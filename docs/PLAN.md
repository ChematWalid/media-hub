# Media Hub — Phased Implementation Plan

## Phase 1: Rust Core & CLI/Desktop Test Harness

**Goal**: Prove end-to-end encrypted, low-latency, multi-peer audio streaming, routing, and DSP between desktop/CLI nodes before writing Android UI/capture code.

### Milestones
1. **Workspace & Protocol Foundation**
   - Initialize Cargo workspace (`media-hub-core`, `media-hub-dsp`, `media-hub-net`, `media-hub-ffi`, `media-hub-cli`).
   - Define wire packet types (`ControlMsg`, `AudioPacketHeader`, `TrackId`) and serialization (`bincode` / `postcard`).
2. **Networking, Discovery & Security (`media-hub-net`)**
   - Implement mDNS advertisement and discovery (`_mediahub._udp.local.`).
   - Implement Noise protocol handshake (`snow`) with 4–6 digit PIN binding and host-approval callback.
   - Implement encrypted UDP datagram transport and peer mesh state (2–6 peers).
3. **Audio DSP & Codec Pipeline (`media-hub-dsp`)**
   - Integrate Opus encode/decode (48 kHz, 20 ms frames, PLC on packet loss).
   - Implement lock-free ring buffers (`ringbuf`) and adaptive per-`(peer_id, track_id)` jitter buffer.
   - Implement per-track biquad EQ (Low/Mid/High), gain/mute/solo mixer, and master soft limiter.
4. **Routing Matrix & Session Engine (`media-hub-core`)**
   - Implement outgoing source-to-peer routing matrix (`system` / `mic` per peer).
   - Implement incoming per-`(peer_id, track_id)` mix/EQ state and `play_local_while_sharing` toggle.
5. **CLI Test Harness (`media-hub-cli`)**
   - Wire `cpal` audio capture/playback (plus WAV/tone test source for headless testing).
   - Interactive CLI commands to host/join rooms, enter PIN/approve peers, toggle routes, and adjust EQ/gain.
   - **Verification**: Automated unit/integration tests for Noise handshake, routing matrix, jitter buffer, and DSP; live 2–3 node local streaming test.

---

## Phase 2: Native Android App (Kotlin + Jetpack Compose)

**Goal**: Deliver the mobile-first Android app (Android 10+ / API 29+) with system audio capture, microphone capture, and the full routing matrix UI.

### Milestones
1. **FFI Bridge (`media-hub-ffi`)**
   - Expose `media-hub-core` session lifecycle, peer events, routing matrix, and DSP controls via UniFFI.
   - Expose zero-allocation audio frame push/pull callbacks (or Oboe/AAudio direct integration) for Android.
   - Cross-compile Rust targets (`aarch64-linux-android`, `armv7-linux-androideabi`, `x86_64-linux-android`) using `cargo-ndk`.
2. **Android Audio Capture & Foreground Service**
   - Implement `MediaProjection` permission flow + Foreground Service (`mediaProjection` + `microphone`).
   - Implement `AudioPlaybackCapture` (`AudioRecord` with `AudioPlaybackCaptureConfiguration`) for `system` audio and `AudioRecord` for `mic`.
   - Implement `AudioTrack` / Oboe low-latency playback and **"Play locally while sharing"** control.
3. **Jetpack Compose UI**
   - **Lobby / Discovery Screen**: Create room (with PIN or Host Approval), browse nearby LAN rooms, join flow.
   - **Session & Routing Matrix Screen**: Outgoing source toggles (`System`, `Mic`, `Play Locally`), visual matrix mapping sources to peers, per-peer/per-track volume/mute/solo, and EQ controls.
4. **Verification**: End-to-end audio streaming between 2+ Android devices and between Android ↔ Desktop CLI harness.

---

## Phase 3: Offline Nearby, Extended DSP & Multi-Platform Expansion

**Goal**: Enable routerless peer-to-peer connections and expand to Desktop GUI and iOS.

### Milestones
1. **Offline Nearby Transport (Android)**
   - Implement Android `Nearby Connections` / `WifiP2pManager` (Wi-Fi Direct) adapter implementing the `media-hub-net` `Transport` trait.
   - Seamless fallback/switching between LAN and Offline Nearby discovery.
2. **Extended DSP & Effects**
   - Acoustic Echo Cancellation (AEC) / feedback suppression when mic + speakers are active in the same room.
   - Additional EQ bands/presets and noise gate.
3. **Desktop & iOS Clients**
   - Desktop GUI (Linux/macOS/Windows) reusing `media-hub-core` + `media-hub-dsp` + `media-hub-net`.
   - iOS client (Swift + SwiftUI via `media-hub-ffi`) supporting mic/in-app audio sharing and receiving.
