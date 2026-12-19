# NetHunter integration — OnePlus Ace 2V (MT6893)

Target base branch: `oneplus/mt6983_b_16.0.0_ace_2v`

This branch is an integration track, not a claim that every Kali NetHunter capability is already working.

## Kernel configuration

`arch/arm64/configs/nethunter_ace2v.config` is a feature fragment. Merge it with the device's OEM defconfig (currently `k6893v1_64_k510_defconfig`) using the kernel's `scripts/kconfig/merge_config.sh`, then run `olddefconfig`. Do not replace the OEM defconfig: it contains MediaTek/OnePlus device-critical settings.

The fragment enables generic USB gadget HID/configfs, USB-IP, packet sockets, netfilter, namespaces, cgroups, overlayfs, and tracing where supported by this 5.10 tree. Kconfig may drop symbols that are unavailable or constrained by the device tree/build configuration; inspect the resulting .config and build logs.

## Important hardware limitations

- Internal MTK Wi-Fi is a vendor firmware/driver stack. Enabling `CFG80211`/`MAC80211` does not magically provide monitor mode or injection for that chipset.
- External USB Wi-Fi monitor mode/injection depends on the exact adapter chipset, its Linux driver, firmware, USB host power, and whether that driver supports injection. Add and validate drivers individually; do not claim universal adapter support.
- USB HID gadget requires a functioning gadget controller/configuration path in the device's USB role/UDC implementation.
- SukiSU is not enabled by this config fragment. It requires a compatible kernel-side implementation/patch and a separate validation pass against this exact 5.10 vendor tree.
- NetHunter userspace (Kali chroot, app, tools, policies and scripts) is separate from kernel compilation.

## Acceptance gates

1. Resolve all Kconfig symbols against this exact source tree and review the final .config.
2. Build the kernel and all in-tree/vendor modules with the matching toolchain.
3. Check module vermagic, symbol versions, module load order, DTB/DTBO and boot image packaging.
4. Validate boot, USB gadget HID, USB networking, packet capture, and each explicitly supported external Wi-Fi adapter on hardware.
5. Keep unsupported features explicitly marked unsupported until tested.
