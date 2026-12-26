# Changelog

All notable changes to **ExtraMetadata Loader Reforged** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Reforged Edition (`v1.81.0`)**: Extracted cleanly from the last stable release (`87752168`, avoiding the uncompilable upstream WIP refactor on `master`) into a standalone NiteForge repository with modern SDK-style `net462` build, `build.ps1` local sync & `.pext` packager, GitHub Actions CI, and NiteForge Reforged branding.
- Preserved full MIT license attribution to original author `darklinkpower` and original Playnite Extension ID (`ExtraMetadataLoader_705fdbca-e1fc-4004-b839-1d040b8b4429`) for seamless drop-in compatibility with all Playnite themes (including Penumbra Dawn/Night/Blur).

### Security
- Upgraded `Newtonsoft.Json` from `10.0.3` to `13.0.3` (resolving `GHSA-5crp-9r3c-p9vr`).
