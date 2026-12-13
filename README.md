<h1 align="center">Uad Lexicon 224 - Classic Digital Reverb Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1668b0?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Uad Lexicon 224 - reverb plugin, LARC controller, digital reverb emulation, VST</i></p>

<p align="center"><img src="./assets/cover.png" alt="Uad Lexicon 224 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">💾 Windows Installer</h2>

<p align="center">
  <a href="https://bharatt2002.github.io/uad-lexicon-224/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Uad Lexicon 224

Uad Lexicon 224 is a Windows plugin emulation of the Lexicon 224 digital reverb and its LARC hardware controller. Universal Audio recreates the original hardware with the same algorithms, presets, and panel workflow for use inside a DAW.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core | Quad-core or higher |
| RAM | 8 GB | 16 GB |
| GPU or network | GPU with OpenGL 2.0, internet for activation | Dedicated GPU, always-on connection |
| Storage | 5 GB free space | 20 GB SSD free space |
| Product-specific | VST3, VST2 or AAX host, iLok account | UAD hardware or iLok USB key for offline use |

## Recipes

### Recipe 1: Add the plugin to a vocal return in your DAW

Route a vocal bus through a dedicated reverb return using Lexicon 224.

1. Create a stereo aux return in your DAW and insert Uad Lexicon 224 on it.
2. Send the lead vocal track to that return with a pre-fader send.
3. Open the LARC panel and pick the Vocal Plate preset from the program bank.
4. Adjust the Decay slider to taste, then set the Wet/Dry mix to fully wet.

**Gotcha:** The return must be fully wet, or the dry vocal doubles and smears the phase.

### Recipe 2: Load a factory program from the LARC program bank

Browse and recall original 224 presets through the on-screen controller.

1. Click the Program button on the LARC panel to open the program list.
2. Scroll the numbered bank and click a preset such as Large Hall or Rich Plate.
3. Press Load to apply it to the current instance.
4. Use the arrow keys to preview adjacent programs without closing the list.

**Gotcha:** Loading a preset overwrites unsaved slider edits, so save a user program first.

### Recipe 3: Save your own preset to a user program slot

Store a custom tweak as a named user program ready for later sessions.

1. Dial in your Decay, Predelay, and Diffusion values on the LARC panel.
2. Click the Save button and choose an empty user program slot from the list.
3. Type a name in the label field and confirm the save.
4. Reload the slot from the program list to verify it recalls correctly.

**Gotcha:** User slots sit after the factory banks, so scroll past the numbered presets to find them.

### Recipe 4: Automate Decay and Predelay from your DAW timeline

Control reverb depth over time by mapping plugin parameters to automation.

1. Enable the automation lane for Uad Lexicon 224 on the return track.
2. Pick Decay from the plugin parameter list and draw a curve across the section.
3. Add a second lane for Predelay and set a short ramp before the chorus.
4. Loop the section and confirm both lanes move the LARC sliders in real time.

**Gotcha:** File-based automation needs the plugin inserted on the same track index it was written for.

### Recipe 5: Run the plugin in offline mode with an iLok USB key

Play sessions without an internet connection using your physical key.

1. Connect the iLok USB key and open the iLok License Manager.
2. Drag the Uad Lexicon 224 license from your account onto the key.
3. Launch a DAW session that already contains the plugin and play a few notes.
4. Disconnect the network and reopen the session to confirm activation persists.
​
**Gotcha:** The key must stay plugged in while the DAW runs, or instances go silent.
​
### Recipe 6: Compare a 224 plate against your stock reverb

A/B the emulation against a built-in reverb on the same source.

1. Duplicate the return track and put your stock reverb on the copy.
2. Match approximate decay and predelay settings on both plugins.
3. Toggle solo between the two returns while the vocal plays.
4. Bypass both and note the dry level before deciding which to keep.

**Gotcha:** Level differences between reverbs skew the comparison, so trim the return faders to match loudness.

## FAQ
​
### Does Uad Lexicon 224 need UAD hardware to run?

No, the plugin runs natively on Windows and activates through an iLok account. A UAD interface is optional and not required for the emulation.

### Can I resize the LARC controller window?

Yes, the panel scales through the plugin window corner or the host resizing controls. Text and sliders stay legible at larger sizes on high-DPI displays.

### Where are user programs stored on disk?

User programs are saved inside the plugin's preset library, which the host also exposes as a file path. Back them up with your DAW project or via the preset manager export option.

### Why does the program list show fewer presets than the original hardware?

The plugin ships a curated bank rather than the full hardware ROM set. Additional programs can be imported if Universal Audio releases them in a later update.

## Notes

Lexicon and 224 are trademarks of their respective owners. Uad Lexicon 224 is a Universal Audio product, and this page is an independent reference. All product names are used for identification only.

<!-- m:b173138ce7 -->
