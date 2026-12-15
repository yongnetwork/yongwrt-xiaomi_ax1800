![Yongwrt for Xiaomi AX1800](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for Xiaomi AX1800

[简体中文](README.md) | **繁體中文** | [English](README.en.md)

小米 AX1800(RM1800,IPQ6000)的 Yongwrt 韌體原始碼，基於 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 說明見 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本倉庫只有韌體原始碼，不含 U-Boot。

**韌體下載:<https://github.com/yongnetwork/yongwrt-xiaomi_ax1800/releases/latest>**

**刷機教學:<https://www.getpicion.com/archives/6107>**

## 硬體

| 項目 | 規格 |
| --- | --- |
| SoC | Qualcomm IPQ6000,4 核 Cortex-A53 |
| 記憶體 | 256 MiB |
| 快閃記憶體 | 128 MiB NAND |
| 交換晶片 | QCA8075 |
| 無線 | IPQ6018 內建 ath11k,2.4 GHz + 5 GHz |
| 網路埠 | LAN1-3 + WAN,全 Gigabit |
| 指示燈 | 系統 藍/黃(GPIO 29/30),網路 藍/黃(GPIO 31/32) |
| 按鍵 | Reset(GPIO 19) |

## 修改內容

- **裝置支援**:`ipq6000-xiaomi-ax1800.dts`,依原廠 MIBIB 讀取分割區(smem-part)。q6_region 縮小到 40 MiB,ath11k 使用記憶體模式 2(與原廠相同),系統可用記憶體更多。
- **網路埠和 MAC**:LAN/WAN 的 MAC 位址從 ART 分割區 0x6/0x18 讀取，與原廠 `getmac` 一致。無線 MAC 已在校準資料中，不再改寫。
- **無線**:新增 `ipq-wifi-xiaomi_ax1800` 板級資料，由原廠 `bdwlan.bin` 轉換而來。
- **指示燈**:WAN 燈隨網路埠速率變化,1000M 亮藍燈,10/100M 亮黃燈。
- **升級**:`sysupgrade` 走 `nand_do_upgrade`。U-Boot 環境變數為 64 KiB,`fw_printenv` 和 `fw_setenv` 可直接使用。
- **預設主機名稱**:Yongwrt。
- **核心模組來源**:新增 `CONFIG_KMODS_REPO` 選項，映像檔裡的 kmods 來源指向自架倉庫，見下文。
- **ath11k**:縮小資料通路的環形緩衝區(AX1800 為 256 MiB 記憶體，使用最小一檔),另加一組當機復原修正補丁(`package/kernel/mac80211/patches/ath11k/95x-96x`)。

原始碼樹裡還有同一作者其他 qualcommax 機型(AX3000、AX6000、AX3000T 等)的修改。它們與 AX1800 共用核心補丁，所以一併保留。

## 實測

已刷入快閃記憶體實測(2026-12-03):

| 測速 | 下載 / 上傳(Mbps) | 路由器 CPU 使用率 |
| --- | --- | --- |
| 有線 | 409.02 / 48.15 | 4-14% |
| 5 GHz | 329.99 / 45.13 | 5-34% |
| 2.4 GHz | 125.21 / 43.32 | 3-10% |

網頁刷入 factory 映像檔、保留設定 sysupgrade 都已測試。無線韌體版本 WLAN.HK.2.5.0.1,開機後可用記憶體約 172 MiB。

## 編譯

需要 Linux 編譯環境，相依套件與 ImmortalWrt 官方要求相同。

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

產出檔案在 `bin/targets/qualcommax/ipq60xx/`:

- `*-xiaomi_ax1800-initramfs-uImage.itb`:記憶體開機用
- `*-xiaomi_ax1800-squashfs-factory.ubi`:首次刷入用
- `*-xiaomi_ax1800-squashfs-sysupgrade.bin`:在系統內升級用

關於 `xiaomi_ax1800.diffconfig`:

- 它開啟了 `CONFIG_ALL_KMODS`,會把全部核心模組(1100 多個)都編譯出來，耗時很長。只需要韌體映像檔的話，刪掉這一行。
- 有幾個 NSS 相關模組編譯不過，所以要加 `IGNORE_ERRORS=m` 略過。
- `CONFIG_KMODS_REPO` 指向作者發布的核心模組來源。只有核心 vermagic 完全一致的韌體(`0aa159b4…`)才能安裝那裡的模組。自己編譯的韌體 vermagic 通常不同，請刪掉這一行，或改成你自己的來源。發布腳本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

當時編譯使用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 預設設定

- 管理位址 `192.168.1.1`,使用者 `root`,無密碼
- 主機名稱 `Yongwrt`

## 授權

與 OpenWrt / ImmortalWrt 相同，以 GPL-2.0 發布，見 [COPYING](COPYING)。
