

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


## Build the inmor application (for ta container) written in Rust

```
cargo build
```

## Setting up a development environment

- `just dev` will setup a local virtualenv and will create required key for the application.
- `docker compose build ta` this will build container image for Trust Anchor.
- `docker compose build admin` this will build admin container image.
- `docker compose up -d` to create the container environment.


## Beginner Python task(s)

The Python code base is under `admin` directory of the project.

- [ ] Update HTML templates in `base.html` so that left sidebar gets all HTML links.
  - [ ] For trustmarks, add/list
  - [ ] For entities add/list
- [ ] Add type annotation to the Python code.

## Devops tasks

- [ ] How to setup more containers to fake RP/OP and have access them with proper DNS names?