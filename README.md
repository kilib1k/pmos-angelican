# postmarketOS port: Xiaomi Redmi 9C NFC

This repository contains a pmaports overlay for the Xiaomi Redmi 9C NFC
(`xiaomi-angelican`) and a GitHub Actions build. The kernel recipe uses the
device-specific Linux 4.9.196 source at
[`steftim/kernel_xiaomi_angelican`](https://github.com/steftim/kernel_xiaomi_angelican),
pinned to commit `7b1c75eac39a268307812e9f3aec3fe32dd87af1`. Its `COPYING`
file identifies the kernel source as GPL-2.0. The device package and port
metadata are MIT-licensed. No proprietary firmware blobs are included or
installed by these recipes.

## Build

Install pmbootstrap for the edge channel, then initialize it with this overlay:

```sh
pmbootstrap --aports "$PWD" init
```

Select `xiaomi-angelican`, edge, and no UI when prompted (the device package
targets `aarch64`). Build the
packages and an install image with:

```sh
pmbootstrap --aports "$PWD" build linux-xiaomi-angelican
pmbootstrap --aports "$PWD" build device-xiaomi-angelican
pmbootstrap --aports "$PWD" install --no-recommends
```

The `Build Angelican port` workflow runs those package builds and image
installation on a privileged Linux runner, then uploads generated APKs, image
files, and pmbootstrap logs as a workflow artifact.

## Flashing and current status

The recipes and image-generation path are build targets, not a claim of a
working device bring-up. The kernel config includes the MT6765 base DTB and
Angelican overlay from the pinned source; the port enables devtmpfs and a
virtual console for a Linux userspace. The fastboot offsets and userdata
mapping originate in an earlier port and have not been verified on hardware.

The intended pmbootstrap flashing commands are `pmbootstrap flasher flash_kernel`
and `pmbootstrap flasher flash_rootfs` (the latter targets `userdata` here).
Do not run them until the boot-image layout and partition
mapping have been checked against the exact phone variant and you have a
recoverable stock backup: flashing the rootfs overwrites user data. No boot,
display, touchscreen, storage, modem,
Wi-Fi/Bluetooth, NFC, camera, or charging behavior has been hardware-tested.
Wi-Fi, Bluetooth, graphics, and other vendor peripherals may require firmware
that this repository deliberately does not redistribute.
