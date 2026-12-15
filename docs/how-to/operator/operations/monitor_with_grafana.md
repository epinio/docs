---
sidebar_label: Monitor with Grafana
sidebar_position: 14
title: Monitor Epinio with Grafana
description: How to scrape Epinio metrics with Prometheus, ship its logs to Loki, and import the Epinio Grafana dashboard
keywords: [epinio, kubernetes, prometheus, grafana, loki, monitoring, observability, rancher monitoring, servicemonitor]
doc-type: [how-to]
doc-topic: [epinio, how-to, observability, monitoring]
doc-persona: [epinio-operator]
---

Epinio publishes Prometheus metrics about its API, builds and deploys,
and every Epinio pod writes its logs to stdout. This guide points the
Prometheus, Loki and Grafana you already run at those, then imports the
Epinio dashboard so build times, startup times, API errors, load and
logs sit on one page.

This guide does not cover installing Prometheus, Loki or Grafana.

## Prerequisites

- Epinio 1.14.5 or later, both the server image and the Helm chart.
- Prometheus in the cluster, with kube-state-metrics.
- Loki, with a node agent that ships pod logs (Alloy, Promtail or
  Fluent Bit).
- Grafana, with Prometheus and Loki data sources.
- The values file you installed Epinio with.

## Enable the metrics endpoint

The metrics endpoint is off by default. Set a port for it in your
Epinio values file:

```yaml title="epinio-values.yaml"
server:
  metrics:
    port: 9100
```

Apply the change:

```bash
helm upgrade epinio epinio/epinio --namespace epinio \
    --version <your version> -f epinio-values.yaml
```

The chart adds a `metrics` port to the `epinio-server` container and
Service, and the `prometheus.io/scrape`, `prometheus.io/port` and
`prometheus.io/path` annotations to the server pod.

:::note The endpoint is cluster-internal
The metrics port has no authentication and the Epinio Ingress does not
route it; the Ingress only forwards `/api`, `/wapi` and `/ready`. If
other tenants share the cluster, restrict the port further with a
NetworkPolicy.
:::

## Check the endpoint

Read the metrics through the Kubernetes API proxy:

```bash
kubectl get --raw \
    /api/v1/namespaces/epinio/services/epinio-server:metrics/proxy/metrics \
    | grep '^epinio_'
```

You should see these series:

| Metric | Labels | Counts |
|---|---|---|
| `epinio_http_requests_total` | `method`, `route`, `status` | API requests. Unknown paths use the route `unmatched`. |
| `epinio_staging_completed_total` | `status` | Finished builds, `success` or `failure` |
| `epinio_deployments_total` | `status` | Deploys started through the API, including restarts and environment, configuration and scale changes |
| `epinio_build_info` | `version` | Always 1. Carries the server version. |

The build and deploy counters have no app label. Per-app numbers come
from kube-state-metrics in the next step.

## Point Prometheus at Epinio

### Scrape the server

If your Prometheus discovers annotated pods, as the community
`prometheus` chart does by default, it scrapes the server once the pod
restarts. Skip to [Allow Epinio labels in kube-state-metrics](#allow-epinio-labels-in-kube-state-metrics).

If you run the Prometheus Operator (kube-prometheus-stack or Rancher
Monitoring), it ignores the annotations. Add a ServiceMonitor for the
`metrics` port instead:

```yaml title="servicemonitor.yaml"
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: epinio-server
  namespace: epinio
  labels:
    # kube-prometheus-stack only: its Helm release name
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: epinio-server
      app.kubernetes.io/part-of: epinio
  endpoints:
    - port: metrics
```

Set the `release` label to match your install:

| Operator install | Needs the `release` label? |
|---|---|
| Rancher Monitoring | No. It selects every ServiceMonitor in every namespace. Drop the label. |
| kube-prometheus-stack, default values | Yes. Its Prometheus only selects ServiceMonitors labeled `release: <its Helm release name>`. Without it, the ServiceMonitor is ignored and no error is reported. |
| kube-prometheus-stack with `serviceMonitorSelectorNilUsesHelmValues: false` | No, same as Rancher Monitoring. |

If you are not sure which labels your Prometheus selects, print its
selector:

```bash
kubectl get prometheus -A \
    -o jsonpath='{.items[*].spec.serviceMonitorSelector}'
```

An empty selector, `{}`, selects every ServiceMonitor.

Apply the ServiceMonitor:

```bash
kubectl apply -f servicemonitor.yaml
```

### Allow Epinio labels in kube-state-metrics

Build and startup times come from kube-state-metrics, which drops
Kubernetes labels unless you allow them. Allow Epinio's labels on Jobs
and Pods so a staging Job and an app pod can be tied to their app and
namespace. Add this to your kube-state-metrics values:

```yaml title="kube-state-metrics values"
metricLabelsAllowlist:
  - jobs=[app.kubernetes.io/name,app.kubernetes.io/part-of,app.kubernetes.io/component]
  - pods=[app.kubernetes.io/name,app.kubernetes.io/part-of,app.kubernetes.io/component]
```

Epinio sets these labels:

| Label | On a staging Job | On an app pod |
|---|---|---|
| `app.kubernetes.io/component` | `staging` | `application` |
| `app.kubernetes.io/name` | App name | App name |
| `app.kubernetes.io/part-of` | Epinio namespace | Epinio namespace |

## Point the log agent at Epinio

Any agent that ships pod logs works. Copy these pod labels into Loki
labels so the dashboard can filter on them:

| Loki label | From pod label |
|---|---|
| `app` | `app.kubernetes.io/name` |
| `component` | `app.kubernetes.io/component` |
| `epinio_namespace` | `app.kubernetes.io/part-of` |
| `stage_id` | `epinio.io/stage-id` (staging pods) |
| `container` | Container name |

With Alloy, add these rules to your `discovery.relabel` block:

```alloy title="Alloy discovery.relabel rules"
rule {
  source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
  target_label  = "app"
}
rule {
  source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_component"]
  target_label  = "component"
}
rule {
  source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_part_of"]
  target_label  = "epinio_namespace"
}
rule {
  source_labels = ["__meta_kubernetes_pod_label_epinio_io_stage_id"]
  target_label  = "stage_id"
}
rule {
  source_labels = ["__meta_kubernetes_pod_container_name"]
  target_label  = "container"
}
```

:::tip Filter builds by Epinio namespace
Staging pods run in the Epinio system namespace, not the app's. Filter
builds by `epinio_namespace`, not by the Kubernetes `namespace` label.
:::

## Import the dashboard

1. Download <a href="pathname:///dashboards/epinio-dashboard.json" download>`epinio-dashboard.json`</a>.
2. In Grafana, open **Dashboards**, **New**, **Import**, and upload the
   file.
3. Pick your Prometheus and Loki data sources in the selectors at the
   top of the dashboard.

Once data arrives, the dashboard looks like this:

![The Epinio Grafana dashboard, with the whole-install section above the per-app section](./epinio-grafana-dashboard.png)

The dashboard has two sections:

| Section | Panels | Filters |
|---|---|---|
| Whole install | Builds and deploys succeeded and failed, API requests per second by status, API non-2xx responses by route, Epinio server CPU and memory, Epinio server errors and warnings | Not affected by Namespace and App. Epinio's counters have no app label, and the other panels watch the server itself. |
| Per app | Build duration, app startup, app CPU, app memory, staging logs, app logs | Follow Namespace and App. With both on All, the log panels interleave every build and every app. |

## Build your own panels

The dashboard is a starting point. Use these queries to build panels of
your own:

| To show | Query |
|---|---|
| API error rate by route | `sum by (route, status) (rate(epinio_http_requests_total{status!~"2.."}[5m]))` |
| Build failure ratio | `sum(rate(epinio_staging_completed_total{status="failure"}[1h])) / sum(rate(epinio_staging_completed_total[1h]))` |
| Build seconds per app | `(kube_job_status_completion_time - kube_job_status_start_time) * on (namespace, job_name) group_left (label_app_kubernetes_io_name) kube_job_labels{label_app_kubernetes_io_component="staging"}` |
| Startup seconds per pod | `(kube_pod_status_ready_time - kube_pod_created) * on (namespace, pod) group_left (label_app_kubernetes_io_name) kube_pod_labels{label_app_kubernetes_io_component="application"}` |
| One build's log | `{stage_id="<stage id>"}` |
| One app's log | `{component="application", epinio_namespace="workspace", app="myapp"}` |
