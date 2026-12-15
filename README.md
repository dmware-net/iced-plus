# iced-plus

> **Batteries included for [iced](https://github.com/iced-rs/iced): design tokens, themes, 30+ widgets, layouts and platform APIs.**

[![Crates.io](https://img.shields.io/crates/v/iced_plus.svg)](https://crates.io/crates/iced_plus)
[![Documentation](https://docs.rs/iced_plus/badge.svg)](https://docs.rs/iced_plus)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust Version](https://img.shields.io/badge/rust-1.75%2B-orange.svg)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey.svg)](#platform-support)
[![CI](https://github.com/dmware-net/iced-plus/actions/workflows/ci.yml/badge.svg)](https://github.com/dmware-net/iced-plus/actions/workflows/ci.yml)

Design tokens, layouts, components and platform APIs that turn iced into a complete desktop framework: 30+ pre-built widgets, consistent theming and cross-platform system integration.

> **Status:** early release (0.1.0, targeting iced 0.13). Some features are UI-only or experimental; see [Feature status](#feature-status).

## Features

- **Design Tokens**: Tailwind/Chakra-inspired design tokens with preset light/dark themes
- **Theme Bridge**: Adapters that wire tokens into iced `Theme` + widget `StyleSheet`s
- **Layouts**: App shells, stacks (HStack/VStack), modal and drawer overlays, and responsive breakpoints
- **Components**: 30+ pre-built widgets including buttons, inputs, cards, modals, tabs, and more
- **Platform Integration**: Unified APIs for system tray, notifications, hotkeys, and window management

## Install

The crates are published on crates.io. Add the umbrella crate to your `Cargo.toml`:

```toml
[dependencies]
iced_plus = "0.1"
```

Platform APIs (tray, notifications, hotkeys) are opt-in:

```toml
[dependencies]
iced_plus = { version = "0.1", features = ["full"] }
```

Cargo features of `iced_plus`: `tokens`, `theme`, `layouts`, `components` (all default), `platform` (opt-in) and `full` (everything).

Or pick individual crates:

```toml
[dependencies]
iced_plus_tokens = "0.1"      # Design tokens only
iced_plus_theme = "0.1"       # Theme bridge
iced_plus_layouts = "0.1"     # Layout primitives
iced_plus_components = "0.1"  # UI components
iced_plus_platform = "0.1"    # Desktop platform APIs
```

## Feature status

| Feature | Status | Notes |
|---------|--------|-------|
| Design Tokens | **Stable** | Full token system with light/dark presets |
| Theme Bridge | **Stable** | Adapts tokens to iced styling |
| Layouts | **Stable** | HStack, VStack, AppShell, Modal/Drawer, Responsive |
| Core Components | **Stable** | Button, Text, Input, Card, Badge, etc. |
| Audio Controls UI | **Stable** | UI controls only |
| Video Controls UI | **Stable** | Audio controls + fullscreen button |
| Audio/Video Player | **Not Implemented** | UI only - requires manual backend integration (see [rodio example](examples/kitchen_sink/src/audio_backend.rs)) |
| Audio/Video Recorder | **Experimental** | UI ready, needs platform mic/camera integration |
| WebView | **Experimental** | System browser works, embedded needs `wry` feature |
| System Tray | **Stable** | Cross-platform tray icon and menu |
| Notifications | **Stable** | Native OS notifications |
| Hotkeys | **Stable** | Global hotkey registration |

> **Note**: Audio and video playback is not built-in. The library provides UI controls and state management, but actual media playback must be integrated manually using libraries like [rodio](https://crates.io/crates/rodio) for audio. See the [kitchen sink example](examples/kitchen_sink/) for reference implementations.

### Licences of optional features

The published crates and their default features stay inside the permissive allow-list in [`deny.toml`](deny.toml). The optional backends in the kitchen-sink example are the exception: `audio` pulls [symphonia](https://crates.io/crates/symphonia) (MPL-2.0), `webview` pulls `wry` and therefore `kuchikiki`/`cssparser`/`selectors` (MPL-2.0), and `webcam` pulls `nokhwa` and therefore `mozjpeg` (IJG). MPL-2.0 is file-level copyleft, so it only affects changes to those crates themselves; the IJG licence is attribution-only. Nothing in the tree is GPL or LGPL in effect.

## Build from source

Prerequisites: Rust 1.75 or later. On Linux, install the Wayland/xkbcommon development headers (as CI does):

```bash
sudo apt-get install -y libxkbcommon-dev libwayland-dev
```

```bash
git clone https://github.com/dmware-net/iced-plus.git
cd iced-plus
cargo build --workspace
cargo test --workspace
```

## Usage

```rust
use iced_plus::prelude::*;

// Use design tokens for consistent styling
let theme = AppTheme::light();

// Build layouts with stacks
let content = VStack::new()
    .spacing(16.0)
    .push(Button::primary("Click me").on_press(Message::Clicked))
    .push(TextInput::new("Enter text...", &self.value));
```

## Project layout


| Crate | Description |
|-------|-------------|
| [`iced_plus`](https://crates.io/crates/iced_plus) | Umbrella crate that re-exports all sub-crates |
| [`iced_plus_tokens`](https://crates.io/crates/iced_plus_tokens) | Design tokens: colors, typography, spacing, elevation |
| [`iced_plus_theme`](https://crates.io/crates/iced_plus_theme) | Theme bridge adapting tokens to iced styling |
| [`iced_plus_layouts`](https://crates.io/crates/iced_plus_layouts) | Layout primitives: stacks, app shell, overlays, responsive |
| [`iced_plus_components`](https://crates.io/crates/iced_plus_components) | 30+ pre-built UI components |
| [`iced_plus_platform`](https://crates.io/crates/iced_plus_platform) | Desktop platform APIs: tray, notifications, hotkeys |

The kitchen sink demo lives in [`examples/kitchen_sink`](examples/kitchen_sink/).

## Documentation

- [User Guide](https://docs.rs/iced-plus) (source in [`documentation/`](documentation/))
- [API Reference](https://docs.rs/iced_plus)
- Design notes: [overview](docs/overview.md), [design system](docs/design-system.md), [components](docs/components.md), [layouts](docs/layouts.md), [platform](docs/platform.md)
- [Examples](examples/)

## Platform support

| Platform | Status |
|----------|--------|
| Linux (X11) | Supported |
| Linux (Wayland) | Supported |
| macOS | Supported |
| Windows | Supported |

CI builds and tests on Ubuntu, macOS and Windows.

## Examples

Run the kitchen sink demo to see all features:

```bash
cargo run -p kitchen_sink

# The audio and webcam features are on by default; add the embedded webview
cargo run -p kitchen_sink --features webview
```

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
