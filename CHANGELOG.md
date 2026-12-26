# Changelog

All notable changes to **ExtraMetadata Loader Reforged** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Reforged Edition (`v2.0.0`)**: Extracted cleanly from the last stable release (`87752168`, avoiding the uncompilable upstream WIP refactor on `master`) into a standalone NiteForge repository with modern SDK-style `net462` build, `build.ps1` local sync & `.pext` packager, GitHub Actions CI, and NiteForge Reforged branding. Bumped version to `2.0.0` so Playnite's addon updater never overwrites Reforged with upstream `1.87`.
- Preserved full MIT license attribution to original author `darklinkpower` and original Playnite Extension ID (`ExtraMetadataLoader_705fdbca-e1fc-4004-b839-1d040b8b4429`) for seamless drop-in compatibility with all Playnite themes (including Penumbra Dawn/Night/Blur).

### Fixed
- **YouTube 1080p & FFmpeg Merge (#687 / #563 / #609)**: Upgraded `yt-dlp` arguments from legacy `-f "mp4"` to `bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[height<=1080][ext=mp4]/best` with `--merge-output-format mp4` and explicit `--ffmpeg-location`, and enabled temp-file cleanup (`deleteSource: true`).
- **Steam Microtrailer CDN & Null-Safe MP4 Handling (#571)**: Switched deprecated `steamcdn-a.akamaihd.net` microtrailer URL to `video.akamai.steamstatic.com/store_trailers/{0}/microtrailer.mp4`, guarded against null `Mp4` streams on HLS/DASH-only Steam trailers, and removed duplicate `ffprobe` invocation.
- **Safe `ffprobe` Duration Parsing**: Replaced `double.Parse` with `double.TryParse` so `N/A` durations don't crash microtrailer conversion.

### Removed
- Removed unused/dead files (`ExtraMetadataLoader.sln`, `app.xaml`, `app.config`, and unused `Shared/PluginsCommon` files) and updated settings help link to `NiteForge/ExtraMetadataLoader`.

### Security
- Upgraded `Newtonsoft.Json` from `10.0.3` to `13.0.3` (resolving `GHSA-5crp-9r3c-p9vr`).
