<h1 align="center">Flux Pure Limiter - Transparent Peak Limiting on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Flux Pure Limiter - peak limiter, loudness control, oversampling, mastering plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Flux Pure Limiter on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Run the Setup</h2>

<p align="center">
  <a href="https://christinaross09.github.io/flux-pure-limiter/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Flux Pure Limiter

Flux Pure Limiter is a peak limiting plugin from Flux:: designed for mastering and post-production work on Windows. It provides adjustable release curves and oversampling options to control loudness while keeping the output clean.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free | 500 MB free |
| Host | VST2/VST3 or AAX compatible DAW | 64-bit DAW with offline bounce support |

## Recipes

### Recipe 1: Insert the limiter on a master bus

Set up Pure Limiter as the final processor in your mastering chain.

1. Open your DAW and select the master output bus.
2. Add Flux Pure Limiter as the last insert slot on that bus.
3. Confirm the plugin loads in VST3 or AAX format matching your DAW.
4. Set the output ceiling before playback begins.

**Gotcha:** Placing the limiter before a dithering plugin will limit the dithered signal and undo the noise shaping.

### Recipe 2: Set a true peak ceiling

Cap output peaks so downstream encoders do not clip.

1. Enable the oversampling option in the limiter panel.
2. Set the ceiling to -1.0 dBTP for lossy delivery targets.
3. Play the loudest section of the program material.
4. Watch the peak readout and adjust ceiling down if it still touches 0 dB.

**Gotcha:** Oversampling adds CPU load, so raise the buffer size if dropouts appear during playback.

### Recipe 3: Shape the release curve

Match the release behavior to the tempo and density of the material.

1. Open the release curve editor in the plugin window.
2. Drag control points to set a slower initial release for transient material.
3. Loop a dense chorus section and watch gain reduction metering.
4. Compare a faster curve against the slower one on the same loop.

**Gotcha:** Very fast release settings on bass-heavy content can produce audible pumping, so audition on headphones and monitors.

### Recipe 4: Audition gain reduction in real time

Judge how hard the limiter is working before committing to a bounce.

1. Reset the gain reduction meter before playback.
2. Play the full track from start to finish without stopping.
3. Note the highest gain reduction value shown on the meter.
4. Reduce input gain if reduction exceeds your preferred target.

**Gotcha:** The meter reads the plugin instance only, so check the master bus meter separately for post-limiter peaks.

### Recipe 5: Bounce a limited master

Render the final file with limiting applied and settings preserved.

1. Confirm the limiter is the last insert with the ceiling you want.
2. Choose offline bounce or export in your DAW.
3. Select 24-bit WAV at the session sample rate.
4. Verify the exported file peak level in a metering tool.

**Gotcha:** Some DAWs bypass plugins during offline export if the render source is set to pre-fader, so check the render source setting.

### Recipe 6: Compare oversampling on and off

Decide whether oversampling is needed for a given delivery format.
​
1. Save a copy of the session with oversampling enabled.
2. Bounce the same section with oversampling disabled.
3. Load both files into an analyzer and compare intersample peaks.
4. Keep the oversampled version for low-bitrate delivery targets.

**Gotcha:** Oversampling introduces a small latency, so re-check alignment if the limiter sits on a parallel bus.

## FAQ

### Does Flux Pure Limiter support AAX for Pro Tools?

Yes, the plugin installs in VST2, VST3, and AAX formats, so it loads in Pro Tools as well as other Windows DAWs.

### Can I automate the ceiling and release in my DAW?

The exposed parameters can be automated from the host, including ceiling and release curve controls, depending on the plugin format.

### What does the oversampling option change in the output?

Oversampling raises the internal processing rate to catch intersample peaks that a sample-rate limiter would miss, at the cost of extra CPU.

### Where does Flux Pure Limiter sit in a mastering chain?

It belongs at or near the end of the chain, after EQ and dynamics, and before any dithering stage.
​
## Notes

Flux Pure Limiter is a product of Flux::, and all trademarks belong to their respective owners. Feature availability and plugin formats may differ between releases, so consult the vendor documentation for the exact build you install.

<!-- m:c754471396 -->
