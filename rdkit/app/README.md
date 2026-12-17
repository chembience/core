# Chembience RDKit Application

This is the RDKit service for your Chembience project. It provides specialized chemical processing capabilities.

## Important Files

- `.env`: Per-app runtime configuration and secrets. It is created during initialization; do not commit it. `APP_NAME` is set when the app is created (for example, `./install rdkit my-project`) and identifies the app images: `chembience/<app_name>:<tag>` and `chembience/<app_name>-prod:<tag>`.
- `docker-compose.yml`: Defines the RDKit sidecar and PostgreSQL services for this app.
- `requirements.txt`: Add Python dependencies for RDKit scripts.
- `Dockerfile`: Development image extension that installs `requirements.txt`; `Dockerfile.prod` creates a source-baked production image.
- `AGENTS.md`, `CLAUDE.md`: App-specific guidance for coding agents and development assistants.
- `PROD/compose.yaml`: Self-hosted production stack, including the bundled RDKit PostgreSQL image.
- `PROD/compose.external.yaml`: Production deployment for an external RDKit-enabled PostgreSQL database.
- `run`: Runs a Python script inside the RDKit container: `./run your_script.py`.
- `shell`: Opens an interactive Python shell in the RDKit container.
- `rdkit-init`: Starts the RDKit service if necessary and verifies the installed RDKit version.
- `rdkit-configure`: Safely applies `.env` updates and refreshes the environment.
- `rdkit-prepare-prod`: Builds the production image and writes `PROD/.env`.
- `PROD/psql`, `PROD/db-backup`, `PROD/db-restore`, `PROD/db-cleanup`: Self-contained database tools for the prepared self-hosted production bundle.
- `PROD/lib/prepare-prod.sh`: Shared implementation of `rdkit-prepare-prod`; refreshed on every development start. Commit it, do not edit it.
- `PROD/k8s/`: Kubernetes Helm bundle; see `PROD/k8s/README.md`.
- `psql`: Opens a PostgreSQL client connected to this app's database.

## Getting Started

To start the stack along with the PostgreSQL database:

```bash
docker compose up -d
```

Verify the environment after the first start:

```bash
./rdkit-init
```

To run a script in the RDKit environment:
```bash
./run your_script.py
```

To access the interactive shell:
```bash
./shell
```

For platform documentation, see the [Chembience core README](https://github.com/chembience/core#readme).

The long-running `rdkit` service is intended for scripts and ad-hoc Python
sessions. It connects to the private database at `postgres:5432`; use `./psql`
or add a local Compose override if host access is needed.

## Configuration

- Use `./rdkit-configure [--rebuild] [NEW_ENV_FILE]` to manage development environment updates safely.
- Use `./rdkit-configure --prod` to create or deliberately refresh `.env.prod` from `.env` before editing production settings.
  - First run creates `./.env.new` from the current `./.env` and prints edit instructions.
  - After editing, rerun with the same file to apply changes and refresh the environment.
  - Add `--rebuild` to force a rebuild/restart after applying changes.

## Upgrading an existing database

Moving to a Chembience release with a newer RDKit version keeps your data, but
RDKit indexes should be rebuilt once. Back up first, then run in `./psql`,
replacing `chembience` with your `POSTGRES_NAME`:

```sql
REINDEX DATABASE chembience;
```

## Dev-to-Prod Image Freeze

Use this workflow when you want a fully self-contained production image for RDKit scripts and runtime tooling.

`rdkit-prepare-prod` uses the matching core image
`chembience/core-rdkit:${CHEMBIENCE_VERSION}` as the base of the source-baked
application image; it is pulled from Docker Hub when it is not available
locally, so no local core-image build is required.

Prepare the self-hosted production bundle from the development workspace:

```bash
./rdkit-prepare-prod
cd PROD
docker compose up -d
```

It uses the Compose project name `<app_name>-prod`, initializes the named
PostgreSQL volume, then stops the prepared stage. `docker compose up -d` from
`PROD/` starts it later.

What the script does:
- Copies `./.env.prod` to `PROD/.env` when it exists; otherwise copies `./.env`, then forces `CHEMBIENCE_RUNTIME_MODE=prod`.
- Builds a dedicated source-baked production image via `Dockerfile.prod`.
- Initializes self-hosted PostgreSQL, then stops the stack without removing its volume.
- Uses the production image name: `chembience/<app_name>-prod:<tag>`.
- Runs an RDKit smoke check from the built image (`MolFromSmiles`).
- Does **not** run `rdkit-configure`, does **not** restart compose services, and does **not** mutate your active dev `.env`.

Optional flags:
- `--keep-env-prod` → reuses existing `PROD/.env`.
- `--image-tag <tag>` → release tag for the produced image.
- `--image-name <name>` → override default production image repository/name.
- `--skip-build` → skip the build step (metadata prep only).

To maintain separate production settings, run `./rdkit-configure --prod`, edit
the generated `.env.prod`, then run `./rdkit-prepare-prod`. `.env.prod` is
copied on each preparation run unless `--keep-env-prod` is supplied.

For a strictly Kubernetes-based deployment, use
`./rdkit-prepare-prod --target ghcr-k8s`. This does not run Docker locally: on
its first use it creates the GitHub Actions configuration that publishes a
private image to GHCR. Commit and push that configuration, wait for the Action,
then rerun the command from the clean pushed commit to generate the SHA-pinned
Helm values file. See [PROD/k8s/README.md](PROD/k8s/README.md) for the complete
workflow.

Examples:

```bash
# Repeatable release image build
./rdkit-prepare-prod --image-tag 1.4.0

# Custom production image repository/name
./rdkit-prepare-prod --image-name registry.example.com/chem/rdkit-prod --image-tag 1.4.0
```

Run the produced image (example):

```bash
docker run --rm --entrypoint /opt/conda/envs/chembience/bin/python chembience/<app_name>-prod:1.4.0 - <<'PY'
from rdkit import Chem
print(bool(Chem.MolFromSmiles('CCO')))
PY
```

## Production deployment

`rdkit-prepare-prod` writes the immutable application image reference and the
matching `CHEMBIENCE_POSTGRES_IMAGE` to `PROD/.env`. For an external database,
set `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, and
`POSTGRES_NAME` in `PROD/.env`; that database must already have the RDKit
extension installed:

```bash
cd PROD
docker compose -f compose.external.yaml up -d rdkit
```

For a self-hosted database, leave `POSTGRES_HOST=postgres`; the overlay creates
a private RDKit PostgreSQL service with a named `postgres-data` volume:

```bash
cd PROD
docker compose up -d
```

For an external database, backups, TLS, and network access are managed by its
operator. The application currently uses the supplied PostgreSQL connection
settings without adding TLS-specific options.

Repeatability note:
- Running the script again with the same `--image-name` and `--image-tag` rebuilds/replaces the same image tag deterministically from the current source state.

Read [PROD/README.md](PROD/README.md) when preparing or operating this RDKit
application with self-hosted Docker Compose.

## Kubernetes deployment

Chembience's Helm chart is the Kubernetes alternative to this application's
self-hosted `PROD/` Compose bundle. Prepare it with
`rdkit-prepare-prod --target ghcr-k8s`; the generated `PROD/k8s/` directory is
self-contained and can be copied to a Kubernetes-only host. Create the
namespace and Secrets before Helm, adapt `values.override.yaml`, then deploy
the SHA-pinned values with Helm. The app-specific Kubernetes README gives the
complete ordered commands.

The RDKit workload has no public Service or Ingress; run scripts with
`kubectl exec` or add a purpose-built worker/API separately. The chart uses
runtime mode `prod`; use `chembience` for the namespace/environment name.

Read [PROD/k8s/README.md](PROD/k8s/README.md) when deploying this RDKit
application to Kubernetes, especially for GHCR and Secrets.
