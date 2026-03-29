# Bluetooth Specs: Plain-English Summary

Source files: [specs/Core_v6.0.pdf](specs/Core_v6.0.pdf) · [specs/A2DP_v1.4.1.pdf](specs/A2DP_v1.4.1.pdf) · [specs/HFP_v1.10.pdf](specs/HFP_v1.10.pdf)

---

## 1. High-level overview
Bluetooth is a layered stack that splits responsibilities between:
- Controller: radio, baseband, link manager — handles physical link and low-level timing.
- HCI (Host–Controller Interface): standardized interface between Host and Controller.
- Host: higher-level protocols (L2CAP, RFCOMM, SDP, GATT) and profile implementations.
- Profiles: end-user features (A2DP for audio streaming, HFP for hands-free telephony, AVRCP for remote control, etc.).

This file summarizes key points from the Core, A2DP and HFP specs in simple terms.

---

## 2. Bluetooth Core (summary)
- Stack layers:
  - Controller (radio, Baseband, Link Manager, Controller-side HCI)
  - HCI (commands/events/data between Host and Controller)
  - Host: GAP (discovery/pairing), SDP (service discovery), L2CAP (multiplexing/segmentation), RFCOMM (serial emulation), ATT/GATT (BLE attribute profiles)
- Roles & links:
  - Classic Bluetooth: ACL (data), SCO/eSCO (synchronous voice)
  - BLE: different PHY and transport (not detailed here)
- Security:
  - Pairing, bonding, link keys, legacy PIN or Secure Simple Pairing (SSP)
  - Encryption and authentication negotiated during pairing
- Key primitives used by profiles: device discovery, service discovery (SDP), connection establishment (L2CAP channels), and transport (ACL/SCO)

---

## 3. A2DP (Advanced Audio Distribution Profile)
Plain goal: send high-quality stereo audio from a Source (phone/PC) to a Sink (headphones/speaker).

- Roles:
  - Source (SRC): the device that encodes and sends audio (e.g., phone)
  - Sink (SNK): the device that decodes and plays audio (e.g., headset, speaker)
- Codec & media:
  - SBC is the mandatory default codec for A2DP.
  - Optional codecs: AAC, aptX, LDAC, etc. (negotiated during setup).
- Protocols used:
  - AVDTP (Audio/Video Distribution Transport Protocol): manages stream setup, configuration, start/stop, and signaling for audio streams.
  - Uses L2CAP and ACL as the underlying transport for media/control.
  - AVRCP is commonly used in parallel to provide media control (play/pause/track) and metadata exchange.
- Typical sequence (simplified):
  1. Pairing/bonding (GAP) if required.
  2. Service discovery (SDP) to find A2DP service and supported codecs.
  3. Open L2CAP/AVDTP signaling channel between SRC and SNK.
  4. Negotiate codec and stream parameters via AVDTP.
  5. Open media channel (often another AVDTP channel) and start streaming encoded frames.
  6. Stop & close when done.
- Notes:
  - A2DP focuses on high-quality unidirectional media; it is not for two-way call audio.
  - Latency depends on codec, packetization, and link quality.

---

## 4. HFP (Hands-Free Profile)
Plain goal: allow a hands-free device (car kit / headset) to control phone calls and carry call audio.

- Roles:
  - Audio Gateway (AG): normally the phone; provides telephony functions.
  - Hands-Free unit (HF): headset or car kit.
- Channels:
  - RFCOMM (serial emulation) carries the AT-style control channel (call setup, status indicators, button presses).
  - SCO / eSCO provides the synchronous audio link for voice (low-latency, narrowband or enhanced).
- Typical control & audio flow (simplified):
  1. Pairing/bonding (GAP) if needed.
  2. Establish RFCOMM connection: HF <-> AG.
  3. Exchange AG/HF supported features and set up call-related indicators (battery, signal, call state).
  4. When a call starts, set up SCO/eSCO link for voice audio.
  5. Use RFCOMM/AT commands for call control (answer, hang up, caller ID, phonebook access optional).
  6. Tear down SCO and RFCOMM when finished.
- Notes:
  - HFP defines many AT-like commands and indicators (e.g., +BRSF, +CIND, +CLCC) — these carry call state and capabilities.
  - HFP supports features like voice recognition activation and wideband speech (if both sides support it via codec negotiation for mSBC).

---

## 5. Quick comparisons & where each fits
- Use A2DP when you need one-way high-quality audio streaming (music).
- Use HFP when you need two-way telephony audio + call control (hands-free calls).
- Core services (GAP/SDP/L2CAP/HCI) are reused by both profiles for discovery, negotiation and transport.

---

## 6. Short cheat-sheet sequences
- A2DP stream setup (short): Pair → SDP discover A2DP → open AVDTP signaling → negotiate codec → open media channel → start streaming.
- HFP call (short): Pair → RFCOMM connect → exchange features → incoming call: AG notifies HF → HF issues AT answer → AG opens SCO → audio flows.

---

## 7. Diagrams (Mermaid — renderable)

**Basic Bluetooth Architecture**
```mermaid
flowchart TB
  App[Application]
  Profiles[Profiles\n(A2DP, HFP, AVRCP, etc.)]
  Host[Host Stack\n(GAP, SDP, L2CAP, RFCOMM, GATT)]
  HCI[HCI]
  Controller[Controller\n(Baseband, Link Manager, Radio)]

  App --> Profiles --> Host --> HCI --> Controller
```

**A2DP High-level Flow**
```mermaid
flowchart LR
  Player[Media Player (Phone/PC)]
  A2DP_SRC[A2DP Source]
  Codec[Codec (SBC/AAC/aptX)]
  AVDTP[AVDTP (transport)]
  L2CAP[L2CAP]
  ACL[ACL Link]
  Radio[Radio]
  A2DP_SNK[A2DP Sink (Headset/Speaker)]
  Playback[Playback]
  AVRCP[AVRCP (optional control)]

  Player --> A2DP_SRC --> Codec --> AVDTP --> L2CAP --> ACL --> Radio --> A2DP_SNK --> Playback
  Player --> AVRCP --> A2DP_SNK
```

**HFP (Hands-Free) Flow**
```mermaid
flowchart LR
  HF[Hands-Free Unit (Car Kit/Headset)]
  AG[Audio Gateway (Phone)]
  RFCOMM[RFCOMM / AT commands (control)]
  SCO[SCO/eSCO (audio channel)]
  HCI[HCI & Controller (links)]

  HF -->|control: AT over RFCOMM| AG
  HF -->|audio: SCO/eSCO| AG
  HF --> HCI
  AG --> HCI
```

---

## 8. Where to read more in the source PDFs
- Core services, discovery and security: see [specs/Core_v6.0.pdf](specs/Core_v6.0.pdf).
- Media streaming details and mandatory codec (SBC): see [specs/A2DP_v1.4.1.pdf](specs/A2DP_v1.4.1.pdf).
- Hands-Free commands, indicators and audio setup (SCO/eSCO details): see [specs/HFP_v1.10.pdf](specs/HFP_v1.10.pdf).

---

If you want, I can:
- Expand each section into a line-by-line mapping to spec sections (e.g., "Core §x.y explains pairing"), or
- Export this Markdown to PDF/slide deck.

Which next action do you want?
