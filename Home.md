

## Container setup explanation


- ta: This is the primary trust anchor exposed over port 8080
- admin: This is the Django based admin application on port 8000
- redis: The primary redis cache
- db: postgresql database for the `admin` Django application.


## Development setup requirement

- Podman / docker
- Rust from https://rustup.rs

### Build the ta application

```
cargo build
```

## Generating key for signing

In a Python virtual environment where `jwcrypto` module is installed.

```Python
from jwcrypto import jwk

key = jwk.JWK.generate(kty='RSA', size=2048, use="sig") 
key.kid = key.thumbprint()
data = key.export_public()
with open("public.json", "w") as f:
    f.write(data)

with open("private.json", "w") as f:
    f.write(key.export())
```

We need a `public.json` and `private.json` for the public and private key.

Copy over the `private.json` to the `admin` directory so that Django application can also access it.




## Beginner Python task(s)

The Python code base is under `admin` directory of the project.

- [ ] Update HTML templates in `base.html` so that left sidebar gets all HTML links.
  - [ ] For trustmarks, add/list
  - [ ] For entities add/list
- [ ] Add type annotation to the Python code.

## Devops tasks

- [ ] How to setup more containers to fake RP/OP and have access them with proper DNS names?