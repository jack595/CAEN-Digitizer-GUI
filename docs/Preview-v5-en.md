# CAEN Digitizer GUI v5 · Connection guide

[Home](../README.md) · [Model list](#model-list) · [Connection](#choose-a-connection-and-driver) · [简体中文](Preview-v5-zh.md) · [Preview 7 release](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v5.0.0-preview.7) · [Stable v4.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/tag/v4.0.5)

Use this preview to try a new board layout or connection. **The installer updates the existing GUI.** Stop recording, close the application and back up profiles first. For a production run, keep the version you have validated with your own hardware.

[Windows 10/11 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_x64_v5.0.0-preview.7.exe) · [Windows 7 SP1 x64](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/CAEN_Digitizer_GUI_Setup_Win7_x64_v5.0.0-preview.7.exe) · [SHA-256 checksums](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/SHA256SUMS.txt) · [User manual](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/Manual-en.pdf)

**DT5751** · All three versions check the trigger registers when applying coincidence settings and before starting. [Review the setup and CH1/CH2 bench test](Manual-en.md#4-set-up-dt5751-hardware-coincidence)

## Detect a board or open a recording

![Launcher showing USB Link 0, board detection and manual family selection](images/v5-launcher-en.png)

1. Use **standard Waveform Recording firmware (WaveDump)**. The GUI does not support CoMPASS DPP firmware. Close any other acquisition program using the device.
2. Select the connection in the blue panel. For the first desktop or NIM board on direct USB, try **Link 0** with **Current SDK** cleared.
3. Click **Detect digitizer**. Check the model, channel count, serial number and firmware. Choose **Connect & open**. Use **Save connection** to reuse the link settings later. Work with one digitizer at a time.
4. Start with a short software-triggered run. Verify channel mapping with a known pulse, then record a short sample and replay it before taking data.
5. For **offline playback**, choose the family and model manually. Match the original channel count and DES mode. Keep the complete recording folder with its metadata, event indexes and calibration tables.

### Detection timeout

**Detect digitizer** starts a five-second countdown. Select **Cancel detection** at any time. If detection times out, your entries remain available for editing and you can still work offline.

1. Check crate and board power, the USB cable and whether another program is using the device.
2. For a V1718, verify the bridge USB link and the **digitizer’s VME base address**. The bridge dials marked 00 do not identify the digitizer address.
3. Wait for Windows to release the previous connection, then choose **Retry for 15 s**. If it still times out, open **Connections & drivers** and check the connection type. Detection leaves acquisition settings unchanged.

## Choose a connection and driver

| Link | Launcher settings and drivers |
| --- | --- |
| USB desktop / NIM | USB link number.<br>Shared USB driver. |
| USB → V1718 / V3718 | USB link and hexadecimal VME base address.<br>Shared USB driver. |
| PCIe A3818 / A5818 → CONET | Controller link and optical node.<br>Matching PCIe driver. |
| A4818 → CONET | Adapter serial number and optical node.<br>Shared USB driver and current SDK. |
| USB → V4718 → VME | Adapter serial number and VME base address.<br>Vendor driver and current SDK. |

For a CONET connection through a VME bridge, select the bridge route and enter the board’s VME base address. The launcher expects a nonzero hexadecimal address aligned to 64 KiB. Connect directly to a digitizer without a base address.

**Windows 10/11.** Select the connections you need during setup. The USB options share one package. You can clear all driver options for offline use. If the USB driver is missing later, open **Connections & drivers → Scan devices → Install / repair USB**. Check the driver details before accepting elevation. A missing device can also indicate a cable, power or address problem.

**PCIe and current SDK.** The driver assistant links to the vendor pages. If a download requires sign-in, use the browser and import the extracted x64 INF. Direct ZIP downloads require an official CAEN HTTPS URL and a trusted SHA-256 value. For A4818 and V4718, supply a matched Windows x64 set of CAENDigitizer 2.x (2.17 or later), CAENComm 1.x (1.7 or later), CAENVMELib 4.x and their dependencies in `caen-current-x64` beside the program. Keep the bundled `caen-x64` folder intact.

**Windows 7 SP1 x64.** Install a compatible CAEN driver in advance. Verify controller and SDK compatibility with the vendor. The Windows 7 package does not install the USB driver.

## Model list

The table lists the layouts available in Preview 7. Match both the model and physical channel count. **All new board and connection combinations are experimental.** Check your setup with a known signal before recording. For direct USB on DT5751, four-channel DT5720B, DT5730S or DT5742, start with [stable v4.0.5](../README.md#downloads). N6742 and N6742B are experimental in both versions.

| Family | Inputs | Model shown in the launcher |
| --- | --- | --- |
| 751 | 4 | DT5751, N6751 |
| 751 | 8 | V1751, VX1751, V1751C, VX1751C |
| 720 | 2 | DT5720, DT5720B, DT5720C, DT5720D, N6720, N6720C, N6720D |
| 720 | 4 | DT5720, DT5720B, N6720, N6720B |
| 720 | 8 | V1720, VX1720 |
| 730 | 8 | DT5730, DT5730S, N6730, N6730S |
| 730 | 8 / 16 | V1730, V1730S, VX1730, VX1730S |
| 742 | 16 | DT5742, DT5742B, N6742, N6742B |
| 742 | 32 | V1742, V1742B, VX1742, VX1742B |

Desktop and NIM boards can use direct USB. For V and VX boards, select the appropriate VME bridge or optical route. [Check drivers and address settings](#choose-a-connection-and-driver).

## Match the workspace to the board

| Family | Notes |
| --- | --- |
| 751 | 1 GS/s. DES uses 2 or 4 odd-numbered inputs at 2 GS/s. |
| 720 | 250 MS/s. Time over threshold is adjustable in 16 ns steps. |
| 730 | 500 MS/s. Hardware combines adjacent channels in pairs. Software filtering offers more coincidence choices. |
| 742 | Select acquisition groups of eight separately from visible and saved channels. |

For example, select **751** for a DT5751, N6751 or V1751. For DES, stop acquisition and return to the launcher. Check the board manual and disconnect even-numbered inputs before applying DES. ADC calibration runs on apply. The sample interval is 0.5 ns. The trigger time tag keeps its own clock. Hardware coincidence availability also depends on firmware.

![Offline V1742 workspace with CH0 through CH31, four acquisition groups and channel saving controls](images/v5-v1742-en.png)

The V1742 example is offline. The top channel buttons control visibility, the right-hand groups control acquisition, and **Save channels** controls per-channel files. **BIN.GZ · groups** keeps complete groups. On the 32-channel layout, TR0 and TR1 are independent. Use global software or external triggers for timing and coincidence across halves.

## Delay compensation

For V1751C through a V1718, choose USB → V1718 and try Link 0 for the first bridge. If the **digitizer** switches read `4321`, enter `43210000` as the VME base. The V1718 bridge switch value `00` is a separate setting.

[Download four V1751C TTL profiles](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v5.0.0-preview.7/V1751C_TTL_AutoDelay_Profiles_v5.0.0-preview.7.zip). Extract the ZIP and load a JSON file matching your sampling rate. The profiles monitor CH1 and CH3 with approximately 20 µs per record and recording off. Disconnect CH0, CH2, CH4 and CH6 before applying 2 GS/s DES. Check levels, baselines and wiring before applying a profile.

1. In the 751 or 720 workspace, select **External trigger train** under **Settings → Trigger & sampling**. Match the TRG IN level to the source.
2. To capture at 5 and 10 ms after each external trigger, set two extra pulses and **5000 µs** spacing. For 5 ms only, choose one extra pulse. There are gaps between records.
3. Select **Delay compensation → Automatic**, apply and start monitoring. Each run learns from 30 complete trains by default, about 3 seconds at 10 Hz, then updates continuously. Manual mode advances each deadline by the same amount. Older profiles default to Off.
4. To record, choose a parent folder and enable recording. Run totals and recordings include calibration. Per-step means, standard deviations and pass rates use matched data after calibration. Compensation adds `advance_us`, `scheduled_us` and `phase` to the pair index. Tolerance uses the original targets. Analyze `actual_us` because random jitter remains.

## Verification status

Preview 7 passed 201 Windows offline tests, including simulated driver hangs, cancellation, unexpected exits and retries. Timeout with an empty V1718 bridge and detection after reconnecting the V1751 still need a bench test.

The four workspaces were opened on Windows. Automated checks covered 11 simulated configurations including 751 DES and higher channel numbers. Earlier V1751C and V1718 tests covered TTL input at 1 and 2 GS/s. With compensation off, replaying 870 recorded events reproduced the original pair tables. Automatic compensation passed offline simulation. **Live compensation accuracy and native Windows 7 installation still need testing.** The [earlier manual](Manual-en.md) covers the existing acquisition and analysis workflows.

↑ [Model list](#model-list) · [Home](../README.md)
