# keycloak

Helm chart that installs Keycloak in the cluster.

## Purpose

The chart wraps the codecentric `keycloakx` chart `7.4.0` (alias `keycloak`) as a dependency. We use it only through values and never fork its templates.
The dependency comes from `oci://ghcr.io/codecentric/helm-charts`. The image is the official `quay.io/keycloak/keycloak`.

The wrapper owns:

- An optional `InfisicalStaticSecret` that syncs the admin password into `keycloak-admin-credentials-secret` (`adminSecret.enabled`).
- Optional Traefik IngressRoutes, one per `ingressRoute.hosts` entry, named `keycloak-ingress-<name>`.

The wrapper also installs our `cnpg-cluster` chart as a dependency, so Keycloak has its own CNPG cluster (see Database dependency).

The chart is published to GHCR (`ghcr.io/raulstechtips/charts`).

## Database dependency

The `cnpg-cluster` dependency creates the CNPG cluster `keycloak-cnpg-cluster` in the release namespace:

- 3 instances, one per node, with a switchover on updates.
- 5Gi data and 2Gi WAL storage (Longhorn local). The chart calculates the Postgres and WAL parameters from the limits and the WAL size.
- TLS from the internal CA, daily Longhorn volume snapshot backups with 14-day retention. For backups to S3, set `cnpg-cluster.barmanCloudBackup.enabled: true` and `cnpg-cluster.backup.enabled: false`, and use a WAL volume of 10Gi. The `cnpg-cluster` README has the migration and restore steps.
- `initdb` creates database `app` with owner `app`. CNPG generates the password and writes the Secret `keycloak-cnpg-cluster-app` (`username`, `password`, `host`, `port`, `dbname`, `uri`).

Keycloak connects to `keycloak-cnpg-cluster-rw` and reads `KC_DB_USERNAME` and `KC_DB_PASSWORD` from `keycloak-cnpg-cluster-app`.
If CNPG generates a new password (for example after a restore), restart the Keycloak pods, because they read it as environment variables.

A new cluster starts with an empty `app` database. To move data in, keep Keycloak at 0 replicas, sync only the CNPG objects, and restore with `platform-operations/scripts/cnpg/copy.sh` before Keycloak starts. If Keycloak starts on an empty database, it creates a new schema and a new admin user.

## Before first install

These must already exist. The chart reads them but never creates them:

- The CNPG operator. The release creates `keycloak-cnpg-cluster` and its Secret `keycloak-cnpg-cluster-app`.
- `raulstechtips-internal-ca-key-pair` in `keycloak`, used for `sslmode=verify-ca`.
- The wildcard TLS Secrets named in `ingressRoute.hosts`.
- `KEYCLOAK_ADMIN_PASSWORD` in Infisical at `/keycloak/admin`, and the `InfisicalAuth` named in `infisical.authRef`.

## Values reference

| Key | Default | Meaning |
| --- | --- | --- |
| `infisical.authRef.name` / `.namespace` | `""` | `InfisicalAuth` used by the admin password sync. Required when `adminSecret.enabled`. |
| `infisical.projectSlug` / `.environmentSlug` | `""` | Infisical project and environment. Required when `adminSecret.enabled`. |
| `adminSecret.enabled` | `false` | `true` syncs the admin password Secret. |
| `adminSecret.secretName` | `keycloak-admin-credentials-secret` | Must match the `KC_BOOTSTRAP_ADMIN_PASSWORD` Secret in `keycloak.extraEnv`. |
| `adminSecret.secretPath` | `/keycloak/admin` | Infisical path to read from. |
| `adminSecret.keys` | `KEYCLOAK_ADMIN_PASSWORD` | Map of Secret key to Infisical key. |
| `ingressRoute.enabled` | `false` | `true` renders the IngressRoutes. |
| `ingressRoute.hosts` | `[]` | List of `{name, host, tlsSecretName}`. At least one when enabled. |
| `ingressRoute.entryPoints` | `[websecure]` | Shared by every host. |
| `ingressRoute.ingressClass` | `traefik-external` | Value of the `kubernetes.io/ingress.class` annotation. |
| `ingressRoute.middlewares` | `[]` | List of `{name, namespace}`, shared by every host. |
| `cnpg-cluster.*` | `storage.size: 5Gi`, `walStorage.size: 2Gi`, other keys from the cnpg-cluster chart | Values for the CNPG cluster `keycloak-cnpg-cluster`. |
| `activeProfile` | `prod` | `prod` renders the wrapper NetworkPolicy. `dev` renders none. `global.activeProfile` wins and also reaches `cnpg-cluster`. |
| `networkPolicy.traefik.*` | `traefik`, `app.kubernetes.io/name: traefik` | Traefik pods, the only ingress source on 8080 besides other Keycloak pods. |
| `networkPolicy.publicEgress.except` | RFC 1918 and link-local ranges | Ranges blocked in the public internet egress rule. |

Any `keycloak.*` key goes straight to the upstream chart. The database settings a deployment usually changes:

| Key | Default | Meaning |
| --- | --- | --- |
| `keycloak.database.hostname` | `keycloak-cnpg-cluster-rw.keycloak.svc.cluster.local` | Postgres host (upstream key, `KC_DB_URL_HOST`). |
| `keycloak.database.database` | `app` | Database name (upstream key, `KC_DB_URL_DATABASE`). |
| `keycloak.database.existingSecret` | `keycloak-cnpg-cluster-app` | Secret with key `password` (upstream key). The username always comes from key `username` of `keycloak-cnpg-cluster-app`, set in `keycloak.extraEnv`; overriding this key does not change it. |
| `keycloak.customPostgresCA.customVerifySslMode` | `verify-ca` | Our own key. `sslmode` in `KC_DB_URL_PROPERTIES`. |
| `keycloak.customPostgresCA.customSslRootCert` | `/etc/custom-certs/postgres-ca.crt` | Our own key. `sslrootcert` in `KC_DB_URL_PROPERTIES`; must match the CA mount in `keycloak.extraVolumes`. |

Read-only root filesystem: `keycloak.extraVolumes` holds `emptyDir` volumes for `/tmp`, `/opt/keycloak/data` and `/opt/keycloak/lib/quarkus`, and `keycloak.extraInitContainers` copies the image build files into the last one. A values file that replaces `extraVolumes`, `extraVolumeMounts` or `extraInitContainers` must keep these entries.

## Upgrades

1. Bump the `keycloakx` dependency version in `charts/Chart.yaml` and run `helm dependency update charts`.
2. Set `keycloak.image.tag` in `charts/values.yaml`. A new Keycloak version changes the database schema at the first start, so back up the `app` database of `keycloak-cnpg-cluster` first.
3. Merge, then sync the Application when you're ready.
