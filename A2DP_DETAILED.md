# A2DP Detailed Flow (Signaling vs Media) — Plain English + Diagrams

This document explains A2DP flow in more detail: the separation between signaling (control) and media (audio payload), the AVDTP state transitions, and Android mapping.

---

## 1) Key concepts
- Signaling (AVDTP control): used to discover stream endpoints, exchange capabilities (codecs, sample rates, channel modes) and control stream state (OPEN, START, SUSPEND, CLOSE).
- Media (AVDTP media): carries the encoded audio frames (SBC/AAC/aptX/etc.). Media is packetized and sent over L2CAP/ACL to the remote sink.
- L2CAP: multiplexes channels for different protocols (SDP, RFCOMM, AVDTP signaling, AVDTP media).
- Jitter buffer (sink-side): smooths arrival time variations before decoding/playback.

---

## 2) Logical channels (high-level)

```mermaid
flowchart LR
  SRC["A2DP Source (phone)"]
  SNK["A2DP Sink (headset)"]
  SDP["SDP (service discovery)"]
  AV_SIG["AVDTP Signaling\n(control)"]
  AV_MEDIA["AVDTP Media\n(media payload)"]
  L2CAP["L2CAP / ACL Link"]

  SRC -->|SDP discover| SDP
  SRC -->|open| AV_SIG
  AV_SIG --> L2CAP
  AV_MEDIA --> L2CAP
  L2CAP --> SNK
  SRC --> AV_MEDIA
```

Notes: SDP is used early to find A2DP service and endpoints. AVDTP signaling and media are separate logical streams transported by L2CAP.

---

## 3) AVDTP state-machine (simplified)
- IDLE: no stream configured.
- CONFIGURED: remote and local endpoints configured (codec params exchanged via SET_CONFIGURATION).
- OPEN: L2CAP channels established (signaling + media channel opened).
- STARTED: streaming media packets flow.

```mermaid
flowchart LR
  IDLE[["IDLE"]]
  CFG[["CONFIGURED"]]
  OPEN[["OPEN"]]
  STARTED[["STARTED"]]

  IDLE --> CFG["SET_CONFIGURATION"]
  CFG --> OPEN["OPEN (L2CAP media channel)"]
  OPEN --> STARTED["START (media flow)"]
  STARTED --> OPEN["SUSPEND"]
  OPEN --> IDLE["CLOSE / RECONFIGURE"]
```

---

## 4) Typical A2DP control + media message sequence
This shows the common sequence of messages between Source and Sink during setup and streaming.

```mermaid
sequenceDiagram
  participant SRC as Source (A2DP)
  participant SNK as Sink (A2DP)
  participant SDP as SDP

  Note over SRC,SDP: 1. Discover services/stream endpoints
  SRC->>SDP: SDP Service Search for A2DP
  SDP-->>SRC: A2DP service record(s)

  Note over SRC,SNK: 2. Establish AVDTP signaling channel (L2CAP)
  SRC->>SNK: L2CAP Connect (AVDTP signaling)
  SNK-->>SRC: L2CAP Connect Ack

  Note over SRC,SNK: 3. Discover endpoints & capabilities
  SRC->>SNK: AVDTP DISCOVER
  SNK-->>SRC: AVDTP DISCOVER RESPONSE (endpoints)
  SRC->>SNK: AVDTP GET_CAPABILITIES (select endpoint)
  SNK-->>SRC: AVDTP CAPABILITIES (codec list)

  Note over SRC,SNK: 4. Configure chosen stream (codec params)
  SRC->>SNK: AVDTP SET_CONFIGURATION (codec config)
  SNK-->>SRC: AVDTP SET_CONFIGURATION ACCEPT

  Note over SRC,SNK: 5. Open media channel
  SRC->>SNK: AVDTP OPEN (open media L2CAP channel)
  SNK-->>SRC: AVDTP OPEN ACCEPT

  Note over SRC,SNK: 6. Start streaming
  SRC->>SNK: AVDTP START
  SNK-->>SRC: AVDTP START ACCEPT
  loop streaming
    SRC->>SNK: AVDTP MEDIA (encoded frames)
  end

  Note over SRC,SNK: 7. Suspend / Stop
  SRC->>SNK: AVDTP SUSPEND
  SNK-->>SRC: AVDTP SUSPEND ACCEPT
  SRC->>SNK: AVDTP CLOSE
  SNK-->>SRC: AVDTP CLOSE ACCEPT
```

Notes: Error handling and reconfiguration (SET_CONFIGURATION during active sessions) are possible. The above omits lower-level L2CAP/HCI setup ACKs for clarity.

---

## 5) Media transport details (packet path)
- On the Source: PCM -> encoder (SBC/etc.) -> AVDTP media payload -> L2CAP segmentation -> HCI -> Controller -> Radio.
- On the Sink: Radio -> Controller/HCI -> L2CAP -> AVDTP media payload -> jitter buffer -> decoder -> PCM -> playback.

```mermaid
flowchart LR
  PCM_SRC["PCM frames\n(Media app)"]
  ENCODER["Encoder (SBC/AAC/aptX)"]
  AVDTP_MEDIA["AVDTP Media Packetization"]
  L2CAP["L2CAP (fragment/seg)"]
  HCI["HCI -> Controller"]
  RADIO["Radio (air)"]
  REMOTE["Sink Receiver & Jitter Buffer"]
  DECODER["Decoder -> PCM"]
  PLAY["Speaker/Playback"]

  PCM_SRC --> ENCODER --> AVDTP_MEDIA --> L2CAP --> HCI --> RADIO --> REMOTE --> DECODER --> PLAY
```

---

## 6) Android implementation mapping (where signaling vs media live)
- Signaling (AVDTP control): handled by Bluetooth system components (Framework service e.g., `BluetoothA2dpService` or `bluetooth_audio` provider) and the native Bluetooth stack — it sets up endpoints and negotiates codecs.
- Media encoding: can be done either in the Bluetooth stack (software encoder in native stack) or in the Audio HAL (offload to DSP/hardware). After encoding, the encoded frames are given to the Bluetooth stack for AVDTP media transport.
- Media transport: implemented in the native Bluetooth stack and HCI layer; Android framework controls stream lifecycle (start/stop) and media routing.

```mermaid
flowchart LR
  APP["Media App (ExoPlayer/MediaPlayer)"]
  AUDIOF["AudioFlinger / Audio HAL"]
  BT_FW["Bluetooth Framework\n(BluetoothA2dpService)"]
  BT_NATIVE["Bluetooth Native Stack\n(AVDTP/A2DP SRC)"]
  HCI["HCI / Controller"]
  RADIO["Radio"]
  SINK["Remote A2DP Sink"]

  APP --> AUDIOF --> BT_FW --> BT_NATIVE --> HCI --> RADIO --> SINK
  AUDIOF -->|offload encoded frames| BT_NATIVE
  BT_FW -->|control| BT_NATIVE
```

---

## 7) Latency, buffers and practical behaviour
- Latency contributors: encoder delay, packetization interval, ACL retransmissions, jitter buffer size at sink, decoding delay.
- For low-latency use cases some vendors use proprietary codecs or reduce frame sizes and sink jitter buffer to optimize.
- If metadata/control (AVRCP) is used, AVRCP commands travel over separate control channels (often via the Bluetooth framework / AVRCP service) and do not carry media payload.

---

## 8) Want a sequence diagram with exact AVDTP signal names and parameters?
I can produce a finer-grained sequence diagram that includes AVDTP signal names with example payload fields (e.g., SEP ID, codec type, media MTU, fragmentation) and show mapping to L2CAP/HCI events. Let me know how deep you want the protocol details (e.g., include exact AVDTP packet field names).

---

## 9) A2DP AOSP File/Class Sequence (Beginner Reference)

```mermaid
sequenceDiagram
  participant App as App (MediaPlayer/ExoPlayer)
  participant AF as AudioFlinger/AudioPolicyManager.cpp
  participant A2dpJava as BluetoothA2dpService.java / A2dpService.java
  participant AudioProv as BluetoothAudioProvider.java
  participant JNI as com_android_bluetooth_a2dp.cpp
  participant Btif as btif_a2dp_source.cc / btif_av.cc
  participant Avdt as avdt_api.c / avdt_scb.c
  participant Codec as btif_a2dp_codec.cc
  participant L2CAP as l2c_api.c
  participant HCI as hcicmds.c
  participant Ctrl as Bluetooth Controller/Radio

  App->>AF: Play audio (PCM)
  AF->>A2dpJava: Route to Bluetooth
  A2dpJava->>AudioProv: Setup audio path
  AudioProv->>JNI: Start A2DP (JNI call)
  JNI->>Btif: Native A2DP start
  Btif->>Avdt: AVDTP signaling (DISCOVER, SET_CONFIG, OPEN, START)
  Btif->>Codec: Configure/encode audio
  Avdt->>L2CAP: Open L2CAP channels
  Codec->>L2CAP: Send encoded frames
  L2CAP->>HCI: Packetize for controller
  HCI->>Ctrl: Transmit over radio
  Note over Ctrl: Remote sink receives, decodes, plays audio
```
