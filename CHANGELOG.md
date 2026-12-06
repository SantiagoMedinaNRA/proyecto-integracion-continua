# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Commit messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

## Versioning

This project uses the release format `vM.S.B.A` defined by The Standard, instead of the three-segment Semantic Versioning format:

| Segment | Meaning | Closest Semantic Versioning equivalent |
|---------|---------|----------------------------------------|
| `M` | Model change | MAJOR |
| `S` | Service or routine change | MINOR |
| `B` | Bug fix or configuration change | PATCH |
| `A` | Automated build version | Build metadata |

Docker images published by the pipelines use the tag `<M>.<S>.<B>.<build>-<origin>`, for example `1.0.2.19-jenkins` and `1.0.2.7-circleci`.
The origin suffix keeps Jenkins and CircleCI images apart, because each one counts its own builds.

Commit hashes below refer to commits on `main`. Pull requests were merged with squash, so the hash is the one that appears on `main`.

## [Unreleased]

## [1.0.2.0] - 2026-12-06

Third delivery: cloud CI services and image publishing.

### Added

- `GetSpellByIdAsync_WhenBrokerThrows_LogsErrorAndRethrows` unit test, merged during the demonstration video (`13513ff`, #12).
- This changelog (`5249f6c`, #11).
- Jenkins `Publish` stage that pushes `potter-api` and `potter-web` to Docker Hub from `main`, using the Jenkins credential `dockerhub-jenkins` by ID (`0a57c1a`, #7).
- CircleCI pipeline in `.circleci/config.yml` with build, unit tests, integration test and Docker Hub publish from `main` (`0eac6d2`, #8).
- `Web.UnitTests` and the Web-to-Api integration check in the GitHub Actions workflow (`32a01ed`, #6).

### Changed

- Valkey image pinned to `valkey/valkey:9.1.3` instead of `latest` (`76deae2`, #5).
- Jenkins removes the images it builds at the end of each build (`76deae2`, #5).
- GitHub Actions tags images with the run number instead of the fixed tag `1.0` (`32a01ed`, #6).
- Published image tags include the origin: `-jenkins` or `-circleci` (`4019ef0`, #9).

### Fixed

- Restored the assertion in `SpellsServiceTests` after an intentional failure that checked the three CI services (`de73cb0` broke it, `01a68d9` fixed it, #10).

## [1.0.1.0] - 2026-11-22

Second delivery: Jenkins continuous integration.

### Added

- Jenkins in a container: `Dockerfile`, `docker-compose.yml`, Configuration as Code file and plugin list under `jenkins/` (`89f5a57`, #3; `e02702a`, #4).
- `Jenkinsfile` with Checkout, Build, Test (unit tests and Web-to-Api integration check) and post stages (`89f5a57`, #3).
- Unit tests for `ApiClient` (`b97675b`, #2).
- Jenkins section and setup steps in the README (`ac2ca7a`, `b73eaa7`).

### Changed

- Expanded `.gitignore` exclusions (`9517f05`).

### Fixed

- Jenkins admin credentials are read only from `jenkins/.env` (`04f1be3`).
- An intentional failure in `MoviesServiceTests` (`9e2b2b5`) verified that the pipeline detects errors, and the next commit restored the assertion (`42003df`).

## [1.0.0.0] - 2026-11-08

First delivery: the application and its containers.

### Added

- Project structure, global usings, launch settings and test dependencies (`38412f0`, `406cdfe`, `8beadea`).
- `GET /api/books` endpoint with caching (`f6e568b`).
- Characters endpoint, Blazor pages for Books and Characters, and character pagination (`39865cb`, `ecda25a`).
- Docker setup with Valkey cache, GitHub Actions workflow and environment configuration (`e9cbbd0`).
- Remaining endpoints (Movies, Potions and Spells) merged in #1 (`45e57dc`).

### Changed

- Ports moved from 6000/6001 to 7000/7001 (`2a4f6bd`, `a64a5ca`).
- API URLs externalized to `appsettings` and HTTP calls centralized (`122675d`).
- JSON deserialization uses JSON:API models (`83a4809`).
- README cleanup and URL and orthography fixes (`df5c61a`, `22c7503`).

### Fixed

- Workflow uses `docker compose` instead of `docker-compose` (`3795443`).
- Added `.env.ci` for CI validation (`a4842a3`).
- Direct asset paths and configurable render modes (`ddd9793`).

### Removed

- `DOCKER.md`, and the README was restored to its previous state (`3996051`).

[Unreleased]: https://github.com/SantiagoMedinaNRA/proyecto-integracion-continua/compare/v1.0.2.0...HEAD
[1.0.2.0]: https://github.com/SantiagoMedinaNRA/proyecto-integracion-continua/compare/v1.0.1.0...v1.0.2.0
[1.0.1.0]: https://github.com/SantiagoMedinaNRA/proyecto-integracion-continua/compare/v1.0.0.0...v1.0.1.0
[1.0.0.0]: https://github.com/SantiagoMedinaNRA/proyecto-integracion-continua/releases/tag/v1.0.0.0
