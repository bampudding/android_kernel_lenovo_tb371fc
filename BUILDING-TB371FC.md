# Building TB371FC kernel

## Toolchains (pinned)

- Android Clang 9.0.3 (`clang-r353983c`)
- GNU ld 2.27 (`aarch64-linux-android-4.9`)

```bash
export PATH=$TOOLCHAINS/clang-r353983c/bin:$TOOLCHAINS/aarch64-linux-android-4.9/bin:$PATH
clang --version                     # 9.0.3
aarch64-linux-android-ld --version   # 2.27
```

## Configure and build

Device config fragment: `tb371fc-final/kernel.config`, applied on top of the
tree's defconfig.

```bash
export OUT=$PWD/out
export KBUILD_BUILD_VERSION=1
export KBUILD_BUILD_TIMESTAMP="$(date -u '+%a %b %-d %H:%M:%S UTC %Y')"
make -C "$PWD" O="$OUT" ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CROSS_COMPILE=aarch64-linux-android- tb371fc-final/kernel.config
make -C "$PWD" O="$OUT" ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CROSS_COMPILE=aarch64-linux-android- -j"$(nproc)" Image dtbs modules
```

Use a fresh `OUT` for every candidate; never overwrite previous build evidence.

## Module signing (important)

`CONFIG_MODULE_SIG_FORCE=y`. The kernel trusts the public certificates in
`certs/`. Vendor modules for the shipped Android image are signed with the
matching private key, which is **not** in this repository.

- To build a kernel that loads the shipped vendor modules, keep the
  certificate set unchanged.
- To sign with your own key, replace `MODULE_SIG_KEY` / `SYSTEM_TRUSTED_KEYS`,
  re-sign every vendor module, and re-verify ABI, CRC and CMS before
  flashing. A mismatched pair will not load.

## Packaging a boot image

Package with the verified parent boot image and, where applicable, the
ramoops DTB. Afterwards verify that the header parameters match the parent,
that `Module.symvers` CRCs match the vendor modules of the same release, and
record the SHA-256 of every artifact.

An offline-verified image is not automatically device-verified.
