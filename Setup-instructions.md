
## Development setup requirement

- Podman / docker
- Rust from https://rustup.rs
- Just from https://github.com/casey/just
- uv from https://docs.astral.sh/uv/getting-started/installation/


## Setting up a development/test environment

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

### Add a Trust Mark Type

Visit http://localhost:8000/trustmarks/types/add to add a TrustMarkType, we are using `https://sunet.se/does_not_exist_trustmark` during development and testing locally.

### Add a Trust Mark (if you have a RP/OP to test with)

Then, you can add a TrustMark for some entity at http://localhost:8000/trustmarks/add (referencing a previously created type). Note that you need to create a TrustMark via this interface to have the relevant data be processed and sent to Redis (and thus visible to the TA).


### Add a subordinate

http://localhost:8000/entities/add use this form to add a new subordinate. 

For testing/development, we have the 3 following entities with signed JWT.

- [https://fakerp0.labb.sunet.se](https://fakerp0.labb.sunet.se/.well-known/openid-federation)
- [https://fakerp1.labb.sunet.se](https://fakerp1.labb.sunet.se/.well-known/openid-federation)
- [https://fakeop0.labb.sunet.se](https://fakeop0.labb.sunet.se/.well-known/openid-federation)


## API(s) for the TA (internet facing)

### List of given TrustMarks

```
curl 'http://localhost:8080/trust_marked_list?trust_mark_type=https://sunet.se/does_not_exist_trustmark'
```

### Get a TrustMark for sub

```
curl 'http://localhost:8080/trust_mark?trust_mark_type=https://sunet.se/does_not_exist_trustmark&sub=https://fakerp0.labb.sunet.se'
```

Output:

```
eyJhbGciOiJSUzI1NiIsImtpZCI6Ik5iWjJQX0xIT3BidEVvV1EzdWtQUl9wbmlpM1lpOGhFN2o0Z2haYUdMT0kifQ.eyJleHAiOjE3ODQ3MzEyOTcuNjU3NTQxLCJpYXQiOjE3NTMxOTUyOTcuNjU3NTQxLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjgwODAiLCJzdWIiOiJodHRwczovL2Zha2VycDAubGFiYi5zdW5ldC5zZSIsInRydXN0X21hcmtfdHlwZSI6Imh0dHBzOi8vc3VuZXQuc2UvZG9lc19ub3RfZXhpc3RfdHJ1c3RtYXJrIn0.lf0wb10MFLFhpfHJfeBxTw2OUkoB43j1yKZrTacQ6vU5COosEJIpM9mCnpPKTYkYbUx7rL6xN563g-w0n8W0oU0QjOyYQyi4oH3bmQLOnnD6UUVAKaR6YsAUIcFdmZXIr1wsto6jKhoNYjOEbNDuIVRAPJY3ytYQvpoF7H3I9zR84VfWFPGdAglDu-7fAj3uBlACFvRqrX5potwUK7LPJD8ciH9gq3hOQkzmxnDJGuEEf5zNCYb7nClJRgvy1bcMGfx1h5ZYWTPR4VNXLkmyLgJck-xIWdCDEl1IT24FXfed6moUs8_dMTaGxRwvbiqc_mFP6vigq87sbKml4vSIFQ
```

### TrustMark status

```
curl 'http://localhost:8080/trust_mark_status?trust_mark=eyJhbGciOiJSUzI1NiIsImtpZCI6Ik5iWjJQX0xIT3BidEVvV1EzdWtQUl9wbmlpM1lpOGhFN2o0Z2haYUdMT0kifQ.eyJleHAiOjE3ODQ0NDk5NDMuODg5NDc1LCJpYXQiOjE3NTI5MTM5NDMuODg5NDc1LCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjgwODAiLCJzdWIiOiJodHRwczovLzkwLnN1bmV0LnNlIiwidHJ1c3RfbWFya190eXBlIjoiaHR0cHM6Ly9zdW5ldC5zZS9kb2VzX25vdF9leGlzdF90cnVzdG1hcmsifQ.KPjwTdxCZ01K5vbSi0DBcRwbvabYkdZpDxkznntVMY9i0jI3jUp3qxxFj3vqDGezJO7HtTX8Ud53HNJVC-cFWmBDo17S24DhOHNoX8oEOPf579rgbKYh-OTqaVVwpoO1dFR04944r63ErinBhDgB4UOwmBIbCmLcyciWufaoumy0ErrUHfM79pK4T5R6QY5HaXAORYwImdqL912-ac3mW6bdOANZc2-1ItQIMxgdLZ_tVqUWnIxIHq2AuxcRXBwu33mFdtse9KXI_qKRfi5Tv8j_WD4Kr8YxNZz6Bfe-wp_yCqFNNfuhs0Vkq0sUGB8vPYPdrimJ8eglZzUC5p33BA'
```

Output:

```
{"active":true}
```

## Testing

We now have two fake RPs and 1 fake OP as mentioned above.

- https://fakerp0.labb.sunet.se/.well-known/openid-federation
- https://fakerp1.labb.sunet.se/.well-known/openid-federation
- https://fakepop0.labb.sunet.se/.well-known/openid-federation

The authority is http://localhost:8080 (see we did not enable the check for only HTTPs according to the SPEC).