# Headlamp

Kubernetes web UI, installed from the official chart
(`https://kubernetes-sigs.github.io/headlamp/`) via a Flux HelmRelease.

## Logging in

Headlamp asks for a bearer token. The chart creates a `headlamp`
ServiceAccount bound to `cluster-admin`; mint a short-lived token for it:

```sh
kubectl -n headlamp create token headlamp --duration=24h
```

Anyone holding that token has full cluster access, so keep the ingress off the
public internet (or behind Cloudflare Access) until OIDC is configured.

## Per-environment values

The ingress host is set in `apps/<env>/headlamp`.
