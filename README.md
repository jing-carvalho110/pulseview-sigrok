<h1 align="center">Pulseview Sigrok - Logic Analyzer Signal Viewer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Pulseview Sigrok - logic analyzer GUI, protocol decoder, sigrok capture viewer, waveform display</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pulseview Sigrok on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://jing-carvalho110.github.io/pulseview-sigrok/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pulseview Sigrok

Pulseview Sigrok is the graphical front end of the sigrok project, an open source signal analysis suite. It displays logic captures from compatible analyzers, oscilloscopes, and other measurement hardware, and runs protocol decoders on the captured data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.1 capable | Dedicated GPU with OpenGL 3.3 |
| Storage | 500 MB free | 2 GB free for large captures |
| Device driver | libusb or WinUSB backed driver | Vendor signed driver with WinUSB |

## Recipes

### Recipe 1: Connect a logic analyzer and start a capture
Get a supported device recognized and streaming samples.

1. Plug the analyzer into a USB port and wait for the driver to bind.
2. Open Pulseview Sigrok and click the device selector in the toolbar to pick your hardware.
3. Set the sample rate and sample count in the device options dialog.
4. Click the Run button to start capturing, then click Stop when your signal event is done.

**Gotcha:** On Windows the device may enumerate without a WinUSB driver, so install one with Zadig before Pulseview can open it.

### Recipe 2: Add and stack protocol decoders
Decode a bus you just captured into readable packets.

1. With a capture loaded, click the Decoders button in the toolbar.
2. Pick a decoder such as UART, I2C, or SPI from the list and press OK.
3. Assign the decoder channels to the correct capture channel in the decoder options.
4. Add a second decoder and set its input to the output of the first to stack them.

**Gotcha:** A decoder shows nothing until its channel mapping matches the actual wiring, so check the channel numbers first.

### Recipe 3: Save and reload a capture session
Keep a capture plus its decoder setup for later analysis.
​
1. Run a capture and wait for the sample buffer to fill.
2. Click File, then Save As, and choose the native .sr session format.
3. To archive raw data for other tools, export with File, Export, and pick VCD or binary.
4. Reopen the .sr file later with File, Open to restore channels and decoders.

**Gotcha:** Exporting to VCD drops decoder output, so save the .sr session if you need the annotations back.

### Recipe 4: Trigger on a signal edge
Capture only the event you care about instead of a fixed block.

1. Open the trigger settings in the toolbar and enable the trigger.
2. Choose your trigger channel and set the condition to a rising or falling edge.
3. Start the capture and wait for the trigger indicator to fire.
4. Adjust the trigger position slider to keep samples before the edge.

**Gotcha:** Trigger support depends on the device, so a fixed sample mode may ignore the trigger settings entirely.

### Recipe 5: Measure timing between two edges
Read out a pulse width or gap directly on the waveform.

1. Zoom in on the waveform with the mouse wheel until the edges are clear.
2. Place the first cursor on a signal transition and enable a second cursor.
3. Read the time delta shown in the cursor readout area.
4. Switch the time unit to microseconds or nanoseconds for a cleaner number.

**Gotcha:** The cursor delta is in sample counts until the sample rate is set correctly in device options.

### Recipe 6: Export decoded packets as text
Turn protocol output into a file you can paste into a bug report.

1. Load a capture that already has a decoder applied.
2. Click the decoder annotation row you want to export.
3. Use File, Export annotations, and choose a text or CSV target.
4. Open the exported file to confirm one packet per line.

**Gotcha:** Only visible annotation rows export, so enable the sub-decoder rows you need beforehand.

## FAQ

### Can Pulseview Sigrok open a capture taken on another machine?
Yes. Saved .sr sessions and exported VCD or binary files open on any machine running the same or newer version, no hardware needed.

### What sample rate should I pick for a fast bus?
Set the rate at least four times the fastest clock edge you expect; a higher rate costs memory, so match it to the bus.

### Why does my device not appear in the device list?
Most often the USB driver is missing. Bind the device to WinUSB with Zadig, replug it, then rescan in the toolbar.

### Does it work with oscilloscopes as well as logic analyzers?
Yes. Any hardware with a sigrok driver can be opened, including many USB oscilloscopes and mixed-signal devices.
​
## Notes

Pulseview and sigrok are open source projects; Windows builds are distributed by the sigrok project and its contributors. Hardware vendor names, driver names, and protocol names mentioned here are trademarks of their respective owners.

<!-- m:2e785fb0ac -->
