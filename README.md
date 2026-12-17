# Chembience

Chembience is a Docker Compose development platform with self-hosted Docker
Compose and Kubernetes production deployment options, prewired with RDKit and
RDKit-enabled PostgreSQL components.
It provides ready-to-use Django, FastAPI, JupyterLab, RDKit, and PostgreSQL services for building chemical informatics 
applications. This repository supersedes the original
[Chembience implementation](https://github.com/chembience/chembience) (versions
0.4.0 and earlier) and starts at version 0.5.0. It is a complete
reimplementation of the original project.

[![Release](https://img.shields.io/github/v/release/chembience/core?sort=semver&label=release&style=flat-square&logo=github)](https://github.com/chembience/core/releases/latest)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22088022.svg)](https://doi.org/10.5281/zenodo.22088022)
[![Build & Smoke Test](https://github.com/chembience/core/actions/workflows/build-test.yml/badge.svg?branch=main)](https://github.com/chembience/core/actions/workflows/build-test.yml)
[![Compose Validate](https://github.com/chembience/core/actions/workflows/compose-validate.yml/badge.svg?branch=main)](https://github.com/chembience/core/actions/workflows/compose-validate.yml)


## What Chembience Provides

Chembience bundles a complete containerized environment for cheminformatics development. 
All images are built with **micromamba** to ensure minimal image size and fast build times.

- **RDKit** for molecular representation, descriptors, fingerprints, similarity search, and chemical data processing.
- **PostgreSQL with the RDKit cartridge** for storing, indexing, and querying chemical structures.
- **Django** for building web applications and administrative interfaces.
- **FastAPI** for building async APIs and lightweight services.
- **JupyterLab** for exploratory cheminformatics workflows.
- **Helper scripts** for bootstrapping, running, and removing generated applications.

All services are wired together with Docker Compose and share a common application directory mounted into the containers.

## Quick Start (Jupyter)

For instance, get a JupyterLab environment with RDKit + PostgreSQL running in a few commands:

```bash
# 1. Clone the repository
git clone https://github.com/chembience/core.git chembience
cd chembience

# 2. Install a Jupyter app from published core images (creates ~/myapp by default)
./install jupyter myapp

# 3. Switch to the generated app directory and start it
cd ~/myapp
docker compose up -d

# 4. Print the Jupyter access URL (with token)
./jupyter-init
```

Then open the printed URL in your browser. Generated Jupyter projects persist a
token in their local `.env`, and `jupyter-init` prints the corresponding URL.
Swap `jupyter` for `django`, `fastapi`, or `rdkit` in step 2 to bootstrap a
different stack.

## Quick Start (FastAPI)

Create a development instance from the published core images, then initialize
and test the API:

```bash
git clone https://github.com/chembience/core.git chembience
cd chembience
./install fastapi myapi

cd ~/myapi
docker compose up -d
./fastapi-init
# Development API: http://localhost:8002/docs

# After changing SQLAlchemy models (Alembic-based):
./fastapi-makemigrations "describe the schema change"
./fastapi-migrate
docker compose exec fastapi pytest
```

When the development source is ready, prepare an isolated self-hosted production
bundle. The helper bakes your `src/` source into a production image, initializes
the production database, and applies Alembic migrations:

```bash
./fastapi-prepare-prod

cd PROD
docker compose up -d
# Production API: http://localhost:9002/docs
```

## Quick Start (Django)

Create and initialize a Django development instance from the published core
images:

```bash
git clone https://github.com/chembience/core.git chembience
cd chembience
./install django mysite

cd ~/mysite
docker compose up -d
./django-init
# Development admin: http://localhost:8001/admin/

# After changing Django models:
./django-manage-py makemigrations
./django-manage-py migrate
./django-manage-py test
```

When ready to deploy the current development source, prepare an isolated
self-hosted production bundle. The helper bakes `src/` into a production image,
initializes the production database, and applies migrations:

```bash
./django-prepare-prod

cd PROD
docker compose up -d
# Production admin: http://localhost:9001/admin/
```

`django-prepare-prod` writes matching local CSRF origins to `PROD/.env`. For a
public hostname or HTTPS reverse proxy, set `DJANGO_CSRF_TRUSTED_ORIGINS` to the
full public origin (for example, `https://chem.example.org`) before starting it.

## Prerequisites

- **Docker**: Version 20.10.0 or higher
- **Docker Compose**: Version 2.0.0 or higher
- **Bash**: Linux (on WSL2) [tested], macOS [not tested yet]

## Testing

Run the fast local suite from the repository root:

```bash
./test
```

It validates shell workflows, shared Python checks, Helm rendering, and Compose
configuration without building images. Checks whose tools are missing
(`helm`, `docker`, `shellcheck`, PyYAML) are reported as SKIPPED in the closing
summary instead of failing; `./test --strict`, which CI uses, fails on any
skipped check. After changing `*-prepare-prod` or `prod-tools/lib/`, run
`tests/compare-prepare-prod.sh <git-rev>` to compare generated bundles, Docker
calls, and output with an earlier revision. For the full Docker suite, including
development and self-hosted `PROD` flows for all app types, run:

```bash
./test --integration
```

The integration suite copies the current working tree to a temporary directory,
creates test-only credentials, and removes generated apps, containers, and
volumes afterward. It retains Docker image cache and may take substantial time
and disk space.

Both test modes also require `CONDA_PY` and `RDKIT_VERSION` to have identical
values in `.env` and `.env.template`. Update the two files together whenever a
core Python or RDKit version changes.

## Kubernetes

Each generated application receives its Kubernetes Helm bundle in
`PROD/k8s/`. Run its `*-prepare-prod` helper to bind the bundle to the
frozen application image, then deploy from that directory; a core checkout is
not required. The bundle supports Django, FastAPI, Jupyter, and RDKit workloads
plus the bundled single-node RDKit PostgreSQL StatefulSet. `PROD/` also remains
the self-hosted Docker Compose deployment path.

`*-prepare-prod --target compose` is the default and builds the application
locally with Docker. `--target ghcr-k8s` is an opt-in alternative: it creates a
GitHub Actions workflow on its first run, which publishes a private immutable
application image to GitHub Container Registry; rerun it after that commit has
been pushed and built to create a Docker-free Helm deployment bundle. The
generated app's `PROD/k8s/README.md` documents the required Kubernetes image
pull Secret and deployment steps.

For a public HTTPS deployment, install an Ingress controller and configure TLS
before enabling a chart's Ingress. See [Kubernetes Ingress and TLS](K8S_INGRESS.md)
for the controller, cert-manager, and deployment sequence.

## Major Software Components

The root [`VERSION`](VERSION) file is the release-version source of truth.
`install` and `build` derive `CHEMBIENCE_VERSION` in `.env` from it; `.env`
continues to hold user-specific runtime configuration and secrets.

- **Python**: 3.14 (configurable via `CONDA_PY`)
- **[RDKit](https://github.com/rdkit/rdkit)**: 2026.09.3 (configurable via `RDKIT_VERSION`)
- **PostgreSQL**: 18 (RDKit-cartridge-enabled)
- **Django**: 5.x-compatible
- **FastAPI**: 0.115+-compatible
- **SQLAlchemy**: 2.x-compatible
- **JupyterLab**: 4.x-compatible
- **[django-rdkit](https://github.com/rdkit/django-rdkit) and [razi](https://github.com/rvianello/razi)**

## Official Docker Images

Published GitHub Releases provide the reusable core images on Docker Hub under
the [`chembience`](https://hub.docker.com/u/chembience) namespace:

- `chembience/core-rdkit`
- `chembience/core-rdkit-postgres`
- `chembience/core-django`
- `chembience/core-fastapi`
- `chembience/core-jupyter`

Use an exact release tag in deployments (for example,
`chembience/core-rdkit:X.Y.Z` with a version from the table below). Stable
releases also update `latest`; prerelease images receive only their exact
version tag.


## Releases

Releases are prepared with `./release prepare <version>` and the next cycle is
opened with `./release start <version>`; see [AGENTS.md](AGENTS.md#releases)
for the full procedure. The table below and the date of the signature at the
end of this README are maintained by that tool.

| Release | Date       | Notes                                                               |
|-------|------------|---------------------------------------------------------------------|
| 0.6.4 | 2026‑12‑18 | RDKit 2026.09.3, Debian 13 base image and updated dependencies with security fixes; database backups work with PostgreSQL 18; `/release` skill |
| 0.6.3 | 2026‑11‑29 | Shared prepare-prod library and entrypoint helpers; helper scripts refresh on every start; more reliable production setup; AI-agent guides and `./release` tooling |
| 0.6.2 | 2026‑09‑06 | RDKit 2026.03.5; isolated `PROD/` bundles; Kubernetes Helm deployments, Ingress guidance, and optional private GHCR publishing |
| 0.6.1 | 2026‑08‑25 | Added Docker Hub-backed installation and centralized release versioning |
| 0.6.0 | 2026‑08‑01 | Renamed environment template to `.env.template` and updated project references |
| 0.5.1 | 2026‑06‑03 | Smaller Docker images, switch to mamba as build system, many minor improvements and bug fixes |
| 0.5.0 | 2026‑05‑27 | Initial release of the re-implemented core architecture |

Releases older than those listed above are no longer supported but are still available in the [archive](https://github.com/chembience/chembience/releases).

## Installation & Setup

1.  **Clone the repository.**
    ```bash
    git clone https://github.com/chembience/core.git chembience
    ```
2.  **Navigate to the project directory.**
    ```bash
    cd chembience
    ```
3.  **Install and set up an application from Docker Hub:**
    ```bash
    ./install <type> <target>
    ```
    - `<type>`: `django`, `fastapi`, `jupyter` or `rdkit`
    - `<target>`: Name of your application (e.g., `myapp`)

  Example:
  ```bash
  ./install django myapp
  ```

  `install` creates the project, pulls the matching published core images, and
  performs an initial setup run. The generated project is left in the target directory;
  start it later with `docker compose up -d` from that directory.

  Contributors who need to test or modify the core images should use
  `./build <type> <target>` instead. It follows the same interface but builds
  the core images from the checked-out source.

  The target is also the published application image name. It must use
  lowercase letters, digits, dots, underscores, or dashes and start with a
  letter or digit. Application names are unique across app types: a project
  named `myapp` uses `chembience/myapp:<tag>` in development and
  `chembience/myapp-prod:<tag>` for its source-baked production image.

  By default, the application is created in `~/myapp`. You can specify a custom directory with the `-d` option:
  ```bash
  ./install rdkit|django|fastapi|jupyter myapp -d /path/to/parent_dir
  ```
  This will create the app in `/path/to/parent_dir/myapp`.

  Useful build flags are `--no-cache`, `--pull`, `--progress=plain`,
  `--no-prompt` (or `-y`), and `--no-quit` (keep the setup run attached).

### Runtime Modes (`CHEMBIENCE_RUNTIME_MODE`)

- `dev` (default): keeps current bootstrap behavior (sync helper files, scaffold app content when missing).
- `prod`: minimizes entrypoint side effects for immutable runtime usage (skip scaffold sync and runtime file mutation).

Set it in your project `.env`:

```bash
CHEMBIENCE_RUNTIME_MODE=prod
```

## Secrets

`DJANGO_SECRET_KEY` is auto-generated on first `./install` (or `./build`) and persisted in the
per-project `.env` inside `APP_HOME` (e.g. `~/myapp/.env`). The same key is
reused on every container restart, so sessions, signed cookies, and password
reset tokens remain valid. Treat that `.env` as a secret.

- To inject your own key (e.g. from Vault or a CI secret store), set
  `DJANGO_SECRET_KEY` in the project's `.env` *before* running `./install`; it will be
  forwarded to the container and persisted into the project `.env`.
- Rotating the key (replacing it in the project `.env` and restarting) will
  log out all existing users and invalidate any outstanding signed tokens.
- The key is never baked into the Docker image; generation happens at
  container start, inside the bind-mounted volume.

### PostgreSQL Password

`POSTGRES_PASSWORD` must be set in the project's `.env` before running `./install`.
The `.env.template` file contains a placeholder (`CHANGE_ME_BEFORE_RUNNING`) as a reminder.
The build and database entrypoint reject empty and known placeholder passwords.

**To change the password later**, use the `<appname>-configure` script located inside
your application directory. Each app type ships its own configure script:

| App type | Script |
| -------- | ------ |
| `django`  | `django-configure` |
| `fastapi` | `fastapi-configure` |
| `jupyter` | `jupyter-configure` |
| `rdkit`   | `rdkit-configure` |

The configure script follows a safe two-phase workflow:

1. **First run** — creates a `.env.new` file (a copy of the current `.env`) and asks you to edit it:
   ```bash
   ./django-configure
   ```
2. **Edit** — open `.env.new` and update `POSTGRES_PASSWORD` to the new value.
3. **Second run** — detects the password change, rotates it live inside the running Postgres container, then adopts the new `.env`:
   ```bash
   ./django-configure
   ```

The script automatically handles the Postgres `ALTER USER` statement with the old credentials before switching to the new ones, so no manual SQL is needed.

### Production configuration

Each generated app can maintain a separate ignored `.env.prod` file. Run
`./<app>-configure --prod` to copy the current `.env` into it (with an
interactive overwrite confirmation), edit the production values, then run
`./<app>-prepare-prod`. Preparation copies `.env.prod` to `PROD/.env`; when no
such file exists, it retains the current `.env` fallback. Pass `--keep-env-prod`
to keep an already prepared `PROD/.env` unchanged.

### Django Superuser Password

`DJANGO_SUPERUSER_PASSWORD` (together with `DJANGO_SUPERUSER_USERNAME` and
`DJANGO_SUPERUSER_EMAIL`) is read from the project's `.env` and used by the
Django init flow to create the initial admin user. Treat it as a secret:
set it in `.env` before running `./install`, never commit it, and rotate it
via `python manage.py changepassword` inside the `django` container if
needed.

For a self-hosted Django `PROD` bundle, all three variables must be set and the
password must not be a placeholder. `django-prepare-prod` creates or updates
that administrator in the separate production database.

### JupyterLab Token

JupyterLab uses token authentication by default. The generated Jupyter
entrypoint creates and persists a strong `JUPYTER_TOKEN` in the project `.env`
when none is supplied, then uses it for later starts. Use the per-app init
helper to verify the environment and print the access URL:

```bash
./jupyter-init
```

If a token was auto-generated by Jupyter, `jupyter-init` will query the running
server and print a URL like `http://localhost:8888/?token=<...>`.

- Core contributors can run the bootstrap `jupyter` service of this repository
  without a token through its overlay (generated apps do not ship it):
  ```bash
  docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
  ```
  The `docker-compose.dev.yml` file sets `--ServerApp.token=''` for the
  `jupyter` service. Never use it for anything reachable by others.

- To choose a stable token yourself, set `JUPYTER_TOKEN` in the project's
  `.env` before starting the service. No compose override is required.

Treat `JUPYTER_TOKEN` as a secret (same as `POSTGRES_PASSWORD` and
`DJANGO_SECRET_KEY`): never commit it, and rotate it by changing `.env`
and restarting the `jupyter` service.

### Protecting the Project `.env`

The per-project `.env` (inside `APP_HOME`) ends up holding
`POSTGRES_PASSWORD`, `DJANGO_SECRET_KEY`, `DJANGO_SUPERUSER_PASSWORD`, and
optionally `JUPYTER_TOKEN`. Treat the whole file as a secret: keep it out
of version control, restrict its file permissions, and back it up
separately from the source tree.

## Services Overview

Chembience ships several services, all wired together via `docker-compose.yml`:

| Service      | Directory    | Purpose                                                 |
| ------------ | ------------ | ------------------------------------------------------- |
| `django`     | `django/`    | Main Django web app.                                    |
| `fastapi`    | `fastapi/`   | Async REST API.                                         |
| `jupyter`    | `jupyter/`   | JupyterLab environment with RDKit + Postgres pre-wired. |
| `rdkit`      | `rdkit/`     | RDKit interactive one-shot Python shell.                |
| `postgres`   | `postgres/`  | PostgreSQL 18 with the RDKit cartridge.                 |

For all services, the connection to the database is wired via environment variables, that can
be imported via the shared chembience python module. The package also let you import a
readily configured SqlAlchemy engine.

```python
from chembience import db
dir(db)
['Base', 'POSTGRES_HOST', 'POSTGRES_NAME', 'POSTGRES_PASSWORD', 'POSTGRES_PORT', 'POSTGRES_USER', 'SQLALCHEMY_DATABASE_URL', 'SessionLocal', 'URL', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', '_build_database_url', 'create_engine', 'declarative_base', 'engine', 'get_db', 'init_db', 'os', 'sessionmaker']
```

### Repository Layout

- `docker-compose.yml`: Authoritative definition of all services and how they interact.
- `.env.template`: Template for environment configuration.
- `VERSION`: Release version; `CHANGELOG.md`: release history.
- `install`, `build`, `core-build`: Scripts to bootstrap a new project.
- `remove`: Script to tear down a project and optionally remove images.
- `psql`: Helper script to open a `psql` shell.
- `test`: Fast validation suite; pass `--strict` to fail on skipped checks or `--integration` for the full Docker suite.
- `test-build-all`: Compatibility alias for `./test --integration`.
- `release`: Release tooling (see [Releases](#releases)).
- `django/`, `fastapi/`, `jupyter/`, `rdkit/`, `postgres/`: Service-specific Dockerfiles, entrypoints, and `app/` templates for generated applications.
- `share/`: Shared `chembience` Python package and entrypoint helpers.
- `prod-tools/`: Production bundle files shipped into every generated `PROD/` directory, including the Helm chart base.
- `tests/`: Workflow, integration, comparison, and release tests.

## Helper Scripts

Thin Bash wrappers around `docker compose` and the per-service entrypoints.

- `./install <type> <target> [-d <parent_dir>]` — bootstrap a project with published core images.
- `./build <type> <target> [-d <parent_dir>]` — bootstrap a project with locally built core images.
- `./core-build` — shared implementation used by `install` and `build`.
- `./remove <target> [-d <parent_dir>] [-i|--images] [-c|--no-core-images] [--silent|-s]` — tear it down. `--images` also removes all `chembience/*` images; `--no-core-images` removes them but keeps the core images. It aborts after production preparation has created `PROD/.env`; handle that deployment and its data manually first. Use `--force-prod` only to confirm that its production Compose stack should be brought down before removal; its named volume is retained.
- `./psql` — open a `psql` shell on the Postgres container.
- `./test [--strict | --integration]` — run the fast validation suite or the complete Docker integration suite.
- `./release check | prepare <version> | start <version>` — validate release metadata, prepare a release, or open the next development cycle (never publishes).
- `./test-build-all` — Compatibility alias for `./test --integration`.

The paths below are the source templates in this repository. During `./install` or `./build`,
the relevant helpers are copied to the root of the generated application
directory, where they should be run:

| App       | Scripts |
|-----------| ------- |
| `django`  | `django/django-init`, `django/django-manage-py`, `django/psql`, `django/app/django-configure`, `django/app/django-prepare-prod` |
| `fastapi` | `fastapi/app/fastapi-init`, `fastapi/app/fastapi-makemigrations`, `fastapi/app/fastapi-migrate`, `fastapi/app/fastapi-configure`, `fastapi/app/fastapi-prepare-prod`, `fastapi/app/db-backup`, `fastapi/app/db-cleanup`, `fastapi/app/db-restore` |
| `jupyter` | `jupyter/app/jupyter-init`, `jupyter/app/jupyter-configure`, `jupyter/app/jupyter-prepare-prod` |
| `rdkit`   | `rdkit/app/rdkit-init`, `rdkit/app/run`, `rdkit/app/shell`, `rdkit/app/rdkit-configure`, `rdkit/app/rdkit-prepare-prod` |

Every generated app also receives `PROD/` with `psql`, `db-backup`, `db-restore`,
`db-cleanup`, `lib/prepare-prod.sh`, and the `k8s/` Helm bundle from `prod-tools/`.

## Development

For more detailed information, see:
- [AGENTS.md](AGENTS.md): Contributor and AI-agent guide: commands, verification per change type, release procedure, guardrails, repository map.
- [CLAUDE.md](CLAUDE.md): Claude Code entry point; imports AGENTS.md.
- [CHANGELOG.md](CHANGELOG.md): Release history.
- [K8S_INGRESS.md](K8S_INGRESS.md): Kubernetes Ingress controller and TLS guide.
- [LICENSE](LICENSE): BSD 3-Clause License.

## License

This project is licensed under the BSD 3-Clause License - see the [LICENSE](LICENSE) file for details.

## Bugs, Comments and anything else
For any bug reports, comments or suggestion please use the tools here at Github or contact me by email.

Markus Sitzmann, 2026-12-18
