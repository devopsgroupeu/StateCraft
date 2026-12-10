# Changelog

All notable changes to this project will be documented in this file.

## [0.6.13](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.12...v0.6.13) (2026-12-10)

### 🏗️ Build System

* **deps:** bump the pip group across 1 directory with 5 updates ([#56](https://github.com/devopsgroupeu/StateCraft/issues/56)) ([2c81613](https://github.com/devopsgroupeu/StateCraft/commit/2c81613a92abeb7be51962d9e0d169f44766d4a5))

## [0.6.12](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.11...v0.6.12) (2026-12-10)

### 🏗️ Build System

* **deps:** bump python from `65a65fc` to `41ffdbb` ([#57](https://github.com/devopsgroupeu/StateCraft/issues/57)) ([632cc44](https://github.com/devopsgroupeu/StateCraft/commit/632cc444813e96ed43651d99a5363cb6a07677cf))

## [0.6.11](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.10...v0.6.11) (2026-12-01)

### 🏗️ Build System

* **deps:** bump the pip group with 4 updates ([#50](https://github.com/devopsgroupeu/StateCraft/issues/50)) ([fdd9954](https://github.com/devopsgroupeu/StateCraft/commit/fdd9954f8f0769a90e42da249557b9fbc7160926))

## [0.6.10](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.9...v0.6.10) (2026-12-01)

### 🐛 Bug Fixes

* **image:** upgrade libzstd1 for CVE-2026-124851 ([#51](https://github.com/devopsgroupeu/StateCraft/issues/51)) ([45482f6](https://github.com/devopsgroupeu/StateCraft/commit/45482f6c61ffd62cbf230497a2b7dc25cb0134cb))

## [0.6.9](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.8...v0.6.9) (2026-11-23)

### 🏗️ Build System

* **image:** supply chain gates, UID 1000 and hash-pinned dependencies (OP-191) ([#46](https://github.com/devopsgroupeu/StateCraft/issues/46)) ([30a04e6](https://github.com/devopsgroupeu/StateCraft/commit/30a04e66b40f4da384c53ca49b9ba0f419fe98b0))

## [0.6.8](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.7...v0.6.8) (2026-11-13)

### 🏗️ Build System

* **deps:** bump python from 3.13-slim to 3.15-slim in the docker group ([#45](https://github.com/devopsgroupeu/StateCraft/issues/45)) ([442fc11](https://github.com/devopsgroupeu/StateCraft/commit/442fc11cdbd6a04b4c43a202601427a15fd7a908))

## [0.6.7](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.6...v0.6.7) (2026-11-10)

### 🏗️ Build System

* **docker:** pin the base image by digest (OP-191) ([#44](https://github.com/devopsgroupeu/StateCraft/issues/44)) ([b7ea541](https://github.com/devopsgroupeu/StateCraft/commit/b7ea541c4f22a45289994a81d0f4dc7d3d539362))

## [0.6.6](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.5...v0.6.6) (2026-11-09)

### 🐛 Bug Fixes

* **chart:** refuse to render without a service token (OP-270) ([#43](https://github.com/devopsgroupeu/StateCraft/issues/43)) ([3ce2b54](https://github.com/devopsgroupeu/StateCraft/commit/3ce2b54dfb774c74434d8bdf5ed9388ff36134cf))

## [0.6.5](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.4...v0.6.5) (2026-10-30)

### 🐛 Bug Fixes

* **chart:** let the NetworkPolicy reach the AWS APIs and resolve DNS over TCP (OP-261) ([#27](https://github.com/devopsgroupeu/StateCraft/issues/27)) ([c35b4e2](https://github.com/devopsgroupeu/StateCraft/commit/c35b4e25f0f2f568d445e9d5a6f56c9e20fe8727))

## [0.6.4](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.3...v0.6.4) (2026-10-30)

### 🐛 Bug Fixes

* make API docs opt-in, validate X-Request-ID and stop mounting the SA token (OP-270) ([#26](https://github.com/devopsgroupeu/StateCraft/issues/26)) ([ce97b18](https://github.com/devopsgroupeu/StateCraft/commit/ce97b1810e8afdfac70943049225e0376c78539f))

## [0.6.3](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.2...v0.6.3) (2026-10-29)

### 🐛 Bug Fixes

* **core:** refuse foreign buckets and tables, delete safely and keep secrets out of errors (OP-261) ([#24](https://github.com/devopsgroupeu/StateCraft/issues/24)) ([1ea56da](https://github.com/devopsgroupeu/StateCraft/commit/1ea56dacb7e6c228a43c31b4c5314365ca95d2ef))

## [0.6.2](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.1...v0.6.2) (2026-10-29)

### 🐛 Bug Fixes

* **core:** refuse requests without customer credentials instead of using our own (OP-258) ([#22](https://github.com/devopsgroupeu/StateCraft/issues/22)) ([3438f4c](https://github.com/devopsgroupeu/StateCraft/commit/3438f4cc6567bad6bacb638210820d959c1b310b))

## [0.6.1](https://github.com/devopsgroupeu/StateCraft/compare/v0.6.0...v0.6.1) (2026-10-29)

### 🐛 Bug Fixes

* **auth:** refuse to start or serve without a service token (OP-260) ([#21](https://github.com/devopsgroupeu/StateCraft/issues/21)) ([c7425d7](https://github.com/devopsgroupeu/StateCraft/commit/c7425d7778615da293e24fdac8834ca0b0c49b8b))

## [0.6.0](https://github.com/devopsgroupeu/StateCraft/compare/v0.5.2...v0.6.0) (2026-10-29)

### 🚀 Features

* **metrics:** expose red metrics on a dedicated port (OP-176) ([#20](https://github.com/devopsgroupeu/StateCraft/issues/20)) ([9543bd5](https://github.com/devopsgroupeu/StateCraft/commit/9543bd5fda9ddd6255ec45c2f6fbd680e837ab70))

### 🐛 Bug Fixes

* **api:** run blocking aws calls off the event loop so health checks keep answering (OP-264) ([#23](https://github.com/devopsgroupeu/StateCraft/issues/23)) ([66de0bc](https://github.com/devopsgroupeu/StateCraft/commit/66de0bcbd1d9c20bc2471ad2e11371d726a29133))

## [0.6.0](https://github.com/devopsgroupeu/StateCraft/compare/v0.5.2...v0.6.0) (2026-10-28)

### 🚀 Features

* **metrics:** expose red metrics on a dedicated port (OP-176) ([#20](https://github.com/devopsgroupeu/StateCraft/issues/20)) ([9543bd5](https://github.com/devopsgroupeu/StateCraft/commit/9543bd5fda9ddd6255ec45c2f6fbd680e837ab70))

## [0.5.2](https://github.com/devopsgroupeu/StateCraft/compare/v0.5.1...v0.5.2) (2026-08-11)

### 🐛 Bug Fixes

* **packaging:** run StateCraft as a real package and report the running version ([#19](https://github.com/devopsgroupeu/StateCraft/issues/19)) ([074fe76](https://github.com/devopsgroupeu/StateCraft/commit/074fe76a4ac40e3dfc5df951afa72decfa58b618))

## [0.5.1](https://github.com/devopsgroupeu/StateCraft/compare/v0.5.0...v0.5.1) (2026-07-11)

### 🐛 Bug Fixes

* **statecraft:** harden state-bucket creation (us-east-1, retry-safety, error surfacing) ([#17](https://github.com/devopsgroupeu/StateCraft/issues/17)) ([02c2980](https://github.com/devopsgroupeu/StateCraft/commit/02c29804ecb99fe559eff3b495e1b103e7a24244))

## [0.5.0](https://github.com/devopsgroupeu/StateCraft/compare/v0.4.4...v0.5.0) (2026-07-07)

### 🚀 Features

* **logging:** unified JSON logs with cross-service request-id correlation ([#15](https://github.com/devopsgroupeu/StateCraft/issues/15)) ([6692046](https://github.com/devopsgroupeu/StateCraft/commit/66920469ae4d115656119717453ebd161a657b03))

## [0.4.4](https://github.com/devopsgroupeu/StateCraft/compare/v0.4.3...v0.4.4) (2026-07-07)

### 🏗️ Build System

* adopt semantic-release pipeline and enable CI (unified versioning) ([#14](https://github.com/devopsgroupeu/StateCraft/issues/14)) ([b5ad3f5](https://github.com/devopsgroupeu/StateCraft/commit/b5ad3f5da9673e9b3997e617e32ff29729a98859))

# Changelog

## [0.3.0] - 2025-11-19

### Added

- Helm chart for Kubernetes deployment with production-ready configuration
- Support for Kubernetes deployment with configurable replicas, resources, and autoscaling
- Service, Ingress, and ServiceAccount Kubernetes resources in Helm templates
- Comprehensive Helm values with sensible defaults for cloud-native deployments

### Fixed

- Log file path changed to `/tmp/statecraft.log` for compatibility with Kubernetes read-only filesystems
- Application now works correctly in containerized environments with restricted filesystem access

## [0.2.0] - 2025-11-18

### Added

- REST API server mode with FastAPI-based endpoints
- Health check endpoint (`/health`) for monitoring
- Resource creation endpoint (`/resources/create`)
- Resource deletion endpoint (`/resources/delete`)
- Dual-mode entrypoint supporting both CLI and server modes
- Comprehensive API documentation with multiple authentication patterns
- Security warnings and best practices for credential handling
- Docker port exposure (8000) for API server mode

### Changed

- Updated Dockerfile to support both CLI and API server modes
- Enhanced `docker-compose.yml` with separate services for CLI and server modes
- Restructured application entry point to support mode selection

### Security

- Added SSL certificate patterns to `.gitignore`
- Included comprehensive security warnings for production deployments
- Documented IAM role usage as preferred authentication method

## [0.1.0] - 2025-08-01

### Added

- Initial public release
- CLI for provisioning S3 and DynamoDB-based backends
- Support for Terraform state locking (S3/DynamoDB)
- Dockerfile for containerized usage
- GitHub Actions CI pipeline
- Project documentation and usage examples
- Instructions for docker
- docker-compose.yml file
