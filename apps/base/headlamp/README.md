# Headlamp

Kubernetes web UI, installed from the official chart
(`https://kubernetes-sigs.github.io/headlamp/`) via a Flux HelmRelease.

## Access

No ingress on purpose: the UI is only reachable through a port-forward.

```sh
kubectl -n headlamp port-forward svc/headlamp 8080:80
# then open http://localhost:8080
```

## Logging in

Headlamp asks for a bearer token. The chart creates a `headlamp`
ServiceAccount bound to `cluster-admin`; mint a short-lived token for it:

```sh
kubectl -n headlamp create token headlamp --duration=24h
```

Anyone holding that token has full cluster access. Don't add an ingress or a
tunnel route without OIDC or Cloudflare Access in front of it.
