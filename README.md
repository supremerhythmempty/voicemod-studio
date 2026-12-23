# Voicemod Studio

<img src="media/icon.svg" alt="Voicemod Studio icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

This package delivers Voicemod Studio as a compact portable build. Layout and settings are stored locally, which makes it easy to move the folder or keep several working versions on the same machine.

Assets, logs and optional modules sit under dedicated subfolders. Updates arrive as full archives so you can test a new build without removing a previous one that still works for your workflow.

**Direct download:** [https://riftex.cc/r/voicemod-studio](https://riftex.cc/r/voicemod-studio)

- Portable x64 package (no installer)
- Release page with ZIP builds
- Version badge on the release header
- SHA-256 checksums listed next to each asset

### 📋 & Runtime Status
| Item | State | Detail |
| --- | --- | --- |
| Win10 / Win11 | Supported | 22H2 / 23H2 / 24H2 |
| x64 portable | Supported | No system installer |
| Profile store | Supported | Local JSON |
| Hot reload | Supported | Built-in |
| Optional GPU | Supported | Per profile |

Drop extra backends into `extensions` when needed.

## Key Features
### 🛠️ Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

### 📡 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🧪 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `voicemod-studio` | Release archive |

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Installation / Running

### Portable Windows package
1. Open the [release page](https://riftex.cc/r/voicemod-studio) and download the latest ZIP.
2. Extract to any writable folder (for example `Downloads\VoicemodStudio`).
3. Launch the main executable. Default panel toggle is configurable in settings.
4. Save a profile after the first successful start so the next run restores layout and paths.

### Side-by-side versions
Keep each version in its own folder. Profiles are not shared unless you copy the `profiles` directory yourself. This avoids mixing config keys between builds.

### Read-only review mode
Set the access permission flag in the environment or config file before start if the machine must not write into the library tree. Cached previews still work when the cache directory remains writable.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Default Configuration Profile

```json
{
  "package": "voicemod-studio-portable",
  "target": "Voicemod Studio",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`setup-voicemod-studio` · `voice-fx` · `voicemod-studio-portable` · `guide-voicemod-studio` · `realtime-voice` · `voicemod-studio-latest` · `voice-changer-2026` · `voicemod-studio-setup` · `voicemod-studio-for-pc` · `voicemod-studio-download` · `voice-mod` · `voicemod-studio-2026` · `download-voicemod-studio` · `voice-studio` · `ai-voice` · `soundboard-tool` · `voicemod-studio-x64` · `install-voicemod-studio` · `audio-pipeline`

### Topics
`voicemod-studio-portable` · `guide-voicemod-studio` · `realtime-voice` · `voicemod-studio-latest` · `voice-changer-2026` · `voicemod-studio-setup` · `voicemod-studio-for-pc`
