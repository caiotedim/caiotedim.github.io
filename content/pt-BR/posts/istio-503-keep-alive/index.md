---
title: "Erro 503 UC no Istio: como corrigir o keep-alive"
date: 2026-12-29T07:48:48-03:00
description: "Como um desencontro de keep-alive entre Envoy e aplicação gera erros 503 UC esporádicos no Istio, e como corrigir no inbound e outbound."
draft: false
tags: ["istio", "envoy", "kubernetes", "http", "keep-alive", "503", "service-mesh"]
math: false
toc: true
---

Poucas coisas são mais frustrantes do que um erro `503` esporádico: ele aparece de vez em quando, não deixa rastro nos logs da aplicação e some quando você tenta reproduzir. Se o seu serviço roda com Istio, existe um suspeito que vale investigar antes de culpar a aplicação: o desencontro entre os timeouts de *keep-alive* do Envoy e do servidor HTTP da sua aplicação.

Este artigo explica como essa corrida acontece, como diagnosticar pelo access log e pelas métricas do Envoy, e como corrigir nos dois sentidos do tráfego: *inbound*, do sidecar para o seu container, e *outbound*, do sidecar para outros serviços.

## O sintoma

O cenário típico é este: a aplicação está saudável, responde `200` na imensa maioria das requisições, mas uma pequena parcela volta com `503`. Nos logs da aplicação, nada. Quem gerou a resposta foi o Envoy.

A pista está no access log do sidecar. Quando o erro vem dessa corrida, a *response flag* costuma ser `UC`, de *UpstreamConnectionTermination* [^1]: o upstream encerrou a conexão TCP bem no momento em que o Envoy estava enviando a requisição por ela. Ou seja, o Envoy reutilizou uma conexão que o outro lado já estava fechando, e a requisição morreu antes de qualquer resposta.

## Por que conexões persistentes existem

No HTTP/1.1, conexões são persistentes por padrão: a mesma conexão TCP pode carregar várias requisições e respostas em sequência. Isso evita pagar o custo de abrir uma conexão nova — DNS, handshake TCP e, quando há TLS, handshake TLS — a cada chamada.

O problema não é reutilizar conexões. O problema é decidir por quanto tempo uma conexão ociosa continua aberta. Manter conexões abertas para sempre também não é opção: cada conexão consome recursos dos dois lados, e depois de um pico de tráfego você pode ficar com centenas de conexões ociosas ocupando memória e file descriptors. Por isso existem os timeouts de *idle* (ou keep-alive): depois de um tempo sem uso, a conexão é fechada.

## A corrida

A regra que evita o problema é simples de enunciar:

> O timeout de keep-alive do **cliente** deve ser estritamente menor do que o timeout do **servidor**.

Quem deve fechar uma conexão ociosa primeiro é sempre o cliente. Se o servidor fecha primeiro, existe uma janela em que o cliente ainda considera a conexão válida, a escolhe para uma nova requisição e descobre — tarde demais — que o outro lado já encerrou [^7]. Dependendo de quem está no caminho, o cliente enxerga isso como `connection reset`, `502` ou, no caso do Envoy, `503`. (Esse é um problema típico do HTTP/1.1; no HTTP/2, o servidor envia um frame `GOAWAY` para avisar que vai encerrar a conexão de forma graciosa antes de fechá-la.)

Agora olhe para os padrões. O Envoy mantém conexões HTTP ociosas por **1 hora** por padrão, tanto no listener (downstream) quanto nos clusters (upstream) [^2]. Já os servidores de aplicação costumam fechar bem antes: o Node.js, por exemplo, usa 5 segundos de `keepAliveTimeout` por padrão — com mais 1 segundo de buffer (`keepAliveTimeoutBuffer`) nas versões mais recentes, totalizando 6 segundos efetivos antes de destruir o socket [^3]. Outros servidores ficam na casa das dezenas de segundos.

No Istio, o Envoy é cliente em dois lugares:

- **Inbound:** o sidecar recebe o tráfego e repassa para o container da sua aplicação. Nessa conversa, o Envoy é o cliente e a sua aplicação é o servidor. Se a aplicação fecha a conexão ociosa em 5 segundos e o Envoy só fecharia em 1 hora, a corrida está armada.
- **Outbound:** o sidecar chama outro serviço — outro sidecar, um gateway, um load balancer ou um host externo. Aqui também vale a mesma regra: o timeout do Envoy precisa ser menor do que o de quem recebe a chamada.

É por isso que o erro é esporádico e difícil de reproduzir: ele só acontece quando uma requisição chega exatamente no instante em que o servidor está fechando a conexão ociosa. Com tráfego constante, as conexões quase nunca ficam ociosas tempo suficiente. O problema aparece justamente nos momentos de tráfego espaçado — por exemplo, requisições em intervalos próximos ao timeout do servidor.

## Como diagnosticar o 503 UC

Dois sinais ajudam a confirmar a hipótese:

1. **Access log com `503 UC`.** Se os `503` vêm acompanhados da flag `UC`, o upstream fechou a conexão com uma requisição em andamento. Vale lembrar que `UC` também pode aparecer quando o processo do upstream morre no meio da requisição, então o contexto importa: `UC` esporádico, com a aplicação saudável, aponta para a corrida de keep-alive.

2. **Métricas do Envoy.** A métrica `envoy_cluster_upstream_cx_destroy_remote_with_active_rq` conta quantas conexões foram fechadas pelo outro lado enquanto havia uma requisição ativa nelas [^4]. Se esse contador cresce junto com os `503`, você encontrou a sua corrida.

## A correção inbound (Sidecar)

Para o tráfego que chega no seu pod, quem controla o timeout do cluster inbound do sidecar é o recurso `Sidecar` do Istio, no campo `inboundConnectionPool.http.idleTimeout` [^5].

O exemplo abaixo aplica a configuração para toda a mesh, a partir do namespace raiz do Istio. O valor de `4s` faz sentido se o servidor da sua aplicação fecha conexões ociosas em 5 segundos: o Envoy passa a fechar antes. Ajuste o número para a sua realidade — o importante é ele ser **menor** do que o keep-alive da aplicação. Se o cluster já tiver um recurso `Sidecar` chamado `default` em `istio-system`, adicione o bloco `inboundConnectionPool` nele em vez de sobrescrever o recurso existente.

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: istio-system
spec:
  inboundConnectionPool:
    http:
      # Deve ser menor do que o keep-alive do servidor da aplicação.
      idleTimeout: 4s
```

Se preferir um escopo menor, o mesmo recurso pode ser aplicado por namespace ou por workload, usando `workloadSelector`. Começar por um namespace ou por um serviço específico é uma boa forma de validar o efeito antes de aplicar para a mesh inteira.

A alternativa é o caminho inverso: aumentar o keep-alive do servidor da aplicação para ficar acima do timeout do Envoy. Isso também resolve, mas exige mexer em cada aplicação — e 1 hora de conexão ociosa aberta no servidor raramente é o que você quer.

## A correção outbound (DestinationRule)

Para as chamadas que saem do sidecar, o timeout é configurado por serviço de destino, no `DestinationRule`, em `trafficPolicy.connectionPool.http.idleTimeout` [^6]. Diferente do inbound — onde o tráfego é local (loopback) e reabrir conexões tem custo quase zero —, no outbound um timeout curto demais aumenta o churn de conexões TCP e handshakes TLS/mTLS.

O exemplo abaixo usa `55s`, adequado para um upstream (como um load balancer ou gateway) que fecha conexões ociosas em 60 segundos:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: meu-servico
spec:
  host: meu-servico
  trafficPolicy:
    connectionPool:
      http:
        # Deve ser menor do que o keep-alive de quem recebe a chamada.
        idleTimeout: 55s
```

Para hosts externos ao cluster, o `DestinationRule` só faz efeito se o host estiver declarado em um `ServiceEntry`. E atenção a um detalhe: essa configuração vale para o tráfego HTTP que o Envoy enxerga. Em conexões HTTPS em que o sidecar apenas repassa o TCP criptografado, quem controla o keep-alive é a sua aplicação, não o Envoy — e aí a regra cliente &lt; servidor precisa ser garantida no cliente HTTP da aplicação.

## E os retries?

A tentação natural é ligar retries no Envoy para "absorver" os `503`. Retry pode ser uma rede de segurança válida para falhas transitórias, mas ele não corrige a corrida: as conexões continuam sendo fechadas pelo servidor no meio do caminho, e sob carga os retries simultâneos podem estourar o limite do Envoy, trocando o `UC` por um `UO` (*UpstreamOverflow*) [^4]. Corrija o timeout primeiro; retry, se fizer sentido, vem depois — e apenas para requisições idempotentes.

## Conclusão

Quando os `503` esporádicos aparecerem sem rastro na aplicação, o checklist para investigar e corrigir é curto:

- Procure `503 UC` nos access logs e acompanhe `envoy_cluster_upstream_cx_destroy_remote_with_active_rq`.
- Para cada par cliente/servidor, garanta que o timeout de keep-alive do cliente seja estritamente menor do que o do servidor.
- No inbound, ajuste com `Sidecar` (`inboundConnectionPool.http.idleTimeout`).
- No outbound, ajuste com `DestinationRule` (`trafficPolicy.connectionPool.http.idleTimeout`), lembrando do `ServiceEntry` para hosts externos.
- Não use retry como correção para um problema de timeout.

Quem fecha a conexão ociosa primeiro deve ser sempre o cliente. Quando essa ordem se inverte, o `503` aparece — sem deixar rastro na aplicação.

## Referências

[^1]: Envoy Proxy, access log response flags: https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage
[^2]: Envoy Proxy, como configurar timeouts: https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/timeouts.html
[^3]: Node.js, `server.keepAliveTimeout`: https://nodejs.org/api/http.html
[^4]: Kai Burjack, "Fixing 503 Errors When Using Istio/Envoy": https://medium.com/hamburger-berater-team/fixing-503-errors-when-using-istio-envoy-bf63aa720826
[^5]: Istio, referência do recurso Sidecar: https://istio.io/latest/docs/reference/config/networking/sidecar/
[^6]: Istio, referência do recurso DestinationRule: https://istio.io/latest/docs/reference/config/networking/destination-rule/
[^7]: Kai Burjack, "HTTP/1.1 Persistent Connections: Cause for HTTP 502/503 Errors": https://medium.com/hamburger-berater-team/http-1-1-persistent-connections-cause-for-http-502-503-errors-530552d35326
