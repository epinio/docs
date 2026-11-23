---
sidebar_label: Deploying a Multi-Service Application
sidebar_position: 5
title: Deploying a Multi-Service Application
description: Deploy the Exam Results example — frontend, backend, report microservice, custom Service Catalog entry, custom builder, and app watch.
keywords: [epinio, kubernetes, multi-service, example, postgresql, catalog, buildpack, app watch]
doc-type: [how-to]
doc-topic: [epinio, how-to, use-develop, multi-service-example]
doc-persona: [epinio-developer, epinio-operator]
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

This walkthrough deploys [example-multi-service](https://github.com/epinio/example-multi-service) — a student exam marks / report card system. It is the richer “complex application” example: several apps wired together, a custom Service Catalog entry, a custom builder image, and the `epinio app watch` inner loop.

## What you deploy

| Piece | Role |
| --- | --- |
| **frontend** | React UI. Teachers enter marks; students view results and download a PDF report card. |
| **backend** | Node/Express REST API. The only app the frontend talks to. |
| **report-service** | Node microservice that renders PDF report cards with Puppeteer (headless Chromium). Called only by the backend. |
| **examresults-db** | PostgreSQL instance from a **custom** Service Catalog entry (Bitnami PostgreSQL chart). |
| **Custom builder** | Cloud Native Buildpack image that installs Chromium OS libraries so Puppeteer can launch. |
| **`.epinio-sync.yaml`** | On the frontend, configures `epinio app watch` for fast local iteration. |

### How traffic flows

```text
frontend  --/api/*-->  backend  --POST /render-->  report-service
                          |
                          +-- bound service -->  examresults-db (PostgreSQL)
```

The frontend never calls `report-service` directly. The backend loads mark data from Postgres, then proxies the PDF request to the report microservice.

:::note Monorepo layout
This repository is a monorepo (`frontend/`, `backend/`, `report-service/`). **Push each app from its own directory.** Pushing the repo root fails buildpack detection (`No buildpack groups passed detection`) because there is no single app at the root.
:::

## Prerequisites

- A working Epinio installation and a targeted namespace:

  ```console
  epinio login https://epinio.<your-domain>
  epinio target <namespace>
  ```

- CLIs: `epinio`, `docker`, and [`pack`](https://buildpacks.io/docs/for-platform-operators/how-to/install/) (for the custom builder)
- Operator-level access to create a catalog entry (once per cluster)
- A registry (or local cluster image store) that staging pods can pull your custom builder from

Clone the example:

```console
git clone https://github.com/epinio/example-multi-service.git
cd example-multi-service
```

## 1. Register a custom Service Catalog entry

Epinio ships built-in catalog classes (`postgresql-dev`, `mysql-dev`, and others). This example registers its **own** catalog entry so you practice extending the catalog.

Create a small Helm values file so Postgres gets known credentials (the backend expects the same values via `PGUSER` / `PGPASSWORD` / `PGDATABASE`):

```console
cat > /tmp/examresults-postgres-values.yaml <<'EOF'
auth:
  username: examresults
  password: examresults-dev-password
  database: examresults
EOF
```

Pick a current Bitnami PostgreSQL chart version:

```console
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/postgresql --versions | head
```

Then register the catalog entry with the CLI or the UI.

<Tabs>
<TabItem value="cli" label="CLI" default>

```console
epinio service catalog create \
  --name examresults-postgresql \
  --chart postgresql \
  --chart-version <CHART_VERSION> \
  --helm-repo-name bitnami \
  --helm-repo-url https://charts.bitnami.com/bitnami \
  --secret-types postgresql,database \
  --short-description "Exam Results PostgreSQL" \
  --description "Bitnami PostgreSQL for the Exam Results multi-service example" \
  --values-file /tmp/examresults-postgres-values.yaml
```

Verify:

```console
epinio service catalog
epinio service catalog examresults-postgresql
```

</TabItem>
<TabItem value="ui" label="UI">

1. Open the Epinio UI and go to **Services → Catalog**.
2. Click **Create**.
3. Fill in:
   - **Name:** `examresults-postgresql`
   - **Short / long description:** e.g. “Exam Results PostgreSQL”
   - **Chart:** `postgresql`
   - **Chart version:** the version from `helm search repo bitnami/postgresql`
   - **Helm repo name:** `bitnami`
   - **Helm repo URL:** `https://charts.bitnami.com/bitnami`
4. Under advanced options, set compatible secret types to include `postgresql` and `database` if the form exposes that field.
5. If the UI offers chart **values** / system settings, paste the same `auth.username` / `auth.password` / `auth.database` block shown above. If it does not, create the entry in the UI and apply matching auth when you create the **instance** (next step), or finish registration with the CLI `--values-file` once so credentials stay fixed for the teaching example.
6. Save, then confirm the new card appears on the Catalog page.

See also [Service Catalog](./concepts/service-catalog/service-catalog.mdx) and [Creating a custom service](../operator/customization/create_custom_service.md).

</TabItem>
</Tabs>

## 2. Create and wait for the database instance

<Tabs>
<TabItem value="cli" label="CLI" default>

```console
epinio service create examresults-postgresql examresults-db
```

Wait until status is deployed:

```console
epinio service show examresults-db
```

</TabItem>
<TabItem value="ui" label="UI">

1. Open **Services → Catalog** and select **examresults-postgresql**.
2. Create an instance named `examresults-db`.
3. Wait until the instance shows as ready / deployed on the Services page.

</TabItem>
</Tabs>

:::tip
Postgres only applies `auth.*` on the **first** initialization of a given instance name’s volume. If you delete and recreate `examresults-db` under the same name, it may keep the old password. Use a new instance name, or delete the PVC, if credentials look wrong.
:::

## 3. Build the custom Chromium builder image

`report-service` uses Puppeteer. The default Paketo run image does not ship the shared libraries Chromium needs. The `builder/` directory defines a small custom buildpack plus Paketo Node.js.

1. Pin the current `paketo-buildpacks/nodejs` version in `builder/builder.toml` (see [paketo-buildpacks/nodejs releases](https://github.com/paketo-buildpacks/nodejs/releases)). Both the `uri` tag and the `order` version must match.
2. Ensure `builder/buildpacks/chromium/bin/detect` and `bin/build` use Unix (`LF`) line endings — Windows (`CRLF`) breaks detect with `/usr/bin/env: 'bash\r'`.
3. Build and publish the image to a registry your cluster can pull:

```console
cd builder
pack builder create <registry>/examresults-chromium-builder:v1 --config builder.toml
docker push <registry>/examresults-chromium-builder:v1
```

4. Point `report-service/epinio.yml` at that image:

```yaml
staging:
  builder: "<registry>/examresults-chromium-builder:v1"
```

:::note
The builder image must be pullable by the cluster’s staging pods. Push it to a registry your cluster can reach. If staging shows `ImagePullBackOff`, the image is not available to the cluster yet.
:::

## 4. Push the backend and bind Postgres

```console
cd backend
epinio push epinio.yml
```

The manifest names the app `examresults-backend` and sets:

- `PGUSER=examresults`
- `PGPASSWORD=examresults-dev-password`
- `PGDATABASE=examresults`

Those must match the catalog / values auth from step 1.

Bind the database:

<Tabs>
<TabItem value="cli" label="CLI" default>

```console
epinio service bind examresults-db examresults-backend
```

</TabItem>
<TabItem value="ui" label="UI">

Open the **examresults-backend** application (or the **examresults-db** service) and bind `examresults-db` to the backend app.

</TabItem>
</Tabs>

### How the backend finds Postgres

Binding a Service Catalog instance does **not** mount credential files under `/configurations` for this chart path. The backend:

1. Discovers host/port from Kubernetes service-discovery env vars (`*_SERVICE_HOST` / `*_SERVICE_PORT` for port `5432`).
2. Uses `PGUSER` / `PGPASSWORD` / `PGDATABASE` from the app environment for credentials.

If you pushed without the manifest env block, set them explicitly:

```console
epinio app update examresults-backend \
  -e PGUSER=examresults \
  -e PGPASSWORD=examresults-dev-password \
  -e PGDATABASE=examresults
```

Confirm migrations succeeded:

```console
epinio app logs examresults-backend
```

You should see something like `Migration complete: schema is up to date.`

## 5. Push the report microservice

```console
cd report-service
epinio push epinio.yml
```

(Or pass the builder on the CLI: `epinio push --name examresults-report-service --path . --builder-image <registry>/examresults-chromium-builder:v1`.)

Show the app and note both routes:

```console
epinio app show examresults-report-service
```

- **Active route** — public HTTPS URL (for browsers).
- **Internal route** — in-cluster service URL shown by `epinio app show` (use this for backend → report-service).

Wire the backend to the report service using the **internal** route so the call stays inside the cluster and does not depend on external DNS or TLS:

```console
epinio app update examresults-backend \
  -e REPORT_SERVICE_URL=http://<internal-route-from-app-show>
```

## 6. Push the frontend and point it at the backend

```console
cd frontend
epinio push epinio.yml
epinio app show examresults-backend
epinio app update examresults-frontend -e API_URL=https://<backend-active-route>
```

The frontend server injects `API_URL` into the page at request time (`window.__CONFIG__`), so you do not need to rebuild the SPA when the backend route changes.

Open the frontend route in a browser.

:::tip Self-signed certificates
If the UI shows **Failed to fetch**, open the backend HTTPS URL once and accept the certificate warning. Cross-origin `fetch` to an untrusted backend origin fails silently in the browser even when the frontend itself loaded.
:::

## 7. Use the application

1. Open the **Teacher** tab.
2. Add a student (roll no., name, class).
3. Enter marks for a subject and term → **Save marks**.
4. Switch to the **Student** tab, select the student, confirm totals and grade.
5. Click **Download report card (PDF)**.

Expected API behaviour:

- `GET /api/students`, `GET /api/subjects`, `POST /api/marks` → backend + Postgres
- `GET /api/students/:id/report-data` → JSON preview
- `GET /api/students/:id/report-card` → backend calls report-service `/render` and returns `application/pdf`

## 8. Iterate with `epinio app watch`

The frontend includes [`.epinio-sync.yaml`](https://github.com/epinio/example-multi-service/blob/main/frontend/.epinio-sync.yaml):

```yaml
build_cmd: "npm run build"
```

After the frontend is deployed once:

```console
cd frontend
epinio app watch examresults-frontend
```

On save, Epinio runs the local build and syncs changed files into the running pod instead of a full `epinio push`. See [Inner-Loop Development With App Watch](./concepts/app_watch.md).

:::caution Experimental
`epinio app watch` is experimental and validated on a limited set of builders. If sync does not apply, fall back to `epinio push`.
:::

## Quick command checklist

```console
# Catalog (once per cluster) + DB instance
epinio service catalog create --name examresults-postgresql --chart postgresql \
  --chart-version <CHART_VERSION> \
  --helm-repo-name bitnami --helm-repo-url https://charts.bitnami.com/bitnami \
  --secret-types postgresql,database \
  --values-file /tmp/examresults-postgres-values.yaml
epinio service create examresults-postgresql examresults-db

# Builder (operator workstation)
cd builder && pack builder create <registry>/examresults-chromium-builder:v1 --config builder.toml
docker push <registry>/examresults-chromium-builder:v1

# Apps (each from its own directory)
cd backend && epinio push epinio.yml
epinio service bind examresults-db examresults-backend

cd ../report-service && epinio push epinio.yml
epinio app update examresults-backend -e REPORT_SERVICE_URL=http://<report-internal-route>

cd ../frontend && epinio push epinio.yml
epinio app update examresults-frontend -e API_URL=https://<backend-route>
```

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| `No buildpack groups passed detection` | Pushed the monorepo root | `cd` into `backend`, `frontend`, or `report-service` and push again |
| Backend `no PostgreSQL user name specified` | Missing `PGUSER` / password / database env | `epinio app update … -e PGUSER=…` (and matching password/database) |
| Backend `Internal server error` on `/api/students` | DB not ready, wrong password, or not bound | `epinio service show examresults-db`, re-bind, check logs |
| `Failed to fetch` in the browser | Backend cert not trusted, or wrong `API_URL` | Visit backend URL once; confirm `API_URL` with `epinio app show` |
| Report card proxy errors from the backend | `REPORT_SERVICE_URL` not reachable from the backend pod | Set `REPORT_SERVICE_URL` to the **internal** route from `epinio app show` |
| Report card `Could not find Chrome` | Default builder used, or Chromium libraries missing | Rebuild with the custom Chromium builder and re-push `report-service` |
| Staging `ImagePullBackOff` for the builder | Builder image not pullable by the cluster | Push the builder to a registry the cluster can use |
| Detect error `bash\r` | CRLF line endings in custom buildpack scripts | Convert `detect` / `build` to LF and recreate the builder image |

## Related docs

- [Example applications overview](./example-apps.md)
- [Service Catalog](./concepts/service-catalog/service-catalog.mdx)
- [Creating a custom service](../operator/customization/create_custom_service.md)
- [App watch](./concepts/app_watch.md)
- Source repository: [epinio/example-multi-service](https://github.com/epinio/example-multi-service)
