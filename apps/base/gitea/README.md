# Gitea

Self-hosted Git service, installed from the official chart
(`https://dl.gitea.com/charts/`) via a Flux HelmRelease. Runs as a single pod
on SQLite. The chart's default Postgres-HA and Valkey cluster are turned off.

## Access

Public, through the Cloudflare tunnel that also serves linkding. The hostname
is routed in `apps/staging/linkding/cloudflare.yaml`, and Gitea's `ROOT_URL`
is set in `apps/<env>/gitea` (staging: https://gitea.ryanrhodes.dev).
Cloudflare terminates HTTPS, so there is no ingress or certificate here.

The hostname needs a proxied (orange cloud) CNAME in Cloudflare with the same
target as `linkding`.

Anonymous visitors only see the login page. Clone over HTTPS with a Gitea
access token. SSH is turned off because the tunnel only carries HTTP.
Cloudflare's free plan limits each upload to 100 MB, so very large pushes can
fail.

## Admin user

The pod's init container waits for a `gitea-admin` Secret. Create it once,
outside git, before the first reconcile or right after it. `admin` is a
reserved name in Gitea, so choose a different username:

```sh
kubectl -n gitea create secret generic gitea-admin \
  --from-literal=username=<you> \
  --from-literal=password="$(openssl rand -base64 24)"
kubectl -n gitea get secret gitea-admin -o jsonpath='{.data.password}' | base64 -d
```

The chart re-applies the Secret's password on every start, so you change the
password by editing the Secret and restarting the pod. Self-registration is
turned off, so you create any other accounts from the admin UI.
