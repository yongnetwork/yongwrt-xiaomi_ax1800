![Yongwrt for Xiaomi AX1800](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Xiaomi AX1800

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

Yongwrt firmware source for the Xiaomi AX1800 (RM1800, IPQ6000), based on the [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 branch (upstream commit `3a0f609352e0`). The original ImmortalWrt readme is in [README-ImmortalWrt.md](README-ImmortalWrt.md).

This repository holds the firmware source only. U-Boot is not included.

**Firmware download: <https://github.com/yongnetwork/yongwrt-xiaomi_ax1800/releases/latest>**

**Flashing guide (Chinese): <https://www.getpicion.com/archives/6107>**

## Hardware

| Item | Spec |
| --- | --- |
| SoC | Qualcomm IPQ6000, quad-core Cortex-A53 |
| RAM | 256 MiB |
| Flash | 128 MiB NAND |
| Switch | QCA8075 |
| Wireless | IPQ6018 built-in ath11k, 2.4 GHz + 5 GHz |
| Ports | LAN1-3 + WAN, all gigabit |
| LEDs | System blue/yellow (GPIO 29/30), network blue/yellow (GPIO 31/32) |
| Button | Reset (GPIO 19) |

## Changes

- **Device support**: `ipq6000-xiaomi-ax1800.dts`, which reads the partitions from the stock MIBIB (smem-part). q6_region is cut to 40 MiB and ath11k uses memory mode 2 (as the stock firmware does), leaving more memory to the system.
- **Ports and MACs**: the LAN/WAN MAC addresses are read from the ART partition at 0x6/0x18, the same as the stock `getmac`. The wireless MACs are already in the calibration data and are left alone.
- **Wireless**: new `ipq-wifi-xiaomi_ax1800` board data, converted from the stock `bdwlan.bin`.
- **LEDs**: the WAN LED follows the link speed: blue at 1000M, yellow at 10/100M.
- **Upgrade**: `sysupgrade` uses `nand_do_upgrade`. The U-Boot environment is 64 KiB, and `fw_printenv` and `fw_setenv` work out of the box.
- **Default hostname**: Yongwrt.
- **Kernel module feed**: a new `CONFIG_KMODS_REPO` option points the image's kmods feed at a self-hosted repository (see below).
- **ath11k**: smaller data path rings (the AX1800 has 256 MiB of RAM and gets the smallest size), plus a set of crash recovery fixes (`package/kernel/mac80211/patches/ath11k/95x-96x`).

The tree also carries the author's changes for other qualcommax boards (AX3000, AX6000, AX3000T and others). They share kernel patches with the AX1800, so they are kept.

## Test results

Tested from flash (2026-12-03):

| Test | Download / upload (Mbps) | Router CPU load |
| --- | --- | --- |
| Wired | 409.02 / 48.15 | 4-14% |
| 5 GHz | 329.99 / 45.13 | 5-34% |
| 2.4 GHz | 125.21 / 43.32 | 3-10% |

Flashing the factory image from the web page and a sysupgrade that keeps settings were both tested. Wireless firmware WLAN.HK.2.5.0.1; about 172 MiB of memory is available after boot.

## Building

You need a Linux build host with the same dependencies as upstream ImmortalWrt.

```sh
git clone https://github.com/yongnetwork/yongwrt-xiaomi_ax1800.git
cd yongwrt-xiaomi_ax1800
./scripts/feeds update -a
./scripts/feeds install -a
cp xiaomi_ax1800.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

The images are in `bin/targets/qualcommax/ipq60xx/`:

- `*-xiaomi_ax1800-initramfs-uImage.itb`: boots from RAM
- `*-xiaomi_ax1800-squashfs-factory.ubi`: for the first flash
- `*-xiaomi_ax1800-squashfs-sysupgrade.bin`: for upgrading from a running system

About `xiaomi_ax1800.diffconfig`:

- It enables `CONFIG_ALL_KMODS`, which builds every kernel module (over 1100) and takes a long time. Remove that line if you only want the firmware images.
- A few NSS modules fail to build, so `IGNORE_ERRORS=m` is needed to skip them.
- `CONFIG_KMODS_REPO` points to the author's published kernel module feed. Only firmware with exactly the same kernel vermagic (`0aa159b4…`) can install modules from it. Your own build will usually have a different vermagic, so remove that line or point it at your own feed. The publishing script is [scripts/publish-kmods.sh](scripts/publish-kmods.sh).

Feed revisions used for the release build:

| Feed | Commit |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## Defaults

- Address `192.168.1.1`, user `root`, no password
- Hostname `Yongwrt`

## License

GPL-2.0, like OpenWrt and ImmortalWrt. See [COPYING](COPYING).
