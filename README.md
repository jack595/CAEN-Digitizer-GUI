# CAEN Digitizer GUI

[English](README.md) · [简体中文](README.zh-CN.md)

**[Download v4.0.2 for Windows 10/11 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_v4.0.2.exe)**　·　[Win7 SP1 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.2.exe)　·　[All downloads](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.2)　·　[SHA-256](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/SHA256SUMS.txt)

> **[v5.0.0-preview.1](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.1)** adds board detection, selectable drivers and 751 / 720 / 730 / 742 workspaces for desktop, NIM and VME boards. New hardware combinations are experimental. [Connection guide and screenshots](docs/Preview-v5-en.md)

Acquire, inspect and replay waveforms from **DT5751, DT5720B, DT5730S and DT5742** in one Windows application. Choose the board at startup. N6742 / N6742B support is experimental.

![DT5730S live display with simulated waveforms and voltage markers](docs/images/dt5730s-live-en.png)

[User manual](docs/Manual-en.md) · [English PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/Manual-en.pdf) · [中文 PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/Manual-zh.pdf) · [DT5730S guide](docs/DT5730S.md) · [DT5751 BIN to ROOT](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

## Install and connect

Use **WaveDump waveform recording firmware**. CoMPASS DPP firmware is incompatible. The installer leaves the board firmware unchanged.

| Package | What you need |
|---|---|
| [Windows 10/11 x64 installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_v4.0.2.exe) | Includes the CAEN USB driver and runtimes. Select Full for the optional DT5751 / DT5720B light yield plugin. |
| [Windows 7 SP1 x64 installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.2.exe) | Requires a working CAEN USB driver. Native Win7 installation and readout still need verification. |
| [Portable ZIP for Windows 10/11](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/CAEN_Digitizer_Readout_Portable_v4.0.2.zip) | Requires the USB driver and VC++ runtimes. Extract the entire ZIP and run CAEN_Readout.exe. The optional plugin is excluded. |

Stop acquisition and close older copies before upgrading. After the runtime check succeeds, Setup removes recognized v2 and v3 installations, including previews. Keep a backup of your profiles. Recordings, settings and shared drivers are preserved.

Close WaveDump, connect the board by USB, select its model and verify the serial number on USB 0. Start with recording off and a software trigger. Confirm that the event count advances before recording.

## DT5730S · Voltage and eight-channel settings

Choose **2 Vpp** or **0.5 Vpp**. Zero on the plot is the lower limit of each channel’s range. A 50% baseline reads about **1000 mV** or **250 mV**, respectively. Measure pulse height relative to that baseline. Raw samples remain in ADC counts.

![DT5730S settings with independent display, save and self-trigger selections](docs/images/dt5730s-settings-en.png)

1. New profiles start at 2 Vpp and Target 50%. For older profiles, use **Reset to 2 Vpp · Target 50%** if desired, then **Apply & calibrate**.
2. Check **Self-Trigger** for the required inputs and enter positive amplitudes in mV. Polarity determines which side of the baseline triggers.
3. Try the [CH0 and CH2 coincidence profile](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.2/DT5730S_CH0_CH2_96ns.json) via **Settings → Load profile**. It uses two positive pulses, a 96 ns window and approximately 183.1 mV on each channel. Adjust for your signals. The screenshot uses simulated 100 and 80 mV settings.
4. Choose **Hardware Coincidence** for sources from distinct pairs. For combinations such as any two of CH0, CH1 and CH2, choose **Self-Trigger + Software Filter** and compare acquired and accepted counts.

[ADC status and recovery](docs/DT5730S.md#adc-status-and-recovery) · [Prior bench results](docs/DT5730S.md#pulse-tests). The new voltage display and baseline calibration are pending a live-board check.

## DT5720B · Four channels at 250 MS/s

Start with **1024 samples**, **50% post-trigger** and **10 Hz software triggers**. Each sample spans 4 ns. Monitoring, recording, replay, cycles, PSD/TTR, occupancy and counting share the DT5751 workflow. The [manual](docs/Manual-en.md) covers trigger trains and light yield. Software-triggered acquisitions and replay were checked on hardware. Coincidence, counter performance and trigger trains need external pulse tests.

**New trigger controls**　Choose one trigger mode. Set time over threshold per channel in ns. Use 0 for no duration filter or ↑ / ↓ for 16 ns steps.

![DT5720B · Trigger mode and time over threshold](docs/images/dt5720b-trigger-en.png)

## DT5751 · Choose how many channels must coincide

In **Settings → Trigger & sampling**, select **Coincidence**, check the trigger sources and set the window. With CH0, CH1 and CH2 enabled, **At least 2** accepts any pair or all three. **At least 3** of four accepts any three or all four. **All** keeps the previous AND behavior.

![DT5751 · At least two of three inputs in a nominal 64 ns window, simulated settings](docs/images/trigger-en.png)

**Counter** offers the same minimum. A separate external trigger train mode records short segments with gaps. The new partial coincidences and trigger trains await live board validation. See [manual sections 4 and 10](docs/Manual-en.md).

## DT5742 · Trigger settings

Check the current mode and sources in **Trigger presets**. Set the position in purple and the **Software AND** window in amber. The green channel table separates hardware **Self-trigger** sources from channels checked by the software filter after acquisition.

![DT5742 · Trigger settings · DEMO](docs/images/742-trigger-en.png)

## DT5742 / N6742 · Saving selected channels

**DT5742 / N6742** · Choose **DAT.GZ**, then **Save channels → Clear** and select CH1 and CH9, or click **Copy visible**. Each saved channel gets one losslessly compressed DAT file. Replay or export TXT/CSV directly. BIN.GZ retains complete acquisition groups.

**Experimental N6742 / N6742B support** · Choose **DT5742 / N6742** at startup. If the DT5751 page reports an unsupported N6742, return to model selection. Close WaveDump, connect USB 0 and check the model and serial number. Start with Software, 1 GS/s, 1024 samples and both groups. Select visible channels, start monitoring and send a trigger. Check counts and traces, then record and replay a short run. The DT5742.json filename stays unchanged. Its model field identifies the board. N6742 readout, corrections, self trigger and timing still need hardware validation.

![DT5742 · DEMO](docs/images/742-wave-en.png)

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
