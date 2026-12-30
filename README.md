# rsi-runtime

Pinned Python runtime images for strict A/B cases in
[yantinglai/chimera-rsi-archive](https://github.com/yantinglai/chimera-rsi-archive).

Each `images/<tag>/` folder holds a `Dockerfile` and `requirements.lock` copied from a
case's `harness/` folder. A push to `main` builds the changed folders and publishes
`ghcr.io/marilyntraas4-stack/rsi-runtime:<tag>`. Cases reference the image by its
`@sha256:` digest, never by tag.
