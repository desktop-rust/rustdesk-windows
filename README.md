# RustDesk 1.5.5 — Self-Hosted Remote Desktop Suite

**RustDesk** (`rustdesk/rustdesk` **1.5.5**, AGPL-3.0) combines a **Flutter / Dart** desktop interface with a Rust P2P networking engine for zero-dependency remote support without third-party cloud lock-in.

<img width="1368" height="684" alt="images1" src="https://github.com/user-attachments/assets/d76a859a-a3f1-4c64-b2bb-a67757f913e8" />

## Self-Hosted Relay & Codec Pipeline

- **Private Rendezvous Control**: Connect directly via UDP hole-punching or route through your own `hbbs` ID server and `hbbr` relay server with Curve25519 public-key verification.
- **Hardware Video Encoding**: Prioritizes AV1 and H.265 hardware encoders for crisp 60 FPS multi-monitor sessions over constrained links, falling back cleanly to VP9.
- **Unattended Fleet Access**: Supports permanent passwords, 2FA verification, clipboard sync, and direct file transfer across x64 desktops, Linux, macOS, and mobile clients.

<img width="739" height="415" alt="image" src="https://github.com/user-attachments/assets/056e0deb-47dc-41ef-84a5-729a43b12b54" />

## Dart Transport Diagnostics Tool

Run the included **Dart** preflight helper (`Dart 3.4+`) to validate your self-hosted relay ports (`21115`–`21119`) and codec policy before rolling out portable clients:

<img width="986" height="743" alt="image" src="https://github.com/user-attachments/assets/cff0687d-a3eb-4749-b0a3-5c8d105a5522" />

```bash
dart pub get
dart run bin/rd_diag.dart --host relay.corp.local --codec av1 --bitrate-kbps 8500
```

<img width="1600" height="500" alt="image" src="https://github.com/user-attachments/assets/058dacd8-117b-4a7a-bcb2-da1ccb74843e" />
