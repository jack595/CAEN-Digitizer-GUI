# CAEN Digitizer GUI

[English](README.md) · [简体中文](README.zh-CN.md)

### DT5730S · v3.0.4-preview.2 · Windows 10/11 x64

**[Download installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/CAEN_Digitizer_Readout_Setup_v3.0.4-preview.2.exe)** · [Portable ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/CAEN_Digitizer_Readout_Portable_v3.0.4-preview.2.zip) · [Quick start and bench tests](docs/DT5730S.md#first-waveform) · [SHA-256](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/SHA256SUMS.txt)

Choose **DT5730S** at startup with standard **WaveDump waveform firmware**. Monitor eight 14-bit inputs at 500 MS/s, record selected channels and follow PSD/TTR, occupancy and count rates. Setup includes the CAEN USB driver and VC++ runtimes.

**Try a two-channel coincidence.** In **Settings → Load profile**, open the included [CH0 + CH2 example](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.4-preview.2/DT5730S_CH0_CH2_96ns.json). It selects two positive pulses, K = 2, a 96 ns window and a relative threshold of 1,500 ADC counts per channel. Check the range and thresholds for your signals before applying.

Preview 2 separates the baseline from a long pulse and reads queued events after Stop. With a 500 Hz source, all 2,508 recorded events in ten short runs had both crossings inside the window. MHz operation and long runs still need testing.

![DT5730S simulated traces](docs/images/dt5730s-preview.png)

### Stable 3.0.3 · DT5751 and DT5742 / N6742

Choose the installer for your Windows version. Select the board at launch and monitor traces, pulse timing and spectra.

**[Windows 10/11 x64 · v3.0.3](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/CAEN_Digitizer_Readout_Setup_v3.0.3.exe)** · [Manual](docs/Manual-en.md) · [PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/Manual-en.pdf) · [SHA-256](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/SHA256SUMS.txt)

**[Windows 7 SP1 x64 · v3.0.3](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.3.exe)** · [SHA-256 · Win7](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.3/SHA256SUMS-Win7.txt)

**Win7 compatibility candidate for DT5751 and DT5742 / N6742.** Requires a working CAEN USB driver. Setup leaves USB drivers unchanged. Native Win7 acquisition is pending verification.

## DT5751 · Choose how many channels must coincide

In **Settings → Trigger & sampling**, select **Coincidence**, check the trigger sources and set the window. With CH0, CH1 and CH2 enabled, **At least 2** accepts any pair or all three. **At least 3** of four accepts any three or all four. **All** keeps the previous AND behavior.

![DT5751 · At least two of three inputs in a nominal 64 ns window, simulated settings](docs/images/trigger-en.png)

**Counter** offers the same minimum. A separate external trigger train mode records short segments with gaps. The new partial coincidences and trigger trains await live board validation. See [manual sections 4 and 10](docs/Manual-en.md).

**DT5742 / N6742** · Choose **DAT.GZ**, then **Save channels → Clear** and select CH1 and CH9, or click **Copy visible**. Each saved channel gets one losslessly compressed DAT file. Replay or export TXT/CSV directly. BIN.GZ retains complete acquisition groups.

**Experimental N6742 / N6742B support** · Choose **DT5742 / N6742** at startup. If the DT5751 page reports an unsupported N6742, return to model selection. Close WaveDump, connect USB 0 and check the model and serial number. Start with Software, 1 GS/s, 1024 samples and both groups. Select visible channels, start monitoring and send a trigger. Check counts and traces, then record and replay a short run. The DT5742.json filename stays unchanged. Its model field identifies the board. N6742 readout, corrections, self trigger and timing still need hardware validation.

![DT5742 · DEMO](docs/images/742-wave-en.png)

Run setup as administrator on Windows 10/11 x64. CAEN USB 1.2.3.20 and runtimes are included. You can connect later. Full adds DT5751 light yield. Version 3 installs separately and copies earlier preferences at first launch.

**Use WaveDump waveform recording firmware. CoMPASS DPP firmware is incompatible. Setup does not flash the board.**

| Model | Trigger and analysis |
|---|---|
|DT5742|16 channels + TR0, hardware OR, software AND, timing, matrix, averaging and observed rates|
|DT5751|4 channels, hardware OR and selectable coincidence levels, MHz counter and optional light yield|

## DT5742 · Timing histogram and Gaussian fit

![Timing · DEMO](docs/images/742-timing-en.png)

For positive pulses select A = CH1, B = CH9, Both + and CFD 50%. If B arrives 70 ns later, look for a peak near +70 ns.

## DT5751 · Acquisition and analysis

![DT5751 · DEMO](docs/images/acquisition-en.png)

| PSD/TTR | Light yield |
|---|---|
|![PSD](docs/images/psd-en.png)|![Fits](docs/images/fits-en.png)|

Screenshots use demo data.

[DT5751 BIN → ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile) · [Win7 DT5751 v2.1.20](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v2.1.20) · [Releases](https://github.com/jack595/CAEN-Digitizer-GUI/releases)

© 2026 Xiaojie Luo and ChatGPT
