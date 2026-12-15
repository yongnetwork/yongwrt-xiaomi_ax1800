![Yongwrt for Xiaomi AX1800](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Xiaomi AX1800

**简体中文** | [繁體中文](README.zh-TW.md) | [English](README.en.md)

小米 AX1800(RM1800,IPQ6000)的 Yongwrt 固件源码，基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 说明见 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本仓库只有固件源码，不含 U-Boot。

**固件下载:<https://github.com/yongnetwork/yongwrt-xiaomi_ax1800/releases/latest>**

**刷机教程:<https://www.getpicion.com/archives/6107>**

## 硬件

| 项目 | 规格 |
| --- | --- |
| SoC | Qualcomm IPQ6000,4 核 Cortex-A53 |
| 内存 | 256 MiB |
| 闪存 | 128 MiB NAND |
| 交换芯片 | QCA8075 |
| 无线 | IPQ6018 内置 ath11k,2.4 GHz + 5 GHz |
| 网口 | LAN1-3 + WAN,全千兆 |
| 灯 | 系统 蓝/黄(GPIO 29/30),网络 蓝/黄(GPIO 31/32) |
| 按键 | Reset(GPIO 19) |

## 改动

- **设备支持**:`ipq6000-xiaomi-ax1800.dts`,按原厂 MIBIB 读分区(smem-part)。q6_region 缩到 40 MiB,ath11k 用内存模式 2(和原厂一样),系统多留出内存。
- **网口和 MAC**:LAN/WAN 的 MAC 地址从 ART 分区 0x6/0x18 读，和原厂 `getmac` 一致。无线 MAC 已在校准数据里，不再改写。
- **无线**:新增 `ipq-wifi-xiaomi_ax1800` 板级数据，由原厂 `bdwlan.bin` 转换而来。
- **灯**:WAN 灯跟随网口速率,1000M 亮蓝灯,10/100M 亮黄灯。
- **升级**:`sysupgrade` 走 `nand_do_upgrade`。U-Boot 环境变量是 64 KiB,`fw_printenv` 和 `fw_setenv` 可以直接用。
- **默认主机名**:Yongwrt。
- **内核模块源**:新增 `CONFIG_KMODS_REPO` 选项，镜像里的 kmods 源指向自建仓库，见下文。
- **ath11k**:改小数据通路的环形缓冲区(AX1800 是 256 MiB 内存，用最小一档)，另加一组崩溃恢复修复补丁(`package/kernel/mac80211/patches/ath11k/95x-96x`)。

源码树里还有同一作者其他 qualcommax 机型(AX3000、AX6000、AX3000T 等)的改动。它们和 AX1800 共用内核补丁，所以一起保留。

## 实测

已刷入闪存实测(2026-12-03):

| 测速 | 下载 / 上传(Mbps) | 路由器 CPU 占用 |
| --- | --- | --- |
| 有线 | 409.02 / 48.15 | 4-14% |
| 5 GHz | 329.99 / 45.13 | 5-34% |
| 2.4 GHz | 125.21 / 43.32 | 3-10% |

网页刷入 factory 镜像、保留配置 sysupgrade 都已测过。无线固件版本 WLAN.HK.2.5.0.1,开机后可用内存约 172 MiB。

## 编译

需要 Linux 编译环境，依赖和 ImmortalWrt 官方要求相同。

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

产物在 `bin/targets/qualcommax/ipq60xx/`:

- `*-xiaomi_ax1800-initramfs-uImage.itb`:内存启动用
- `*-xiaomi_ax1800-squashfs-factory.ubi`:首次刷入用
- `*-xiaomi_ax1800-squashfs-sysupgrade.bin`:在系统里升级用

关于 `xiaomi_ax1800.diffconfig`:

- 它开了 `CONFIG_ALL_KMODS`,会把全部内核模块(1100 多个)都编出来，耗时很长。只想要固件镜像的话，删掉这一行。
- 有几个 NSS 相关的模块编译不过，所以要加 `IGNORE_ERRORS=m` 跳过。
- `CONFIG_KMODS_REPO` 指向作者发布的内核模块源。只有内核 vermagic 完全一致的固件(`0aa159b4…`)才能装那里的模块。自己编的固件 vermagic 一般不同，请删掉这一行，或者改成你自己的源。发布脚本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

当时编译用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 默认设置

- 管理地址 `192.168.1.1`,用户 `root`,无密码
- 主机名 `Yongwrt`

## 许可

和 OpenWrt / ImmortalWrt 一样，以 GPL-2.0 发布，见 [COPYING](COPYING)。
