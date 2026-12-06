# Headlamp

Kubernetes web UI, installed from the official chart
(`https://kubernetes-sigs.github.io/headlamp/`) via a Flux HelmRelease.

## Access

No hostname on purpose. The service is a NodePort, so the UI is at
`http://<node-ip>:30080` from the LAN (staging: http://192.168.1.188:30080).

## Logging in

Headlamp asks for a bearer token. The chart creates a `headlamp`
ServiceAccount bound to `cluster-admin`; mint a short-lived token for it:

```sh
kubectl -n headlamp create token headlamp --duration=24h
```

Anyone holding that token has full cluster access, and the port is open to the
whole LAN. Don't add an ingress or a tunnel route without OIDC or Cloudflare
Access in front of it.
