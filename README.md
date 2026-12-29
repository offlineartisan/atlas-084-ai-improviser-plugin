# atlas-084-ai-improviser-plugin

**Chain response** · Generate variations from a MIDI performance.

![Atlas 084 Chain response CLAP editor with Memory, Range, Seed and Gate controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [yeeking/ai-improviser-plugin](https://github.com/yeeking/ai-improviser-plugin) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Markov-chain MIDI improviser effect

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-084-ai-improviser-plugin/releases) page:

- **Linux (`x86_64`)**: `atlas-084-ai-improviser-plugin-linux-x86_64.clap.tar.gz` — extract `atlas-084-ai-improviser-plugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-084-ai-improviser-plugin-macos-arm64.clap.tar.gz` — extract `atlas-084-ai-improviser-plugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=84 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_084_ai_improviser_plugin.so` to `atlas-084-ai-improviser-plugin.clap`.
On macOS, package `target/release/libatlas_084_ai_improviser_plugin.dylib` into `atlas-084-ai-improviser-plugin.clap/Contents/MacOS/atlas-084-ai-improviser-plugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
