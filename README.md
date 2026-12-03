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

Install pmbootstrap for the edge channel. The overlay is built against the
pmaports revision `ea0a1f0ce195adb6976d69194cf10c3d337eb2e7`; prepare that
upstream tree and copy in these package recipes:

```sh
git init pmaports
git -C pmaports remote add origin https://gitlab.postmarketos.org/postmarketOS/pmaports.git
git -C pmaports fetch --depth 1 origin ea0a1f0ce195adb6976d69194cf10c3d337eb2e7:refs/remotes/origin/main
git -C pmaports checkout -b main --track origin/main
cp -a device/testing/device-xiaomi-angelican pmaports/device/testing/
cp -a device/testing/linux-xiaomi-angelican pmaports/device/testing/
pmbootstrap --aports "$PWD/pmaports" init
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
Angelican overlay from the pinned source. The device package requests a gzip
initramfs for the legacy 4.9 kernel, and the kernel package creates a DTBO
image for the Angelican overlay. The boot image uses Android header v2 to
carry the MT6765 base DTB. The port enables devtmpfs and a virtual console for
a Linux userspace. The fastboot offsets and userdata mapping originate in an
earlier port and have not been verified on hardware.

The generated components are the boot image, `dtbo.img`, and rootfs image.
The corresponding pmbootstrap operations are `pmbootstrap flasher flash_kernel`,
`pmbootstrap flasher flash_dtbo`, and `pmbootstrap flasher flash_rootfs` (the
latter targets `userdata` here). Do not run them until the boot-image layout
and partition mapping have been checked against the exact phone variant and
you have a recoverable stock backup: flashing the rootfs overwrites user data.
A tested phone has returned to fastboot shortly after showing the Redmi logo;
successful Linux boot and display, touchscreen, storage, modem, Wi-Fi/Bluetooth,
NFC, camera, or charging behavior remain unverified.
Wi-Fi, Bluetooth, graphics, and other vendor peripherals may require firmware
that this repository deliberately does not redistribute.
