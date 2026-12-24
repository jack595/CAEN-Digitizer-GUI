# CAEN Digitizer GUI v5 连接指南

[English](Preview-v5-en.md) · [预览版下载页](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.1) · [稳定版 v4.0.2](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.2)

需要试用新机型或连接方式时，可以安装预览版。**安装程序会更新已有的 GUI。** 安装前请停止录制、退出程序并备份配置。正式测量建议继续使用已在本机和板卡上验证过的版本。

[Windows 10/11 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.1/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.1.exe) · [Windows 7 SP1 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.1/CAEN_Digitizer_GUI_Setup_Win7_x64_v5.0.0-preview.1.exe) · [SHA-256 校验清单](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.1/SHA256SUMS.txt)

## 连接一块采集卡，或打开已有数据

![启动页上的 USB Link 0、识别采集卡和手动选择系列](images/v5-launcher-zh.png)

1. 使用 **WaveDump 标准波形记录固件**。软件不支持 CoMPASS DPP 固件。先关闭占用这块卡的其他采集软件。
2. 在蓝色区域选择连接方式。桌面式或 NIM 板卡通过 USB 直连时，第一块卡可先用 **Link 0**，不勾选「新版 SDK」。
3. 点击 **识别采集卡**，核对型号、通道数、序列号和固件，再点 **连接并进入工作台**。一次连接一块卡。「保存连接」可以保留地址供下次使用。
4. 先在短采样窗口下测试软件触发，再用已知脉冲核对通道顺序。正式测量前，录制一小段数据并回放，检查波形和时间戳。
5. **只做离线分析**时，在下方手动选择与数据一致的系列、型号、通道数和 DES 模式。请保留整个录制目录，包括测量信息、事例索引和校准表。

## 选择驱动和连接参数

| 连接方式 | 启动页需填写 | 需安装的组件 |
| --- | --- | --- |
| 桌面式 / NIM 直连 USB | USB Link 编号 | 通用 USB 驱动 |
| USB → V1718 / V3718 | USB Link、VME 板卡十六进制基地址 | 通用 USB 驱动 |
| PCIe A3818 / A5818 → CONET | 控制器 Link、光纤 Node | 对应的 PCIe 驱动 |
| A4818 → CONET | 适配器序列号、光纤 Node | 通用 USB 驱动和新版 SDK |
| USB → V4718 → VME | 适配器序列号、VME 板卡基地址 | 厂商驱动和新版 SDK |

如果光纤连接经过 VME 桥接器，还需选对应的桥接方式，并填写板卡的 VME 基地址。启动页要求基地址非零，按 64 KiB 对齐，使用十六进制。直连采集卡无需填写基地址。

**Windows 10/11** 安装时按需勾选连接方式。共用的 USB 驱动只安装一次。仅做离线分析时可以取消全部驱动选项。以后需要补装时，打开 **连接与驱动 → 重新检测 → 安装或修复 USB 驱动**，核对驱动信息后再确认管理员授权。若没检测到设备，也要检查供电、线缆和地址。

**PCIe 与新版 SDK** 可从「连接与驱动」打开厂商下载页。若需登录，请用浏览器下载、解压，再导入 x64 INF。直接下载 ZIP 需要 CAEN 官方 HTTPS 直链和可信的 SHA-256 值。A4818 和 V4718 还需要另行准备一套配套的 Windows x64 运行库，包括 CAENDigitizer 2.x（至少 2.17）、CAENComm 1.x（至少 1.7）、CAENVMELib 4.x 和依赖 DLL，放在程序旁的 `caen-current-x64` 文件夹。保留原有的 `caen-x64`。

**Windows 7 SP1 x64** 需预装可用的 CAEN 驱动，并向厂商确认对应控制器和 SDK 的兼容性。Win7 安装包不安装 USB 驱动。

## 按系列使用工作台

| 系列 | Desktop / NIM | VME / VME64x | 操作要点 |
| --- | --- | --- | --- |
| 751 | 4 路 | 8 路 | 常规 1 GS/s。DES 使用 2 或 4 个奇数通道，采样率 2 GS/s。 |
| 720 | 2 或 4 路 | 8 路 | 250 MS/s，过阈时间按 16 ns 调整。 |
| 730 | 8 路 | 8 或 16 路 | 500 MS/s，硬件先将相邻两路分组。更灵活的符合条件可用软件筛选。 |
| 742 | 16 路 | 32 路 | 每 8 路为一组。采集组、显示通道和保存通道分别选择。 |

例如，DT5751、N6751 和 V1751 都选 **751**。切换 DES 前先停止采集并回到启动页。请查阅板卡手册，断开偶数通道输入后再应用 DES。应用时会校准 ADC。此时采样间隔为 0.5 ns，触发时间戳仍按板卡时钟计时。硬件符合功能还受固件版本限制。

![V1742 离线工作台，包含 CH0 至 CH31、四个采集组和独立的保存通道选择](images/v5-v1742-zh.png)

图中是 V1742 的离线布局。上方通道按钮控制波形显示，右侧分组控制实际采集，下方「保存通道」控制按通道输出的文件。「BIN.GZ · 整组」保留完整采集组。32 路版的 TR0 和 TR1 相互独立。跨两半区域做时间差或符合分析时，请使用全局软件触发或外触发。

## 已验证范围

四个系列的工作台已在 Windows 上打开检查。自动化测试覆盖了 11 组模拟配置，包括 751 DES 和高编号通道。新机型与控制器组合、实机采集、驱动绑定及原生 Win7 安装仍待验证。原有的采集和分析操作可查阅[中文手册](Manual-zh.md)。
