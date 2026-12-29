# atlas-009-monksynth

**Stone chant** · Shape a chant with formant grains and flutter.

![Atlas 009 Stone chant Deco Cabinet CLAP editor with Vowel, Flutter, Chest and Echo controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [JonET/monksynth](https://github.com/JonET/monksynth) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Deco Cabinet UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — FOF chanting vocal synth inspired by Delay Lama

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-009-monksynth/releases) page:

- **Linux (`x86_64`)**: `atlas-009-monksynth-linux-x86_64.clap.tar.gz` — extract `atlas-009-monksynth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-009-monksynth-macos-arm64.clap.tar.gz` — extract `atlas-009-monksynth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Deco Cabinet** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
