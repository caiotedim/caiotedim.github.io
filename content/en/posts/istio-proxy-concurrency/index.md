---
title: "Istio-proxy OOMKilled? Check concurrency: 0"
date: 2027-01-04
description: "In Istio, concurrency: 0 uses every host core, not your container limit. Learn the version history, why memory spikes, and how to fix it."
draft: true
tags: ["istio", "envoy", "kubernetes", "service-mesh", "concurrency", "oomkilled"]
math: false
toc: true
---

I ran into this issue in staging. The `istio-proxy` container had a CPU request of 1 vCPU, a CPU limit of 2, and 1Gi of memory for both request and limit. Nothing out of the ordinary for a sidecar. The catch was that the pod landed on a 32-vCPU node, and `concurrency` was set to `0`.

With those numbers, Envoy spins up 32 worker threads inside a container capped at 2 CPUs and 1Gi of memory. That's 16 times more workers than the CPU limit can support, each carrying its own overhead under the same memory ceiling.

The root cause is a common misconception: in Istio, `concurrency: 0` doesn't mean automatic. Automatic means leaving the field unset.

## What concurrency actually controls

The `concurrency` setting defines how many worker threads Envoy runs. Alongside them is the main thread, which handles control tasks such as configuration updates and aggregated stats. Connections are distributed across workers and stay pinned to the worker that accepted them.

Istio's current official `ProxyConfig` documentation is clear about this:

> The number of worker threads to run. If unset, this will be automatically determined based on CPU limits. If set to 0, all cores on the machine will be used.

In practice, that gives you three behaviors:

- **Unset:** Istio calculates worker threads from the proxy's CPU limit, falling back to the CPU request if no limit is set.
- **`concurrency: 0`:** Uses all cores on the machine, meaning the entire node.
- **Positive integer:** Runs that exact number of worker threads.

The catch is that it wasn't always this way. That version history is the reason so many teams ended up with `0` thinking they had configured automatic scaling.

## The history: how the semantics changed across versions

### Pre-operator era: the default was 0

In older Helm values, up to around Istio 1.4, `global.proxy.concurrency` defaulted to `0`, with a comment along the lines of *"If set to 0 (default), then start worker thread for each CPU thread/core."* The injector template wrote that value straight into MeshConfig's `defaultConfig`.

Back then, `0` was baked into the configuration by default, even if nobody explicitly chose it. Teams that installed Istio in that era and carried their config forward through upgrades could easily inherit the value without noticing.

### Operator era: the default became 2

With the operator and installation profiles starting in 1.5, the default profile switched to `values.global.proxy.concurrency: 2`. For years, the `ProxyConfig` docs stated *"Default is 2 worker threads."*

That changes how you read newer installations. I've been using Istio since 1.10, and in this era `concurrency: 0` was never an Istio default. If you see it in a mesh created on 1.10 or later, it came from somewhere else: an explicit override, an inherited template, values copied from another cluster, a gateway configuration reused for sidecars, or outdated advice claiming `0` meant automatic.

I also checked whether mesh management tools set it by default. I found no public evidence that Solo's IstioLifecycleManager (ILM), used with Gloo Mesh, sets `concurrency: 0` out of the box. In official examples, the ILM `istioOperatorSpec` includes settings like access logs and `proxyMetadata`, with no concurrency field. ILM essentially passes `IstioOperatorSpec` through to the installation, so if `0` is there, someone or an internal template almost certainly put it there.

### Sidecars and gateways behaved differently

For years, there was a notable inconsistency tracked in [issue istio/istio#23470](https://github.com/istio/istio/issues/23470):

- On sidecars, via the injector, `concurrency: 0` or leaving it unset could end up being computed from the pod's CPU requests.
- On gateways, `concurrency: 0` or leaving it unset used all available CPUs.

The issue lays out how confusing things were at the time: Envoy's `--concurrency` flag, Istio's `concurrency` field, and the injector didn't share a single, obvious semantic. The proposal discussed there was to separate the three cases we see documented today: a positive number sets that exact thread count, `0` uses all host CPUs, and unset derives it from the pod's resource settings.

In short, the confusion wasn't just on users. The project itself acknowledged the behavior was inconsistent.

### Where things stand today

In recent versions, the documented behavior is the one from the start of this post: unset calculates from CPU limits (or requests), `0` uses all cores on the machine, and a positive value pins the worker count.

The practical fallout for anyone carrying `concurrency: 0` from an older config, or setting `0` assuming it's automatic, is that the sidecar spawns one worker thread per node core. The problem surfaces as soon as your nodes get bigger, even if the deployment itself never changed. The exact same pod runs fine on a smaller node and starts crashing on a larger one.

| Era or context | Default or behavior | What `0` meant in practice |
|---|---|---|
| Pre-operator, legacy Helm, up to ~1.4 | `global.proxy.concurrency: 0` written via template | Default inherited from installation |
| Operator and default profile, 1.5 onward | Default profile with `concurrency: 2` | Explicit value, not the default |
| Sidecar vs. gateway, issue #23470 era | Inconsistent behavior between injector and gateway | Sidecars could fall back to CPU requests; gateways used all cores |
| Current documented behavior | Unset calculates from CPU limits/requests | `0` uses all cores on the machine |

## Why memory spikes

An Envoy worker thread isn't an idle thread waiting for CPU. Each worker carries its own footprint:

- Its own event loop.
- A thread-local copy of cluster state in the cluster manager.
- Its own connection pools per cluster, host, and protocol.
- Thread-local stats and counters.
- TLS contexts and certificates on listeners that terminate TLS.
- Buffers for every connection pinned to that worker.

Memory scales with the number of workers multiplied by the size of your mesh configuration, plus active connections. In a large mesh, configuration alone is already one of the biggest memory consumers in the sidecar. Multiplying workers multiplies part of that cost. With a tight memory limit, the container hits the ceiling and gets OOMKilled, showing up as seemingly random application restarts.

There's another side effect in the connection pools. Circuit breaker counters like `max_connections` are shared across workers, but each worker maintains its own pools and its own upstream connections. With 32 workers, you multiply idle connections, file descriptors, and open TLS sessions. In practice, that can cause the proxy to hit `max_connections` *sooner*, rather than giving you more headroom.

And you get zero CPU benefit. Thirty-two threads fighting over a 2-CPU limit only produce contention, context switching, and throttling, with no extra throughput.

Bottom line: `concurrency: 0` sizes Envoy to the node, while your container's memory limit pays the bill.

## Symptoms

- `istio-proxy` getting OOMKilled with no traffic increase.
- Sidecar memory running much higher on specific pods of the same deployment, specifically the ones scheduled on larger nodes.
- CPU throttling on `istio-proxy` despite low average usage.
- Dozens of `wrk:worker_N` threads inside the Envoy process.
- Issues starting right after migrating to larger instance types or adding a new node pool.

## How to diagnose it

First, check the configured value in the proxy bootstrap:

```bash
istioctl proxy-config bootstrap <pod> -n <ns> -o json | grep -i concurrency
```

This shows what's in `PROXY_CONFIG`, for example `0` or an unset field. It doesn't necessarily show how many worker threads Envoy actually started. To check the effective runtime value, query Envoy's `server_info`:

```bash
kubectl exec <pod> -n <ns> -c istio-proxy -- pilot-agent request GET /server_info | jq '.command_line_options.concurrency'
```

You can also check the corresponding stat:

```bash
kubectl exec <pod> -n <ns> -c istio-proxy -- pilot-agent request GET '/stats?filter=^server\.concurrency$'
```

Cross-checking both values closes the loop: bootstrap tells you what was configured, and `server_info` tells you what actually ran. If configured is `0` and effective is 32 on a 32-vCPU node, you've found your bug.

Next, trace where the value is coming from. Check MeshConfig in the `istio` ConfigMap under `istio-system`, your IstioLifecycleManager (`istioOperatorSpec.meshConfig.defaultConfig` and `values.global.proxy.concurrency`), `proxy.istio.io/config` annotations on workloads, and `ProxyConfig` resources.

Compare that against the `istio-proxy` container's requests and limits and the size of the node hosting the pod. For Envoy memory breakdown, `localhost:15000/memory` inside the proxy container helps separate configuration, connections, and overhead. If your mesh config is huge, measure it with `istioctl proxy-config all <pod>` and consider a `Sidecar` resource to scope egress. That complements the fix, though it doesn't replace fixing concurrency.

## How to fix it

In most cases, the best option is to remove `concurrency` altogether and let Istio calculate it from CPU limits and requests. That's the automatic behavior most people thought `0` gave them.

If you prefer an explicit value, pick a small number that matches your CPU limit, for example `concurrency: 2` with a 2-CPU limit. A good rule of thumb is keeping your CPU limit greater than or equal to concurrency, since each worker can use up to 1 core.

For specific high-throughput workloads, you can tune it per workload using the `proxy.istio.io/config` annotation alongside proportional `sidecar.istio.io/proxyCPU`, `sidecar.istio.io/proxyCPULimit`, `sidecar.istio.io/proxyMemory`, and `sidecar.istio.io/proxyMemoryLimit` annotations. Note that those four use the `sidecar.istio.io/` prefix, unlike `proxy.istio.io/config`.

Two important caveats. First, changing concurrency requires restarting affected workloads, since it isn't applied dynamically to running proxies. Second, bumping only the memory limit treats the symptom. The root cause is too many threads for the container's size.

And be careful when copying gateway configs to sidecars. Dedicated gateways have a completely different sizing profile, with different requests, limits, and memory budgets.

## Conclusion

`concurrency: 0` isn't automatic. It tells Envoy to use every core on the host, ignoring the resources you reserved for the container. On large nodes, that turns into dozens of worker threads competing for limited CPU and multiplying memory overhead inside a tight limit.

If you want Istio to size workers automatically, remove the field. If you want explicit control, pin a value that matches your CPU limit. And if you spot a stray `0` in your mesh, track down where it came from before a new node pool turns it into OOMKilled pods.

## References

- [Istio ProxyConfig](https://istio.io/latest/docs/reference/config/networking/proxy-config/)
- [Istio MeshConfig](https://istio.io/latest/docs/reference/config/istio.mesh.v1alpha1/)
- [Issue istio/istio#23470: Concurrency setting on proxy](https://github.com/istio/istio/issues/23470)
- [Envoy threading model](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/threading)
