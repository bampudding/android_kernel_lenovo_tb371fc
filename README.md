# Kernel for Lenovo TB371FC

Linux 4.19 kernel development for the Lenovo TB371FC tablet, including the
device bring-up, the Linux 4.19.325 uplift, EROFS support, runtime fixes and
KernelSU-Next integration used on this device.

## Current tested baseline

The current public baseline is the `main` branch tested with:

- Lenovo TB371FC
- Linux `4.19.325`
- KernelSU-Next `v1.1.1`
- Slot `a`

Verified on the current baseline:

- Boot (slot `a`)
- Wi-Fi
- Touchscreen
- KernelSU root

## Download / installation

**[Download the v4.19.325-ksunext1 release](https://github.com/bampudding/android_kernel_lenovo_tb371fc/releases/tag/v4.19.325-ksunext1)**.
It contains the boot image, the matched vendor image, the ramoops DTB, the
stock dtbo, the vbmeta template and `SHA256SUMS.txt`.

Before flashing:

- Verify every file against `SHA256SUMS.txt`.
- Keep the previous release's images for rollback.
- Flash slot `a` only. Slot `b` is not a verified rollback slot.
- Keep the bootloader unlocked. Never relock it with this kernel.

This repository does not redistribute Lenovo firmware, the installed
Android system image, or user data.

## Build notes

See [BUILDING-TB371FC.md](BUILDING-TB371FC.md).

Toolchains are pinned: Android Clang 9.0.3 (`r353983c`) and GNU ld 2.27.
Do not substitute a newer compiler unless you re-verify module CRCs.

Branch `main` is the verified development baseline.

## License

GPL-2.0; see [COPYING](COPYING) and the per-file notices.
