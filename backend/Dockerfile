FROM python:3.14-slim AS builder

# Use PyPI for the pinned build tool so the VPS can build without GHCR.
# The runtime stage only receives the application environment.
# renovate: datasource=pypi depName=uv
RUN pip install --no-cache-dir --only-binary=:all: --no-deps uv==0.13.10

# The environment lives outside /app so the development bind mount of
# ./backend (docker-compose.yml) can't hide it, nor a host .venv leak in.
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=0 \
    UV_PROJECT_ENVIRONMENT=/opt/venv

WORKDIR /app

# Dependencies come from uv.lock (the source of truth — see scripts/lock.sh).
# --locked fails the build if the lock is out of date with pyproject.toml, and
# uv checks every download against the hashes recorded in the lock, so the
# image only ever contains the exact audited versions. Extras (dev) are left
# out. This layer is cached until pyproject.toml or uv.lock change; the cache
# mount keeps downloads across builds even then. `RUN --mount` needs BuildKit
# (the default in Docker Engine 23+ and Docker Desktop; Podman supports it too).
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --locked --no-install-project

# The runtime image: the environment and the code, no compiler, no uv.
FROM python:3.14-slim

COPY --from=builder /opt/venv /opt/venv
# The project isn't installed as a package (there is no build backend);
# PYTHONPATH makes `app`, `mcp_server` and `plugin_runner` importable from
# any working directory.
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONPATH=/app

WORKDIR /app
COPY . .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
