<h1 align="center">Cinesamples Cinestrings Core - Orchestral String Articulation Library for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat&labelColor=555" alt="Release v1.0"></p>
​
<p align="center"><i>Cinesamples Cinestrings Core - orchestral string articulations, cinematic legato patches, sampler library, Windows sampler workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinesamples Cinestrings Core on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Launch the Installer</h2>

<p align="center">
  <a href="https://serverlightblue825.github.io/cinesamples-cinestrings-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added support for performance legato patches with redesigned transition crossfades on all five string sections.
* Fixed an articulation mapping error that caused spiccato and staccato slots to swap when loading older `.cinesamples` presets.
* Improved sample streaming throughput during fast divisi passages, reducing voice dropouts at low buffer sizes.
* Removed the legacy 32-bit instrument shell from the installer package and from the plugin list.
* Updated the bundled preset browser to remember the last loaded articulation set across sessions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Performance legato crossfades, articulation map fix, 32-bit shell removed |
| 2026.1 | 2026-01-14 | Divisi streaming improvements, preset browser memory, installer cleanup |
| 2025.9.2 | 2025-09-30 | Tremolo patch corrections, keyswitch latency fix, sample path validation |
| 2025.9.1 | 2025-09-08 | New sustain round robins, marcato velocity curve, library index rebuild |
| 2025.9 | 2025-09-01 | Strings core library release, five section patches, legato engine update |

## Core features

* Loads orchestral string articulations across violins, violas, cellos, and basses into the Windows sampler workflow.
* Provides performance legato patches with configurable transition time and portamento amount.
* Ships sustained, spiccato, staccato, pizzicato, tremolo, and marcato articulation sets per section.
* Exposes keyswitch mapping for articulation switching directly from a controller or MIDI keyboard.
* Offers per-section mic balance controls for close, room, and hall positions.
* Supports preset saving in the `.cinesamples` format with articulation memory.
* Reports sample streaming diagnostics through the plugin status panel.
* Installs alongside existing sampler instrument libraries without changing shared configuration files.

## Migration from previous versions

Version 2026.2 changes how articulation maps are stored: mappings are now written into the `.cinesamples` preset rather than a separate `.artmap` side file, and the 32-bit instrument shell is gone. Existing `.artmap` files are read once on load and then ignored, so any custom keyswitch layout needs to be reassigned inside the preset. Sample folders and library index paths are unchanged.

Before upgrading, copy your `Documents\Cinesamples\Presets` folder to a backup location and export any custom articulation maps as screenshots or notes, since the side files are no longer used. Run the 2026.2 installer over the existing installation, then reopen each saved preset and confirm the legs and keyswitches before saving it back out. Old installs can be rolled back by reinstalling the previous installer and restoring the preset backup.

## FAQ

### Can I keep my articulation map from the 2025.9 installer?

The old `.artmap` side file is read once during the first load in 2026.2 and then dropped. Reassign the keyswitches inside the preset and save it to keep the layout.

### Which mic positions are included in the cello section patch?

The cello patch exposes close, room, and hall positions, matching the violin and viola sets. Balance is adjusted per section from the mic panel.

### Does the plugin still appear in my 32-bit host after the update?

No. The 32-bit instrument shell was removed in 2026.2, so the plugin only registers with 64-bit hosts. Uninstall the previous version first if the old shell is still listed.

### Where does the installer place the library index on Windows?

The installer writes the index under `ProgramData\Cinesamples\Cinestrings Core`. The plugin reads that path on startup and rebuilds it if the sample folder moved.

## Notes

Cinesamples and Cinestrings are trademarks of their respective owner. This page describes the Windows sampler library and its release history; sample content and instrument design remain the property of the vendor. Version numbers and dates above reflect published releases.

<!-- m:b9bb8a7b6a -->
