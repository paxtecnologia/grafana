# grafana

Ler a doc 01-assume-unchanged para não fazer commit dos datasource de desenvolvimento

## Dashboards que leem o Loki

| Arquivo | Dashboard | Precisa de |
|---|---|---|
| `dashboards/loki/logs-by-deployment.json` | Logs por namespace e deployment | fluent-bit com o filtro `kubernetes` (campo `kubernetes.pod_name` no texto); labels `namespace`, `container` e `service_name` no Loki; `kube_pod_info` no Prometheus, para a lista de pods |
| `dashboards/istio/response-time-by-url.json` | Tempo de resposta por URL | access log do Istio em JSON; labels `namespace`, `container` e `service_name` no Loki; gateways no namespace `l1-gw-istio` |

Os dois escolhem o data source por variável. O de logs tem um link no topo para o de tempo de resposta: instale os dois.

Este repositório é público: dashboard não leva nome de cliente, domínio, conta da AWS nem nome de aplicação.
