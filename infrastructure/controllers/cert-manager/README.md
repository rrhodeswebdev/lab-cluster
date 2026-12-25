# cert-manager

Issues and renews Let's Encrypt certificates, installed from the official
chart via a Flux HelmRelease. The `letsencrypt` ClusterIssuer lives in
`infrastructure/configs/cert-manager` and is applied once cert-manager is
healthy, because it needs the CRDs.

Certificates are validated through DNS (DNS-01) on Cloudflare, so LAN-only
hosts get trusted certificates without being reachable from the internet.

## Cloudflare token

The issuer reads a Cloudflare API token from a Secret that is created once, by
hand, outside git. The token needs `Zone - DNS - Edit` and `Zone - Zone - Read`
on `ryanrhodes.dev`.

```sh
kubectl create namespace cert-manager   # if Flux hasn't created it yet
read -rsp 'Token: ' T; echo
kubectl -n cert-manager create secret generic cloudflare-api-token \
  --from-literal=api-token="$T"
unset T
```

## Adding HTTPS to an app

Annotate its Ingress with `cert-manager.io/cluster-issuer: letsencrypt` and
add a `tls` block with the host and a `secretName`. See `apps/base/gitea`.
