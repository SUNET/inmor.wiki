## Version number

Make sure the following files have the same version number.

- Cargo.toml
- Cargo.lock
- admin/pyproject.toml
- pyproject.toml
- docker-compose.yml

Run `scriv collect` to create the updated `CHANGELOG.md` file from all the changes.

Remember to build and push the docker images.