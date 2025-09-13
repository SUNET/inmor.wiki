

## Container setup explanation


- ta: This is the primary trust anchor exposed over port 8080
- admin: This is the Django based admin application on port 8000
- redis: The primary redis cache
- db: postgresql database for the `admin` Django application.


## Development setup requirement

- Podman / docker
- Rust from https://rustup.rs
- Just from https://github.com/casey/just
- uv from https://docs.astral.sh/uv/getting-started/installation/




## Setting up a development environment

- `just dev` will setup a local virtualenv and will create required key for the application. For the exact fake RP/OP instances, use keys available in the repositoty.
- `just build-rs` will build the rust application
- `docker compose build ta` this will build container image for Trust Anchor.
- `docker compose build admin` this will build admin container image.
- `docker compose up -d` to create the container environment.

## Build the inmor application (for ta container) written in Rust

If you are making any change to the Rust code, then you have to rebuild the application and restart the `ta` container.

```
just build-rs
docker compose restart ta
```

If you are using local rust (not in a container), then you can also use normal `cargo build` to build the application.

## Running tests

Make sure that the docker containers are not running.

```
uv run pytest -vvv
```
