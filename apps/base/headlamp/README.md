# Headlamp

Kubernetes web UI, installed from the official chart
(`https://kubernetes-sigs.github.io/headlamp/`) via a Flux HelmRelease.

## Access

LAN-only. The ingress host is set in `apps/<env>/headlamp` (staging:
http://headlamp.ryanrhodes.io), resolved by a DNS-only (grey cloud) Cloudflare
A record pointing at the node's LAN IP, or an `/etc/hosts` entry.

## Logging in

Headlamp asks for a bearer token. The chart creates a `headlamp`
ServiceAccount bound to `cluster-admin`; mint a short-lived token for it:

```sh
kubectl -n headlamp create token headlamp --duration=24h
```

Anyone holding that token has full cluster access. Keep it LAN-only: don't
route it through the Cloudflare tunnel without OIDC or Cloudflare Access in
front of it.
