# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add our `cnpg-cluster` chart as a dependency, so Keycloak has its own CNPG cluster `keycloak-cnpg-cluster` (3 instances, 5Gi data, 2Gi WAL). Keycloak now connects to `keycloak-cnpg-cluster-rw`, database `app`, with the Secret `keycloak-cnpg-cluster-app` that CNPG generates ([DEVSECOPS-214](https://raulstechtips.atlassian.net/browse/DEVSECOPS-214)).

### Changed
- Update the `cnpg-cluster` dependency to `0.2.0-feature-devsecops-233-89f6b4c-1554b62-1`. The default `storage` and `walStorage` StorageClass is now `longhorn-storage-class-cnpg`. Existing PVCs keep their class; only new PVCs get it ([DEVSECOPS-233](https://raulstechtips.atlassian.net/browse/DEVSECOPS-233)).
- Replaced the Bitnami chart and image with the codecentric keycloakx chart 7.4.0 and the official Keycloak 26.3.3 image; same database and settings, Service is now keycloak-http ([DEVSECOPS-198](https://raulstechtips.atlassian.net/browse/DEVSECOPS-198))
- Updated harbor from prod to dev ([DEVSECOPS-197](https://raulstechtips.atlassian.net/browse/DEVSECOPS-197))

### Fixed

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/keycloak/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/keycloak/releases/tag/0.1.0
