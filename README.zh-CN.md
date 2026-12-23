# CAEN Digitizer GUI

[English](README.md) · [简体中文](README.zh-CN.md)

### DT5730S · v3.0.4-preview.2 · Windows 10/11 x64

**[下载安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/CAEN_Digitizer_Readout_Setup_v3.0.4-preview.2.exe)** · [便携版 ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/CAEN_Digitizer_Readout_Portable_v3.0.4-preview.2.zip) · [中文指南与实测记录](docs/DT5730S.md#中文操作指南) · [SHA-256 校验值](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/SHA256SUMS.txt)

请使用 **WaveDump 标准波形固件**，启动时选择 **DT5730S**。支持八路 14 位、500 MS/s 采集、按通道保存、PSD/TTR、占有率和计数。首次安装建议使用含 CAEN USB 驱动和 VC++ 运行库的安装包。

**快速体验双路符合**。在 **参数设置 → 加载配置** 中打开随附的 [CH0＋CH2 示例](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/DT5730S_CH0_CH2_96ns.json)。示例采用两路正脉冲，K = 2，符合窗 96 ns，每路相对阈值 1,500 ADC。应用前请按实际信号核对量程与阈值。

预览版 2 改进了长脉冲的基线识别，停止时会读完已缓存的事例。500 Hz 信号源实测中，10 轮共 2,508 条记录都在符合窗内检测到两路过阈。MHz 计数和长期稳定性仍待验证。

![DT5730S 八路模拟波形](docs/images/dt5730s-preview.png)

### 稳定版 3.0.3 · DT5751 和 DT5742 / N6742

按 Windows 版本下载安装包。启动时选择型号，实时查看波形、时间差和能谱。

**[Windows 10/11 x64 · v3.0.3](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/CAEN_Digitizer_Readout_Setup_v3.0.3.exe)** · [图文手册](docs/Manual-zh.md) · [PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/Manual-zh.pdf) · [SHA-256](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/SHA256SUMS.txt)

**[Windows 7 SP1 x64 · v3.0.3](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.3.exe)** · [SHA-256 · Win7](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/SHA256SUMS-Win7.txt)

**Win7 兼容候选版，支持 DT5751 和 DT5742 / N6742。** 需预装兼容的 CAEN USB 驱动。本包不会安装或替换 USB 驱动，Win7 实机采集待验证。

## DT5751 · 可选最低符合路数

在 **设置 → 触发与采样** 选择 **符合**，勾选触发通道并设定符合时间窗。CH0、CH1、CH2 选 **至少 2 路**，任意两路或三路同时过阈都可以触发。四路选 **至少 3 路**，任意三路或全部四路都可以触发。**全部** 保留原来的 AND 行为。

![DT5751 三选二，标称符合窗 64 ns，模拟配置](docs/images/trigger-zh.png)

**计数器** 也能直接设置最低符合路数。新版另提供外触发后的分段采样，段与段之间有采样空隙。新增符合组合及分段采样均待实机验证。详见[手册第 4、10 节](docs/Manual-zh.md)。

**DT5742 / N6742**　选择 **DAT.GZ**，在「保存通道」中清空后勾选 CH1、CH9，或点击「复制显示通道」。每路保存一个无损压缩的 DAT 文件。回放、导出 TXT/CSV 无需解压。BIN.GZ 仍保存完整采集组。

**N6742 / N6742B 试验性支持**　启动时选择 **DT5742 / N6742**。若在 DT5751 页看到 N6742 的序列号和不支持提示，请返回机型选择页。关闭 WaveDump，选择 USB 0 并连接，核对型号和序列号。先选软件触发、1 GS/s、1024 点，开启两组及所需显示通道。开始监测后发送软件触发，确认计数和波形，再短时录制并回放。记录目录沿用 DT5742.json，model 字段为实际型号。N6742 实机读出、校正、自触发和定时仍待验证。

![DT5742 · DEMO](docs/images/742-wave-zh.png)

Windows 10/11 x64。以管理员身份运行安装包，已含 CAEN USB 1.2.3.20 和运行库。可先安装再连接板卡。Full 另含 DT5751 光产额插件。v3 独立安装，首次打开时复制旧设置。

**使用 WaveDump 对应的波形记录固件。CoMPASS 的 DPP 固件不兼容。安装程序不会刷写板卡。**

| 型号 | 触发与分析 |
|---|---|
| DT5742 | 16 路 + TR0，硬件 OR、软件 AND、时间差、符合矩阵、平均波形、波形计数 |
| DT5751 | 4 路，硬件 OR 与可选路数符合、MHz 计数、可选光产额插件 |

## DT5742 · 时间差直方图与高斯拟合

![Timing · DEMO](docs/images/742-timing-zh.png)

CH1 和 CH9 接双正脉冲时，选 A = CH1、B = CH9，点击双正脉冲，试用 CFD 50%。B 晚 70 ns 时，Δt 峰应在 +70 ns 左右。

## DT5751 · 采集与分析

![DT5751 · DEMO](docs/images/acquisition-zh.png)

| PSD/TTR | 光产额 |
|---|---|
|![PSD](docs/images/psd-zh.png)|![Fits](docs/images/fits-zh.png)|

截图为模拟数据。

[DT5751 BIN → ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile) · [Win7 DT5751 v2.1.20](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v2.1.20) · [Releases](https://github.com/jack595/CAEN-Digitizer-GUI/releases)

© 2026 Xiaojie Luo and ChatGPT
