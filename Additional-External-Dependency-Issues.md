This contains extensive documentation for additional issues with building packages requiring external dependencies.

**Table of Contents**

- [System Packages and ARMv6 HF](#system-packages-and-armv6-hf)

# System Packages and ARMv6 HF

Ubuntu and Debian packages for the `armhf` Debian architecture are for ARMv7-a targets, and therefore cannot be used for the `arm-unknown-linux-gnueabhf` target. Although the resulting library will compile fine and run on a generic ARM interpreter or ARMv7-a hardware, it will likely produce illegal instructions when run on real ARMv6 hardware, like the [RPi Zero W](https://github.com/cross-rs/cross/issues/1017).

The solution is to build your packages from source. We've attempted to [deny](https://github.com/cross-rs/cross/pull/1018) all system packages for the `armhf` architecture for this reason: any packages that your are able to install is a bug and you should file an [issue](https://github.com/cross-rs/cross/issues/new?assignees=&labels=&template=b_issue_report.yml&labels=bug,A-arm).