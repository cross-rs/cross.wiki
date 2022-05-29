This contains recipes for common logic use cases.

**Table of Contents**

- [OpenSSL](#openssl)

# OpenSSL

You can either use the vendored or system packages for the [openssl](https://crates.io/crates/openssl) crate. In order to use the system packages, see. A sample Dockerfile for `aarch64` is:

```Dockerfile
FROM ghcr.io/cross-rs/aarch64-unknown-linux-gnu:edge
RUN dpkg --add-architecture arm64
RUN apt-get update && apt-get install --assume-yes libssl-dev:arm64
```

Build this image and use it, as is described extensively in [Custom Images](https://github.com/cross-rs/cross/wiki/FAQ#custom-images).

For non-GNU targets, use the vendored option by adding the following to your dependencies in `Cargo.toml`:

```toml
openssl = { version = "0.10", features = ["vendored"] }
```