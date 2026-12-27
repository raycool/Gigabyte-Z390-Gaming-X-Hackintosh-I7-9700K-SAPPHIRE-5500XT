# Gigabyte Z390 Gaming X · i7-9700K · Radeon RX 5500 XT

| 本机环境 | 版本或机型 |
| --- | --- |
| macOS | **Sequoia 15.8.5**（24H350） |
| OpenCore | [**1.0.4 RELEASE**](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.4) |
| SMBIOS | `iMac19,1` |

> [!IMPORTANT]
> **先备份可独立启动的 EFI。** 修改仓库副本中的 [config.plist](EFI/OC/config.plist)，通过 [U 盘试启动](#用-u-盘试启动) 后再替换系统盘上的引导文件。
>
> - **必须替换** [四项机型标识](#机型标识)，不要用仓库的示例值登录 Apple 服务。
> - **务必确认** [博通无线与安全设置](#博通无线与安全设置)，此配置降低了部分系统安全保护。

## 机型标识

**必改** · `PlatformInfo → Generic`

- **原机升级**时，以下四项都沿用原 EFI 的值。
- **全新安装**时，按下表为 `iMac19,1` 生成或填写本机标识。

| 配置项 | 类型 | 新装时填写 |
| --- | --- | --- |
| **`SystemSerialNumber`** | String | 为本机生成的系统序列号 |
| **`MLB`** | String | 与该机型配套的主板序列号 |
| **`SystemUUID`** | String | 为本机生成的唯一 UUID |
| **`ROM`** | Data | 本机的 **6 字节** ROM 值 |

## 启动前检查

### 主板 BIOS

以下设置沿用原仓库记录，本次未进入固件界面复核。

| BIOS 选项 | 建议值 |
| --- | --- |
| `Above 4G Decoding` | **开启** |
| `EHCI Hand-off` | **开启** |
| `CSM` | 关闭 |
| `VT-d` | 关闭 |
| `Fast Boot` | 关闭 |
| `CFG Lock` | 关闭 |
| `Serial Ports` | 关闭 |

### USB 端口映射

**重点核对蓝牙接线。** 机箱接口或蓝牙接线与本机不同时，请重新映射端口。

| 配置项 | 仓库设置 |
| --- | --- |
| [USBPorts.kext](EFI/OC/Kexts/USBPorts.kext/Contents/Info.plist) | 启用，已映射 13 个端口 |
| `HS12` | **内建**（`UsbConnector = 255`） |
| `USBInjectAll.kext` | 停用 |
| `Kernel → Quirks → XhciPortLimit` | `False` |

### Windows 双启动

**可选** · `Misc → Entries → Windows 10`

自定义启动项默认停用。仅使用 macOS 时无需修改。

1. 将 **`Path`** 改为本机 Windows EFI 分区的完整 UEFI 设备路径，末尾应为 `\EFI\Microsoft\Boot\bootmgfw.efi`。
2. 确认路径指向正确的磁盘后，再将 **`Enabled`** 改为 `True`。

## 博通无线与安全设置

> [!WARNING]
> **使用其他网卡时，请先确认是否需要这些设置。** 如果系统已应用无线根补丁，先通过 OCLP 还原补丁，再恢复完整的安全策略。

| 配置项 | 当前值 | 对系统的影响 |
| --- | --- | --- |
| **`SecureBootModel`** | `Disabled` | 关闭 OpenCore 的 Apple 安全启动验证 |
| **`csr-active-config`** | `03080000`（Data） | 放宽 SIP 对内核扩展签名、文件系统和认证根卷的限制 |

- `SecureBootModel` 位于 `Misc → Security`。
- `csr-active-config` 位于 `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82`。

### Wi-Fi 无法使用时

EFI 不包含 macOS 系统卷上的根补丁。系统更新后，可能需要重新应用补丁。

1. 打开与当前系统版本匹配的 [OpenCore Legacy Patcher（OCLP）](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)。
2. 进入 **Post-Install Root Patch**。
3. 查看 **Networking: Modern Wireless** 的检测结果，按提示处理。

<details>
<summary>查看博通驱动版本与内核适用范围</summary>

本机已加载下表前五项。AirPortBrcmNIC 是 IO80211FamilyLegacy 内的插件，已在配置中启用。

| 驱动或插件 | 版本 | Darwin 内核范围 |
| --- | --- | --- |
| AirportBrcmFixup | 2.1.9 | 未限定 |
| BlueToolFixup | 2.7.2 | 21 及以上 |
| AMFIPass | 1.4.1 | 23–24 |
| IOSkywalkFamily | 1.0 | 23–24 |
| IO80211FamilyLegacy | 1200.12.2b1 | 23–24 |
| AirPortBrcmNIC | 1400.1.1 | 23–24 |

在 Darwin 23–24（macOS 14–15）上，`Kernel → Block` 排除系统自带的 IOSkywalkFamily，再由 `Kernel → Add` 注入兼容版本。本次仅核对了本机的 Sequoia 15.8.5。

</details>

## 配置校验与试启动

仓库副本已通过静态校验，尚未在本机试启动。**替换机型标识后，请先用 U 盘验证。**

### 校验修改后的配置

在仓库根目录检查 plist 语法。

```sh
plutil -lint EFI/OC/config.plist
```

再使用 **OpenCore 1.0.4** 发行包内的 `ocvalidate`。请按实际解压位置修改命令中的路径。

```sh
/path/to/OpenCore-1.0.4-RELEASE/Utilities/ocvalidate/ocvalidate EFI/OC/config.plist
```

### 用 U 盘试启动

- [ ] 将 [EFI/BOOT](EFI/BOOT) 和 [EFI/OC](EFI/OC) 放到测试 U 盘 EFI 分区的 `EFI` 目录下，保留其他系统的引导目录。
- [ ] 从主板启动菜单选择测试 U 盘，确认能进入 macOS。
- [ ] 检查显示输出和分辨率。
- [ ] 测试有线网络、Wi-Fi 和蓝牙。
- [ ] 逐个测试 USB 端口。
- [ ] 验证睡眠和唤醒。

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

## 引导文件与驱动

### 启动菜单

仓库副本保留内置启动菜单。为通过同版本 `ocvalidate` 校验，副本停用了下表中的 OpenCanopy 和 IgnoreTextInGraphics。图形资源仍保留在 [Resources](EFI/OC/Resources) 中。

| 配置位置 | 配置项 | 仓库设置 |
| --- | --- | --- |
| `Misc → Boot` | `PickerMode` | `Builtin` |
| `UEFI → Drivers` | `OpenCanopy.efi` | **停用** |
| `UEFI → Output` | `TextRenderer` | `BuiltinGraphics` |
| `UEFI → Output` | `IgnoreTextInGraphics` | **`False`** |

<details>
<summary>查看主要驱动版本</summary>

| 驱动 | 版本 | 用途 |
| --- | --- | --- |
| Lilu | 1.7.0 | 补丁框架 |
| VirtualSMC | 1.3.6 | SMC 模拟 |
| WhateverGreen | 1.6.9 | 图形支持 |
| AppleALC | 1.9.4 | 板载音频 |
| IntelMausi | 1.0.7 | Intel 有线网卡 |
| NVMeFix | 1.1.2 | NVMe 电源管理 |

</details>

<details>
<summary>查看与 OpenCore 1.0.4 RELEASE 官方 X64 发行包一致的文件</summary>

- [BOOTx64.efi](EFI/BOOT/BOOTx64.efi)
- [OpenCore.efi](EFI/OC/OpenCore.efi)
- [OpenRuntime.efi](EFI/OC/Drivers/OpenRuntime.efi)
- [OpenCanopy.efi](EFI/OC/Drivers/OpenCanopy.efi)
- [OpenUsbKbDxe.efi](EFI/OC/Drivers/OpenUsbKbDxe.efi)
- [ResetSystem.efi](EFI/OC/Tools/ResetSystem.efi)

</details>

## 历史版本

[2021 年配置与说明](https://github.com/raycool/Gigabyte-Z390-Gaming-X-Hackintosh-I7-9700K-SAPPHIRE-5500XT/tree/253285d63382cf76127004d1a7a41f1a57678a55) 适用于 macOS Big Sur 11.6.1 和 OpenCore 0.7.4。
