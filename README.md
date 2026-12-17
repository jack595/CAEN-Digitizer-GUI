# CAEN Digitizer Readout 3.0.0 · DT5751 & DT5742

[English](README.md) · [简体中文](README.zh-CN.md)

Choose the installer for your Windows version. Select the board at launch and monitor traces, pulse timing and spectra.

**[Windows 10/11 x64 · v3.0.0](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/CAEN_Digitizer_Readout_Setup_v3.0.0.exe)** · [Manual](docs/Manual-en.md) · [PDF](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/Manual-en.pdf) · [SHA-256](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/SHA256SUMS.txt)

**[Windows 7 SP1 x64 · v3.0.0](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.0.exe)** · [SHA-256 · Win7](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/download/v3.0.0/SHA256SUMS-Win7.txt)

**Win7 compatibility candidate for DT5751 and DT5742.** Requires a working CAEN USB driver. Setup leaves USB drivers unchanged. Native Win7 acquisition is pending verification.

![DT5742 · DEMO](docs/images/742-wave-en.png)

Run setup as administrator on Windows 10/11 x64. CAEN USB 1.2.3.20 and runtimes are included. You can connect later. Full adds DT5751 light yield. Version 3 installs separately and copies earlier preferences at first launch.

**Use WaveDump waveform recording firmware. CoMPASS DPP firmware is incompatible. Setup does not flash the board.**

| Model | Trigger and analysis |
|---|---|
|DT5742|16 channels + TR0, hardware OR, software AND, timing, matrix, averaging and observed rates|
|DT5751|4 channels, hardware AND/OR, MHz counter and optional light yield|

## DT5742 · Timing histogram and Gaussian fit

![Timing · DEMO](docs/images/742-timing-en.png)

For positive pulses select A = CH1, B = CH9, Both + and CFD 50%. If B arrives 70 ns later, look for a peak near +70 ns.

## DT5751 · Acquisition and analysis

![DT5751 · DEMO](docs/images/acquisition-en.png)

| PSD/TTR | Light yield |
|---|---|
|![PSD](docs/images/psd-en.png)|![Fits](docs/images/fits-en.png)|

Screenshots use demo data.

[DT5751 BIN → ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile) · [Win7 DT5751 v2.1.20](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases/tag/v2.1.20) · [Releases](https://github.com/jack595/DT5751-DT5742-Readout-GUI/releases)

© 2026 Xiaojie Luo and ChatGPT
