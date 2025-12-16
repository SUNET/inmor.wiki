## Version number

Make sure the following files have the same version number.

- Cargo.toml
- admin/pyproject.toml
- pyproject.toml
- docker-compose.yml

## Update lock files

- `cargo build` in the main directory.
- `uv lock` in the main directory.
- `cd admin && uv lock` for admin.

Run `scriv collect` to create the updated `CHANGELOG.md` file from all the changes.

Remember to build and push the docker images.