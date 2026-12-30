<p align="center"><a href="README.md"><strong>English</strong></a>　/　<strong>简体中文</strong></p>

<h1 align="center"><img src="docs/images/caen-digitizer-gui.png" width="54" height="54" alt="Waveform logo"><br>CAEN Digitizer GUI</h1>

<p align="center">适用于 CAEN 751、720、730 和 742 系列的 Windows 波形采集与分析软件。</p>

<p align="center">
  <a href="#按型号选版"><strong>选型号</strong></a> · <a href="#下载">下载</a> · <a href="#快速上手">快速上手</a> · <a href="#使用指南">手册</a>
</p>

<p align="center">
  <a href="https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_v4.0.5.exe"><img src="docs/images/stable-zh.svg" alt="下载 Windows 10/11 x64 稳定版 v4.0.5" width="218" height="54"></a>
  <a href="https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.7.exe"><img src="docs/images/preview-zh.svg" alt="下载 Windows 10/11 x64 预览版 v5.0.0-preview.7" width="218" height="54"></a>
</p>

<p align="center">
  <strong>稳定版</strong>适用于 USB 直连的 DT5751、DT5720B（4 路）、DT5730S 和 DT5742。<br>
  <strong>预览版</strong>可试用更多机型、VME、光纤连接和 751 DES，可在 751 和 720 上试用外触发延迟补偿。
</p>

![DT5730S 实时采集页面，八路模拟脉冲、电压刻度和触发标线](docs/images/dt5730s-live-zh.png)

<p align="center"><sub>DT5730S · 在同一电压坐标下对比八路模拟脉冲</sub></p>

## 按型号选版

请使用 **WaveDump 标准波形记录固件**。CoMPASS 的 DPP 固件不兼容。安装程序不会刷写板卡固件。

| 采集卡 | 版本 | 指南 |
| --- | --- | --- |
| DT5751 | [稳定](#下载) | [4 路](docs/Manual-zh.md#dt5751--1-安装与连接) |
| DT5720B（4 路） | [稳定](#下载) | [4 路](docs/Manual-zh.md#dt5720b--首次采集) |
| DT5730S | [稳定](#下载) | [8 路](docs/DT5730S.md#中文操作指南) |
| DT5742 | [稳定](#下载) | [16 路](docs/Manual-zh.md#dt5742--第一条波形与采样窗口) |
| N6742、N6742B<br>DT5742B | [试验](#下载) | [DT5742](docs/Manual-zh.md#n6742--n6742b) |
| N6751<br>V1751、VX1751<br>V1751C、VX1751C | [预览](#下载) | [751](docs/Preview-v5-zh.md#完整型号表) |
| DT5720B（2 路）<br>N6720、V1720 | [预览](#下载) | [720](docs/Preview-v5-zh.md#完整型号表) |
| DT5730<br>N6730、V1730 | [预览](#下载) | [730](docs/Preview-v5-zh.md#完整型号表) |
| V1742、VX1742<br>V1742B | [预览](#下载) | [742](docs/Preview-v5-zh.md#完整型号表) |

[查看 v5 完整型号与通道数](docs/Preview-v5-zh.md#完整型号表) · [USB、VME 和光纤连接指南](docs/Preview-v5-zh.md#选择驱动和连接参数)

**试验性支持** · N6742、N6742B 或 DT5742B 通过 USB 直连时，可先试用 v4.0.5 的 DT5742 / N6742 工作台，使用前请用已知信号核对读出。两版软件在 N6742 和 N6742B 上均待实机验证。

## 下载

**DT5751** · 三个版本都在波形下方保留[录制设置](docs/Manual-zh.md#5-记录周期测量与回放)，并在应用符合配置和开始采集前核对触发寄存器。[查看配置步骤和 CH1、CH2 实测波形](docs/Manual-zh.md#4-设置-dt5751-硬件符合)

| Windows x64 | [稳定版 v4.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.5) | [v5 预览版 7](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.7) |
| --- | --- | --- |
| 10 / 11 | [安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_v4.0.5.exe) | [安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.7.exe) |
| 7 SP1 | [Win7 安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.5.exe) | [Win7 安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_Win7_x64_v5.0.0-preview.7.exe) |
| 10 / 11 便携版 | [ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Portable_v4.0.5.zip) | — |

**[经典版 v3.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v3.0.5)** · 需要保留 DT5751 或 DT5742 的 v3 界面时可选。 [Windows 10/11](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Setup_v3.0.5.exe) · [Win7 SP1](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.5.exe) · [便携版 ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Portable_Win10-11_x64_v3.0.5.zip) · [中文手册](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/Manual-zh.pdf)

**预览版 7** · [识别超时与重试](docs/Preview-v5-zh.md#识别超时) · [V1751C 连接与延迟补偿](docs/Preview-v5-zh.md#延迟补偿) · [下载 4 套 TTL 配置](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/V1751C_TTL_AutoDelay_Profiles_v5.0.0-preview.7.zip)

**安装前**请停止录制，退出软件并备份配置。预览版会更新已有安装。Windows 7 需预装兼容驱动。

<details>
<summary><strong>驱动、光产额插件与便携版的区别</strong></summary>

- **Windows 10/11** 安装包附带通用 USB 驱动。v5 可以按连接方式勾选，以后需要补装时，打开「连接与驱动 → 安装或修复 USB 驱动」。A4818 和 V4718 还需要[另配新版 SDK](docs/Preview-v5-zh.md#选择驱动和连接参数)。
- **Windows 7 SP1** 需要[预装兼容驱动](docs/Manual-zh.md#windows-7-sp1-x64)，原生 Win7 系统安装和采集仍待验证。
- **便携版 ZIP** 需要已有 CAEN USB 驱动和 VC++ 运行库。完整解压后运行 `CAEN_Readout.exe`。DT5751 或 DT5720B 用户如需光产额插件，请使用安装包并选择 **Full** 或勾选插件。

</details>

<details>
<summary><strong>如何校验下载文件或查找历史版本？</strong></summary>

在 PowerShell 中输入 `Get-FileHash -Algorithm SHA256`，空格后加上下载文件的路径。请与对应版本校验清单中同名文件的 SHA-256 比对。

[稳定版校验清单](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/SHA256SUMS.txt) · [经典版校验清单](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/SHA256SUMS.txt) · [预览版校验清单](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/SHA256SUMS.txt) · [DT5751 Win7 v2.1.20](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v2.1.20) · [所有版本](https://github.com/jack595/CAEN-Digitizer-GUI/releases)

</details>

## 快速上手

1. **安装软件**前，确认固件和机型，选择对应的安装包。关闭 WaveDump 和其他占用板卡的软件。
2. **连接板卡**时，第一块 USB 设备可先选编号 0。v3 和 v4 选择型号后连接。v5 点击「识别采集卡」，核对序列号，再点「连接并进入工作台」。
3. **检查波形**前，先关闭保存数据，启用采集通道或采集组，选择软件触发。应用配置，开始监测，再发送一次软件触发。检查事例数是否增加、波形是否出现。
4. 停止监测，选择存储父文件夹，打开保存数据。**录制一小段再回放**，检查波形和时间戳。

## 功能预览

点击截图可放大查看操作界面。以下均为模拟数据。

| [触发与符合](docs/Manual-zh.md#4-设置-dt5751-硬件符合) | [PSD 与 TTR](docs/Manual-zh.md#dt5742--积分谱与-psdttr) |
| :---: | :---: |
| ![DT5751 符合设置](docs/images/trigger-zh.png) | ![积分能谱与高斯拟合](docs/images/742-psd-zh.png) |
| DT5751 · 三选二 | DT5742 · 能谱 |
| [**时间分析**](docs/Manual-zh.md#dt5742--时间差直方图与高斯拟合) | [**光产额分析**](docs/Manual-zh.md#8-离线比较光产额) |
| ![时间差分布与高斯拟合](docs/images/742-timing-zh.png) | ![光产额插件比较两份样品的能谱拟合](docs/images/fits-zh.png) |
| DT5742 · 两路时间差 B − A | DT5751 / DT5720B · 选装插件 |

## 使用指南

**[稳定版在线手册](docs/Manual-zh.md)** · [中文 PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/Manual-zh.pdf) · [English PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/Manual-en.pdf) · **[v5 连接指南](docs/Preview-v5-zh.md)** · [v5 快速入门](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/V5-GUIDE.txt)

- **DT5751 和 DT5720B** · [相对阈值](docs/Manual-zh.md#3-设置基线与相对阈值) · [DT5720B 最短过阈时间](docs/Manual-zh.md#dt5720b--触发方式与最短过阈时间) · [PSD 积分区间](docs/Manual-zh.md#6-设置-psdttr-积分和筛选) · [计数器](docs/Manual-zh.md#10-计数器) · [占有率](docs/Manual-zh.md#7-监测占有率) · [周期录制与回放](docs/Manual-zh.md#5-记录周期测量与回放)
- **DT5730S** · [基线、阈值与符合](docs/Manual-zh.md#dt5730s--基线阈值与符合触发) · [CH0 + CH2 配置示例，96 ns](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/DT5730S_CH0_CH2_96ns.json) · [ADC 状态与恢复](docs/DT5730S.md#adc-温度与恢复)
- **DT5742** · [自触发与软件符合](docs/Manual-zh.md#dt5742--自触发与软件符合) · [平均波形](docs/Manual-zh.md#dt5742--平均波形) · [按通道保存](docs/Manual-zh.md#dt5742--保存与周期测量) · [回放与排查](docs/Manual-zh.md#dt5742--回放与排查)
- **DT5751 文件转换** · [BIN 和 DAT 转 ROOT 说明](docs/Manual-zh.md#9-将采集波形转换为-root) · [独立转换程序](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

<details>
<summary><strong>连不上板卡、没有事例或看不到波形？</strong></summary>

- **连接失败时**，检查供电、USB 驱动、机型和连接编号，关闭其他读出软件。v5 用户请[核对控制器、Node 和 VME 地址](docs/Preview-v5-zh.md#选择驱动和连接参数)。
- **事例数不增加时**，先开始监测，再发送软件触发。若计数增加但波形为空，请分别检查采集通道和显示通道。
- **DT5730S 出现 ADC 保护提示时**，尝试恢复前请先查看[温度和 ADC 状态](docs/DT5730S.md#adc-温度与恢复)。

</details>

[返回型号选择](#按型号选版) · [反馈问题](https://github.com/jack595/CAEN-Digitizer-GUI/issues)

© 2026 Xiaojie Luo and ChatGPT · 本软件由作者独立开发，与 CAEN S.p.A. 无隶属关系。
