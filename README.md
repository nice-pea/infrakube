# Kubernetes Manifests

This directory contains Kubernetes manifests for services managed in this repository. Apply everything at once with:

```bash
kubectl apply -k kube
```

- `namespaces` — base namespaces (`infra`, `observability`) created for shared services.
- `traefik` — ingress controller with Cloudflare DNS resolver, dashboard ingress route, and basic‑auth middlewares.
- `npchat` — application workload migrated from Docker Compose.
- `infrabot` — Telegram bot service with HTTP probe and Traefik ingress.
- `adminer`, `pgadmin4` — database tooling deployments exposed through Traefik.
- `grafana`, `prometheus`, `loki`, `vector` — observability stack with persistent storage and RBAC.

Secrets in the manifests are placeholders. Replace them with real values or source them from your external secret management workflow before applying.
