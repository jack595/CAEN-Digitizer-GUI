# CAEN Digitizer GUI

[English](README.md) · [简体中文](README.zh-CN.md)

**[下载 v4.0.2 · Windows 10/11 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_v4.0.2.exe)**　·　[Win7 SP1 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.2.exe)　·　[所有下载](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.2)　·　[SHA-256 校验](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/SHA256SUMS.txt)

> **[v5.0.0-preview.1 预览版](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.1)** 新增板卡识别、按需安装驱动，以及 751 / 720 / 730 / 742 系列的桌面式、NIM 和 VME 工作台。新机型和连接方式仍待实机验证。[连接指南与界面截图](docs/Preview-v5-zh.md)

启动时选择 **DT5751、DT5720B、DT5730S 或 DT5742**，即可监视波形、录制数据和离线回放。N6742 / N6742B 目前为试验性支持。

![DT5730S 实时采集，模拟波形与电压标线](docs/images/dt5730s-live-zh.png)

[在线手册](docs/Manual-zh.md) · [中文 PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/Manual-zh.pdf) · [English PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/Manual-en.pdf) · [DT5730S 详细指南](docs/DT5730S.md#中文操作指南) · [DT5751 BIN 转 ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

## 安装与连接

请使用 **WaveDump 标准波形记录固件**。CoMPASS 的 DPP 固件不兼容。安装程序不会刷写板卡固件。

| 下载包 | 使用条件 |
|---|---|
| [Windows 10/11 x64 安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_v4.0.2.exe) | 已含 CAEN USB 驱动及运行库。选择 Full 可安装 DT5751 / DT5720B 光产额插件。 |
| [Windows 7 SP1 x64 兼容安装包](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.2.exe) | 需要已有可用的 CAEN USB 驱动。Win7 真机安装和采集仍待验证。 |
| [Windows 10/11 便携 ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Portable_v4.0.2.zip) | 需要已有 USB 驱动及 VC++ 运行库。完整解压后运行 CAEN_Readout.exe。便携包不含可选插件。 |

升级前请停止采集、退出旧程序并备份配置。安装程序通过运行库自检后，会卸载能识别的 v2、v3 旧版和预览版，保留测量数据、设置及共享驱动。

关闭 WaveDump，连接板卡电源和 USB。进入对应机型的工作台，连接 USB 0，核对序列号。先关闭保存数据，使用软件触发确认波形和事例数正常，再开始录制。

## DT5730S · 电压波形与八路参数

量程可选 **2 Vpp** 或 **0.5 Vpp**。纵轴零点是各路量程下限，50% 基线分别约为 **1000 mV** 和 **250 mV**。读脉冲高度时取峰值与实测基线之差。原始数据仍按 ADC 保存。

![DT5730S 八路配置，自触发、相对阈值、目标基线和实测电平](docs/images/dt5730s-settings-zh.png)

1. 新配置默认 2 Vpp、目标基线 50%。旧配置保留原值，需要切换时点 **恢复 2 Vpp · 目标基线 50%**，再点 **应用并校准**。
2. 在需要参与触发的通道上勾选 **自触发**。相对阈值以 mV 为单位，填正数，触发方向由极性决定。
3. 在 **参数设置 → 加载配置** 中打开 [CH0 和 CH2 符合示例](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/DT5730S_CH0_CH2_96ns.json)。示例用于两路正脉冲，符合窗 96 ns，两路阈值约为 183.1 mV。使用前请按信号调整。截图使用 100 和 80 mV 的模拟设置。
4. 硬件多路符合时，0/1、2/3、4/5、6/7 每对最多选一个触发源。若要 CH0、CH1、CH2 三选二，选 **自触发后软件筛选**，分别核对硬件和筛选后计数。

[ADC 状态与恢复](docs/DT5730S.md#adc-温度与恢复) · [早期实机测试](docs/DT5730S.md#pulse-tests)。新版电压显示及基线校准仍待实机复测。

## DT5720B · 四路 250 MS/s

首次建议设为 **1024 点、触发后占比 50%、自动软件触发 10 Hz**，每点 4 ns。采集、录制回放、周期、PSD/TTR、占有率和计数器沿用 DT5751 操作方式。[手册](docs/Manual-zh.md)也介绍了外触发序列和光产额插件。软件触发采集和回放已做实测，符合、计数性能及触发序列仍待外部信号验证。

**新版触发设置**　在「触发方式」中单选模式。左侧通道表直接填写最短过阈时间，单位 ns。0 表示不限，按 ↑ / ↓ 以 16 ns 调整。

![DT5720B · 触发方式与最短过阈时间](docs/images/dt5720b-trigger-zh.png)

## DT5751 · 可选最低符合路数

在 **设置 → 触发与采样** 选择 **符合**，勾选触发通道并设定符合时间窗。CH0、CH1、CH2 选 **至少 2 路**，任意两路或三路同时过阈都可以触发。四路选 **至少 3 路**，任意三路或全部四路都可以触发。**全部** 保留原来的 AND 行为。

![DT5751 三选二，标称符合窗 64 ns，模拟配置](docs/images/trigger-zh.png)

**计数器** 也能直接设置最低符合路数。新版另提供外触发后的分段采样，段与段之间有采样空隙。新增符合组合及分段采样均待实机验证。详见[手册第 4、10 节](docs/Manual-zh.md)。

## DT5742 · 触发设置分区

在蓝色「触发预设」核对当前模式和通道，在紫色「触发位置」调整采样窗口，在黄色「软件符合 AND」设置符合窗。绿色通道表把**硬件自触发**和**软件符合**分成两列，便于检查哪些通道触发采集、哪些通道参与采集后的筛选。

![DT5742 · 触发设置分区 · DEMO](docs/images/742-trigger-zh.png)

## DT5742 / N6742 · 按通道压缩保存

**DT5742 / N6742**　选择 **DAT.GZ**，在「保存通道」中清空后勾选 CH1、CH9，或点击「复制显示通道」。每路保存一个无损压缩的 DAT 文件。回放、导出 TXT/CSV 无需解压。BIN.GZ 仍保存完整采集组。

**N6742 / N6742B 试验性支持**　启动时选择 **DT5742 / N6742**。若在 DT5751 页看到 N6742 的序列号和不支持提示，请返回机型选择页。关闭 WaveDump，选择 USB 0 并连接，核对型号和序列号。先选软件触发、1 GS/s、1024 点，开启两组及所需显示通道。开始监测后发送软件触发，确认计数和波形，再短时录制并回放。记录目录沿用 DT5742.json，model 字段为实际型号。N6742 实机读出、校正、自触发和定时仍待验证。

![DT5742 · DEMO](docs/images/742-wave-zh.png)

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
