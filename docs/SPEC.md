# Media Hub — Functional & Technical Specification

## 1. Overview & Goals

Media Hub lets nearby devices or devices on the same local network form a real-time audio sharing mesh (2–6 devices). Any connected device can simultaneously send and receive audio, with fine-grained control over **what it shares**, **who hears which source**, and **how incoming audio is mixed and processed**.

### Design Goals
- **Low-latency real-time streaming**: Target ~40–80 ms end-to-end latency over LAN/nearby links using Opus over UDP.
- **User-controlled audio sources**: Independently toggle System/App Playback Audio and Microphone, plus control whether shared audio still plays locally.
- **Full routing matrix & DSP**: Per-peer/per-source routing, volume/mute controls, and real-time EQ/effects.
- **Zero-cloud operation**: All discovery, authentication, control signaling, and media transport happen locally.
- **Portable core**: All networking, cryptography, codec, routing, and DSP logic live in a shared Rust core; platform layers provide only UI and OS audio/transport adapters.

### Non-Goals (v1)
- Internet / WAN relay servers or cloud accounts.
- Sample-accurate multi-room clock synchronization for phase-locked speaker arrays (real-time low latency is prioritized over sub-millisecond speaker sync).
- Capturing other apps' internal audio on iOS (blocked by iOS OS sandbox; iOS clients in later phases will support mic/in-app audio and receiving).

---

## 2. Platform Strategy & OS Constraints

| Platform | Phase | Capture Capabilities | Transport |
| :--- | :--- | :--- | :--- |
| **Desktop (Linux/macOS/Windows)** | Phase 1 (CLI harness), Phase 3 (GUI) | Mic + Loopback/Virtual audio device | LAN (mDNS + UDP) |
| **Android (10+ / API 29+)** | Phase 2 | System/app playback (`AudioPlaybackCapture` via `MediaProjection`) + Mic | LAN (mDNS + UDP) + Offline Nearby / Wi-Fi Direct (Phase 3) |
| **iOS** | Phase 3+ | Mic + in-app audio (no cross-app capture due to iOS sandbox) | LAN (mDNS + UDP) |

### Android-Specific Notes
- `AudioPlaybackCapture` requires a `MediaProjection` user consent prompt and a running Android Foreground Service (`mediaProjection` + `microphone` service types).
- Apps that explicitly set `android:allowAudioPlaybackCapture="false"` or DRM-protected streams cannot be captured by Android OS rules; the UI should surface a clear status indicator when capture is restricted.

---

## 3. Audio Sources & Local Playback

Each node exposes independent **logical source tracks**:
1. **`system` (Playback Capture)**: Audio played by apps/OS on the device.
2. **`mic` (Microphone)**: Live voice/ambient input from the device mic.

### Local Playback Toggle
- Users can toggle **"Play locally while sharing"** on the source device.
- Default behavior: Keep playing locally, with an option to mute local output when acting as a pure remote sender (e.g., streaming phone audio to a tablet/PC speaker) or when avoiding acoustic feedback in the same room.
- When `mic` and `system` are both active, acoustic echo cancellation (AEC) / feedback suppression hooks are supported in the DSP pipeline.

---

## 4. Session Topology & Lifecycle

### Topology
- **Small Group Mesh (2–6 devices)**: Every peer connects directly to the other peers in the session (up to $N=6$, max 5 peer links per device).
- Any device can act as a **Room Host** (creates the session, advertises it, and manages admission) or a **Participant**.

### Discovery & Admission
1. **LAN Discovery**: Room host advertises `_mediahub._udp.local.` via mDNS with room name, protocol version, and capability flags.
2. **Offline Nearby (Phase 3)**: Android Nearby Connections / Wi-Fi Direct advertises and establishes a local IP/socket link or byte-stream channel.
3. **Authorization**:
   - Host selects **4–6 digit PIN** or **Host Approval Prompt** (or both).
   - Joining peer performs an authenticated key exchange (Noise protocol / DTLS) bound to the room PIN or host approval before any audio packets are accepted.

---

## 5. Audio Pipeline, Routing Matrix & DSP

### Encoding & Transport
- **Sample Rate / Format**: 48 kHz internal pipeline (native to Opus and Android/desktop audio HALs), mono for `mic`, stereo (or configurable) for `system`.
- **Frame Size**: 20 ms frames (960 samples/channel @ 48 kHz) for balanced latency and packet overhead.
- **Codec**: **Opus** (CBR/VBR configurable, ~32–128 kbps depending on source type: voice vs music).
- **Packet Framing**: Encrypted UDP datagrams containing:
  - `session_id`, `sender_id`, `track_id` (`system` | `mic`), `sequence_number`, `timestamp`, `opus_payload`.
- **Jitter Buffer**: Adaptive per-incoming-track jitter buffer (target 1–3 frames / 20–60 ms) with Opus PLC (Packet Loss Concealment).

### Full Audio Routing Matrix
Instead of forcing a single mixed stream on all peers, the routing matrix controls:
- **Outgoing Routing (Sender side)**: Choose which connected peers are allowed to receive `system` and/or `mic` (avoids unnecessary bandwidth and gives per-peer privacy).
- **Incoming Routing & Mix (Receiver side)**: For each `(peer_id, track_id)` pair:
  - Mute / Solo toggle
  - Gain / Volume slider
  - Output bus assignment

### DSP & Effects
- Per-track and master **Parametric / Graphic EQ** (e.g., 3-band or 5-band biquad filters).
- **Noise Gate / Compressor / Limiter** on master output to prevent clipping when multiple peers are mixed together.

---

## 6. Security & Privacy
- **Transport Encryption**: All control messages and media datagrams are encrypted using **Noise** (`Noise_XX` or `Noise_IK` with ephemeral keys + PIN/approval binding) or **DTLS-SRTP**.
- **Explicit Consent**: Visual persistent notification/indicator whenever `system` or `mic` is actively being captured and broadcast.
- **No Telemetry / No Cloud**: Zero external network calls required.
