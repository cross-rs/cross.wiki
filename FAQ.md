Documentation for answers to common questions and examples of how to extend cross.

**Table of Contents**

- [Custom Images](#custom-images)
- [Docker in Docker](#docker-in-docker)
- [Explicitly choose the container engine](#explicitly-choose-the-container-engine)
- [Linking External Libraries](#linking-external-libraries)
- [Using Debian Repositories](#using-debian-repositories)
- [Using Bindgen](#using-bindgen)
- [Newer Linux Versions](#newer-linux-versions)
- [Github Workflows](#github-workflows)
- [Gitlab CI](#gitlab-ci)
- [Managing Images](#managing-images)

# Custom Images

You can place a Cross.toml file in the root of your Cargo project or use a `CROSS_CONFIG` environment variable to tweak cross's behavior. 
`cross` provides default Docker images for the targets listed below. However, it
can't cover every single use case out there. For other targets, or when the
default image is not enough, you can use the `target.{{TARGET}}.image` field in
`Cross.toml` to use custom Docker image for a specific target:

``` toml
[target.aarch64-unknown-linux-gnu]
image = "my/image:tag"
```

In the example above, `cross` will use a image named `my/image:tag` instead of
the default one. Normal Docker behavior applies, so:

- Docker will first look for a local image named `my/image:tag`

- If it doesn't find a local image, then it will look in Docker Hub.

- If only `image:tag` is specified, then Docker won't look in Docker Hub.

- If only `tag` is omitted, then Docker will use the `latest` tag.

It's recommended to base your custom image on the default Docker image that
cross uses: `ghcr.io/cross-rs/{{TARGET}}:{{VERSION}}` (where `{{VERSION}}` is cross's version).
This way you won't have to figure out how to install a cross C toolchain in your
custom image. Example below:

**Dockerfile**

``` Dockerfile
FROM ghcr.io/cross-rs/aarch64-unknown-linux-gnu:latest

RUN dpkg --add-architecture arm64 && \
    apt-get update && \
    apt-get install --assume-yes libfoo:arm64
```

**Building**

```
$ docker build -t my/image:tag path/to/where/the/Dockerfile/resides
```

**Cross.toml**

```toml
[target.aarch64-unknown-linux-gnu]
image = "my/image:tag"
```

# Docker in Docker

When running `cross` from inside a docker container, `cross` needs access to
the hosts docker daemon itself. This is normally achieved by mounting the
docker daemons socket `/var/run/docker.sock`. For example:

```
$ docker run -v /var/run/docker.sock:/var/run/docker.sock -v .:/project \
  -w /project my/development-image:tag cross build --target mips64-unknown-linux-gnuabi64
```

The image running `cross` requires the rust development tools to be installed.

With this setup `cross` must find and mount the correct host paths into the
container used for cross compilation. This includes the original project directory as
well as the root path of the parent container to give access to the rust build
tools.

To inform `cross` that it is running inside a container set `CROSS_DOCKER_IN_DOCKER=true`.

A development or CI container can be created like this:

```
FROM rust:1

# set CROSS_DOCKER_IN_DOCKER to inform `cross` that it is executed from within a container
ENV CROSS_DOCKER_IN_DOCKER=true

# install `cross`
RUN cargo install cross

...

```

**Limitations**: Finding the mount point for the containers root directory is
currently only available for the overlayfs2 storage driver. In order to access
the parent containers rust setup, the child container mounts the parents
overlayfs. The parent must not be stopped before the child container, as the
overlayfs can not be unmounted correctly by Docker if the child container still
accesses it.

# Explicitly choose the container engine

By default, `cross` tries to use Docker or Podman, in that order.
If you want to choose a container engine explicitly, you can set the
binary name (or path) using the `CROSS_CONTAINER_ENGINE`
environment variable.

For example in case you want use Podman, you can set `CROSS_CONTAINER_ENGINE=podman`.

# Linking External Libraries

Some rust projects depend on external libraries, which are not provided in the pre-built containers. For information on how to create, build, and use custom images, see [Custom Images](#custom-images). For example, a Dockerfile containing ALSA Development files for an `arm-unknown-linux-gnueabihf` target would be as follows:

```Dockerfile
# base pre-built cross image
FROM ghcr.io/cross-rs/arm-unknown-linux-gnueabihf:latest

# add our foreign architecture and install our dependencies
RUN apt-get update && apt-get install -y --no-install-recommends apt-utils
RUN dpkg --add-architecture armhf
RUN apt-get update && apt-get -y install libasound2-dev:armhf

# add our linker search paths and link arguments
ENV CARGO_TARGET_ARM_UNKNOWN_LINUX_GNUEABIHF_RUSTFLAGS="-L /usr/lib/arm-linux-gnueabihf -C link-args=-Wl,-rpath-link,/usr/lib/arm-linux-gnueabihf $CARGO_TARGET_ARM_UNKNOWN_LINUX_GNUEABIHF_RUSTFLAGS"
```

# Using Debian Repositories

More packages for other architectures can be found in Debian repositories rather than Ubuntu. To install packages from Debian repositories (buster in the example below), you can extend the pre-built Docker images as follows. First, save the following file to `install_deb.sh`, and make sure it's executable (`chmod +x install_deb.sh`).

```bash
#!/bin/bash
set -x
set -euo pipefail

arch="${1}"
shift

# need to install certain local dependencies
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install --assume-yes --no-install-recommends \
  ca-certificates \
  curl \
  cpio \
  sharutils \
  gnupg

# get our debian sources
debsource="deb http://http.debian.net/debian/ buster main"
debsource="${debsource}\ndeb http://security.debian.org/ buster/updates main"

# temporarily use debian sources rather than ubuntu.
mv /etc/apt/sources.list /etc/apt/sources.list.bak
echo -e "${debsource}" > /etc/apt/sources.list

dpkg --add-architecture "${arch}" || echo "foreign-architecture ${arch}" \
  > /etc/dpkg/dpkg.cfg.d/multiarch

# Add Debian keys.
curl --retry 3 -sSfL 'https://ftp-master.debian.org/keys/archive-key-{7.0,8,9,10}.asc' -O
curl --retry 3 -sSfL 'https://ftp-master.debian.org/keys/archive-key-{8,9,10}-security.asc' -O
curl --retry 3 -sSfL 'https://ftp-master.debian.org/keys/release-{7,8,9,10}.asc' -O
curl --retry 3 -sSfL 'https://www.ports.debian.org/archive_{2020,2021,2022}.key' -O

for key in *.asc *.key; do
  apt-key add "${key}"
  rm "${key}"
done

# allow apt-get to retry downloads
echo 'APT::Acquire::Retries "3";' > /etc/apt/apt.conf.d/80-retries

apt-get update
for dep in $@; do
  apt-get install "${dep}:${arch}" --assume-yes
done

# restore our old sources list
mv -f /etc/apt/sources.list.bak /etc/apt/sources.list
if [ -f /etc/dpkg/dpkg.cfg.d/multiarch.bak ]; then
    mv /etc/dpkg/dpkg.cfg.d/multiarch.bak /etc/dpkg/dpkg.cfg.d/multiarch
fi

# can fail if arch is used (amd64 and/or i386)
dpkg --remove-architecture "${arch}" || true
apt-get update
```

Next, extend our Dockerfile with the custom logic (this uses `aarch64-unknown-linux-gnu`, but most architectures work):

```Dockerfile
FROM ghcr.io/cross-rs/aarch64-unknown-linux-gnu:main

COPY install_deb.sh /
# Change the packages to your dependencies.
RUN /install_deb.sh arm64 libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev \
  libssl-dev

# Update any environment variables required with `ENV`.
# ENV MYVAR=MYVALUE
```

We can then build our image and use it for our target as shown in [Custom Images](#custom-images). For certain architectures, you may need to use other Debian repositories or more complex logic. See [linux-image.sh](https://github.com/cross-rs/cross/blob/main/docker/linux-image.sh) for code to handle more complex cases.

# Using Bindgen

In order to use bindgen with cross, you must extend the Dockerfile to install `clang-3.9` and `libclang-3.9-dev` (or a later version of clang). An example Dockerfile is:

```Dockerfile
FROM ghcr.io/cross-rs/armv7-unknown-linux-gnueabihf:main

RUN apt-get update && apt-get install --assume-yes --no-install-recommends libclang-3.9-dev clang-3.9
```

# Newer Linux Versions

Due to backwards compatibility, `cross` uses older images and repositories for binary compatibility with code compiled against older libc versions. This requires older Ubuntu versions and Linux images. However, this can break some more recent workflows. Updating the images isn't trivial, so until [#591](https://github.com/cross-rs/cross/pull/591) is merged, you can use these Dockerfiles to build your own images and run cross inside these containers.

```bash
# Clone our repository
git clone --single-branch --depth 1 --branch increment_versions https://github.com/Alexhuszagh/cross
cd cross
cargo build-docker-image $TARGET # Where target is the target provided to cross, for example: aarch64-unknown-linux-gnu
```

These images will be tagged as `ghcr.io/cross-rs/$TARGET:local`. If you would like to use the image on another machine, you can [tag](https://docs.docker.com/engine/reference/commandline/image_tag/) and [push](https://docs.docker.com/engine/reference/commandline/image_push/) the new images with `--tag $TAG --repository $REPO --push`. Then, update `Cross.toml` to use the desired target.

```toml
[target.$TARGET]
image = "$REPO/$TARGET:$TAG"
```

# Github Workflows

[actions-rs/cargo](https://github.com/actions-rs/cargo) provides built-in support for using cross with the `use-cross` key. For example, to test your crate on `aarch64-unknown-linux-gnu` and `arm-unknown-linux-gnueabi` when pushing new commits, you can use the following sample workflow:

```yaml
on: [push]

name: Cross CI

jobs:
  cross:
    name: Rust ${{matrix.target}}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        target:
          - aarch64-unknown-linux-gnu
          - arm-unknown-linux-gnueabi
    steps:
      - uses: actions/checkout@v2
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
          target: ${{matrix.target}}
          override: true
      - uses: actions-rs/cargo@v1
        with:
          use-cross: true
          command: test
          args: --target ${{matrix.target}}
```

# Gitlab CI

Gitlab CI uses a remote docker build, which requires the use of [cross remote](). A sample `.gitlab-ci.yml` file as as follows:

```yaml
variables:
    # the host where the docker instance is running
    DOCKER_HOST: tcp://docker:2375/
    # use for much faster builds
    DOCKER_DRIVER: overlay2
    # ensure cross knows it's running remotely
    CROSS_REMOTE: 1

services:
    - docker:18.09-dind

armv6:
    script:
        - cross test --target arm-unknown-linux-gnueabihf
```

# Managing Images

Due to the large storage requirements of cross images, we provide utilities to list and remove images associated with cross. Images can be listed and removed with `cross-util`:

```bash
# list all images created by cross
$ cross-util images list
# a dry-run of removing all images created by cross
$ cross-util images remove
# remove all images created by cross
$ cross-util images remove --execute
# remove all images for the given target created by cross
$ cross-util images remove arm-unknown-linux-gnueabihf --execute
```