<p align="center"><strong>English</strong>　/　<a href="README.zh-CN.md"><strong>简体中文</strong></a></p>

<h1 align="center"><img src="docs/images/caen-digitizer-gui.png" width="54" height="54" alt="Waveform logo"><br>CAEN Digitizer GUI</h1>

<p align="center">Waveform acquisition and analysis for CAEN 751, 720, 730 and 742 on Windows.</p>

<p align="center">
  <a href="#choose-by-model"><strong>Models</strong></a> · <a href="#downloads">Downloads</a> · <a href="#quick-start">Start</a> · <a href="#user-guides">Guides</a>
</p>

<p align="center">
  <a href="https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_v4.0.5.exe"><img src="docs/images/stable-en.svg" alt="Download stable v4.0.5 for Windows 10/11 x64" width="218" height="54"></a>
  <a href="https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.7.exe"><img src="docs/images/preview-en.svg" alt="Download v5.0.0-preview.7 for Windows 10/11 x64" width="218" height="54"></a>
</p>

<p align="center">
  <strong>Stable</strong> for DT5751, DT5720B (4 CH), DT5730S and DT5742 on USB.<br>
  <strong>Preview</strong> for more models, VME, optical links and 751 DES. Try delay compensation on 751 and 720.
</p>

![DT5730S live view with eight simulated pulses, voltage scale and trigger markers](docs/images/dt5730s-live-en.png)

<p align="center"><sub>DT5730S · Eight simulated pulses on one voltage scale</sub></p>

## Choose by model

Use **WaveDump standard waveform recording firmware**. CoMPASS DPP firmware is incompatible. Setup leaves board firmware unchanged.

| Model | Version | Guide |
| --- | --- | --- |
| DT5751 | [v4 stable](#downloads) | [4 CH](docs/Manual-en.md#dt5751--1-install-and-connect) |
| DT5720B (4 CH) | [v4 stable](#downloads) | [4 CH](docs/Manual-en.md#dt5720b--first-acquisition) |
| DT5730S | [v4 stable](#downloads) | [8 CH](docs/DT5730S.md#first-waveform) |
| DT5742 | [v4 stable](#downloads) | [16 CH](docs/Manual-en.md#dt5742--your-first-waveform) |
| N6742, N6742B, DT5742B | [v4 test](#downloads) | [DT5742](docs/Manual-en.md#n6742--n6742b) |
| N6751, V1751, VX1751<br>V1751C, VX1751C | [v5 preview](#downloads) | [751](docs/Preview-v5-en.md#model-list) |
| DT5720B (2 CH), N6720, V1720 | [v5 preview](#downloads) | [720](docs/Preview-v5-en.md#model-list) |
| DT5730, N6730, V1730 | [v5 preview](#downloads) | [730](docs/Preview-v5-en.md#model-list) |
| V1742, VX1742, V1742B | [v5 preview](#downloads) | [742](docs/Preview-v5-en.md#model-list) |

[Full v5 model list and channel counts](docs/Preview-v5-en.md#model-list) · [USB, VME and optical connections](docs/Preview-v5-en.md#choose-a-connection-and-driver)

**Experimental** · For N6742, N6742B or DT5742B on USB, try the DT5742 / N6742 workspace in v4.0.5. Verify readout with a known signal before use. N6742 and N6742B need live testing in both versions.

## Downloads

**DT5751** · All three versions keep [recording controls](docs/Manual-en.md#5-record-repeat-and-replay) below the waveform and check coincidence registers on Apply and Start. [Review the setup and CH1/CH2 bench test](docs/Manual-en.md#4-set-up-dt5751-hardware-coincidence)

| Windows x64 | [Stable v4.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.5) | [v5 Preview 7](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.7) |
| --- | --- | --- |
| 10 / 11 | [Installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_v4.0.5.exe) | [Installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.7.exe) |
| 7 SP1 | [Win7 installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.5.exe) | [Win7 installer](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_Win7_x64_v5.0.0-preview.7.exe) |
| 10 / 11 portable | [ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Portable_v4.0.5.zip) | — |

**[Classic v3.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v3.0.5)** · Keep the v3 interface for DT5751 or DT5742. [Windows 10/11](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Setup_v3.0.5.exe) · [Win7 SP1](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Setup_Win7_x64_v3.0.5.exe) · [Portable ZIP](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/CAEN_Digitizer_Readout_Portable_Win10-11_x64_v3.0.5.zip) · [Manual](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/Manual-en.pdf)

**Preview 7** · [Detection timeout and retry](docs/Preview-v5-en.md#detection-timeout) · [V1751C setup and delay compensation](docs/Preview-v5-en.md#delay-compensation) · [Four TTL profiles](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/V1751C_TTL_AutoDelay_Profiles_v5.0.0-preview.7.zip)

**Before installing** · Stop recording, close the GUI and back up profiles. The preview updates the existing installation. Windows 7 requires a compatible driver in advance.

<details>
<summary><strong>Drivers, optional plugin and portable ZIP</strong></summary>

- The **Windows 10/11 installer** includes the shared USB driver. In v5 select only the connections you use. To add USB later, open **Connections & drivers → Install / repair USB**. A4818 and V4718 need a [separate current SDK](docs/Preview-v5-en.md#choose-a-connection-and-driver).
- **Windows 7 SP1** needs a [compatible preinstalled driver](docs/Manual-en.md#windows-7-sp1-x64). Native Windows 7 installation and acquisition remain unverified.
- **Portable ZIP** needs the CAEN USB driver and VC++ runtimes. Extract the whole archive and run `CAEN_Readout.exe`. For the light yield plugin on DT5751 or DT5720B, use the installer and select **Full** or the plugin component.

</details>

<details>
<summary><strong>Verify a download or find an older version</strong></summary>

Compare the installer’s SHA-256 with the matching list. In PowerShell, run `Get-FileHash -Algorithm SHA256` followed by the downloaded file path.

[Stable checksums](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/SHA256SUMS.txt) · [Classic checksums](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v3.0.5/SHA256SUMS.txt) · [Preview checksums](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/SHA256SUMS.txt) · [DT5751 Win7 v2.1.20](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v2.1.20) · [All releases](https://github.com/jack595/CAEN-Digitizer-GUI/releases)

</details>

## Quick start

1. Check the firmware and **install** the matching package above. Close WaveDump and other applications using the board.
2. **Connect the board** using index 0 for the first USB device. In v3 and v4, select the model and connect. In v5 choose **Detect digitizer**, check the serial number, then **Connect & open**.
3. Leave recording off, enable the inputs or groups and select software triggering. Apply settings, start monitoring and send a software trigger. **Check the waveform** and make sure the event count increases.
4. Stop monitoring, select a parent folder and enable recording. **Record a short run**, stop and replay the folder to check traces and timestamps.

## Explore the controls

Open a screenshot to see the controls at full size. All examples use simulated data.

| [Trigger and coincidence](docs/Manual-en.md#4-set-up-dt5751-hardware-coincidence) | [PSD and TTR](docs/Manual-en.md#dt5742--charge-spectra-and-psdttr) |
| :---: | :---: |
| ![DT5751 coincidence settings](docs/images/trigger-en.png) | ![Charge spectrum with a Gaussian fit](docs/images/742-psd-en.png) |
| DT5751 · Any two of three inputs | DT5742 · Charge spectrum |
| [**Timing**](docs/Manual-en.md#dt5742--timing-histogram-and-gaussian-fit) | [**Light yield**](docs/Manual-en.md#8-compare-light-yield-offline) |
| ![Time difference and Gaussian fit](docs/images/742-timing-en.png) | ![Light yield plugin comparing two fitted spectra](docs/images/fits-en.png) |
| DT5742 · Time difference B − A | DT5751 / DT5720B · Optional plugin |

## User guides

**[Stable manual](docs/Manual-en.md)** · [English PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/Manual-en.pdf) · [中文 PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/Manual-zh.pdf) · **[v5 connection guide](docs/Preview-v5-en.md)** · [v5 quick start](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/V5-GUIDE.txt)

- **DT5751 and DT5720B** · [Relative thresholds](docs/Manual-en.md#3-set-the-baseline-and-trigger-threshold) · [DT5720B time over threshold](docs/Manual-en.md#dt5720b--trigger-mode-and-time-over-threshold) · [PSD gates](docs/Manual-en.md#6-analyze-pulses-with-psdttr) · [Counter](docs/Manual-en.md#10-counter) · [Occupancy](docs/Manual-en.md#7-monitor-occupancy) · [Cycles and replay](docs/Manual-en.md#5-record-repeat-and-replay)
- **DT5730S** · [Baselines and coincidence](docs/Manual-en.md#dt5730s--baseline-and-coincidence) · [CH0 + CH2 example, 96 ns](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/DT5730S_CH0_CH2_96ns.json) · [ADC status and recovery](docs/DT5730S.md#adc-status-and-recovery)
- **DT5742** · [Self-trigger and software coincidence](docs/Manual-en.md#dt5742--self-trigger-and-software-coincidence) · [Mean traces](docs/Manual-en.md#dt5742--mean-traces) · [Save selected channels](docs/Manual-en.md#dt5742--files-and-cycles) · [Replay and diagnostics](docs/Manual-en.md#dt5742--replay-and-diagnostics)
- **DT5751 files** · [Convert BIN and DAT to ROOT](docs/Manual-en.md#9-convert-recorded-waveforms-to-root) · [External converter](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

<details>
<summary><strong>Connection failed, no events or no waveform?</strong></summary>

- If **connection fails**, check power, the USB driver, the selected model and the link. Close other readout programs. For v5, [check the controller, node and VME address](docs/Preview-v5-en.md#choose-a-connection-and-driver).
- If **no events arrive**, start monitoring before sending a software trigger. If the counter moves but the plot is blank, check both the acquisition mask and the visible channels.
- If **ADC protection** activates on a DT5730S, check [temperature and ADC status](docs/DT5730S.md#adc-status-and-recovery) before attempting recovery.

</details>

[Back to model selection](#choose-by-model) · [Report a problem](https://github.com/jack595/CAEN-Digitizer-GUI/issues)

© 2026 Xiaojie Luo and ChatGPT · Independently developed software. Unaffiliated with CAEN S.p.A.
