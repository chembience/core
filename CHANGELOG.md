# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.4] - 2026-12-18

### Added
- Added a `/release` Claude Code skill (`.claude/skills/release/`) that walks
  through `./release` and leaves pushing and publishing to the maintainer.

### Security
- Django 5.2.20 (LTS), Django REST framework 3.18.3, sqlparse 0.6.1,
  JupyterLab 4.6.7, and pytest 9.2.0 fix known vulnerabilities in the previously
  pinned versions.

### Changed
- **Behavior change:** RDKit and the PostgreSQL cartridge move from 2026.03.5 to
  2026.09.3. RDKit 2026.09 changes the default ring-finding algorithm; recompute
  stored ring-dependent values (fingerprints, descriptors) if they must match.
- **Behavior change:** the micromamba base image moves from 1.5.8 (Debian 12) to
  2.10.0 (Debian 13). Existing data directories are used as they are; run
  `REINDEX DATABASE` once because of the RDKit upgrade (see "Upgrading an
  existing database" in the app README).
- **Behavior change:** SQLAlchemy 2.1.10. `chembience.db` now names the
  `psycopg2` driver explicitly; in your own code, a bare `postgresql://` URL now
  selects psycopg 3, which the RDKit image does not include. SQLAlchemy 2.1
  installs `greenlet` only with the `asyncio` extra; the FastAPI and JupyterLab
  images request it, the RDKit and Django images do not include it.
- **Behavior change:** FastAPI 0.168.1 changes how omitted, empty, and `null`
  request values are handled, and removes `**extra` arguments from `Query`,
  `Body`, and related functions. See the FastAPI release notes.
- **Behavior change:** the JupyterLab image pins pandas 3.1.2 instead of 2.3.3;
  notebooks written for pandas 2 may need changes, and `pytz` is no longer
  installed. The other images already received pandas 3 through conda's RDKit
  package.
- **Behavior change:** generated GHCR publishing workflows use
  `actions/checkout@v7`, `docker/setup-buildx-action@v4`, and
  `docker/login-action@v4`. Core CI workflows were updated likewise, plus
  `actions/setup-python@v7` and `azure/setup-helm@v5`.
- Gunicorn 27.0.1 (control socket disabled in the Django image), Uvicorn 0.57.0,
  django-extensions 4.1, django-dbbackup 5.4.5, Alembic 1.20.1,
  pydantic-settings 2.16.4, psycopg 3.3.10, psycopg2-binary 2.9.13,
  ipywidgets 8.1.9, and Matplotlib 3.11.2.
- `./release check` no longer reports `package==X.Y.Z` pins as stale release
  versions.

### Fixed
- Shell scripts pass the checks added in newer ShellCheck releases (`cp -R`, no
  `grep -q` at the end of a pipeline).
- The CI smoke test reads the JSON output of micromamba 2.10.
- `./remove --no-core-images` (`-c`) now keeps `chembience/core-fastapi` like the
  other core images.
- Documentation: the generated Jupyter app README no longer points to the
  core-only `docker-compose.dev.yml` overlay; corrected the FastAPI test
  description and the `chembience.db` listing, and documented `--no-core-images`.
- New Django apps configure django-dbbackup through `STORAGES["dbbackup"]`;
  the generated `DBBACKUP_STORAGE*` settings were no longer supported. In an
  existing app, replace them in `src/src/settings.py` the same way.
- `manage.py dbbackup` works against PostgreSQL 18: the core app images install
  `postgresql-client-18` from apt.postgresql.org instead of the older Debian
  client. Building them now needs access to that repository, which the
  `apt_mirror` build argument does not redirect.
- The RDKit core image now pins SQLAlchemy and psycopg2-binary instead of
  installing the newest versions at build time.
- `docker-compose.yml` falls back to the same RDKit version as `.env.template`.
- The `apt_mirror` build argument applies to the Debian base image's
  `debian.sources`.

## [0.6.3] - 2026-11-29

### Changed
- Bumped release version to 0.6.3, including the Helm chart
  `appVersion` and default RDKit PostgreSQL image tags.
- `./test` now verifies that Helm chart and values versions match `VERSION`.
- Pinned the ShellCheck GitHub Action to release 2.0.0 by commit SHA, and run
  the Lint and Compose Validate workflows on `dev/*` branches too.
- `./test` runs ShellCheck (warning severity, matching CI) when `shellcheck`
  is installed.
- Bumped `pytest-asyncio` to 1.5.0 in the FastAPI core image. The upstream
  `asyncio.get_event_loop_policy` deprecation warning (removal in Python 3.16)
  remains until a pytest-asyncio release stops calling it.
- Reduced `postgres/postgresql.conf` to the 16 settings Chembience sets; all
  other parameters keep PostgreSQL defaults as before.
- Moved the duplicated entrypoint logic (runtime-mode normalization, app
  user/group setup, ownership fixes, file sync, PROD bundle sync, and ignore
  file seeding) into a shared `share/entrypoint/helpers.sh` sourced by all four
  core images.
- **Behavior change:** shipped helper scripts (`*-configure`,
  `*-prepare-prod`, `*-init`, `psql`, `PROD/db-*`, RDKit `run`/`shell`) are now
  refreshed from the image on every development start for all app types, as
  FastAPI already did. Upgrading `CHEMBIENCE_VERSION` now delivers script
  fixes to existing Django, JupyterLab, and RDKit apps; local edits to these
  scripts are overwritten. Configuration and documentation files are still
  copied only when missing.
- Moved the shared `*-prepare-prod` implementation into
  `prod-tools/lib/prepare-prod.sh`, shipped to generated apps as
  `PROD/lib/prepare-prod.sh` (`prod/lib/` for a legacy `prod/` directory) and
  refreshed with the scripts. The four per-app scripts shrink from about 300
  lines to 40-70 lines of settings and hooks; generated bundles, Compose
  commands, and messages are unchanged. Commit `PROD/lib/` with the app; the
  shipped `.gitignore` now re-includes it despite its Python `lib/` rule, and
  the entrypoint adds `!PROD/lib/` to existing app `.gitignore` files.
- JupyterLab and RDKit production preparation now stop the bundled stack
  when the PostgreSQL readiness check fails, as Django and FastAPI already did.
- Made `AGENTS.md` the single, tool-neutral agent guide for the repository and
  each generated app type; `CLAUDE.md` files now import it (`@AGENTS.md`), and
  `./test` enforces that. The guides add working contexts, a change-to-
  verification table, a definition of done, and guardrails for destructive
  commands. Rewrote the outdated `llms.txt`.
- `./test` reports checks whose tools are missing (`helm`, `docker`,
  `shellcheck`, PyYAML) as SKIPPED with a closing summary instead of aborting;
  the new `--strict` flag (used in CI) fails on skips. The test scripts no
  longer need ripgrep.
- Added `tests/compare-prepare-prod.sh <git-rev>` to prove that changes to
  `*-prepare-prod` or `prod-tools/lib/` preserve behavior.
- Added `./release` (`check`, `prepare <version>`, `start <version>`), which
  performs all mechanical release steps (version references, CHANGELOG
  section, README release row, validation, commit) and never tags, pushes, or
  publishes. `./release check` runs in `./test` and also rejects released
  version strings left in docs; the generated-app README examples now use
  app-owned image tags, and the CHANGELOG uses a bare `## [Unreleased]`
  heading. The release procedure is documented in `AGENTS.md`.
- `./release prepare` dates the signature line at the end of `README.md` with
  the release date, and `./release check` verifies it; the release runbook in
  `AGENTS.md` now includes a documentation review before each release.
- Brought the Markdown documentation up to date: README repository layout,
  helper-script table, development links, installation steps, and the
  core-only Jupyter token overlay; app READMEs describe core-image resolution
  (local image first, then Docker Hub), list `PROD/lib/` and `PROD/k8s/`, and
  use `<app_name>` in production image examples.
- Added shared Claude Code project settings (`.claude/settings.json`): allowed
  validation commands, denied destructive commands, and a PostToolUse hook that
  lints edited shell scripts with `bash -n` and ShellCheck. The settings also
  disable AI attribution; `AGENTS.md` forbids AI co-author trailers and
  "Generated with" lines in commits, pull requests, and release notes.

### Fixed
- Jupyter and RDKit `*-prepare-prod` now wait up to 120 seconds (was 30) for
  the freshly initialized production PostgreSQL, matching its healthcheck
  budget, and report a timeout explicitly; slow first starts no longer abort
  preparation. Override with `PREPARE_PROD_POSTGRES_TIMEOUT`.
- RDKit apps now restore missing shipped files on each development start
  instead of only during first initialization.
- Removed unused loop variables flagged by ShellCheck in the FastAPI, Jupyter,
  and RDKit `*-configure` scripts.

## [0.6.2] - 2026-09-06

### Added
- Added isolated `PROD/` self-hosted Docker Compose bundles for Django,
  FastAPI, JupyterLab, and RDKit applications, including external-database
  Compose profiles and database maintenance helpers (`psql`, backup, restore,
  and cleanup).
- Added self-contained `PROD/k8s/` Helm bundles for all generated application
  types, with optional bundled RDKit PostgreSQL storage, Secrets, Ingress, and
  migration Jobs for Django and FastAPI.
- Added the `ghcr-k8s` production target. It bootstraps a GitHub Actions image
  publisher, publishes immutable private GitHub Container Registry images, and
  generates Helm values pinned to the pushed Git commit SHA.
- Added [Kubernetes Ingress and TLS](K8S_INGRESS.md) guidance for installing an
  Ingress controller, cert-manager, and Let's Encrypt certificates.
- Added a unified `./test` command and `./test --integration` Docker workflow;
  retained `test-build-all` as an integration-test compatibility alias.
- Added app-specific `AGENTS.md` and `CLAUDE.md` guidance files to generated
  Django, FastAPI, JupyterLab, and RDKit application roots.

### Changed
- Replaced legacy self-hosted production scripts with the per-app
  `*-configure --prod` and `*-prepare-prod` workflow. Production configuration
  is prepared in ignored `.env.prod` and copied to `PROD/.env`.
- Renamed generated application Kubernetes directories from `kubernetes` to
  `k8s` and standardized the documented Kubernetes namespace as `chembience`.
- Production helpers now derive the project name from `.env` `APP_NAME` or the
  generated app directory, and substitute it into generated deployment docs.
- Updated core RDKit to 2026.03.5 and require `CONDA_PY` and `RDKIT_VERSION` to
  match between `.env` and `.env.template` during testing.
- Refreshed root, production-bundle, application, and Kubernetes documentation
  for the current Docker Compose, GHCR, Kubernetes, TLS, migration, and
  database-access workflows.

### Fixed
- Fixed generated Kubernetes README substitution so GHCR preparation does not
  leave an otherwise clean generated application Git working tree modified.
- Added explicit namespace creation before namespaced Kubernetes Secret commands.

## [0.6.1] - 2026-08-25

### Added
- Added `VERSION` as the single source of truth for the Chembience release
  version.
- Added Docker Hub-backed `install` and local-core `build` bootstrap commands.

### Changed
- Production image-preparation helpers now pull their matching published core
  images before building source-baked application images.
- Release and validation workflows derive `CHEMBIENCE_VERSION` from `VERSION`.

## [0.6.0] - 2026-08-01

### Changed
- Renamed the root environment template from `.env.example` to `.env.template`.
- Updated build scripts, CI workflows, Dockerfiles, and documentation to use `.env.template` consistently.
- Added a release-triggered GitHub Actions workflow that publishes the reusable
  core images to Docker Hub.
- Refreshed the root contributor and agent guidance (`README.md`, `CLAUDE.md`,
  and `AGENTS.md`) to distinguish core-repository and generated-app workflows.
- Updated the Django, FastAPI, JupyterLab, and RDKit application README
  templates with current setup, database-networking, migration, and token-auth
  guidance.

## [0.5.1] - 2026-06-03

### Changed
- Switched to `mamba` as the primary build system for faster image builds, including the PostgreSQL image.
- Reduced Docker image sizes by optimizing layers and dependencies across all services.
- Updated installed `psycopg` and `psycopg-binary` dependencies to asynchrosus version 3.
- Modified container entrypoints to prevent overwriting user-edited configuration files (e.g., `.gitignore`, `.dockerignore`, `docker-compose.yml`) in `APP_HOME`.
- Disabled automatic generation of `.dist` configuration files during container startup.

### Fixed
- Many minor improvements and bug fixes across all services.

## [0.5.0] - 2026-05-27

### Added
- Initial release of the re-implemented core architecture.
- Integrated Django, FastAPI, JupyterLab, and RDKit services.
- Multi-service `docker-compose.yml` orchestration.
- Support for PostgreSQL 18 with RDKit cartridge.
- Shared Python module `chembience` for database access.
- Automated application build and setup scripts.
