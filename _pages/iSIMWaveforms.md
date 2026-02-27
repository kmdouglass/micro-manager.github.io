---
title: iSIMWaveforms
layout: page
---

<table>
<tr><td markdown="1">**Summary**</td><td markdown="1">NI-DAQ waveform generation adapter for iSIM (galvo, camera trigger, AOTF)</td></tr>
<tr><td markdown="1">**Author**</td><td markdown="1">Kyle M. Douglass</td></tr>
<tr><td markdown="1">**License**</td><td markdown="1">BSD</td></tr>
<tr><td markdown="1">**Platforms**</td><td markdown="1">Windows</td></tr>
<tr><td markdown="1">**Devices**</td><td markdown="1">iSIM Waveforms, iSIM Illumination Selector</td></tr>
<tr><td markdown="1">**Example Config File**</td><td markdown="1">None</td></tr>
</table>

## Overview

The iSIMWaveforms adapter wraps a physical camera and drives a National Instruments DAQ board to
generate synchronized analog waveforms for iSIM illumination and scanning. On each camera frame
trigger, the DAQ outputs:

- **Galvo Waveform** — a sawtooth scan waveform that drives the galvanometer mirror
- **Camera Trigger** — a TTL pulse to fire the physical camera
- **AOTF Blanking** — a blanking voltage that gates the AOTF during camera readout
- **AOTF MOD IN 1–4** — modulation voltages that control laser power for up to four colors

The adapter exposes two Micro-Manager devices:

- **iSIM Waveforms** (`MM::CameraDevice`) — acts as the camera seen by the acquisition engine;
  all snaps and live acquisitions are routed through it to the wrapped physical camera while the
  waveform output is automatically synchronized.
- **iSIM Illumination Selector** (`MM::StateDevice`) — a sequenceable state device used for
  multi-color interleaved MDA. Each state activates one AOTF MOD IN channel; the MDA engine
  hardware-sequences the states to alternate colors without software latency between frames.

For testing or development without hardware, device names `MockDev1` and `MockDev2` are always
available and route all DAQ calls to a logging-only mock backend.

## Prerequisites

### Hardware

- NI-DAQ card with at least 4 analog output channels and a counter output (example: **NI PCI-6733**,
  8 AO channels)
- Camera with a TTL trigger input and a frame-start fire output (example: **Photometrics Prime BSI**
  via PVCAM)
- Galvanometer mirror with an analog voltage input
- AOTF with blanking and modulation analog inputs

### Software

- NI-DAQmx driver (Windows only)
- Micro-Manager with the iSIMWaveforms adapter built or installed
- The iSIM Java plugin (optional, for waveform visualization and interactive alignment mode)

## Physical Wiring

The table below shows how semantic channels map to NI PCI-6733 analog output pins and downstream
hardware. Pin assignments are configured by property, so the physical wiring on your system may
differ.

| Semantic Channel | Example NI-DAQ Pin | Connected To |
|---|---|---|
| Galvo Waveform | `Dev1/ao0` | Galvo amplifier analog input |
| Camera Trigger | `Dev1/ao1` | Camera fire/trigger input (TTL) |
| AOTF Blanking | `Dev1/ao2` | AOTF blanking input |
| AOTF MOD IN 1 | `Dev1/ao3` | AOTF modulation input (color 1) |
| AOTF MOD IN 2 | `Dev1/ao4` | AOTF modulation input (color 2) |
| AOTF MOD IN 3 | `Dev1/ao5` | AOTF modulation input (color 3) |
| AOTF MOD IN 4 | `Dev1/ao6` | AOTF modulation input (color 4) |
| Counter | `Dev1/ctr1` | Internal clock source (no external connection needed) |
| Trigger Input | `PFI3` | Camera fire output (frame-start signal from camera) |

> The camera fire output carries the frame-start signal **from** the camera **to** the DAQ.
> The camera trigger (ao1) carries a pulse **from** the DAQ **to** the camera to initiate
> each exposure.

## Hardware Configuration Wizard

1. **Open the Hardware Configuration Wizard** and add a new device. Select the
   `iSIMWaveforms` adapter and choose `iSIM Waveforms` from the device list.

2. **Set pre-initialization properties** before clicking Initialize:

   | Property | Example Value | Notes |
   |---|---|---|
   | AO Device | `Dev1` | NI-DAQ device name as reported by NI-MAX |
   | Galvo Waveform Channel | `Dev1/ao0` | AO channel driving the galvo |
   | Camera Trigger Channel | `Dev1/ao1` | AO channel driving the camera trigger input |
   | AOTF Blanking Channel | `Dev1/ao2` | AO channel driving the AOTF blanking input |
   | AOTF MOD IN Channel 1 | `Dev1/ao3` | AO channel for color 1 (or `None` to disable) |
   | AOTF MOD IN Channel 2 | `Dev1/ao4` | AO channel for color 2 (or `None` to disable) |
   | AOTF MOD IN Channel 3 | `None` | Set to a channel name to enable |
   | AOTF MOD IN Channel 4 | `None` | Set to a channel name to enable |
   | `{Channel}` Min Voltage | `-10.0` | Output voltage lower limit for each channel |
   | `{Channel}` Max Voltage | `10.0` | Output voltage upper limit for each channel |
   | Counter Channel | `Dev1/ctr1` | Counter used to generate the retriggerable AO clock |
   | Clock Source | `/Dev1/Ctr1InternalOutput` | AO task sample clock terminal |
   | Physical Camera Readout Time Property Name | `Timing-ReadoutTimeNs` | Property on the physical camera that reports readout time. Set to `None` to specify readout time manually. |
   | Readout Time Conversion Factor to ms | `1e-06` | Multiplier to convert the camera property value to milliseconds. The default converts nanoseconds (PVCAM) to milliseconds. |

   At least one of `AOTF MOD IN Channel 1–4` must be set to a hardware channel. Galvo Waveform,
   Camera Trigger, and AOTF Blanking are all required.

3. **Click Initialize.** If initialization succeeds, proceed to the next step.

4. **Set the Physical Camera** property to the device name of your camera (e.g., `Prime BSI`).
   This must be done after initialization because the adapter enumerates loaded cameras at that time.

5. **(Optional) Add the iSIM Illumination Selector** as a second device for multi-color
   sequenced imaging. It has no pre-initialization properties. After initialization it will
   automatically reflect the MOD IN channels configured on the `iSIM Waveforms` device.

## Post-Initialization Configuration

After initialization, the following properties are available in the Device Property Browser:

| Property | Default | R/W | Description |
|---|---|---|---|
| Physical Camera | `Undefined` | RW | Name of the wrapped camera device. Must be set before snapping or streaming. |
| Sampling Rate (Hz) | `50000` | RW | DAQ waveform output sample rate. Higher rates give smoother galvo waveforms but require more memory. Range: 1000–1 000 000 Hz. |
| Galvo Offset (V) | `-0.075` | RW | DC center position of the galvo scan. Adjust to center the illumination stripe on the sample. |
| Exposure Voltage (Vpp) | `0.46` | RW | Peak-to-peak amplitude of the galvo scan during the exposure window. |
| Parking Fraction | `0.8` | RW | Fraction of the readout period during which the galvo holds its parked position. Increase to reduce flyback artifacts; decrease to extend the scan. Range: 0.0–1.0. |
| AOTF Blanking (V) | `-10.0` | RW | Voltage output on the AOTF Blanking channel during the exposure period. Change from the minimum to enable active blanking. |
| Alignment Mode Enabled | `No` | RW | When `Yes`, the galvo locks to Galvo Offset and AOTF outputs a constant voltage — useful for optical alignment. |
| AOTF MOD IN N Enabled | `No` | RW | Enable channel N in live/snap waveforms. Only appears for channels with a hardware mapping. |
| AOTF MOD IN N (V) | (min voltage) | RW | Modulation voltage output for channel N during each exposure. Only appears for channels with a hardware mapping. |
| Trigger Source | `/Dev1/PFI3` | RW | PFI terminal that receives the camera frame-start fire signal. Change if your camera's trigger output is wired to a different PFI pin. |
| Physical Camera Readout Time (ms) | `22.94` | RW | Manual readout time in milliseconds. Only appears when the readout time property name is set to `None`. |
| ReadoutTimeMs | (computed) | RO | Effective readout time currently in use (from camera property or manual setting). |
| ExposureTimeMs | (computed) | RO | Effective exposure time = frame interval − readout time. |
| Camera Pulse Width (ms) | (computed) | RO | Width of the analog camera trigger pulse, in milliseconds. |

## Single-Color Live and Snap Imaging

1. Open the Device Property Browser and set **AOTF MOD IN N Enabled** to `Yes` for your desired
   color channel.
2. Set **AOTF MOD IN N (V)** to the modulation voltage that gives the desired laser power.
3. Optionally adjust **AOTF Blanking (V)** to suppress illumination during camera readout.
4. Snap a single image or start Live mode. The adapter will build and output the waveforms
   automatically, synchronized to the camera.

All enabled MOD IN channels are active simultaneously on every frame. For single-color imaging,
enable only the channel corresponding to your laser line.

## Two-Color Interleaved MDA

Hardware sequencing allows the adapter to alternate AOTF MOD IN channels on consecutive frames
with no software round-trip between frames. The MDA engine loads a sequence of illumination states
onto the `iSIM Illumination Selector` device before acquisition starts; the adapter then expands
its waveform buffer to hold all frames of the sequence and the DAQ regenerates the buffer
cyclically on each camera trigger.

### Step-by-Step Setup

1. **Configure both MOD IN channels** in the Hardware Configuration Wizard (pre-initialization).
   Assign `AOTF MOD IN Channel 1` and `AOTF MOD IN Channel 2` to hardware channels `ao3` and
   `ao4` (or your equivalent wiring).

2. **Set voltages** for each MOD IN channel in the Device Property Browser. Enable both
   channels (`AOTF MOD IN 1 Enabled = Yes`, `AOTF MOD IN 2 Enabled = Yes`) and dial in the
   modulation voltages.

3. **Create channel presets** using the `iSIM Illumination Selector` state device:
   - In the Micro-Manager Group/Preset editor, create a channel group (e.g., `Channels`).
   - Add a preset for color 1 that sets `iSIM Illumination Selector` → `Label` to
     `AOTF MOD IN Channel 1`.
   - Add a preset for color 2 that sets `iSIM Illumination Selector` → `Label` to
     `AOTF MOD IN Channel 2`.

4. **Open the MDA dialog** → Channels tab → add both presets.

5. **Run the MDA.** The acquisition engine detects that the two channels differ only in the
   `iSIM Illumination Selector` state (which is sequenceable up to 1024 events) and uses
   hardware sequencing. It sends the state sequence `[0, 1, 0, 1, ...]` to the adapter, which
   rebuilds the waveform buffer to interleave the two MOD IN patterns:

```
Frame 0: MOD IN 1 HIGH, MOD IN 2 LOW  →  Color 1 image
Frame 1: MOD IN 1 LOW,  MOD IN 2 HIGH →  Color 2 image
Frame 2: MOD IN 1 HIGH, MOD IN 2 LOW  →  Color 1 image
...
```

No software intervention occurs between frames; the DAQ counter retriggers on each camera fire
pulse and advances through the waveform buffer autonomously. For z-stacks, colors alternate at
every z-step.

For background on the hardware sequencing protocol (how MMCore routes sequence calls to the
adapter's `OnState` handler), see `hardware_sequencing.md`.

## Alignment Mode

Set **Alignment Mode Enabled** to `Yes` in the Device Property Browser (or via the iSIM Java
plugin's alignment panel). In this mode:

- The galvo holds a constant output equal to **Galvo Offset (V)**, positioning the illumination
  stripe at the center of the field.
- The AOTF MOD IN channels output a steady voltage (the configured modulation voltage) so the
  laser is continuously on.

This is useful for adjusting the microlens array and pinhole alignment with the illumination stripe
stationary. The iSIM plugin provides an interactive alignment overlay in live view. For the full
alignment SOP, see `microlens_and_pinhole_alignment.md`.

Alignment mode is automatically deactivated when a snap or sequence acquisition is started.

## Properties Reference

### iSIM Waveforms

#### Pre-Initialization Properties

| Property | Default | Description |
|---|---|---|
| AO Device | (first detected device) | NI-DAQ device name (e.g., `Dev1`). MockDev1 and MockDev2 are always available for testing. |
| Galvo Waveform Channel | `None` | AO channel for galvo mirror drive voltage. Required. |
| Camera Trigger Channel | `None` | AO channel for camera trigger pulse. Required. |
| AOTF Blanking Channel | `None` | AO channel for AOTF blanking signal. Required. |
| AOTF MOD IN Channel 1 | `None` | AO channel for illumination color 1. At least one MOD IN channel is required. |
| AOTF MOD IN Channel 2 | `None` | AO channel for illumination color 2. |
| AOTF MOD IN Channel 3 | `None` | AO channel for illumination color 3. |
| AOTF MOD IN Channel 4 | `None` | AO channel for illumination color 4. |
| `{Channel}` Min Voltage | `-10.0` | Lower voltage limit for the specified semantic channel. Applies to all seven channels above. |
| `{Channel}` Max Voltage | `10.0` | Upper voltage limit for the specified semantic channel. |
| Counter Channel | `Dev1/ctr1` | Counter task channel used to generate a retriggerable sample clock for the AO task. |
| Clock Source | `/Dev1/Ctr1InternalOutput` | Terminal name of the sample clock fed to the AO task. Must match the output of the counter channel. |
| Physical Camera Readout Time Property Name | `Timing-ReadoutTimeNs` | Name of the camera property that reports the sensor readout time. Set to `None` to specify the readout time manually post-initialization. For PVCAM cameras (e.g., Prime BSI), use `Timing-ReadoutTimeNs`. |
| Readout Time Conversion Factor to ms | `1e-06` | Multiplier applied to the raw camera property value to convert it to milliseconds. Default converts nanoseconds to milliseconds. |

#### Post-Initialization Properties

| Property | Default | R/W | Description |
|---|---|---|---|
| Physical Camera | `Undefined` | RW | Device name of the wrapped camera. Must be set before acquiring images. |
| Sampling Rate (Hz) | `50000` | RW | DAQ waveform sample rate in Hz. Range: 1000–1 000 000. |
| Galvo Offset (V) | `-0.075` | RW | Galvo DC offset (center position). |
| Exposure Voltage (Vpp) | `0.46` | RW | Galvo scan amplitude during the exposure window. |
| Parking Fraction | `0.8` | RW | Fraction of the readout period the galvo holds its parked position. Range: 0.0–1.0. |
| AOTF Blanking (V) | `-10.0` | RW | Blanking voltage during the readout period. Default equals the minimum voltage (blanking off). |
| Alignment Mode Enabled | `No` | RW | `Yes` locks the galvo and AOTF outputs to constant values for optical alignment. |
| AOTF MOD IN N Enabled | `No` | RW | `Yes` activates channel N in live/snap waveforms. Only shown for configured channels. |
| AOTF MOD IN N (V) | (min voltage) | RW | Modulation voltage for channel N during exposure. Only shown for configured channels. |
| Trigger Source | `/Dev1/PFI3` | RW | PFI terminal receiving the camera frame-start fire output. |
| Physical Camera Readout Time (ms) | `22.94` | RW | Manual readout time. Only shown when `Physical Camera Readout Time Property Name = None`. |
| Readout Time Property Name | (configured value) | RO | Shows the configured readout time property name. Only shown in auto mode. |
| ReadoutTimeMs | (computed) | RO | Effective readout time currently in use. |
| ExposureTimeMs | (computed) | RO | Effective exposure time (frame interval − readout time). |
| Camera Pulse Width (ms) | (computed) | RO | Width of the analog camera trigger pulse. |

### iSIM Illumination Selector

| Property | Description |
|---|---|
| State | Current illumination state index (0 to N−1, where N = number of enabled MOD IN channels). Sequenceable up to 1024 events. |
| Label | Human-readable label for the current state, corresponding to the active MOD IN channel name (e.g., `AOTF MOD IN Channel 1`). |

## MockDAQ Adapter

Two mock device names are always available regardless of installed hardware:

| Mock Device | AO Channels |
|---|---|
| `MockDev1` | `MockDev1/ao0` – `MockDev1/ao4` (5 channels) |
| `MockDev2` | `MockDev2/ao0` – `MockDev2/ao1` (2 channels) |

All DAQ operations (channel configuration, waveform writes, start/stop) are logged to the
Micro-Manager log rather than sent to hardware. MockDev1 and MockDev2 are useful for:

- Testing adapter configuration and property behavior without a DAQ card
- Developing and debugging the iSIM Java plugin
- Demonstrating the adapter in a training environment

## Troubleshooting

| Symptom | Likely Cause | Solution |
|---|---|---|
| "No physical camera selected" error | `Physical Camera` property is still `Undefined` | Open the Device Property Browser and set `Physical Camera` to your camera's device name. |
| "Frame interval must be greater than readout time" | The requested exposure is too short relative to the camera readout | Increase exposure time, or reduce the camera readout time (e.g., by using a smaller ROI or faster readout mode). |
| "Galvo waveform voltage exceeds configured voltage limits" | The computed waveform amplitude exceeds the channel's min/max voltage | Reduce `Exposure Voltage (Vpp)` or adjust `Galvo Offset (V)` so the swing fits within the configured voltage range. |
| Waveforms don't update when exposure changes | `Physical Camera Readout Time Property Name` does not match the actual property name on the camera | Verify the property name in the Device Property Browser; check the camera adapter docs for the correct readout time property name. |
| No trigger received / acquisition hangs | PFI terminal not wired to the camera fire output, or `Trigger Source` property set to wrong PFI | Check the physical cable from the camera fire output to the DAQ PFI pin; verify that the `Trigger Source` property matches the wired pin. |
| "At least one AOTF MOD IN channel must be configured" | All MOD IN channel properties are set to `None` in the pre-init step | Re-run the Hardware Configuration Wizard and assign at least one hardware channel to `AOTF MOD IN Channel 1`. |
| Multi-color MDA acquires sequentially instead of interleaved | `iSIM Illumination Selector` not added to the hardware configuration | Add `iSIM Illumination Selector` as a second device and use its state labels when creating MDA channel presets. |
