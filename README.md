# grafana

Ler a doc 01-assume-unchanged para não fazer commit dos datasource de desenvolvimento

## Dashboards que leem o Loki

| Arquivo | Dashboard | Precisa de |
|---|---|---|
| `dashboards/loki/logs-by-deployment.json` | Logs por namespace e deployment | fluent-bit com o filtro `kubernetes` (campo `kubernetes.pod_name` no texto); labels `namespace` e `container` no Loki; kube-state-metrics no Prometheus (`kube_deployment_created`, `kube_statefulset_created`, `kube_daemonset_created`, `kube_cronjob_created`, `kube_job_owner`, `kube_pod_info`), para as listas de workload e de pod |
| `dashboards/istio/response-time-by-url.json` | Tempo de resposta por URL | access log do Istio em JSON; labels `namespace`, `container` e `service_name` no Loki; gateways no namespace `l1-gw-istio` |

Os dois escolhem o data source por variável. O de logs tem um link no topo para o de tempo de resposta: instale os dois.

Este repositório é público: dashboard não leva nome de cliente, domínio, conta da AWS nem nome de aplicação.
