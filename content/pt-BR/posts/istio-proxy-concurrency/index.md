---
title: "Istio-proxy OOMKilled? Verifique o concurrency: 0"
date: 2027-01-04
description: "No Istio, concurrency: 0 usa todos os cores do host, não o limit do container. Entenda o histórico, por que isso estoura memória e como corrigir."
draft: true
tags: ["istio", "envoy", "kubernetes", "service-mesh", "concurrency", "oomkilled"]
math: false
toc: true
---

Vi esse problema em homologação. O `istio-proxy` estava com CPU request de 1 vCPU, CPU limit de 2 e memória de 1Gi em request e limit. Nada absurdo para um sidecar. O detalhe é que o pod caiu em um node de 32 vCPUs e a configuração de `concurrency` estava em `0`.

Com esses números, o Envoy sobe com 32 worker threads dentro de um container limitado a 2 CPUs e 1Gi de memória. São 16 vezes mais workers do que o limit de CPU comporta, cada um com seu custo próprio, dentro do mesmo teto de memória.

A causa está em uma confusão comum: no Istio, `concurrency: 0` não significa automático. Automático é não definir o campo.

## O que é o concurrency

O `concurrency` define quantas worker threads o Envoy roda. Além delas existe a main thread, responsável por tarefas de controle como configuração e estatísticas agregadas. As conexões são distribuídas entre os workers e ficam presas ao worker que as aceitou.

A referência oficial atual do Istio, na documentação do `ProxyConfig`, é direta:

> The number of worker threads to run. If unset, this will be automatically determined based on CPU limits. If set to 0, all cores on the machine will be used.

Traduzindo os três casos:

- Não definir: o Istio calcula as worker threads a partir do CPU limit do proxy e, se não houver limit definido, usa o CPU request como referência.
- `concurrency: 0`: usa todos os cores da máquina, ou seja, do node.
- Valor positivo: usa exatamente aquele número de worker threads.

O problema é que nem sempre foi assim. E é esse histórico que explica por que tanta gente colocou `0` achando que estava pedindo o comportamento automático.

## O histórico: a semântica mudou entre versões

### Era pré-operator: o default era 0

Nos Helm values antigos, até por volta da versão 1.4, `global.proxy.concurrency` tinha default `0`, com um comentário no estilo "If set to 0 (default), then start worker thread for each CPU thread/core". O template do injector escrevia esse valor no `defaultConfig` do MeshConfig.

Nessa era, `0` era o default gravado na configuração, mesmo sem ninguém ter escolhido isso explicitamente. Quem instalou assim e foi carregando a configuração ao longo dos upgrades pode ter herdado o valor sem perceber.

### Era operator: o default passou a ser 2

Com o operator e os profiles de instalação, a partir da 1.5, o profile default passou a trazer `values.global.proxy.concurrency: 2`. A documentação do `ProxyConfig` por anos disse "Default is 2 worker threads".

Isso muda a leitura de instalações mais novas. Eu uso Istio desde a 1.10, e nessa era `concurrency: 0` nunca foi o default do Istio. Se esse valor aparece em uma mesh que nasceu na 1.10 ou depois, ele veio de configuração explícita, de um template herdado, de values copiados de outra instalação, de uma configuração pensada para gateway aplicada a sidecars, ou de alguma recomendação antiga de que `0` significava automático.

Também investiguei se poderia ser default de ferramenta de gestão da mesh. Não encontrei evidência pública de que o ILM, o IstioLifecycleManager da Solo usado com Gloo Mesh, defina `concurrency: 0` por padrão. Nos exemplos oficiais, o `istioOperatorSpec` do ILM traz itens como access log e `proxyMetadata`, sem concurrency. O ILM basicamente repassa o IstioOperatorSpec para a instalação. Se o valor está lá, o mais provável é que alguém ou algum template interno colocou.

### Sidecar e gateway se comportavam diferente

Durante anos houve uma inconsistência importante, registrada na [issue istio/istio#23470](https://github.com/istio/istio/issues/23470):

- No sidecar, via injector, `concurrency: 0` ou não definir acabava convertido com base nos CPU requests do pod.
- No gateway, `concurrency: 0` ou não definir usava todos os CPUs disponíveis.

A issue descreve o estado confuso da época: a flag `--concurrency` do Envoy, o campo `concurrency` do Istio e o injector não tinham uma semântica única e óbvia. A proposta discutida ali era separar os três casos que hoje estão na documentação: valor positivo usa aquele número de threads, `0` usa todos os CPUs e não definir usa os requests do pod.

Ou seja, a confusão não é só de quem configurou. O próprio projeto reconheceu que o comportamento era inconsistente.

### A posição atual

Nas versões mais recentes, a semântica documentada é a que citei no início: não definir calcula por CPU requests e limits, `0` usa todos os cores da máquina e valor positivo fixa o número de workers.

O efeito prático para quem carregava `concurrency: 0` de uma configuração antiga, ou colocou `0` achando que era automático, é que o sidecar passa a ter uma worker thread por core do node. O problema aparece quando os nodes crescem, mesmo sem nenhuma mudança no deployment. O mesmo pod funciona em um node menor e começa a falhar em um node maior.

| Era ou contexto | Default ou comportamento | O que `0` significava na prática |
|---|---|---|
| Pré-operator, Helm antigo, até ~1.4 | `global.proxy.concurrency: 0` gravado via template | Default herdado da instalação |
| Operator e profile default, 1.5 em diante | Profile default com `concurrency: 2` | Valor explícito, não default |
| Sidecar versus gateway, período da issue #23470 | Comportamento inconsistente entre injector e gateway | No sidecar podia virar cálculo por CPU request; no gateway, todos os cores |
| Posição atual documentada | Não definir calcula por CPU requests e limits | `0` usa todos os cores da máquina |

## Por que a memória estoura

Worker thread do Envoy não é uma thread vazia esperando CPU. Cada worker tem custo próprio:

- Event loop próprio.
- Cópia thread-local do estado de clusters, no cluster manager.
- Connection pools próprios por cluster, host e protocolo.
- Stats e counters thread-local.
- Contexto de TLS e certificados em listeners que terminam TLS.
- Buffers das conexões que caíram naquele worker.

A memória cresce com o número de workers multiplicado pelo tamanho da configuração da mesh, mais as conexões. Em uma mesh grande, a configuração já é um dos maiores consumidores de memória do sidecar. Multiplicar workers multiplica parte desse custo. Com memory limit pequeno, o container bate no teto e é OOMKilled, o que aparece como restart aparentemente aleatório da aplicação.

Tem outro efeito colateral nos connection pools. O contador de circuit breaker, como `max_connections`, é compartilhado entre os workers, mas cada worker mantém seus próprios pools e suas próprias conexões para os upstreams. Com 32 workers, multiplicam-se conexões ociosas, file descriptors e sessões TLS abertas. Na prática, isso pode fazer o proxy bater no teto de `max_connections` mais cedo, e não deixar esse teto maior.

E na CPU não há ganho. Trinta e duas threads disputando um limit de 2 CPUs geram contenção, context switch e throttling, sem throughput adicional.

Resumindo: `concurrency: 0` dimensiona o Envoy pelo tamanho do node, mas quem paga a conta é o memory limit do container.

## Sintomas

- `istio-proxy` OOMKilled sem aumento de tráfego.
- Memória do sidecar muito maior em alguns pods do mesmo deployment, justamente os que caíram em nodes grandes.
- CPU throttling no `istio-proxy` mesmo com uso médio baixo.
- Dezenas de threads `wrk:worker_N` no processo do Envoy.
- Problema aparece depois de migração para instâncias maiores ou de um node pool novo.

## Como diagnosticar

Primeiro, confira o valor configurado no bootstrap do proxy:

```bash
istioctl proxy-config bootstrap <pod> -n <ns> -o json | grep -i concurrency
```

Esse comando mostra o que está no `PROXY_CONFIG`, por exemplo `0` ou o campo ausente. Ele não mostra necessariamente quantas worker threads o Envoy abriu de fato. Para ver o valor efetivo em runtime, consulte o `server_info` do Envoy:

```bash
kubectl exec <pod> -n <ns> -c istio-proxy -- pilot-agent request GET /server_info | jq '.command_line_options.concurrency'
```

Também dá para consultar a estatística correspondente:

```bash
kubectl exec <pod> -n <ns> -c istio-proxy -- pilot-agent request GET '/stats?filter=^server\.concurrency$'
```

Mostrar os dois valores deixa o diagnóstico fechado: o bootstrap diz o que foi configurado e o `server_info` diz o que efetivamente rodou. Se o configurado é `0` e o efetivo é 32 em um node de 32 vCPUs, você achou o problema.

Depois, descubra de onde o valor vem. Os lugares para procurar são o MeshConfig no ConfigMap `istio` em `istio-system`, o IstioLifecycleManager em `istioOperatorSpec.meshConfig.defaultConfig` e `values.global.proxy.concurrency`, annotations `proxy.istio.io/config` nos workloads e recursos `ProxyConfig`.

Compare com os requests e limits do container `istio-proxy` e com o tamanho do node onde o pod caiu. Para a memória do Envoy, o endpoint `localhost:15000/memory` no container do proxy ajuda a separar o que é configuração, conexões e overhead. E se a configuração da mesh for gigante, vale medir com `istioctl proxy-config all <pod>` e considerar um recurso `Sidecar` para escopar o egress. Isso complementa a correção, mas não substitui ajustar o concurrency.

## Como corrigir

A opção preferida na maioria dos casos é remover o `concurrency` e deixar o Istio calcular a partir dos CPU requests e limits. É o comportamento automático que muita gente achava que o `0` fazia.

Se preferir valor explícito, use um número pequeno e coerente com o CPU limit. Por exemplo, `concurrency: 2` com limit de 2 CPUs. A regra prática é CPU limit maior ou igual ao concurrency, porque cada worker pode usar até 1 core.

Para workloads específicos de alto throughput, dá para ajustar por workload com a annotation `proxy.istio.io/config`, junto das annotations `sidecar.istio.io/proxyCPU`, `sidecar.istio.io/proxyCPULimit`, `sidecar.istio.io/proxyMemory` e `sidecar.istio.io/proxyMemoryLimit` proporcionais. Note que essas quatro usam o prefixo `sidecar.istio.io/`, diferente de `proxy.istio.io/config`.

Dois avisos importantes. Primeiro, mudar concurrency exige restart dos workloads afetados, porque esse campo não é aplicado dinamicamente nos proxies que já estão rodando. Segundo, aumentar só o memory limit trata o sintoma. A causa é thread demais para o tamanho do container.

E cuidado ao copiar configuração de gateway para sidecar. Gateway dedicado é outro dimensionamento, com outros requests, limits e memória.

## Conclusão

`concurrency: 0` não é automático. Ele manda o Envoy usar todos os cores do host, ignorando o tamanho que você reservou para o container. Em node grande, isso vira dezenas de worker threads disputando pouco CPU e multiplicando o custo de memória dentro de um limit apertado.

Se a intenção é o Istio dimensionar sozinho, remova o campo. Se a intenção é controlar, fixe um valor coerente com o CPU limit. E se você encontrar um `0` perdido na sua mesh, vale investigar de onde ele veio antes que um node pool novo transforme isso em OOMKilled.

## Referências

- [Istio ProxyConfig](https://istio.io/latest/docs/reference/config/networking/proxy-config/)
- [Istio MeshConfig](https://istio.io/latest/docs/reference/config/istio.mesh.v1alpha1/)
- [Issue istio/istio#23470: Concurrency setting on proxy](https://github.com/istio/istio/issues/23470)
- [Envoy threading model](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/threading)
