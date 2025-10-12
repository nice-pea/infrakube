# npchat on Kubernetes

## Structure

- `namespace.yaml` — target namespace definition (`npchat`).
- `deployment.yaml` — application deployment with probes and resource limits.
- `service.yaml` — cluster service on port `8080`.
- `ingress.yaml` — Traefik ingress routing `api.npchat.dsaime.ru` to the service.
- `kustomization.yaml` — bundles manifests and manages config/secret generators.

## Configuration

Populate the `npchat-config` ConfigMap and `npchat-secrets` Secret with production values before applying:

- Update callback URLs in `kustomization.yaml` if they differ between environments.
- Replace all `changeme` entries in the secret generator (or remove them and use `kubectl create secret ...`).
- The default PostgreSQL DSN expects an in-cluster service named `postgres`. Adjust as needed.

To apply:

```bash
kubectl apply -k kube/npchat
```

## Continuous Delivery

Current GitHub Actions workflow connects over SSH to restart the Docker Compose service. After migrating to Kubernetes, update the workflow to:

1. Authenticate to the target cluster (for example via `kubectl` + `kubeconfig` or OIDC).
2. Push the new image tag to the deployment:
   ```bash
   kubectl set image deployment/npchat npchat=ghcr.io/nice-pea/npchat:${GITHUB_SHA}
   ```
   or apply a rendered manifest with the new image reference.
3. Optionally wait for the rollout to finish:
   ```bash
   kubectl rollout status deployment/npchat
   ```

This keeps the CD pipeline in GitHub Actions while leveraging Kubernetes rolling updates instead of Compose restarts.
