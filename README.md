# Kubernetes Observability Lab

A beginner-friendly, fully local Kubernetes + Observability project for learning and portfolio use.

This lab deploys a simple health-check API onto a local kind cluster, adds health probes and resource limits, installs Prometheus + Grafana, and demonstrates practical troubleshooting and CI validation of Kubernetes manifests.

**Cost: £0** — everything runs on the local machine. No cloud account required.

## Architecture

```
Windows host
    │
    ├── Docker Desktop
    │       └── kind cluster ("observability-lab")
    │               ├── Ingress (ingress-nginx)
    │               │       ├── /health + /metrics  → healthcheck-api
    │               │       └── /grafana            → Grafana
    │               │
    │               ├── Namespace: healthcheck
    │               │       ├── Deployment (healthcheck-api)
    │               │       ├── Service
    │               │       └── Ingress
    │               │
    │               └── Namespace: monitoring
    │                       ├── Prometheus
    │                       ├── Grafana
    │                       └── kube-state-metrics / node-exporter
    │
    └── http://localhost → Ingress
```

## Technologies

- Kubernetes (kind)
- Docker
- kubectl
- Prometheus + Grafana (kube-prometheus-stack)
- prometheus-client (Python)
- ingress-nginx
- GitHub Actions + kubeconform
- PowerShell on Windows

## Prerequisites

- Docker Desktop (WSL 2 backend recommended)
- kubectl
- kind
- Helm 3
- Git

## Quick Start

```powershell
# 1. Create the kind cluster (with Ingress port mappings)
kind create cluster --name observability-lab --config kind-config.yaml

# 2. Load the local health-check image
kind load docker-image healthcheck-api:latest --name observability-lab

# 3. Deploy the application + Ingress
kubectl apply -f kubernetes/

# 4. Install the monitoring stack
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack `
  --namespace monitoring --create-namespace `
  -f monitoring/values.yaml `
  --wait --timeout 5m

# 5. Access the services
curl http://localhost/health
# → {"status":"healthy"}

# Grafana
# → http://localhost/grafana/
```

## Accessing the Services

| Service              | URL                          | Notes                                      |
|----------------------|------------------------------|--------------------------------------------|
| Health check         | http://localhost/health      | Ingress                                    |
| Metrics              | http://localhost/metrics     | Ingress                                    |
| Grafana              | http://localhost/grafana/    | Ingress (username: `admin`)                |
| Prometheus UI        | http://localhost:9090        | Still uses port-forward                    |

### Grafana password

The Grafana admin password is stored in a Kubernetes secret. Retrieve it with:

```powershell
kubectl get secret monitoring-grafana -n monitoring -o jsonpath="{.data.admin-password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

### Prometheus UI (optional)

```powershell
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

## What This Lab Demonstrates

- Kubernetes Deployments, Services, Namespaces, probes and resource limits
- Scaling with `kubectl scale`
- Prometheus metrics and Grafana dashboards
- Common failure modes (ImagePullBackOff, probe failures, CrashLoopBackOff)
- Automated YAML validation on every push/PR
- Ingress with ingress-nginx on kind
- Application metrics instrumentation
- Basic Prometheus alerting
- Custom Grafana dashboard
- Exposing Grafana via Ingress with correct subpath configuration

## Application Metrics (V1.1)

The Flask health-check API is instrumented with Prometheus client metrics.

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `http_requests_total` | Counter | method, endpoint, status | Total number of HTTP requests |
| `http_request_duration_seconds` | Histogram | method, endpoint | Request latency in seconds |

These are **application-level** metrics. They complement the Kubernetes-level metrics (CPU, memory, pod restarts, etc.) provided by kube-state-metrics and node-exporter.

### Viewing the metrics

```powershell
curl http://localhost/metrics
```

In Prometheus:
```
http_requests_total
rate(http_requests_total[1m])
```

## Alerting (V1.2)

Two Prometheus alerts are defined:

| Alert | Condition | Severity |
|-------|-----------|----------|
| `HealthcheckAppDown` | Scrape target is missing or down for > 2 minutes | critical |
| `HealthcheckHighErrorRate` | > 5% of requests return 5xx for > 5 minutes | warning |

Rules are defined in `kubernetes/prometheus-rules.yaml`.

## Grafana Dashboard (V1.3)

A custom dashboard called **Healthcheck API** is available in Grafana.

Panels:
- Request Rate
- Error Rate %
- Request Latency (p95)
- Total Requests

Dashboard JSON is stored at: `grafana/dashboard-healthcheck.json`

## Ingress

**V1.4** – Health-check API exposed via Ingress  
- Available at `http://localhost/health` and `http://localhost/metrics`

**V1.5** – Grafana exposed via Ingress  
- Available at `http://localhost/grafana/`
- Dedicated Ingress resource (`kubernetes/grafana-ingress.yaml`)
- Configured `GF_SERVER_ROOT_URL` and `GF_SERVER_SERVE_FROM_SUB_PATH` to prevent redirect loops when serving Grafana under a subpath

## Cleanup

```powershell
kind delete cluster --name observability-lab
```

## Limitations (honest)

- This is a single-node local cluster. It is excellent for learning but is **not** equivalent to operating a production multi-node cloud cluster.
- No persistent storage or external load balancer is configured.
- Monitoring retention is deliberately short to keep resource usage low.
- Prometheus UI still requires port-forward.

## Possible Next Steps

- Add TLS/HTTPS to the Ingress
- Add Horizontal Pod Autoscaler (HPA)
- Add NetworkPolicies
- Promote the same manifests to a free-tier cloud cluster

## CI

Every push and pull request runs `kubeconform` against the manifests in `kubernetes/`.  
Invalid YAML fails the workflow.