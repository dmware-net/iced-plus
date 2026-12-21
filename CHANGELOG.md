# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Project moved to the dmware-net organisation; README refreshed.
- `cargo-deny` checks licences, advisories and sources in CI.

### Fixed

- Audio and video control fixes, and a layout issue.

## [0.1.0] - 2026-01-26

### Added

- Design tokens with light and dark presets, and a theme bridge into iced styling.
- Layouts: app shell, HStack/VStack, modal and drawer overlays, responsive breakpoints.
- 30+ components, including buttons, inputs, cards, badges, modals and tabs.
- Audio and video control UIs, and experimental recorder and webview widgets.
- Platform APIs for system tray, notifications, global hotkeys and window management.
- Kitchen-sink example with optional audio, webcam and webview backends.

[Unreleased]: https://github.com/dmware-net/iced-plus/commits/main
[0.1.0]: https://crates.io/crates/iced_plus/0.1.0
