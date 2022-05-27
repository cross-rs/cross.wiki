**Table of Contents**

- [Config File](#config-file)
- [Environment Variables](#environment-variables)
- [Unstable Features](#unstable-features)

# Config File

You can place a Cross.toml file in the root of your Cargo project or use a `CROSS_CONFIG` environment variable to tweak cross's behavior. 

## Format

The `cross` configuration in the `Cross.toml` file, can contain the following elements:

### `build`
The `build` key allows you to set global variables, e.g.:

```toml
[build]
xargo = true
default-target = "x86_64-unknown-linux-gnu"
```

### `build.env`
With the `build.env` key you can globally set volumes that should be mounted
in the Docker container or environment variables that should be passed through.
For example:

```toml
[build.env]
volumes = ["VOL1_ARG", "VOL2_ARG"]
passthrough = ["IMPORTANT_ENV_VARIABLES"]
```

### `target.TARGET`
The `target` key allows you to specify parameters for specific compilation targets.

```toml
[target.aarch64-unknown-linux-gnu]
xargo = false
image = "test-image"
runner = "custom-runner"
```

### `target.TARGET.env`
The `target` key allows you to specify environment variables that should be used for a specific compilation target.
This is similar to `build.env`, but allows you to be more specific per target.

```toml
[target.x86_64-unknown-linux-gnu.env]
volumes = ["VOL1_ARG", "VOL2_ARG"]
passthrough = ["IMPORTANT_ENV_VARIABLES"]
```

# Environment Variables

Cross can be further customized by setting certain environment variables.

- `CROSS_CONTAINER_ENGINE`: The container engine to run cross in. Defaults to `docker` then `podman`, whichever is found first (example: `docker`).
- `XARGO_HOME`: Home for [xargo](https://github.com/japaric/xargo) (example: `~/.xargo`).
- `NIX_STORE`: The directory for the [Nix store](https://nixos.org/manual/nix/stable/introduction.html) (example: `/nix/store`).
- `CROSS_CONTAINER_UID`: Set the user identifier for the cross command (example: `1000`).
- `CROSS_CONTAINER_GID`: Set the group identifier for the cross command (example: `1000`).
- `CROSS_DOCKER_IN_DOCKER`: Inform cross that it is running inside a container (example: `true`).
- `DOCKER_OPTS`: Additional arguments to provide to `docker run` (example: `--env MYVAR=1`).
- `CROSS_CONFIG`: Specify cross config behavior (see [Config File](#config-file)).
- `CROSS_DEBUG`: Print debugging information for cross.
- `CROSS_COMPATIBILITY_VERSION`: Use older cross behavior (example: `0.2.1`).
- `QEMU_STRACE`: Get a backtrace of of system calls from “foreign” (non x86_64) binaries when using `cross run`.

# Unstable Features

Certain unstable features can enable additional functionality useful to 
cross-compiling. Note that these are unstable, and may be removed at any
time (particularly if the feature is stabilized or removed), and will
only be used on a nightly channel.

- `CROSS_UNSTABLE_ENABLE_DOCTESTS=true`: also run doctests.