# Kubernetes

Manifests to run Job Tracker in a Kubernetes cluster, applied with
[Kustomize](https://kustomize.io/) (built into `kubectl`). The web app, the
JSON API and the MCP server each run as a Deployment, sharing a PostgreSQL
database.

| File                      | What it is                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------- |
| `kustomization.yaml`      | Images and tags, settings (a ConfigMap) and secrets: **edit this**                                    |
| `secrets.env.example`     | The secrets to put in `secrets.env` (not committed)                                                   |
| `namespace.yaml`          | The `app-tracker` namespace, enforcing the `restricted` Pod Security Standard                         |
| `serviceaccount.yaml`     | The pods' service account, with no Kubernetes API access                                              |
| `migrate-job.yaml`        | A Job that applies database migrations for each release                                               |
| `web.yaml`                | The site (and API): Deployment, Service, HorizontalPodAutoscaler and PodDisruptionBudget              |
| `api.yaml`                | The API on its own, which the ingress sends `/api/` to: the same four                                 |
| `mcp.yaml`                | The MCP server: the same four                                                                         |
| `uploads-pvc.yaml`        | The volume for uploaded files, used by the web pods                                                   |
| `ingress.yaml`            | HTTPS for the site and the MCP server, on two hostnames                                               |
| `network-policy.yaml`     | Denies connections into the namespace except to the app's HTTP ports                                  |
| `components/postgres/`    | Optional: PostgreSQL in the cluster (a StatefulSet), when there's no managed database                 |

## What you need

- **The three images**, built from the repository's Dockerfile and pushed to a
  registry the cluster can pull from. They must be the same version:

  ```powershell
  $tag = "1.0.0"
  docker build --target web -t registry.example.com/app-tracker:$tag .
  docker build --target api -t registry.example.com/app-tracker-api:$tag .
  docker build --target mcp -t registry.example.com/app-tracker-mcp:$tag .
  docker push registry.example.com/app-tracker:$tag
  docker push registry.example.com/app-tracker-api:$tag
  docker push registry.example.com/app-tracker-mcp:$tag
  ```

- **PostgreSQL**: a managed database, or `components/postgres`. SQLite won't
  work, since the pods run on several nodes.
- **A ReadWriteMany storage class** for uploads, since every web replica mounts
  them (see `uploads-pvc.yaml` for running one web replica instead).
- **An ingress controller** that terminates TLS, and a certificate (e.g. from
  cert-manager) in the `app-tracker-tls` secret.
- **metrics-server**, for the autoscalers.

## Deploying

1. In `kustomization.yaml`, set the images' registry and tag, and the
   hostnames in the ConfigMap. Use the same hostnames in `ingress.yaml`.
2. Create the secrets:

   ```powershell
   Copy-Item kubernetes/secrets.env.example kubernetes/secrets.env
   # then fill in kubernetes/secrets.env
   ```

   To run PostgreSQL in the cluster, uncomment `components/postgres` in
   `kustomization.yaml` and use the in-cluster `DJANGO_DATABASE_URL` from the
   example.
3. Check what will be applied, then apply it:

   ```powershell
   kubectl kustomize kubernetes/
   kubectl apply -k kubernetes/
   kubectl -n app-tracker rollout status deployment/app-tracker-web
   ```

4. Create your account:

   ```powershell
   kubectl -n app-tracker exec -it deployment/app-tracker-web -- python manage.py createsuperuser
   ```

### Upgrading

Push the new images, set the new tag in `kustomization.yaml`, and replace the
migrate Job (its pod template can't be changed in place):

```powershell
kubectl -n app-tracker delete job app-tracker-migrate --ignore-not-found
kubectl apply -k kubernetes/
```

New pods wait in their `wait-for-migrations` init container until the Job has
applied the release's migrations, then replace the old pods one at a time. Old
pods keep serving meanwhile, so a release's migrations must work with the
previous release's code (add columns before using them, remove them a release
later).

## How it's set up

- **Migrations** run once per release in the Job, not in every web pod (the
  image's own command runs them, and replicas starting together would race).
  Every Deployment's init container waits for `migrate --check` to pass.
- **Rolling updates** add one new pod at a time and remove an old one only once
  the new one is ready (`maxUnavailable: 0`). On shutdown, pods wait 5 seconds
  for the ingress to stop sending requests, then finish the ones in progress.
- **Probes:** a startup probe allows 60 seconds to start; readiness takes a
  pod out of the Service while it can't answer; liveness restarts a stuck one.
  They call `/login/` (web), `/api/v1/openapi.json` (api) and `/healthz` (mcp),
  with `Host: localhost`, which is in `DJANGO_ALLOWED_HOSTS`.
- **Scaling and availability:** each Deployment runs 2 or more replicas, scaled
  on CPU, spread across zones and nodes, and a PodDisruptionBudget lets node
  drains take only one at a time.
- **Security:** the containers run as the image's unprivileged user (uid 1000)
  with a read-only root filesystem (`/tmp` is a scratch volume), no Linux
  capabilities, no privilege escalation, the default seccomp profile, and no
  service account token.
- **Resources:** each container requests CPU and memory and has a memory
  limit, but no CPU limit, so it can use spare CPU without being throttled.
- **Configuration:** settings are a generated ConfigMap and the secrets a
  generated Secret. Their names carry a hash of their contents, so changing a
  value rolls out the pods that use it.
- **HTTPS:** the ingress terminates TLS. `DJANGO_BEHIND_HTTPS_PROXY=1` makes
  Django trust its `X-Forwarded-Proto` header (needed for CSRF checks on
  form posts) and send cookies over HTTPS only, and
  `DJANGO_TRUSTED_PROXY_COUNT=1` reads client addresses for the OAuth rate
  limits from `X-Forwarded-For`. Raise the count for each further proxy or load
  balancer that adds to that header.

## Backups

Back up the database (as in the main README's
[PostgreSQL in production](../README.md#in-production)) and the uploads
volume, e.g. with your storage's snapshots or Velero. With
`components/postgres`:

```powershell
kubectl -n app-tracker exec app-tracker-postgres-0 -- pg_dump --format=custom --username=app_tracker app_tracker > app_tracker.dump
```
