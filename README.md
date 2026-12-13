<h1 align="center">Soundtoys Echoboy - Analog Echo and Delay Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Soundtoys Echoboy - tape delay, echo plugin, modulation, saturation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Echoboy on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Download and Install</h2>

<p align="center">
  <a href="https://jians54.github.io/soundtoys-echoboy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Echoboy

Soundtoys Echoboy is a delay and echo plugin from Soundtoys that models tape, analog, and digital echo units, with built-in modulation and saturation stages. It runs as a VST, VST3, or AAX plugin inside a Windows DAW.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core | Quad-core or higher |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 500 MB free | 1 GB free |
| Host | VST3 or AAX capable DAW | 64-bit DAW with VST3 support |

## Recipes

### Recipe 1: Set up a slapback vocal echo

Add a short single-tap echo behind a lead vocal to thicken it.

1. Insert Echoboy on the vocal track and open the plugin window.
2. Set the Delay Time to roughly 80 to 120 ms.
3. Lower the Feedback to under 10 percent for a single repeat.
4. Pull the Mix to about 20 percent and blend to taste.

**Gotcha:** Very short delay times can cause comb filtering if the dry and wet signals are near equal level.

### Recipe 2: Switch to a tape-style echo

Use the tape mode to get a warm, slightly degrading repeat.

1. Open the Style selector and choose a tape-based delay type.
2. Raise the Saturation knob until the repeats thicken.
3. Engage the Low Cut filter to keep the low end from building up.
4. Reduce the High Cut slightly so each repeat darkens with time.

**Gotcha:** High saturation plus high feedback can push the output into clipping, so trim the output level.

### Recipe 3: Add pitch-modulated chorus to a guitar

Route a modulated short delay to get movement on a clean guitar part.

1. Set a short delay time around 20 to 40 ms.
2. Turn up the Modulation depth and set a slow rate.
3. Set Mix to about 30 percent so the dry signal stays dominant.
4. Disable Feedback to keep the effect as a chorus rather than an echo.

**Gotcha:** Fast modulation rates on short delays produce vibrato rather than chorus.

### Recipe 4: Sync the delay to your project tempo

Lock the echo repeats to the host tempo for rhythmic parts.
​
1. Click the Sync button so the delay time follows the host tempo.
2. Pick a note division such as 1/8 or dotted 1/8 from the division menu.
3. Adjust Feedback to taste for the number of rhythmic repeats.
4. Ride the Mix to sit the echoes behind the dry signal.

**Gotcha:** If the host tempo is not sent to the plugin, Sync falls back to a fixed internal time.

### Recipe 5: Automate the delay time for a tape-stop effect

Create a pitch-bending tail by automating the delay time in the DAW.

1. Enable the delay time parameter for automation in your DAW.
2. Draw an automation curve that ramps the time down over a beat.
3. Keep Feedback moderate so the tail does not run away.
4. Bounce or freeze the track once the effect is printed.
​
**Gotcha:** Large time jumps cause pitch artifacts, so make the ramp gradual.

### Recipe 6: Save a custom preset for reuse

Store a dialed-in echo as a user preset in the plugin.

1. Dial in the delay, feedback, and filter settings you want.
2. Open the preset menu in the Echoboy window.
3. Choose Save As and name the preset.
4. Reload it from the user preset folder in a later session.

**Gotcha:** Presets saved under one plugin format do not always load in another (VST3 versus AAX).

## FAQ

### Does Echoboy run as a standalone Windows application?

No. It is a plugin and needs a VST3 or AAX compatible host DAW to load and process audio.

### Can I use Echoboy on more than one track at once?
​
Yes, you can instantiate it on as many tracks as your DAW and CPU allow, each with its own settings.

### What delay styles does Echoboy include?

It covers tape, analog, digital, and modulated echo types selected from the Style menu.

### Does Echoboy support tempo-synced delays?

Yes. Enable Sync and pick a note division to lock repeats to the host tempo.

## Notes

Soundtoys and Echoboy are trademarks of Soundtoys, Inc. This page is an independent guide and is not affiliated with or endorsed by Soundtoys. Plugin formats and host compatibility depend on the installed version and DAW.

<!-- m:507744214b -->

