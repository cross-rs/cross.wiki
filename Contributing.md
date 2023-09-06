Thank you for looking to contribute to cross. Have a new feature you'd like to add? Know how to fix an open bug? Want to add an image for a new target? Here's a guide for how to get up-to-speed with how cross's internal work and how to contribute new features, bug fixes, and additional targets for cross. 

Please read our [code of conduct](https://github.com/cross-rs/cross/blob/main/CODE_OF_CONDUCT.md) so our community stays positive and welcoming. If you have any additional questions, please feel free to ask in either our [discussions](https://github.com/cross-rs/cross/discussions) or our [Matrix room](https://matrix.to/#/#cross-rs:matrix.org).

**Table of Contents**

- [Getting Started](#getting-started)
- [Cheatsheet](#cheatsheet)
- [How Cross Works](#how-cross-works)
- [Adding New Targets](#adding-new-targets)
  - [Building and Testing](#building-and-testing)
  - [Creating a Toolchain and Dockerfile](#creating-a-toolchain-and-dockerfile)
- [Adding to Cross Toolchains](#adding-to-cross-toolchains)

# Getting Started

First, clone the repository and build it:

```bash
$ git clone https://github.com/cross-rs/cross
$ cd cross
$ cargo build
```

Next, install our Git hooks: this ensures automated checks are run whenever you commit or push code, so you can detect bugs prior to submitting a pull request:

```bash
cargo xtask install-git-hooks
```

Now, checkout your own branch, make your changes, and get hacking. Remember that if you want to implement a new feature, we recommend first opening a [feature request](https://github.com/cross-rs/cross/issues/new?assignees=&labels=feature-request&template=z_feature_request.yml) and offering to work on it yourself so we can determine if we want to include it in `cross` prior to you putting in the implementation work.

Made a substantial change? Add a changelog entry. We use JSON files documenting the changes to auto-generate our changelog, which is documented [here](https://github.com/cross-rs/cross/blob/main/.changes/README.md).

Still unsure of how to get started after reading this? Please ask us on our [discussions](https://github.com/cross-rs/cross/discussions) or in our [Matrix room](https://matrix.to/#/#cross-rs:matrix.org).

# Cheatsheet

- [src](https://github.com/cross-rs/cross/tree/main/src): where the code for the `cross` CLI command is located. this is packaged as a library, with the binaries for `cross` and `cross-util` provided in the [src/bin](https://github.com/cross-rs/cross/tree/main/src/bin) directory.
- [src/docker](https://github.com/cross-rs/cross/tree/main/src/docker): code specific to interfacing with the container engine is located. this includes starting the container, copying data to and from data volumes with remote cross, and building custom images.
- [xtask](https://github.com/cross-rs/cross/tree/main/xtask): extra tasks useful for maintaining cross, including:
  - Extract and print info for targets
  - Build docker images
  - Lint and check our code
  - Run our unittests
  - Configure our crosstool-based images
- [docker](https://github.com/cross-rs/cross/tree/main/docker): Dockerfiles and scripts to build images containing the cross-compiler toolchains

# How Cross Works

Cross effectively has two layers:
1. The CLI utility which processes configuration settings, command-line arguments, and data to pass to forward to a cross-compiler toolchain.
2. Pre-built container images with the necessary toolchain and runners required to cross-compile and run foreign binaries.

**CLI Utility**

To do this, `cross` parses the command-line arguments and configuration settings in order to mount the the host Rust toolchain, the package data, and any additional configuration options to the container. This includes:
- Determining the container image to use
- Detecting the correct Rust toolchain to use
- Find the Rust manifest, target, target directory, and additional flags
- Forwarding cargo-specific environment variables to the container

Advanced use also encapsulates:
- Efficiently copying data to and from data-volumes to cross-compile on a remote machine
- Building custom images
- Detecting container engine features and supporting cross-platform image builds.

**Images**

Meanwhile, the container images require:
- Linker for the target
- C and (optionally) C++ standard library for the target
- C and (optionally) C++ cross-compiler
- Binary utilities (binutils) for the target

The correct environment variables must also be provided so `cargo`, as well as other crates like [cc](https://github.com/rust-lang/cc-rs/) and [bindgen](https://github.com/rust-lang/rust-bindgen) detect the correct toolchai (especially, linker, binutils, and cross-compilers). For example, for `aarch64-linux-android`, we can do this by specifying the following environment variables:

```bash
# the linker, required for pure-rust packages
export CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER=aarch64-linux-android-gcc
# C and C++ compilers. required for packages with external dependencies.
export CC_aarch64_linux_android=aarch64-linux-android-gcc
export CXX_aarch64_linux_android=aarch64-linux-android-g++
# the archive utility. required for cc-rs to build static libs.
export AR_aarch64_linux_android=aarch64-linux-android-ar
# additional arguments so bindgen can find the include headers
export BINDGEN_EXTRA_CLANG_ARGS_aarch64_linux_android="--sysroot=/android-ndk/sysroot"
```

The more information provided, the less setup a user will have to do when using `cross`. Additional, useful information includes `PKG_CONFIG_PATH` (where `pkg-config` can find installed libraries) and the `QEMU_LD_PREFIX` (where the Qemu runners can find system libraries for the cross-compiled targets).

# Adding New Targets

New targets should ideally be [officially](https://doc.rust-lang.org/rustc/platform-support.html) supported by Rust itself. Tier 1 and tier 2 targets are fit for submission in cross [itself](github.com/cross-rs/cross), tier 3 targets should be submitted to [cross-toolchains](https://github.com/cross-rs/cross-toolchains/).

## Building and Testing

We describe how to build your toolchain and create your dockerfile in [Creating a Toolchain and Dockerfile](#creating-a-toolchain-and-dockerfile). Once your Dockerfile is created, run the following to build and test your new target:

```bash
# this should be the name after `Dockerfile.`, which may not be the target name
# for example, for `cross-toolchains`, it's `$target-cross`.
cargo build-docker-image $target

# then, get our test script up. you may need to remove or add features 
# here. options are:
# - DYLIB: supports dynamic libraries
# - STD: target has a rust standard library
# - CPP: toolchain supports C++
# - RUN: target has a binary runner
# - BUILD_STD: target requires the rust standard library to be built
test() {
  declare CROSS_TARGET_$name_IMAGE="ghcr.io/cross-rs/$target:local"
  DYLIB=1 STD=1 RUN=1 TARGET=$target ci/test.sh
}

test
```

## Creating a Toolchain and Dockerfile

Ideally, the new target should be based on a Ubuntu docker image, and use either official system packages, our [musl](https://github.com/cross-rs/cross/blob/main/docker/musl.sh), or [crosstool-ng](https://github.com/cross-rs/cross/blob/main/docker/crosstool-ng.sh) scripts to build and install the toolchain. 

**Official Repositories**

For official repositories, this is typically as simple as:

```Dockerfile
RUN apt-get update && apt-get install --assume-yes --no-install-recommends \
    g++-aarch64-linux-gnu \
    libc6-dev-arm64-cross
```

**Musl**

When using our musl toolchains, you must provide the desired target as well as any additional config variables required to [musl.sh](https://github.com/cross-rs/cross/blob/79eeb91c8031b0a02448a7c73fd07ef57b3e2ea8/docker/musl.sh), which builds the toolchain. Afterwards, use [musl-symlink.sh](https://github.com/cross-rs/cross/blob/79eeb91c8031b0a02448a7c73fd07ef57b3e2ea8/docker/musl-symlink.sh) to symlink the generated libraries so Rust and Qemu know how to interact with the GCC and musl toolchain. For example, with [mips64-unknown-linux-muslabi64](https://github.com/cross-rs/cross/blob/79eeb91c8031b0a02448a7c73fd07ef57b3e2ea8/docker/Dockerfile.mips64-unknown-linux-muslabi64):

```Dockerfile
COPY musl.sh /
RUN /musl.sh \
    TARGET=mips64-linux-musl \
    "COMMON_CONFIG += -with-arch=mips64r2"

ENV CROSS_MUSL_SYSROOT=/usr/local/mips64-linux-musl
COPY musl-symlink.sh /
RUN /musl-symlink.sh $CROSS_MUSL_SYSROOT mips64
```

**Crosstool**

The last type are the crosstool-based images, which require a config file and a build script. We use template config files, which are then configured via `cargo xtask configure-crosstool $target`, so we can allow flexible GCC and libc versions. In order to get your first config file, check out [ct-ng menuconfig](https://crosstool-ng.github.io/docs/configuration/) or copy from one of our existing config files.

Once the config file has been generated, add the following to your Dockerfile:

```Dockerfile
ARG VERBOSE
COPY crosstool-ng.sh /
COPY crosstool-config/$target.config /
RUN /crosstool-ng.sh $target.config 5
```

Additional examples can be found in [cross-toolchains](https://github.com/cross-rs/cross-toolchains/tree/main/crosstool-ng).

**Other Targets**

If your target cannot be built using any of the above tools, some examples for how to get started include the [macOS](https://github.com/cross-rs/cross-toolchains/blob/main/docker/Dockerfile.aarch64-apple-darwin-cross), [MSVC](https://github.com/cross-rs/cross-toolchains/blob/main/docker/Dockerfile.i686-pc-windows-msvc-cross), [iOS](https://github.com/cross-rs/cross-toolchains/blob/main/docker/Dockerfile.aarch64-apple-ios-cross), [wasm](https://github.com/cross-rs/cross/blob/main/docker/Dockerfile.wasm32-unknown-emscripten), [Dragonfly BSD](https://github.com/cross-rs/cross/blob/main/docker/Dockerfile.x86_64-unknown-dragonfly), and [FreeBSD](https://github.com/cross-rs/cross/blob/main/docker/Dockerfile.x86_64-unknown-freebsd) images.

# Adding to Cross Toolchains

When adding an image to `cross-toolchains`, you should initiate the repository with your own fork, rather than the default submodule:

```bash
# clone cross as usual
git clone https://github.com/cross-rs/cross
cd cross

# clone your own fork into the `cross-toolchains` directory, rather than the default
git clone https://github.com/cross-rs/cross-toolchains docker/cross-toolchains
```

Now, you can add Dockerfiles to `docker/cross-toolchains/docker` and build docker images as described above.