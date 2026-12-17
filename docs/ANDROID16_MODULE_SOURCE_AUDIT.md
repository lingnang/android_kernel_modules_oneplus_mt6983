# Android 16 Ace 2V vendor-module source audit

Audit date: 2026-12-18

## Source baseline

- Upstream: `OnePlusOSS/android_kernel_modules_oneplus_mt6983`
- Target branch: `oneplus/mt6983_b_16.0.0_ace_2v`
- Fork work branch: `lingnang/android_kernel_modules_oneplus_mt6983:nethunter/android16-base`

## Verified layout

The upstream repository contains:

- `kernel/common-5.10/` — a common 5.10 kernel subtree
- `kernel/kernel-5.10` — a symlink to `../kernel-5.10`
- `vendor/oplus/kernel/`
- `vendor/oplus/kernel_5.10/`
- `vendor/mediatek/`

The `kernel/kernel-5.10` entry is a symlink, not an independent source directory. Build automation must preserve symlinks when checking out or packaging the module tree.

## Compatibility requirements

The kernel source branch currently audited reports Linux 5.10.236. The user's previously captured runtime kernel reports 5.10.246. Until the exact matching 5.10.246 source/build baseline is found, this module tree must be treated as a reference candidate only, not a proven drop-in module set for the current phone firmware.

For any module build, record and compare:

- kernel source commit and complete local version string
- generated kernel headers and `Module.symvers`
- `CONFIG_MODVERSIONS` and relevant KMI/ABI configuration
- Clang/LLVM and linker versions
- module signing and verification settings
- vendor module dependency order and symbol dependencies

Never infer compatibility from the shared `5.10` major/minor prefix alone.

## Next audit tasks

1. Resolve the phone firmware/kernel source pairing.
2. Enumerate the MTK and Oplus module Makefiles/Kbuild files and their config dependencies.
3. Identify the actual stock module packaging and load list for the target firmware.
4. Reproduce the stock module build before introducing NetHunter or root-related changes.
5. Add external USB Wi-Fi drivers only after the exact adapter chipset is selected, then verify firmware and module dependencies.

No module binaries are produced by this audit. No device partitions are written.
