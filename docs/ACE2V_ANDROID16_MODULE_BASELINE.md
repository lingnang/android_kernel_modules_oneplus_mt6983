# Ace 2V Android 16 Vendor Module Baseline

## Repository branch

`nethunter/android16-base`

This branch is based on the public OnePlusOSS MT6983 Android 16 Ace 2V module branch:

`oneplus/mt6983_b_16.0.0_ace_2v`

## Compatibility warning

The matching kernel source branch currently reports Linux 5.10.236 in its top-level Makefile, while the target PHP110 firmware reported by the device owner runs Linux 5.10.246.

Do not assume these vendor modules are compatible with the 5.10.246 runtime. Before using or rebuilding them, verify:

- exact OTA/build fingerprint;
- module source revision and build configuration;
- module vermagic and symbol versions;
- KMI / exported symbol compatibility;
- firmware dependencies and load order.

## Policy

No vendor module is to be copied into a flashable package until the exact kernel/module ABI pairing is verified.
