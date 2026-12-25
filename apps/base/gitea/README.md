# Gitea

Self-hosted Git service, installed from the official chart
(`https://dl.gitea.com/charts/`) via a Flux HelmRelease. Runs as a single pod
on SQLite. The chart's default Postgres-HA and Valkey cluster are turned off.

## Access

LAN-only. The ingress host and Gitea's `ROOT_URL` are set in
`apps/<env>/gitea` (staging: https://gitea.ryanrhodes.dev). The hostname
resolves through a DNS-only (grey cloud) Cloudflare A record that points at
the node's LAN IP, or through an `/etc/hosts` entry.

HTTP redirects to HTTPS. cert-manager issues the certificate from Let's Encrypt;
see `infrastructure/controllers/cert-manager`.

Clone over HTTPS. SSH is turned off because the chart's ssh Service isn't
exposed outside the cluster.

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
