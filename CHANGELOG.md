# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

### Fixed

## [1.2.1] - 2026-12-29

### Changed

- Dependency updates
  - Upgrade the `cnpg-cluster` chart from `1.1.0` to `1.1.1`.

## [1.2.0] - 2026-12-29

### Changed

- Dependency updates
  - Upgrade the `cnpg-cluster` chart from `1.1.0-feature-253-08fb4-2` to `1.1.0`.

- [DEVSECOPS-253](https://raulstechtips.atlassian.net/browse/DEVSECOPS-253)
  - Upgrade the `cnpg-cluster` chart from `1.0.1` to the pre-release `1.1.0-feature-253-08fb4-2`. It adds Barman Cloud backups to S3 (`cnpg-cluster.barmanCloudBackup`), which are off by default. The Longhorn backups stay on by default.

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

## [1.1.1] - 2026-12-27

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.2.0` to `1.3.0`.
  - Upgrade the `keycloakx` chart from `7.4.0` to `7.4.1`.

## [1.1.0] - 2026-12-26

### Changed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Upgrade the `cnpg-cluster` chart from `0.2.0-main-60e1817-6` to `1.0.1`. The database certificate is now valid for 90 days instead of 1 year. The backup cleanup job also gets the image `alpine/k8s` `1.37.3`.

- [DEVSECOPS-250](https://raulstechtips.atlassian.net/browse/DEVSECOPS-250)
  - Upgrade `jenkins-shared-library` from `1.1.0` to `1.2.0`.

- Hotfix: Upgrade `jenkins-shared-library` from `1.0.0` to `1.1.0`.

## [1.0.0] - 2026-12-12

### Added

- [DEVSECOPS-214](https://raulstechtips.atlassian.net/browse/DEVSECOPS-213)
    - Add our `cnpg-cluster` chart as a dependency, so Keycloak has its own CNPG cluster `keycloak-cnpg-cluster` (3 instances, 5Gi data, 2Gi WAL). Keycloak now connects to `keycloak-cnpg-cluster-rw`, database `app`, with the Secret `keycloak-cnpg-cluster-app` that CNPG generates.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
    - Add `activeProfile` (default `prod`, `global.activeProfile` wins). With `prod`, a NetworkPolicy denies all traffic to and from the Keycloak pods except: ingress from Traefik on 8080 and from other Keycloak pods; egress to Keycloak pods, DNS, the own Postgres, and public internet addresses (private and link-local ranges blocked). The `cnpg-cluster` dependency lets only the Keycloak pods connect to the database.

### Changed

- [DEVSECOPS-245](https://raulstechtips.atlassian.net/browse/DEVSECOPS-245)
    - Fix CHANGELOG format.
    - Update Shared Jenkins Library to 1.0.0

- [DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)
    - Set `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a release opens a `cluster-config` pull request for `argo/prod/keycloak.yaml`. The library no longer uses `project-name` as a default target.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
    - Turn off the dev Argo CD deploy step (`argo-deploy: false`). The dev Application was removed from cluster-config, so the step would fail because `argo/dev/keycloak.yaml` is missing.
    - Turn off the upstream keycloakx NetworkPolicy, which allowed all traffic.
    - Keycloak runs with a read-only root filesystem. `emptyDir` volumes hold `/tmp`, `/opt/keycloak/data` and `/opt/keycloak/lib/quarkus`; the init container `copy-quarkus` copies the image build files into the last one. The ServiceAccount token is no longer mounted.
    - Update the `cnpg-cluster` dependency to `0.2.0-main-60e1817-6`, the version with NetworkPolicies.

- [DEVSECOPS-233](https://raulstechtips.atlassian.net/browse/DEVSECOPS-233)
    - Update the `cnpg-cluster` dependency to `0.2.0-feature-devsecops-233-89f6b4c-1554b62-1`. The default `storage` and `walStorage` StorageClass is now `longhorn-storage-class-cnpg`. Existing PVCs keep their class; only new PVCs get it.

- [DEVSECOPS-198](https://raulstechtips.atlassian.net/browse/DEVSECOPS-198)
    - Replaced the Bitnami chart and image with the codecentric keycloakx chart 7.4.0 and the official Keycloak 26.3.3 image; same database and settings, Service is now keycloak-http.

- [DEVSECOPS-197](https://raulstechtips.atlassian.net/browse/DEVSECOPS-197)
    - Updated harbor from prod to dev.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/keycloak/compare/1.2.1...HEAD
[1.2.1]: https://github.com/raulstechtips/keycloak/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/raulstechtips/keycloak/compare/1.1.1...1.2.0
[1.1.1]: https://github.com/raulstechtips/keycloak/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/raulstechtips/keycloak/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/raulstechtips/keycloak/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/keycloak/releases/tag/0.1.0
