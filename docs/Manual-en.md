# CAEN Digitizer Readout 4.0.5

[Home](../README.md)　·　[简体中文](Manual-zh.md)　·　[PDF](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/Manual-en.pdf)　·　[v5 connection guide](Preview-v5-en.md)

## Contents

Select a board to jump to its controls. Use the v5 guide for the family launcher and VME connections.

**Install**　[Windows 7 SP1 x64](#windows-7-sp1-x64) · [Windows 10/11 x64](#windows-1011-x64)

**DT5720B**　[First acquisition](#dt5720b--first-acquisition) · [Trigger mode and time over threshold](#dt5720b--trigger-mode-and-time-over-threshold)

**DT5730S**　[Read the waveform in mV](#dt5730s--read-the-waveform-in-mv) · [Baseline and coincidence](#dt5730s--baseline-and-coincidence)

**DT5742 / N6742**　[N6742](#n6742--n6742b) · [Your first waveform](#dt5742--your-first-waveform) · [Baseline, thresholds and clipping](#dt5742--baseline-thresholds-and-clipping) · [Self trigger and software coincidence](#dt5742--self-trigger-and-software-coincidence) · [Timing histogram and Gaussian fit](#dt5742--timing-histogram-and-gaussian-fit) · [Coincidence matrix](#dt5742--coincidence-matrix) · [Occupancy](#dt5742--occupancy) · [Charge spectra and PSD/TTR](#dt5742--charge-spectra-and-psdttr) · [Mean traces](#dt5742--mean-traces) · [Waveform counter](#dt5742--waveform-counter) · [Files and cycles](#dt5742--files-and-cycles) · [Replay and diagnostics](#dt5742--replay-and-diagnostics)

**DT5751**　[Install and connect](#dt5751--1-install-and-connect) · [Read your first waveform](#2-read-your-first-waveform) · [Set the baseline and trigger threshold](#3-set-the-baseline-and-trigger-threshold) · [Set up DT5751 hardware coincidence](#4-set-up-dt5751-hardware-coincidence) · [Record, repeat and replay](#5-record-repeat-and-replay) · [Analyze pulses with PSD/TTR](#6-analyze-pulses-with-psdttr) · [Monitor occupancy](#7-monitor-occupancy) · [Compare light yield offline](#8-compare-light-yield-offline) · [Convert recorded waveforms to ROOT](#9-convert-recorded-waveforms-to-root) · [Counter](#10-counter)

[DT5730S diagnostics](DT5730S.md#adc-status-and-recovery) · [DT5751 conversion tools](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

---

DT5751 + DT5720B + DT5730S + DT5742 / N6742 · © 2026 Xiaojie Luo and ChatGPT

Stop acquisition and close older copies before upgrading. After the runtime check succeeds, Setup removes recognized v2 and v3 installations, including previews. Keep a backup of your profiles. Recordings, settings and shared drivers are preserved.

### N6742 / N6742B

**Experimental support** · Choose **DT5742 / N6742** at startup. If the DT5751 page reports an unsupported N6742, return to model selection. Close WaveDump, connect USB 0 and check the model and serial number. Start with Software, 1 GS/s, 1024 samples and both groups. Select visible channels, start monitoring and send a trigger. Check counts and traces, then record and replay a short run. The DT5742.json filename stays unchanged. Its model field identifies the board. N6742 readout, corrections, self trigger and timing still need hardware validation.

## Windows 7 SP1 x64

**[Windows 7 SP1 x64 · v4.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_Win7_x64_v4.0.5.exe)** · [SHA-256 · Win7](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/SHA256SUMS-Win7.txt)

**Win7 compatibility candidate for DT5751, DT5720B, DT5730S and DT5742 / N6742.** Requires a working CAEN USB driver. Setup leaves USB drivers unchanged. Native Win7 acquisition is pending verification.

1. Verify readout on the target PC in WaveDump, then close it. Do not install the Windows 10 USB driver on Windows 7.
2. Check for vendor OpenGL graphics drivers and KB2533623 or a superseding update supporting secure DLL loading. Run the Win7 installer as administrator. Standard includes the app, CAEN x64 DLLs, VC++ 2010 x64 and both PDFs. Full adds the optional DT5751 / DT5720B light-yield plugin requiring a modern JavaScript browser.
3. Start CAEN Digitizer GUI. Select the model and connect USB 0. Enable inputs or groups, select Software, start monitoring and send one trigger. Verify the event count and waveform. Record briefly, stop and replay. Check triggering, analysis and cycle recording before measurements.
4. The installer self-check confirms DLL loading only. Check driver, model and competing applications if connection fails. Check graphics drivers for a blank display. Automatic USB driver installation in the PDFs applies only to Windows 10/11.

## Windows 10/11 x64

**[Download the Windows 10/11 x64 installer · v4.0.5](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/CAEN_Digitizer_Readout_Setup_v4.0.5.exe)**

Run setup as administrator on Windows 10/11 x64. CAEN USB 1.2.3.20 and runtimes are included. You can connect later. Full adds DT5751 / DT5720B light yield.

**Use WaveDump waveform recording firmware. CoMPASS DPP firmware is incompatible. Setup does not flash the board.**

Power the board and connect directly over USB. Look for CAEN Desktop Waveform Digitizers Carrier in Device Manager. If absent check power, cable and the Windows setupapi.dev.log, then rerun setup. Close other readers including WaveDump. Select the model at startup, connect and verify the serial number.

The DT5751 section includes hardware coincidence, counting, light yield and ROOT conversion. Screenshots use demo data.

[DT5742](https://caen.it/products/dt5742/) · [DT5751](https://caen.it/products/dt5751/)

↑ [Contents](#contents) · [Home](../README.md)

## DT5720B · First acquisition

**Upgrade to v4.0.5** Stop acquisition and exit older copies. After the runtime self-check, Setup removes recognized older releases and previews. Your recordings, preferences and shared drivers remain. If cleanup is incomplete, close the previous version and retry or remove it through Programs and Features. Choose Full for the optional light yield plugin.

**Connect** Select DT5720B and connect USB 0 with WaveDump waveform recording firmware. Verify the serial number. The four 12-bit channels sample every 4 ns at 250 MS/s. Start with 1024 samples, 50% post-trigger and software triggers only. Apply settings, start monitoring and trigger manually or automatically at 10 Hz.

**Set thresholds** Stop acquisition. Set a target baseline such as 2048 ADC or enter a manual DAC code. Polarity is shared. For negative pulses, a relative threshold of 100 at a measured baseline of 2048 gives 1948 ADC. Start with zero for time over threshold. Each step adds 16 ns.

**Coincidence and counting** Select CH0, CH1 and CH2, at least 2 and 64 ns to accept any pair. Verify waveforms before counting. Counter uses short event headers without saving traces. Register readback has been checked. Validate coincidence efficiency and rate limits using your signal source.

**Long records and trigger trains** Standard mode supports up to 1048576 samples, about 4.194 ms. Reduce rate for longer records. USB throughput depends on channel count. For trigger trains enable external and software triggers only. A 50 µs record uses 12500 samples. Use actual intervals in trigger_pairs.csv. Online analysis uses the first event of each train.

**Recording and analysis** Select a parent folder, enable recording and optionally set cycle duration, sleep and repetitions. Keep capture.json with events.x720.bin.gz or channel DAT/TXT files. Replay in the same workspace. For PSD, occupancy and light yield use gates in ns, preferably multiples of 4. Integrals use ADC·ns. Calibrate models separately. The DT5751 ROOT converter cannot read x720 records.

## DT5720B · Trigger mode and time over threshold

![Simulated settings. At least two of CH0, CH1 and CH2 must cross within 64 ns.](images/dt5720b-trigger-en.png)

Select one Trigger mode in Settings. Software trigger allows manual and automatic pulses. External uses TRG-IN with NIM or TTL levels. External trigger train adds timed software pulses after TRG-IN. Legacy combinations are retained until you select and apply a new mode.

For Self-trigger or Coincidence, enable sources in the channel table. Check polarity, relative thresholds and baselines. Coincidence also needs a minimum number of channels and a window.

Time over threshold is the minimum continuous time past the threshold for each channel. Enter ns directly. Zero skips the duration filter. Use ↑ / ↓ for 16 ns steps. A legacy value of 2 displays as 32 ns. Counter shares these values.

For DT5751, set Trigger logic to Coincidence to reveal Coincidence level. Enable at least two trigger sources, select the minimum or All and apply the configuration.

↑ [Contents](#contents) · [Home](../README.md)

## DT5730S · Read the waveform in mV

![Live acquisition with simulated pulses](images/dt5730s-live-en.png)

Simulated pulses at 2 Vpp. Short dashes show the baseline and long dashes show the trigger level.

**First trace** Close other readers, choose DT5730S, connect USB 0 and check the serial number and ADC status. Use waveform recording firmware. In Settings choose Software Trigger, 1000 samples and 50% post-trigger. At 500 MS/s this covers 2 µs. Click Apply & calibrate. Keep recording off, enable automatic software triggers at 10 Hz and start monitoring.

**Read the scale** Each channel uses its own range. Zero marks the bottom of the range. A 50% baseline gives about 1000 mV at 2 Vpp or 250 mV at 0.5 Vpp. Measure pulse height from the baseline. A connector DC measurement needs a separate reference.

**Inspect** Drag a rectangle with the right button. Scroll to zoom time or hold Shift to zoom voltage. Double-click to reset. Freeze pauses the display while recording continues.

**Record** Stop, select a parent folder, turn recording on and start recording. Keep the run metadata with the raw ADC data. For older replays, supply the original range if prompted.

## DT5730S · Baseline and coincidence

![Channel settings and hardware coincidence](images/dt5730s-settings-en.png)

Simulated example with positive pulses. CH0 uses 100 mV and CH2 uses 80 mV.

**Range** New settings use 2 Vpp and Target 50%. Older profiles retain their values. Select Reset to 2 Vpp · Target 50% to change the range and baseline targets. Use Device Range reads the range for each input.

**Threshold** Choose the common pulse polarity. Enter a positive amplitude relative to the measured baseline. Apply & calibrate. Check the rounded trigger level. A rising 100 mV threshold at 1000 mV gives about 1100 mV.

**Hardware Coincidence** Enable Self-Trigger for CH0 and CH2. Require 2 channels in 96 ns. For multiple required channels use one source per pair (0/1, 2/3, 4/5, 6/7). The supplied CH0/CH2 profile keeps existing baselines and uses about 183.1 mV on both channels. Adjust for your signals.

**Self-Trigger + Software Filter** Use this for combinations including adjacent sources. Capture all crossings in one record. Compare hardware and accepted counts. Check for USB losses before interpreting rates.

[DT5730S guide and ADC status](DT5730S.md) · [CH0 and CH2 example](https://github.com/jack595/CAEN-Digitizer-GUI/releases/download/v4.0.5/DT5730S_CH0_CH2_96ns.json)

The new DT5730S voltage display and baseline calibration need live verification. DT5720B external pulse tests are pending.

↑ [Contents](#contents) · [Home](../README.md)

## DT5742 · Your first waveform

![DT5742 wave](images/742-wave-en.png)

On Live acquisition, use Device to connect and Acquisition controls to start. In a small window, open Run options for Quick settings and Recording. Waveform checkboxes control visibility. Select saved channels separately under Recording.

Open DT5742 / N6742, connect USB 0 and verify the model. Group 0 covers CH0–7 and group 1 covers CH8–15. For a first check enable both groups, 1 GS/s, 1024 samples and Software. Select visible channels, turn recording off, start monitoring and send a software trigger or enable periodic requests at 10 Hz. A baseline and advancing event count confirm readout.

Choose 5, 2.5 or 1 GS/s, or 750 MS/s where supported. The available lengths are 136, 256, 520 and 1024 samples. Divide length by rate for duration. At 1024 samples this gives 204.8 ns at 5 GS/s or 1024 ns at 1 GS/s. Right-drag to zoom, left-drag to pan and double-click to reset. Use F11 in the detached waveform window. Freeze holds only the display.

## DT5742 · Baseline, thresholds and clipping

![DT5742 offset](images/742-offset-en.png)

Stop acquisition and set each polarity. In Baseline & Offset choose Keep current, Target ADC or Manual DAC in the Channel baselines table. Start near 1024 ADC for positive pulses or 3072 for negative pulses. Use Apply and calibrate in the Calibration panel. Measure only preserves offsets. Reapply targets after reconnecting.

Wave ADC is the corrected trace baseline. HW ADC is the discriminator baseline. Enter a positive threshold above noise and below pulse height. Add it to the baseline for positive pulses or subtract it for negative pulses. Raw samples at 0 or 4095 flag the event once per channel. Stop and lower the baseline for upper clipping or raise it for lower clipping.

## DT5742 · Self trigger and software coincidence

![DT5742 trigger](images/742-trigger-en.png)

Check the current mode and sources in the blue Trigger presets panel. Adjust Trigger position in purple and the Software AND window in amber. In the green Channel triggers table, Self-trigger selects hardware sources and Software AND selects channels checked after acquisition. The group buttons only change which rows you see.

In Trigger settings → Trigger position, turn off Auto to edit the post-trigger percentage or time from the start. Readback tolerance defaults to ±5 percentage points. It changes the accepted difference only. The board readback determines the position and baseline checks still apply.

Choose Self trigger, 1 GS/s and 1024 samples with both groups enabled. Hardware OR sources share polarity. For positive CH1 and CH9 pulses start with CH1 alone as the source, set both positive and calibrate. Try 150 ADC only if both pulses comfortably exceed it. Compatible boards also support self triggering at 750 MS/s. Use TRG-IN for external triggers or TR0 for fast triggering with optional trigger traces.

Enable Software AND and choose 2–16 members. At least one crossing from each must fit in one inclusive window. Turn Save matches only off for diagnosis. At about 70 ns crossing separation with zero corrections, expect rejection at 64 ns and acceptance at 128 ns. Compare matches to acquired events. Show matches only affects the display.

## DT5742 · Timing histogram and Gaussian fit

![DT5742 timing](images/742-timing-en.png)

Choose reference A and test B in Channel pair. Use Timing method to set polarities, thresholds and delays. Use Results to change the view or inspect earlier segments.

Enable Timing. Choose blue A = CH1 and orange B = CH9. Select Both +, 20 ADC on each, zero delays and CFD 50%. Check that the first 20 ns contain a flat baseline. Start monitoring. A B pulse arriving 70 ns later peaks near +70 ns. Swap A/B to reverse the sign.

Corrected Δt = (tB − delayB) − (tA − delayA). Set B delay to 70 ns to center this peak near zero. Timing is independent of AND. Use Windows & fit to set gates, binning and fit limits. Read μ as peak location and σ as the spread of differences. Inspect χ²/ndf and the fit interval. Apply & start segment keeps earlier results during recording. Export CSV after stopping.

## DT5742 · Coincidence matrix

![DT5742 matrix](images/742-matrix-en.png)

Enable the matrix and check the analysis thresholds and coincidence window. Rows are references i and columns are measurements j. P(j∣i) divides coincidences by valid times on i, so reversing direction may change the denominator. The matrix uses one selected time per channel. Software AND considers multiple crossings. Click a cell while stopped to choose a Timing pair.

↑ [Contents](#contents) · [Home](../README.md)

## DT5742 · Occupancy

![DT5742 occ](images/742-occ-en.png)

Set the absolute baseline and signal gates, polarity and relative threshold. Signal end zero extends to record end. Occupancy divides valid traces crossing at least once by all valid traces. Select a channel to inspect its trend. Trigger selection biases the sample. Use an independent trigger for random occupancy.

## DT5742 · Charge spectra and PSD/TTR

![DT5742 psd](images/742-psd-en.png)

Enable Analysis and select a channel. Enter start and end times in Integration windows. Gaussian fit has separate Total and Tail ranges. Set both endpoints to zero for automatic selection. Stop acquisition to export CSV from Results.

Enable analysis and select a channel. Baseline and search windows start from the waveform origin. Total and Tail gates are relative to the peak in ns. Keep Tail inside Total. The integral is the polarity-corrected baseline-subtracted ADC sum times sample spacing. TTR = Tail / Total requires positive Total. Inspect the 2D distribution. Shorten gates or adjust trigger placement if the integral extends beyond the record.

## DT5742 · Mean traces

![DT5742 avg](images/742-avg-en.png)

Choose a channel and align to CFD for pulse shape comparisons. A rolling length of zero selects cumulative averaging. Area normalization uses the full mean trace. Shading shows the standard error of the mean. Samples outside the aligned record are zero-filled. PSD and Average follow the save filter by default. Other modules initially use all acquired events.

## DT5742 · Waveform counter

![DT5742 rates](images/742-rates-en.png)

Enable counting, choose channels and gates and start monitoring. OR uses selected members. For AND configure Software AND on the trigger page first. Timed stop applies to a single run. The observed rate includes dead time. DT5751 MHz counter results do not apply here.

## DT5742 · Files and cycles

![DT5742 cycles](images/742-cycles-en.png)

**DT5742 / N6742** · Choose **DAT.GZ**, then **Save channels → Clear** and select CH1 and CH9, or click **Copy visible**. Each saved channel gets one losslessly compressed DAT file. Replay or export TXT/CSV directly. BIN.GZ retains complete acquisition groups.

Pick a writable parent folder, enable Record data and start recording. DAT, DAT.GZ and TXT save selected channels as calibrated floating-point ADC values independently of visibility. TXT uses seven header lines per event and one sample per line. Multiply the zero-based index by the sample interval in ns. BIN.GZ preserves raw events and calibration tables. Analysis only requires an enabled module and saves no waveforms.

Set cycle duration, sleep and count. Defaults are ten minutes and zero sleep. Count zero runs until stopped. Each cycle closes before the next. Copy whole folders including DT5742.json, event_index.csv and calibration files. Review timing_segments.csv per run and cycle_timing.csv per batch.

## DT5742 · Replay and diagnostics

![DT5742 offline](images/742-offline-en.png)

After stopping, open a complete run folder to browse or repeat analysis. Discarded waveforms cannot be restored. Header time tags may repeat. Check both group tags. A recording.inprogress marker indicates a potentially incomplete recording.

If no events arrive, try Software first and check groups and sources. For an empty histogram check A/B validity, polarity, gates, thresholds, filters and overflow. For a full queue lower the rate or save fewer channels. Replay of 1,352 CH1/CH9 events gave a mean near 70.31 ns. Verify short records, fast triggers and sustained throughput on the target system.

↑ [Contents](#contents) · [Home](../README.md)

## DT5751 · 1. Install and connect

Use a four-input CAEN DT5751 in normal 1 GS/s waveform mode with **D-WAVE (Waveform Recording) firmware**, the firmware used by WaveDump. CoMPASS DPP firmware, including DPP-PSD, is incompatible. This application computes PSD on the PC from recorded samples. Check the board information in the vendor tool if the installed firmware is unknown. The installer sets up the PC; it does not flash the board.

1. Choose DT5751 in the launcher.
2. For the optional browser analysis, select **Full** or tick **Light yield offline analysis** during installation. Use a modern Edge or Chrome browser for the plugin.
3. Power the digitizer, connect it directly by USB and close WaveDump, CoMPASS or any other process holding the device. Open DT5751, select USB index 0 for the first board and click **Connect**. Confirm model, serial and ROC/AMC in the connection details.
4. Connect detector pulses to analog CH0–CH3. Check signal amplitude, polarity and termination against the specifications of your particular DT5751. TRG-IN is a separate external logic input.

## 2. Read your first waveform

1. While stopped, open **Settings → Trigger presets → Software trigger test**. Select the channels to acquire, use a short record (e.g. 1024 samples) and click **Apply configuration**.
2. In Live acquisition choose a **Parent folder**, leave **Record data** off and click **Start monitor**. If prompted for a folder, select a writable local directory. Monitor previews events in memory.
3. Click **Software trigger**. The event count should increase. Enable automatic software triggers at **10 Hz** to see repeated updates. Each trigger samples the input at that instant; a quiet input gives a baseline trace. A detector pulse needs a suitable self-trigger or timed input to appear consistently.
4. Right-drag a box to zoom, left-drag to pan and double-click to reset. **Open waveform window** detaches the plot. F11 toggles full screen. Stop acquisition before editing hardware settings.

![Four simulated channels in the live acquisition view.](images/acquisition-en.png)

Four simulated channels in the live acquisition view.

## 3. Set the baseline and trigger threshold

In Settings, **Acquire** selects the waveforms to read. **Trigger** selects the channels allowed to initiate an event. An acquired channel can be a passive observer. Each channel has its own relative threshold and baseline target in 10-bit ADC counts (0–1023). The hardware trigger polarity is shared by all four channels.

With the board stopped, choose **Positive · rising** or **Negative · falling** to match the input. Measure the baseline in a pulse-free interval. If the waveform needs more headroom, edit the target baseline and apply. Set the relative threshold above the noise excursions and below the pulse amplitude.

For a measured baseline of **600 ADC** and a relative setting of **100 ADC**, the absolute crossing is **700 ADC** for a positive pulse or **500 ADC** for a negative pulse. Apply measures the baseline and programs the resolved threshold. Check **Readback** before starting. A raw DAC value adjusts the analog offset and is not a measured ADC reading.

Editing a target ADC value enables automatic baseline control for that channel. Editing its raw DAC selects manual offset control for that channel. During calibration the application checks complete waveforms and retries an incomplete probe once. If calibration fails, check the channel, target and reported restoration status. Use **Copy diagnostic details** to retain the event length and executable version.

![Channel settings and board-wide trigger controls.](images/settings-en.png)

Channel settings and board-wide trigger controls.

## 4. Set up DT5751 hardware coincidence

Use standard WaveDump waveform firmware. Each trigger channel counts once per window. An amber warning means the firmware needs a bench check. Apply and Start both verify the trigger registers. A mismatch blocks acquisition.

The DT5751 now accepts version numbers with or without leading zeros. A recognized waveform version outside the reference combinations can be tested with a known signal. Check the selected sources, minimum and window. If a check fails, open **Device details**, copy the diagnostics and check the reported restoration status before retrying. The software does not update firmware.

1. Test each channel in **OR**. Check the baseline, relative threshold and rate. Set the shared polarity. Stop acquisition, turn off the external trigger train and choose **Settings → Trigger & sampling → Coincidence**.
2. Under **Channel inputs**, enable **Trigger** for each participant. This enables **Acquire** for that input. Other channels can be acquired with Trigger off. Plot visibility has no effect on triggering.
3. Choose the **Coincidence level** and a nominal **Coincidence window** of 8–120 ns in 8 ns steps. Check the blue summary, click **Apply configuration**, then start monitoring or recording. Coincidence disables manual, automatic software and external triggers.

![DT5751 two-of-three setup](images/trigger-en.png)

Simulated setup with a 64 ns window. CH3 is acquired for observation only.

| Trigger sources | Level | Accepted hits |
| --- | --- | --- |
| CH0, CH1, CH2 | At least 2 | Any pair or all three |
| CH0 through CH3 | At least 3 | Any three or all four |
| Any 2–4 channels | All | Every selected channel |

**DT5751 bench test with two positive pulses**

![CH2 crossed the threshold about 69 ns before CH1. Each channel triggered at 10 Hz on its own.](images/dt5751-coincidence.png)

CH2 crossed the threshold about 69 ns before CH1. Each channel triggered at 10 Hz on its own. On a DT5751 with ROC 4.16 / AMC 0.7, we selected CH1 and CH2 and required both channels. The 56 ns window gave 0 events in 3 s, 64 ns gave 13 in 4 s, 72 ns gave 30 in 3 s and 80 ns gave 60 in 6 s. Raising either threshold above its pulse eliminated coincidences. Choose a window from your measured crossing times and jitter. The 80 ns setting applies to this wiring.

### 4.1 Check the selection and saved records

**All** follows the number of selected channels and preserves older AND profiles. A numeric minimum stays fixed as you add channels. If too few remain, select more sources or lower the minimum. To resume single-channel triggering, select OR and re-enable any software or external sources you need.

**Live acquisition → Quick settings** also lets you edit the sources, minimum and window. On smaller displays open **Run options**. Starting with the last applied configuration uses the previous settings for that run.

Test one input, each pair and all three inputs. To check rejection, delay one input well beyond the nominal window plus pulse width and leave fewer than two crossings in the window. Compare actual threshold crossings. Pulse shapes and the board clock affect the boundary. The new 2-of-3, 2-of-4 and 3-of-4 combinations have been checked in software and await live pulse tests.

Each recording includes `capture.json`. A `coincidence_mask` of 7 selects CH0, CH1 and CH2. In this example `coincidence_participant_count` is 3 and `coincidence_level` is 2. The logic is `majority` for partial coincidence and `and` when every source is required. Waveform formats are unchanged.

### 4.2 External trigger train (experimental)

Select **OR** and enable **External trigger train** under **Trigger & sampling**. Match the TRG-IN level to the source. Sampling remains at 1 GS/s. For two records about 5 ms apart, set one extra pulse with 5,000 µs spacing. Start with a slow external source such as 1 Hz.

The **10 ms preset** requests eleven 50 µs segments at 1,000 µs intervals. The first and last triggers span 10 ms with about 550 µs of total sampled time. Signals in the gaps are lost. Shorten the record or reduce the count if the board has insufficient buffers.

USB latency and host scheduling affect the spacing. Keep `trigger_pairs.csv` and `capture.json` and match event counters and hardware time tags. Step 0 is the external trigger and is the only segment used by PSD and Occupancy. Expired slots may be skipped. Check measured delays, tolerance flags and missing segments before relying on these measurements.

↑ [Contents](#contents) · [Home](../README.md)

## 5. Record, repeat and replay

In **Live acquisition**, the file format and folder stay below the waveform. Small windows show them in one row, even with a firmware warning. Click **Browse** to choose a writable parent folder and **Save folder** to remember it.

![DT5751 file format, folder, Browse and Save folder controls in a small window](images/dt5751-recording-en.png)

*Offline example with simulated firmware revisions. Verify coincidence with known pulses after a successful register check.*

Turn **Record data** on. Choose **Compressed BIN** for compact raw events, **WaveDump DAT** for per-channel binary waveforms with headers, or **WaveDump TXT** for readable output. Start recording and stop normally to finalize the timestamped run and its capture manifest.

For a batch, enable **Cycle recording** in Settings. Set acquisition duration (default 10 min), sleep between cycles (default 0 min) and a finite cycle count or repeat until stopped. Select the parent directory and start the batch from Live acquisition. Each cycle receives its own directory. Preserve the entire batch, including metadata, when moving it for analysis.

While stopped, use **Save config / Load config** for reusable settings. After loading, review the folder and apply. If Start detects edits, choose whether to apply the draft or use the last applied settings. For replay open **Offline decoder**, select a completed run or a supported waveform file, step through events or convert the whole input to TXT in a new output folder.

## 6. Analyze pulses with PSD/TTR

Enable **PSD / TTR** explicitly. Analysis starts on subsequent events. In the analysis parameters select the channel, polarity and a pulse-free baseline gate. Baseline time is absolute from sample zero; Total and Tail times are relative to the pulse peak. Example gates in ns are baseline **[0,150)**, Total **[−20,200)** and Tail **[30,200)**. The right endpoint is excluded. Place the pulse far enough from both record edges and keep Tail inside Total. Apply to start a new analysis segment.

The software subtracts the baseline and orients the pulse before summing samples. Total and Tail are in ADC·ns; **TTR = Tail / Total** is dimensionless. Compare the integral spectrum, TTR distribution and TTR versus Total heatmap. Color represents events per bin in counts mode. For a Gaussian fit, select Total or Tail, check the fit interval around the peak, then inspect μ, σ and deviance per degree of freedom (D/ndf).

If plots stay empty, check acquisition events first, then PSD received, analyzed and rejected counts. A software trigger on a quiet baseline may be rejected by the amplitude cut. Inspect the event preview, time gates, polarity, saturation and histogram limits. Skipped events indicate analysis could not keep up. Recording writes histogram and fit CSVs by segment; enable cycle fit summaries to collect results across cycles.

![Per-channel analysis parameters in the PSD workspace.](images/psd-parameters-en.png)

Per-channel analysis parameters in the PSD workspace.

## 7. Monitor occupancy

Open **Occupancy** and enable it. For each monitored channel specify an absolute baseline window, an absolute signal window (ns from the first sample), and a signed threshold in ADC counts relative to that waveform’s mean baseline. A positive threshold detects an upward excursion; a negative one detects a downward excursion. A signal end of zero extends to the end of the record. Apply and clear counters before comparing samples.

Occupancy is the number of waveforms crossing the threshold in the signal window divided by the number counted for that channel. A waveform contributes at most once. Keep trigger selection, gates and threshold fixed when comparing detector states. A self-trigger on the monitored channel preferentially selects above-threshold pulses.

## 8. Compare light yield offline

Open **Plugins → Light yield**. Add a batch folder, individual measurement folders or supported files. Set a distinct tag for each sample, select the recorded channel, polarity, integration gates and Total or Tail. Use identical gates and acquisition conditions for a meaningful comparison. Select rows and click **Analyze selected measurements**.

Inspect the overlaid spectra and each sample’s Gaussian fit and data/fit ratio. Automatic fitting searches for the rightmost suitable peak. Click a peak-position point to review the spectrum, enter new fit bounds and apply the refit when background or inadequate statistics affect the interval. D/ndf and residuals help diagnose fit quality. Uncertainties on μ and σ are statistical for the chosen interval.

Inspect both the raw and unit-area mean waveforms aligned by constant-fraction timing. Use the first to compare amplitude and the second to compare shape. Mark a reference sample to highlight its point. Export the results table or full-precision CSV, print a PDF, or save interactive HTML. **About** opens the installed manual; standalone HTML links to the manual for its originating version.

![Two synthetic spectra fitted by the plugin.](images/fits-en.png)

Two synthetic spectra fitted by the plugin.

↑ [Contents](#contents) · [Home](../README.md)

## 9. Convert recorded waveforms to ROOT

Choose **Compressed BIN** when recording. After stopping the run, use **BinaryFileV2ToROOT** on Linux or WSL to write one run or cycle’s waveforms and trigger times to ROOT. [Converter repository](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile)

Install Conda first. Run the following setup once, then replace the paths on the last line with your recording and a new output filename.

```bash
git clone https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile.git dt5751-tools
cd dt5751-tools/cpp/dt5751_bin
CONDA_CHANNEL_PRIORITY=strict conda env create -f environment.yml
conda activate wavedump-binroot
make
make check
./BinaryFileV2ToROOT "/path/to/run/events.bin.gz" "/path/to/output.root"
```

The input can also be an uncompressed BIN file or its run directory. Keep the adjacent `capture.json` for timestamp-mode detection. Convert each cycle separately. Omitting the event limit checks the whole stream. Choose a fresh output filename.

Open the ROOT output and inspect the `WaveDump` tree. Each entry represents one event. `waveform_chN` contains the original ADC samples for physical channel N. `eventCounter` retains the board counter, `triggerTimeTag` is in hardware ticks and `triggerTime` is in microseconds. Compare `WaveDump->GetEntries()` with the recorded event count in the capture manifest.

For per-channel DAT, use the [WaveDump DAT converter](https://github.com/jack595/CAEN_DT5751_ReadoutIntoROOTFile/tree/HEAD/cpp/wavedump_dat) with an aligned channel directory and continuous counters. The legacy TXT reader expects a specific 1029-sample layout; use BIN for the workflow above.

[CAEN DT5751](https://caen.it/products/dt5751/) · [CAEN WaveDump](https://caen.it/products/wavedump/) · [D-WAVE](https://caen.it/products/d-wave/) · [CoMPASS](https://caen.it/product/compass/)

## 10. Counter

### Measure one channel

1. Stop waveform acquisition or cycle recording and wait for PSD processing to finish. Open **Counter** and click **Connect**, or use the existing connection.
2. For negative pulses on CH1, select CH1 alone, **OR**, and **Negative pulses**. Enter a positive relative threshold above the baseline noise and below the pulse amplitude. A baseline of 900 ADC and a relative threshold of 150 ADC give a falling-edge threshold of 750 ADC.
3. To keep the current offset, leave **Auto baseline** off. To set a target, enable it for the channel and enter the target ADC. Polarity applies to all four inputs. Each channel has its own threshold and baseline control. Counter and Settings share these edits.
4. Set **Duration** to 10 s (the default) and click **Start counting**. The software calibrates and applies the selected conditions. Read the average rate, trigger total and effective time. Click **Stop** to finish early. A normal stop restores the previous hardware configuration.
5. Click **Export CSV** after the run. The first section records conditions, requested and effective times, mean rate and validity. The second contains elapsed time, cumulative triggers and interval rate. Changing the editor after a run leaves its exported measurement snapshot intact.

![Single-channel counter controls and results with a simulated 1 MHz input.](images/counter-en.png)

### Compare OR and coincidence rates

Verify each channel on its own in OR. Check the desired inputs and select **Coincidence**, the minimum and the window. Two inputs with **All** reproduce the original AND measurement. Choose **At least 2** of three or **At least 3** of four to allow one input to miss.

![Counter set to accept at least two of three inputs, simulated device](images/and-en.png)

This example counts common triggers when at least two inputs cross threshold within 64 ns. Overlapping requests can merge. Compare OR, a numeric minimum and All over equal durations. The CSV includes the measured configuration's mask, participant count, minimum and window.

### Interpret the result

The counting loop transfers short events, reads the hardware counter and timestamp, and saves no waveforms. The first header establishes the reference. Average rate is the trigger increment divided by hardware time between the first and last valid headers. Effective time may differ slightly from the requested duration. **Readout details** shows how many headers reached the PC. The trigger total can be much larger.

A dash in the average-rate field means the software lacks a valid rate. For a single header, check the channels individually, the polarity and the coincidence window. A gap of **134.217728 ms** or more between accepted headers or host samples can make counter rollover ambiguous and invalidates the interval. Sparse inputs can reach this limit.

### Hardware measurements

These external pulser results were obtained with v2.1.19. At nominal 1 MHz with a −800 mV negative NIM input on CH1, the board counted 20,001,359 triggers in 20.001270672 s. At nominal 10 MHz it counted 200,032,307 in 20.003142384 s, about 10.000044 MHz.

For synchronous negative inputs on CH1 and CH3, both baselines were near 570 ADC. Relative thresholds of 124 and 123 ADC gave hardware thresholds near 446–447 ADC. CH1 alone, CH3 alone, OR and 64 ns AND each measured about 10.000044 MHz over 10 s. Inhibiting either channel suppressed continuing AND triggers after the initial reference header. OR retained about 10 MHz from the other channel. These tests cover synchronous inputs and threshold inhibition up to the highest tested input of 10 MHz.

Version 2.1.20 passed 110 automated tests, including short-read recovery on a 1029-sample calibration event and per-channel offset control. Field verification of the revised baseline procedure and installation and USB readout on a target Win7 PC remain pending.

↑ [Contents](#contents) · [Home](../README.md)
