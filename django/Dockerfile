ARG build_tag=latest
FROM chembience/core-rdkit:$build_tag
ARG conda_py
ARG conda_mirror
ARG app_name

LABEL maintainer="markus.sitzmann@gmail.com"

# set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
# Gunicorn >= 25.1 opens a management socket under $HOME by default; unused here.
ENV GUNICORN_CMD_ARGS="--no-control-socket"

RUN mkdir -p /opt/django

COPY django/docker-entrypoint.sh /
COPY django/django-init /django/django-init
COPY django/django-manage-py /django/django-manage-py
COPY django/app/django-configure /django/django-configure
COPY django/app/django-prepare-prod /django/django-prepare-prod
COPY .gitignore /
COPY .dockerignore /
COPY django/docker-compose.yml /django/docker-compose.yml
COPY django/app/Dockerfile /django/Dockerfile
COPY django/app/Dockerfile.prod /django/Dockerfile.prod
COPY django/app/PROD /django/PROD
COPY django/app/requirements.txt /django/requirements.txt
COPY django/app/README.md /django/README.md
COPY django/app/AGENTS.md /django/AGENTS.md
COPY django/app/CLAUDE.md /django/CLAUDE.md
COPY django/psql /django/psql
COPY django/app/django-rdkit-test-app /django/django-rdkit-test-app/
COPY VERSION /opt/VERSION
COPY share /opt/share
COPY .env.template /django/.env.template
COPY django/requirements.txt /opt/django

# Do not bake the project source into the image — rely on bind mounts in dev
# and a separate builder/publisher for production images.

ENV PATH=/opt/conda/envs/chembience/bin:/opt/conda/bin:$PATH

RUN if grep -qE '^\s*[^#\s]' /opt/django/requirements.txt; then \
        micromamba run -n chembience python -m pip install --no-cache-dir -r /opt/django/requirements.txt; \
    else \
        echo "requirements.txt is empty; skipping pip install"; \
    fi && \
    micromamba run -n chembience python -m pip install -e /opt/share --config-settings editable-mode=compat && \
    micromamba run -n chembience python -c "import django_rdkit" && \
    micromamba clean -a -y && \
    find /opt/conda/ -follow -type f -name '*.a' -delete && \
    find /opt/conda/ -follow -type f -name '*.pyc' -delete && \
    find /opt/conda/ -follow -type f -name '*.js.map' -delete

# Runtime deployment tooling is intentionally copied after dependencies so
# chart and documentation edits do not invalidate the Python dependency layer.
COPY prod-tools /django/prod-tools
COPY prod-tools/k8s/chart-base /django/k8s
COPY django/app/k8s /django/k8s

WORKDIR /home/app/src
