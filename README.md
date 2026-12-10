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
    │               ├── Namespace: healthcheck
    │               │       ├── Deployment (healthcheck-api)
    │               │       ├── Service (ClusterIP)
    │               │       └── Ingress
    │               │
    │               └── Namespace: monitoring
    │                       ├── Prometheus
    │                       ├── Grafana
    │                       └── kube-state-metrics / node-exporter
    │
    └── http://localhost → Ingress → application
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

# 4. Access the application (no port-forward needed)
curl http://localhost/health
# → {"status":"healthy"}

# 5. Access Grafana (still uses port-forward)
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# → http://localhost:3000  (admin / admin)
```

## Accessing the Application (Ingress)

The health-check API is exposed via Ingress on the local kind cluster.

```powershell
curl http://localhost/health
curl http://localhost/metrics
```

No port-forward is required for the application itself.

## What This Lab Demonstrates

- Kubernetes Deployments, Services, Namespaces, probes and resource limits
- Scaling with `kubectl scale`
- Prometheus metrics and Grafana dashboards
- Common failure modes (ImagePullBackOff, probe failures, CrashLoopBackOff)
- Automated YAML validation on every push/PR
- Ingress with ingress-nginx on kind

## Application Metrics (V1.1)

The Flask health-check API is now instrumented with Prometheus client metrics.

### Metrics exposed

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `http_requests_total` | Counter | method, endpoint, status | Total number of HTTP requests |
| `http_request_duration_seconds` | Histogram | method, endpoint | Request latency in seconds |

These are **application-level** metrics (how the application itself is behaving).  
They complement the **Kubernetes-level** metrics (CPU, memory, pod restarts, etc.) that we already have from kube-state-metrics and node-exporter.

### Viewing the metrics

**Directly from the application**
```powershell
curl http://localhost/metrics
```

**In Prometheus**
```powershell
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
Then open http://localhost:9090 and run:
```
http_requests_total
```
or
```
rate(http_requests_total[1m])
```

### How Prometheus scrapes the application
Prometheus is configured (via `additionalScrapeConfigs` in the Helm values) to scrape the Service:
```
healthcheck-api.healthcheck.svc.cluster.local:80/metrics
```
every 15 seconds.

## Alerting (V1.2)

Two Prometheus alerts are defined for the health-check application:

| Alert | Condition | Severity |
|-------|-----------|----------|
| `HealthcheckAppDown` | Scrape target is missing or down for > 2 minutes | critical |
| `HealthcheckHighErrorRate` | > 5% of requests return 5xx for > 5 minutes | warning |

The rules are defined in `kubernetes/prometheus-rules.yaml` and are automatically loaded by the Prometheus Operator.

You can view their current state in the Prometheus UI under **Alerts**.

## Grafana Dashboard (V1.3)

A custom dashboard called **Healthcheck API** is available in Grafana.

It contains four panels:
- Request Rate
- Error Rate %
- Request Latency (p95)
- Total Requests

The dashboard JSON is stored in the repository at: grafana/dashboard-healthcheck.json

### How to import it again (if needed)

1. Open Grafana → Dashboards → New → Import
2. Upload the `grafana/dashboard-healthcheck.json` file
3. Select the Prometheus data source
4. Click Import

## Cleanup

```powershell
kind delete cluster --name observability-lab
```

## Limitations (honest)

- This is a single-node local cluster. It is excellent for learning but is **not** equivalent to operating a production multi-node cloud cluster.
- No persistent storage or external load balancer is configured.
- Monitoring retention is deliberately short to keep resource usage low.
- Grafana still requires port-forward (only the application is exposed via Ingress).

## Possible Next Steps

- Expose Grafana via Ingress as well
- Add TLS/HTTPS to the Ingress
- Promote the same manifests to a free-tier cloud cluster (e.g. Oracle Cloud, Civo, or Azure free tier)

## CI

Every push and pull request runs `kubeconform` against the manifests in `kubernetes/`.  
Invalid YAML fails the workflow.