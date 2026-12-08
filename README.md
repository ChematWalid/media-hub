# Media Hub

A low-latency, peer-to-peer local audio sharing system. Connect nearby devices or devices on the same network into a shared audio session (2–6 devices) where each participant chooses which audio sources to broadcast and can route, mix, and apply DSP/EQ to streams in real time.

## Key Capabilities

- **Mobile-first, cross-platform core**: Native Android app (**Kotlin + Jetpack Compose**) powered by a shared **Rust core** (`media-hub-core`), designed to expand to Desktop (Windows, macOS, Linux) and iOS.
- **Configurable audio sources**: Share **system/app playback audio** (`AudioPlaybackCapture` on Android 10+), **microphone**, or a mix of both, with a per-device **"Play locally while sharing"** toggle.
- **Full audio routing matrix**: Route specific outgoing sources to specific peers, adjust per-peer/per-source levels, and apply **EQ/effects** in the Rust DSP pipeline.
- **Local & nearby discovery**:
  - **Same Wi-Fi / LAN**: Zero-config **mDNS** discovery + encrypted **Opus over UDP** (~40–80 ms target latency).
  - **Offline Nearby**: Transport-agnostic architecture supporting Android **Nearby Connections / Wi-Fi Direct** when no router is available.
- **Authorized & encrypted sessions**: Host approval or 4–6 digit room PIN, with end-to-end encrypted media and control streams.

## Documentation

- [Technical & Functional Specification](docs/SPEC.md)
- [System Architecture](docs/ARCHITECTURE.md)
- [Phased Implementation Plan](docs/PLAN.md)

## Roadmap

1. **Phase 1 — Rust Core & CLI Test Harness**: Discovery, encrypted UDP/Opus streaming, PIN/approval handshake, per-peer routing matrix, and DSP/EQ verified between desktop/CLI nodes.
2. **Phase 2 — Native Android App**: Kotlin + Jetpack Compose UI, `MediaProjection` / `AudioPlaybackCapture`, microphone capture, and UniFFI bindings to the Rust core.
3. **Phase 3 — Offline Nearby, Extended DSP & Multi-Platform**: Android Nearby / Wi-Fi Direct transport adapter, expanded EQ/effects, and Desktop / iOS clients.
