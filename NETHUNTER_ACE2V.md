# NetHunter integration — OnePlus Ace 2V (MT6983)

Target base branch: `oneplus/mt6983_b_16.0.0_ace_2v`

Integration branch: `nethunter/ace2v-mt6983` (the earlier `nethunter/ace2v-mt6893` branch is retained as a checkpoint)

This branch is an integration track, not a claim that every Kali NetHunter capability is already working.

## Kernel configuration

`arch/arm64/configs/nethunter_ace2v.config` is a feature fragment. The current CI uses the kernel tree's Android `gki_defconfig` as its baseline, then merges this fragment with `scripts/kconfig/merge_config.sh` and runs `olddefconfig`. This preserves Android Binder, vendor hooks, and GKI KABI-reserved structure layout. The legacy `k6893v1_64_k510_defconfig` was found to select MT6893-specific platform options and is not used for the Ace 2V MT6983 target. The GKI baseline is not yet a reconstructed full OEM product configuration.

The fragment enables Android Binder and `CONFIG_ANDROID_KABI_RESERVE`, plus generic USB gadget HID/configfs, USB-IP, packet sockets, netfilter, namespaces, cgroups, overlayfs, and tracing where supported by this 5.10 tree. Kconfig may drop symbols that are unavailable or constrained by the device tree/build configuration; inspect the resulting .config and build logs.

## Important hardware limitations

- Internal MTK Wi-Fi is a vendor firmware/driver stack. Enabling `CFG80211`/`MAC80211` does not magically provide monitor mode or injection for that chipset.
- External USB Wi-Fi monitor mode/injection depends on the exact adapter chipset, its Linux driver, firmware, USB host power, and whether that driver supports injection. Add and validate drivers individually; do not claim universal adapter support.
- USB HID gadget requires a functioning gadget controller/configuration path in the device's USB role/UDC implementation.
- SukiSU Nova is integrated by CI from pinned upstream revision `4d2be92086794b33afad813e7e032dab99a97623` into `drivers/kernelsu`; `CONFIG_KSU` and `CONFIG_KPM` are requested. Successful full compilation and runtime validation are still pending.
- NetHunter userspace (Kali chroot, app, tools, policies and scripts) is separate from kernel compilation.

## Acceptance gates

1. Resolve all Kconfig symbols against this exact source tree and review the final .config.
2. Build the kernel and all in-tree/vendor modules with the matching toolchain.
3. Check module vermagic, symbol versions, module load order, DTB/DTBO and boot image packaging.
4. Validate boot, USB gadget HID, USB networking, packet capture, and each explicitly supported external Wi-Fi adapter on hardware.
5. Keep unsupported features explicitly marked unsupported until tested.

## Current integration branch additions

The kernel build workflow now checks out the matching vendor repository and resolves the kernel tree's relative OPlus vendor symlinks at the parent workspace level. It also checks out SukiSU Nova at pinned revision
`4d2be92086794b33afad813e7e032dab99a97623`, wires its kernel component into `drivers/Kconfig` and `drivers/Makefile`, and enables `CONFIG_KSU` / `CONFIG_KPM` in the NetHunter config fragment.

The config fragment requests these in-tree USB Wi-Fi drivers as modules: Atheros `ath9k_htc`, `carl9170`, Ralink `rt2800usb`, Realtek `rtl8187`, and `rtl8xxxu`. This is a driver build selection, not a claim that every adapter revision works. Firmware blobs must be supplied separately, and each adapter still needs monitor-mode and injection testing.

The MT6983 internal WLAN vendor driver is present in the module tree as `wlan_drv_gen4m_6983`. Source review found a conditional monitor/sniffer path in `gl_cfg80211.c`: it registers `NL80211_IFTYPE_MONITOR`, configures the monitor channel and uses the radiotap path when `CFG_SUPPORT_SNIFFER_RADIOTAP` is compiled in. The CI module build now passes `CONFIG_MTK_WIFI_SNIFFER_RADIOTAP=y` for the MT6983 driver. This is source-level monitor capture support, not proof of successful on-device capture, all-band/channel support, or arbitrary packet injection. TX injection remains unverified and must not be advertised as working until the TX path and hardware behavior are tested.

The CI build is still being debugged. A green configuration stage and successful `Image` / `modules` / `dtbs` build are required before packaging or device flashing.

## Ace 2V platform correction

The handset is the MT6983 platform (PHP110 / OP5927; board `k6983v1_64`). The earlier CI attempt used the unrelated `k6893v1_64_k510_defconfig` and MT6893 WLAN platform selection. That was incorrect for this handset and has been removed from the workflow. The current CI baseline is the kernel tree's generic MediaTek `defconfig`, with explicit MT6983 pinctrl and connectivity selections; this is a compile baseline, not a claim that the full OEM product configuration has been reconstructed. Device-specific boot/DTBO compatibility remains unverified.

The MediaTek vendor WLAN build now targets `WLAN_CHIP_ID=6983` and `MTK_COMBO_CHIP=CONNAC2X2_SOC3_0`, using the existing `os/linux/plat/mt6983` platform directory. The module build and hardware operation still require CI and device validation.
