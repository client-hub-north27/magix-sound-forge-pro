<h1 align="center">Magix Sound Forge Pro - Digital Audio Editing and Mastering Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ffa500?style=flat" alt="Release 2026"></p>

<p align="center"><i>Magix Sound Forge Pro - audio editor, recording software, mastering tools, waveform editing, VST plugins</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Sound Forge Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup Assistant</h2>

<p align="center">
  <a href="https://client-hub-north27.github.io/magix-sound-forge-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Magix Sound Forge Pro

Magix Sound Forge Pro is a digital audio editor from Magix Software for recording, editing, and mastering sound files on Windows. It handles sample-accurate waveform editing, multitrack recording, restoration, and plugin-based processing for music and post-production work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5/i7 or AMD Ryzen 5/7 |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Display 1280x768, DirectX 9 compatible | Display 1920x1080, dedicated GPU |
| Storage | 1 GB free for installation | 4 GB free plus space for audio projects |
| Audio interface | Any Windows-compatible sound device | ASIO-capable audio interface for low-latency recording |

## Recipes

### Recipe 1: Record a mono voice track from a microphone
​
Capture a clean spoken-word recording into a new project.

1. Choose File > New, then set sample rate and bit depth for the session.
2. Click Record on the transport bar and enable the desired input under the Record options dialog.
3. Speak into the microphone, watching the level meters to avoid clipping.
4. Press Stop, then save the take with File > Save As in WAV format.

**Gotcha:** If nothing is captured, check the record device assignment in the Record dialog, not just the Windows input setting.

### Recipe 2: Remove background noise from a field recording

Reduce steady room hum or hiss using the noise restoration tools.

1. Select a region containing only noise, with no voices or music.
2. Open Effects > Noise Reduction and capture the noise profile from the selection.
3. Play back the whole file in the dialog preview and adjust reduction amount.
4. Apply the effect and save a copy before further edits.
​
**Gotcha:** Capturing a profile from a region with unwanted content bakes artifacts into the reduction, so pick a clean noise-only slice.

### Recipe 3: Trim and crossfade two music clips

Join two audio segments with a smooth transition.

1. Place both clips on the timeline and position the overlap region.
2. Select the overlap and choose Effects > Fade > Crossfade.
3. Adjust the fade curve in the dialog for the desired shape.
4. Play back the join and fine-tune the boundary if a click remains.

**Gotcha:** Crossfades need overlapping audio; butt-spliced clips with no overlap produce an audible jump instead.

### Recipe 4: Batch convert a folder of WAV files to MP3

Convert multiple files to MP3 without opening each one.

1. Choose File > Batch Converter.
2. Add the source WAV files or drag a folder into the list.
3. Set the output format to MP3 and choose a bitrate preset.
4. Select an output folder and start the conversion.

**Gotcha:** Batch Converter output shares the source folder by default if no destination is set, which can overwrite originals.

### Recipe 5: Normalize loudness for podcast delivery

Set consistent peak or loudness levels across an episode.

1. Open the finished episode in the editor.
2. Choose Effects > Normalize and select the peak or loudness target.
3. Set the target value matching the delivery spec and preview the result.
4. Apply, then check the meters before exporting.

**Gotcha:** Peak normalization does not equal loudness normalization; use the loudness option if the delivery target is expressed in LUFS.

### Recipe 6: Apply a VST plugin to a selection only
​
Process part of a file with a third-party effect.

1. Select the region to process in the waveform view.
2. Open Effects > VST/DX Plugins and pick the installed plugin.
3. Adjust plugin parameters and use the preview button to audition.
4. Click OK to render the effect to the selection.

**Gotcha:** Plugins that write their own output files may ignore the selection and process the whole file, so verify the result.

## FAQ

### How do I record with an ASIO audio interface in Sound Forge Pro?

Install the manufacturer's ASIO driver, open the audio preferences, and select the ASIO driver type there. Then assign inputs in the Record dialog before arming a track.

### Can Sound Forge Pro edit multichannel or surround files?

Yes, it supports multichannel editing and surround formats up to 5.1, with channel routing available in the surround panner and channel mixer dialogs.

### Where does Sound Forge Pro store temporary recording files?

Temporary and undo files go to the folder set under Options > Preferences > Temporary Files. Point it to a fast drive with free space for long sessions.

### Does Sound Forge Pro support 32-bit float and 64-bit audio processing?

Yes, it records and processes at up to 32-bit float and 64-bit precision internally, and exports to common bit depths and formats including WAV, AIFF, FLAC, and MP3.

## Notes

Magix Sound Forge Pro is a commercial product of Magix Software GmbH. Windows is a trademark of Microsoft Corporation. Feature sets and menu paths may differ between versions, so confirm behavior against the documentation for your installed release.

<!-- m:73dd9fd2b2 -->
