# Gigabyte Z390 Gaming X · i7-9700K · Radeon RX 5500 XT

本次同步来自运行 **macOS Sequoia 15.8.5（24H350）** 的系统盘 EFI，使用 **OpenCore 1.0.4 RELEASE** 和 **iMac19,1** 机型。引导文件位于 [EFI](EFI)，配置文件为 [EFI/OC/config.plist](EFI/OC/config.plist)。

> [!WARNING]
> 使用前请备份可启动的 EFI，并替换下面列出的四项机型信息。此配置为博通无线兼容性降低了部分系统安全保护，详见[无线与安全设置](#无线与安全设置)。

## 使用前

1. 保留一份能独立启动的 EFI。先将仓库中的 `EFI/BOOT` 和 `EFI/OC` 放到测试 U 盘的 EFI 分区，保留其他系统的引导目录。
2. 在 `PlatformInfo → Generic` 中替换 OpenCore 示例值。原机升级请沿用自己的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 `ROM`。新装请为 `iMac19,1` 单独生成前三项，并填写本机的 6 字节 `ROM`（Data）。不要使用示例值登录 Apple 服务。
3. 核对 USB 接线。`USBPorts.kext` 按本机的 13 个端口映射，`HS12` 设为内建。`USBInjectAll.kext` 和 `XhciPortLimit` 均未启用。机箱接口或蓝牙接线不同时请重新映射。
4. Windows 双启动的自定义条目默认关闭。如需使用，在 `Misc → Entries` 填入本机 Windows EFI 分区的完整 UEFI 设备路径，指向 `\EFI\Microsoft\Boot\bootmgfw.efi`，再启用该条目。
5. 从主板启动菜单选择测试 U 盘，确认能进入 macOS，并检查显示、网络、USB 和睡眠唤醒后再替换系统盘上的引导文件。

## 本机硬件

| 项目 | 配置 |
| --- | --- |
| 主板 | Gigabyte Z390 Gaming X |
| 处理器 | Intel Core i7-9700K |
| 显卡 | 蓝宝石 AMD Radeon RX 5500 XT 8 GB，Metal 3 |
| 内存 | 金士顿 DDR4 16 GB × 4，系统报告 2400 MHz |
| macOS 系统盘 | Crucial P5 1 TB NVMe（CT1000P5SSD8） |
| 无线与蓝牙 | Broadcom BCM94360CD |
| 显示器 | Dell U2723QX，3840 × 2160 |

主板 BIOS 设置沿用原仓库记录，本次未进入固件界面复核。开启 Above 4G Decoding、EHCI Hand-off，关闭 CSM、VT-d、Fast Boot、CFG Lock 和 Serial Ports。

## 无线与安全设置

本机已加载 AirportBrcmFixup 2.1.9、BlueToolFixup 2.7.2、AMFIPass 1.4.1、IOSkywalkFamily 1.0 和 IO80211FamilyLegacy 1200.12.2b1。配置对 Darwin 23–24 排除系统自带的 IOSkywalkFamily，并注入兼容版本、IO80211FamilyLegacy 和 AirPortBrcmNIC。该范围覆盖 macOS 14 和 15，本次仅核对了上述 Sequoia 系统。

- `SecureBootModel` 设为 `Disabled`，`csr-active-config` 为 `03080000`（Data）。这会关闭 OpenCore 的 Apple 安全启动验证，并放宽 SIP 对内核扩展签名、文件系统和认证根卷的限制。
- EFI 不包含已安装到 macOS 系统卷的根补丁。如果博通 Wi-Fi 无法使用，请用与系统版本匹配的 [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/releases) 检查 **Post-Install Root Patch → Networking: Modern Wireless**，按检测结果处理。系统更新后可能需要重新应用补丁。
- 使用其他网卡时，请先评估是否需要上述驱动和安全设置。如已应用根补丁，请先通过 OCLP 还原补丁，再恢复完整的安全策略。

## 引导文件与校验

`BOOTx64.efi`、`OpenCore.efi`、OpenRuntime、OpenCanopy、OpenUsbKbDxe 和 ResetSystem 均与 [OpenCore 1.0.4 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.4) 的 X64 文件一致。主要驱动包括 Lilu 1.7.0、VirtualSMC 1.3.6、WhateverGreen 1.6.9、AppleALC 1.9.4、IntelMausi 1.0.7 和 NVMeFix 1.1.2。

仓库副本已替换机型标识并移除 Windows 磁盘标识。为保留本机的内置启动菜单并通过同版本校验，副本在 `PickerMode=Builtin` 下停用 OpenCanopy，在 `TextRenderer=BuiltinGraphics` 下关闭 `IgnoreTextInGraphics`。对应文件和图形资源仍保留在 EFI 中。

在仓库根目录运行以下命令复核配置。第二条命令使用 OpenCore 1.0.4 发行包内的 `Utilities/ocvalidate/ocvalidate`，请按解压位置调整路径。

```sh
plutil -lint EFI/OC/config.plist
/path/to/OpenCore-1.0.4-RELEASE/Utilities/ocvalidate/ocvalidate EFI/OC/config.plist
```

仓库副本通过了静态校验，尚未用替换标识后的副本重新启动。旧版 Big Sur 11.6.1 和 OpenCore 0.7.4 的配置及历史说明见 [2021 年版本](https://github.com/raycool/Gigabyte-Z390-Gaming-X-Hackintosh-I7-9700K-SAPPHIRE-5500XT/tree/253285d63382cf76127004d1a7a41f1a57678a55)。
