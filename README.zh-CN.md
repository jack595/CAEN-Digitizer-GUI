# CAEN Digitizer Readout 3.0.0 · DT5751 & DT5742

[English](README.md) · [简体中文](README.zh-CN.md)

按 Windows 版本下载安装包。启动时选择型号，实时查看波形、时间差和能谱。

**[Windows 10/11 x64 · v3.0.0](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/CAEN_Digitizer_Readout_Setup_v3.0.0.exe)** · [图文手册](docs/Manual-zh.md) · [PDF](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/Manual-zh.pdf) · [SHA-256](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/SHA256SUMS.txt)

**[Windows 7 SP1 x64 · v3.0.0](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.0.exe)** · [SHA-256 · Win7](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/SHA256SUMS-Win7.txt)

**Win7 兼容候选版，支持 DT5751 和 DT5742。** 需预装兼容的 CAEN USB 驱动。本包不会安装或替换 USB 驱动，Win7 实机采集待验证。

![DT5742 · DEMO](docs/images/742-wave-zh.png)

Windows 10/11 x64。以管理员身份运行安装包，已含 CAEN USB 1.2.3.20 和运行库。可先安装再连接板卡。Full 另含 DT5751 光产额插件。v3 独立安装，首次打开时复制旧设置。

**使用 WaveDump 对应的波形记录固件。CoMPASS 的 DPP 固件不兼容。安装程序不会刷写板卡。**

| 型号 | 触发与分析 |
|---|---|
| DT5742 | 16 路 + TR0，硬件 OR、软件 AND、时间差、符合矩阵、平均波形、波形计数 |
| DT5751 | 4 路，硬件 AND/OR、MHz 计数、可选光产额插件 |

## DT5742 · 时间差直方图与高斯拟合

![Timing · DEMO](docs/images/742-timing-zh.png)

CH1 和 CH9 接双正脉冲时，选 A = CH1、B = CH9，点击双正脉冲，试用 CFD 50%。B 晚 70 ns 时，Δt 峰应在 +70 ns 左右。

## DT5751 · 采集与分析

![DT5751 · DEMO](docs/images/acquisition-zh.png)

| PSD/TTR | 光产额 |
|---|---|
|![PSD](docs/images/psd-zh.png)|![Fits](docs/images/fits-zh.png)|

截图为模拟数据。

[DT5751 BIN → ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile) · [Win7 DT5751 v2.1.20](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/tag/v2.1.20) · [Releases](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases)

© 2026 Xiaojie Luo and ChatGPT
