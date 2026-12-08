# Media Hub — System Architecture

## 1. High-Level Structure

Media Hub separates **portable core logic (Rust)** from **platform adapters (Kotlin/Android, Desktop, Swift/iOS)**:

```text
+-------------------------------------------------------------------+
|                     Platform Layer (UI & OS)                      |
|  - Phase 1: media-hub-cli (Desktop CLI / test harness)            |
|  - Phase 2: Android App (Kotlin + Jetpack Compose + MediaProj)    |
|  - Phase 3: Desktop GUI / iOS App                                 |
+-------------------------------------------------------------------+
                                  |
                         UniFFI / C-ABI Bridge
                                  |
+-------------------------------------------------------------------+
|                      Rust Core (media-hub)                        |
|  +-----------------+  +-----------------+  +-------------------+  |
|  | media-hub-net   |  | media-hub-dsp   |  | media-hub-core    |  |
|  | - mDNS          |  | - Opus enc/dec  |  | - Session/Mesh    |  |
|  | - UDP + Noise   |  | - Jitter buffer |  | - Routing Matrix  |  |
|  | - Transport     |  | - Mixer & EQ    |  | - Auth / PIN      |  |
|  |   trait         |  | - Limiter       |  | - State machine   |  |
|  +-----------------+  +-----------------+  +-------------------+  |
+-------------------------------------------------------------------+
```

---

## 2. Rust Workspace Layout (Planned)

```text
media-hub/
├── Cargo.toml                  # Rust workspace root
├── crates/
│   ├── media-hub-core/         # Session state, peer mesh, auth/PIN, routing matrix
│   ├── media-hub-dsp/          # Opus codec, jitter buffer, biquad EQ, mixer, limiter
│   ├── media-hub-net/          # mDNS discovery, UDP socket, Noise encryption, Transport trait
│   ├── media-hub-ffi/          # UniFFI bindings + audio ring-buffer bridge for Android/iOS
│   └── media-hub-cli/          # Phase 1 CLI/desktop test harness (cpal audio I/O)
├── android/                    # Phase 2 Native Android (Kotlin + Jetpack Compose)
└── docs/                       # Specifications, architecture, and plans
```

---

## 3. Core Abstractions

### 3.1 Audio I/O & Real-Time Threading
Real-time audio callbacks (Android `AudioRecord`/`AudioTrack` or `AAudio`/`Oboe`, Desktop `cpal`) **must never block, allocate, or acquire contended mutexes**:
- **Lock-free SPSC Ring Buffers** (`ringbuf`) sit between the OS audio threads and the Rust DSP/network worker threads.
- **Frame cadence**: 20 ms chunks (960 samples @ 48 kHz) are pulled from capture ring buffers, processed/encoded in `media-hub-dsp`, and handed to `media-hub-net`.
- Incoming packets are decrypted, placed in per-`(peer_id, track_id)` jitter buffers, decoded on demand, passed through per-track EQ/gain, summed into the master bus with a soft limiter, and pushed to the playback ring buffer.

### 3.2 Transport Abstraction (`Transport` Trait)
To support both **Same Wi-Fi/LAN** and **Offline Nearby (Wi-Fi Direct / Nearby Connections)** without rewriting session or audio logic:
- `media-hub-net` defines a `Transport` trait with `send_datagram(peer, bytes)` and `recv_datagram()`.
- **LAN implementation**: Async Tokio UDP sockets + mDNS (`mdns-sd`).
- **Android Nearby implementation (Phase 3)**: Kotlin-side `Nearby Connections` / `WifiP2pManager` passes discovered peers and packet streams across the FFI boundary (or opens a local loopback/Wi-Fi Direct socket consumed directly by Rust).

### 3.3 Routing Matrix Data Model
Each node maintains:
- **Outgoing Policy**: `Map<(PeerId, TrackId), bool>` — determines whether `system` or `mic` frames are transmitted to a given peer.
- **Incoming Mix State**: `Map<(PeerId, TrackId), TrackMixConfig>` — `gain: f32`, `muted: bool`, `solo: bool`, `eq_bands: [BiquadParams; 3..5]`.
- **Master Config**: `play_local_while_sharing: bool`, `master_gain: f32`, `limiter_enabled: bool`.

---

## 4. Security & Handshake Flow

1. **Discovery**: Host advertises room metadata (`room_name`, `room_id`, `auth_mode: Pin | Approval`, `port`).
2. **Control & Key Exchange**:
   - Joining peer connects and initiates a **Noise** handshake (`snow` crate) over the session control channel.
   - If `auth_mode == Pin`, the 4–6 digit PIN is mixed into the handshake (PSK/PAKE-style binding) so an incorrect PIN fails authentication without leaking the PIN.
   - If `auth_mode == Approval`, the host UI prompts the user to accept/reject the peer's public key fingerprint.
3. **Mesh Propagation**: Once admitted by the host, the host shares the current peer list and session keys/endpoints so the new peer establishes direct encrypted links with the other 1–4 peers in the room.
