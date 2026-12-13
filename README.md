# Remotix — Zero-Trust Cross-Platform Remote Desktop

> **Download Portal:** **[https://minjxnx.github.io/remotix-releases/](https://minjxnx.github.io/remotix-releases/)**  
> **Active Release:** `0.1.0+f69f5cb` (`latest-build`) · **Published:** `2026-12-13T08:31:43Z`

**Remotix** is a fast, lightweight remote desktop application (inspired by AnyDesk and RustDesk) engineered with **Rust, Tauri v2, and React/TypeScript**. It lets you securely view and control desktops across **Windows**, **macOS**, and **Linux** over your local network or behind NAT/firewalls using end-to-end encryption.

---

## Download Latest Installers (`0.1.0+f69f5cb`)

| Operating System | Package Type | Size | Download Link | SHA-256 (Prefix) |
| :--- | :--- | :--- | :--- | :--- |
| **Windows** | NSIS Installer (.exe) | 3.8 MB | [`Remotix-Windows-x64-Setup.exe`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Windows-x64-Setup.exe) | `c9c4e9f8cd57...` |
| **Windows** | Portable Single Executable (.exe) | 15.6 MB | [`Remotix-Windows-x64-Portable.exe`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Windows-x64-Portable.exe) | `bfe31f90d940...` |
| **Windows** | Session-0 Service Binary (.exe) | 1.2 MB | [`Remotix-Windows-x64-Service.exe`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Windows-x64-Service.exe) | `30e5f8ac4011...` |
| **Linux** | Portable AppImage (x86_64) | 82.2 MB | [`Remotix-Linux-x86_64.AppImage`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Linux-x86_64.AppImage) | `c763f287a107...` |
| **Linux** | Debian / Ubuntu Package (.deb) | 8.1 MB | [`Remotix-Linux-amd64.deb`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Linux-amd64.deb) | `879e84a9e455...` |
| **Linux** | Binary Archive (.tar.gz) | 7.8 MB | [`Remotix-Linux-x86_64.tar.gz`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-Linux-x86_64.tar.gz) | `a838c6460e09...` |
| **macOS** | Universal Disk Image (.dmg) | 11.4 MB | [`Remotix-macOS-Universal.dmg`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-macOS-Universal.dmg) | `e55814df0e18...` |
| **macOS** | App Bundle Archive (.app.tar.gz) | 11.3 MB | [`Remotix-macOS-Universal.app.tar.gz`](https://github.com/Minjxnx/remotix-releases/releases/download/latest-build/Remotix-macOS-Universal.app.tar.gz) | `bb8437cf35ed...` |
| **Integrity & Updates** | Checksums + JSON Manifest | — | [`SHA256SUMS.txt`](https://minjxnx.github.io/remotix-releases/SHA256SUMS.txt) · [`latest.json`](https://minjxnx.github.io/remotix-releases/latest.json) | Full hashes inside |

Or use the **OS-auto-detecting Download Webpage** at **[https://minjxnx.github.io/remotix-releases/](https://minjxnx.github.io/remotix-releases/)**.

---

## Product Capabilities

- **Cross-OS Screen Streaming & Control (Windows · macOS · Linux)**
  - Native screen capture (`xcap`: DXGI/WGC on Windows, ScreenCaptureKit on macOS, X11 & PipeWire Wayland Portal on Linux) paired with a custom **64×64 dirty-tile LZ4 + RGB565** encoder and adaptive frame pacing.
  - Multi-monitor switcher (`Display 1 | Display 2 | All`), normalized `[0..1]` pointer mapping (`MOUSEEVENTF_VIRTUALDESK` on Windows), Fit-to-Window vs `1:1` Pixel view, View-Only safety toggle, and **65+ cross-OS physical scancodes** including automatic **`Cmd ↔ Ctrl`** mapping for macOS controllers/hosts.
- **Zero-Trust End-to-End Encryption (E2EE)**
  - Every device generates a persistent **Ed25519** cryptographic identity mapped to a deterministic **9-digit Remotix ID** (e.g., `482 910 374`) and human-verifiable peer fingerprint.
  - Sessions negotiate ephemeral **X25519** shared keys + **HKDF-SHA256** directional **ChaCha20-Poly1305 AEAD** ciphers—keeping video frames, mouse/keyboard events, clipboard data, chat, and files unreadable to any relay server.
  - Supports interactive **Host Consent Modals** (granular toggles for Input Control, Clipboard, File Manager, Audio, and Privacy Curtain flag) as well as **Argon2id** challenge-response password authentication for unattended access.
- **Instant LAN Discovery + Global Relay Traversal**
  - Automatic zero-config LAN discovery via UDP `7070` / mDNS beacons for sub-5ms direct local TCP sessions.
  - **RFC 5389 STUN** NAT public-endpoint probing + persistent WebSocket signaling and **zero-knowledge TLS/WSS Rendezvous Relay** fallback when devices sit on separate networks.
  - Includes a self-hostable Docker Compose + Caddy automatic HTTPS relay server.
- **Built-In Collaboration & Media Tools**
  - **Dual-Pane File Manager & Drag-and-Drop**: Upload/download files across OSes in verified `64 KB` chunks with per-transfer SHA-256 verification and cancel cleanup.
  - **Bidirectional Clipboard Sync**: Synchronizes plain text and PNG images with SHA-256 digest loop prevention.
  - **In-Session E2EE Chat Drawer**: Encrypted real-time messaging alongside remote desktop control.
  - **System Audio Forwarding & Recording**: `cpal` host loopback audio streamed over an encrypted audio channel to Web Audio, plus client-side `.webm` session recording.
- **Elevated OS Background Services & Permissions**
  - **Windows (`RemotixService`)**: Optional Session-0 Windows SCM background service unlocking pre-login Winlogon access, UAC secure desktop visibility, and **`Ctrl+Alt+Del` (`SendSAS`)** via named pipe.
  - **macOS**: Guided TCC Permissions Onboarding (Screen Recording + Accessibility status & System Settings deep links) plus `launchd` LaunchDaemon helper.
  - **Linux**: `systemd --user` background agent unit and XDG Portal `restore_token` persistence so Wayland screen sharing stays authorized across reconnects.

---

## First-Launch & Checksum Verification

### Verify Download Integrity
```bash
curl -fsSLO https://minjxnx.github.io/remotix-releases/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
```
On Windows PowerShell:
```powershell
Get-FileHash .\Remotix-Windows-x64-Setup.exe -Algorithm SHA256
```

### OS-Specific Setup Notes
- **Windows**: Standard SmartScreen notice appears on unsigned binaries (`More info -> Run anyway`). To interact with elevated apps, UAC prompts, or lock screens, open **Settings -> OS Service & Permissions** inside Remotix and click **Install & Start Service**.
- **macOS (Apple Silicon & Intel)**: Without Apple Developer notarization certificates, clear macOS Gatekeeper quarantine once after dragging to `/Applications`:
  ```bash
  xattr -cr /Applications/Remotix.app
  ```
  Then grant **Screen Recording** and **Accessibility** access using the in-app Permissions Wizard.
- **Linux**: Built on `ubuntu-22.04` for wide distro compatibility.
  - AppImage: `chmod +x Remotix-Linux-x86_64.AppImage && ./Remotix-Linux-x86_64.AppImage`
  - Debian/Ubuntu: `sudo apt install ./Remotix-Linux-amd64.deb`
  - Wayland users: Authorize screen sharing once inside Settings to persist your `restore_token`.

---

## Update Channels & Automation

This repository hosts both **Stable Releases** (`v*.*.*` git tags) and **Latest Main Branch Builds** (`latest-build`). Every new build updates:
- [`https://minjxnx.github.io/remotix-releases/`](https://minjxnx.github.io/remotix-releases/) — Auto-updating download portal webpage
- [`https://minjxnx.github.io/remotix-releases/latest.json`](https://minjxnx.github.io/remotix-releases/latest.json) — In-app update check manifest
- [`https://minjxnx.github.io/remotix-releases/channels.json`](https://minjxnx.github.io/remotix-releases/channels.json) — Channel index (`stable` & `nightly`)
- [`https://minjxnx.github.io/remotix-releases/SHA256SUMS.txt`](https://minjxnx.github.io/remotix-releases/SHA256SUMS.txt) — Signed SHA-256 verification sums
