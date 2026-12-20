# Edel World

Private, post-quantum encrypted, code-only communication in one place: **end-to-end encrypted 1:1 chat**, an **encrypted drive**, and **remote access to your own PC and Linux servers**. One account and one key ring across four surfaces: **Edel Chat** (web, Android, iPhone PWA), **Edel Drive** (Windows; Drive/files on Linux via Satellite; Edel Droid Android dev APK), **Edel Desktop** (Windows PC from the browser), and **Edel Satellite** (Linux console + Drive/files, no screen capture). Platforms: web (Windows/macOS/Linux), Android, Windows, Linux; iPhone uses the PWA in Safari (no native iOS app by policy).

**Website: [edel.world](https://edel.world)**

The server relays opaque envelopes and opaque blobs; it never holds your private keys and cannot read messages, file names, or file contents. Offline messages are deleted after the recipient confirms delivery.

## Download

Every release is published here, in **[Releases](https://github.com/edelworld/edelworld/releases/latest)**. The links below always point to the latest published build:

| Product | Platform | Download |
|---|---|---|
| **Edel Drive** | Windows 10/11 | [EdelDrive-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelDrive-setup.exe) |
| **Edel Desktop** | Windows 10/11 | [EdelDesktop-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelDesktop-setup.exe) |
| **Edel Satellite** | Linux amd64 (console + files) | [edel-satellite-linux-amd64](https://github.com/edelworld/edelworld/releases/latest/download/edel-satellite-linux-amd64) |
| **Edel AI** (preview) | Windows 10/11 x64 | [EdelAI-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelAI-setup.exe) |
| **Edel AI console** (preview) | Linux amd64 | [edel_ai_amd64](https://github.com/edelworld/edelworld/releases/latest/download/edel_ai_amd64) |
| **Edel Chat** (dev APK) | Android | [EdelWorld_dev.apk](https://github.com/edelworld/edelworld/releases/latest/download/EdelWorld_dev.apk) |
| **Edel Droid** (Drive & Desktop, dev APK) | Android | [EdelDroid_dev.apk](https://github.com/edelworld/edelworld/releases/latest/download/EdelDroid_dev.apk) |

Android users can also install Edel Chat as a PWA from the browser; iPhone uses the PWA in Safari. Install page: [edel.world/apk.html](https://edel.world/apk.html). Release notes list the exact version and SHA-256 of every asset. The same metadata is available at [`https://edel.world/api/v2/system/download/version`](https://edel.world/api/v2/system/download/version) (Drive/Desktop/Satellite).

## Edel AI (in development; preview builds)

Edel AI is Edel World's own local AI agent layer (in development): a Go core/gateway with its own orchestrator, OpenAI-compatible providers, direct HTTP API tools, toolcall_mode (deny, confirm, allow) without PIN, allowlist, audit journal and kill switch. It serves a loopback web UI and installable PWA at http://127.0.0.1:13335/app/ (Aurora Dark/Light, tabs Edel AI / Status / About, [Edel AI | Edel World] launcher without iframe, 11 forms, five languages). Optional adapters are data-only JSON manifests (edel-ai.adapter/v1) registered only after explicit consent; the core never bundles, downloads or executes third-party agents, engines, models or scripts. Text-first; the voice engine is postponed. No Python, no access scripts, no PIN.

- Product page: [edel.world/edel-ai.html](https://edel.world/edel-ai.html)
- Status: **in development**. On the main site the Edel AI download button shows "In development. Coming soon" until final user verification. Preview builds below are for preview and have not passed final verification.
- Windows preview installer: [EdelAI-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelAI-setup.exe) (per-user Inno Setup; `edel-ai.exe`, `edel-ai-service.exe`; selected icon v01 Aurora Core; Start Menu shortcut runs `edel-ai.exe web`; shows the license agreement with the **Disclaimer** and third-party components/adapters sections in EN/RU/DE/FR/ZH before installation; stored under `licenses\eula-edelai-*.txt`)
- Linux amd64 console preview: [edel_ai_amd64](https://github.com/edelworld/edelworld/releases/latest/download/edel_ai_amd64) (static binary; same permissions/confirmations/audit/kill switch; also serves the local web UI with `web --no-open`; cross-compiled preview, Linux smoke was not part of this preview)
- Checksums: [SHA256SUMS.txt](https://github.com/edelworld/edelworld/releases/latest/download/SHA256SUMS.txt) — verify before running. Edel AI SBOM and manifest are kept under `edel_ai_dist/` in this distribution repository.
- **Disclaimer:** Edel AI answers and automated actions can be wrong or unexpected; the software is provided **as is** and used at your own risk. Actions on your home, devices, files, console and external APIs are your responsibility. Do not use it for life-critical, medical, fire, security, alarm, lock, vehicle, industrial or financial systems. Third-party components and adapters are independent products with their own licenses; they are not included in Edel AI, are not downloaded, installed or updated by the core, are not affiliated with or endorsed by Edel, and their publishers are responsible for them. Optional adapters are data-only manifests (edel-ai.adapter/v1) with explicit consent; the core never executes code, scripts or commands from a manifest.
- Preview limits: the Windows installer is an unsigned preview (no Authenticode signature); Linux build is a cross-compiled preview (Linux smoke not performed); final verification and release notes are pending. The voice engine is postponed and not being built now. No third-party components are bundled.

## Edel Satellite (Linux amd64)

One static binary for headless Linux servers: remote **console (PTY)** and **Edel Drive / files** in the browser. No GUI, X11/Wayland, or shared libraries. Screen capture and mouse input are not included.

```bash
curl -fL https://github.com/edelworld/edelworld/releases/latest/download/edel-satellite-linux-amd64 -o edel-satellite
chmod +x edel-satellite
sudo install -m 0755 edel-satellite /usr/local/bin/edel-satellite
sudo useradd --system --create-home --shell /usr/sbin/nologin edel   # once, if missing
sudo edel-satellite pair --code 123456789                            # 9-digit code from the hub
sudo edel-satellite service install
sudo edel-satellite doctor
```

The pairing code is created in the web hub under **Add devices**. Then open the Linux device card and use **Console** or **Files**. Full guide: **[EDEL-SATELLITE.md](EDEL-SATELLITE.md)**. Server fallback for the binary: [`/api/v2/system/download/edelsatellite-linux`](https://edel.world/api/v2/system/download/edelsatellite-linux).

## Surfaces

- **Edel Chat** — 1:1 end-to-end encrypted chat on web, Android (APK/PWA) and iPhone (PWA); no Google Play Services, no groups or channels. Text, images, files, voice messages, and 1:1 calls.
- **Edel Drive** — Windows app that mounts an encrypted drive as a folder (two storage modes: encrypted cloud or zero-storage gateway). Names and content are sealed on the device. On Linux, Edel Drive/files are available through Edel Satellite; on Android, Edel Droid (Drive & Desktop) is a dev APK.
- **Edel Desktop** — Windows satellite for browser-based remote access to your own PC: screen, two-panel file manager, cmd/PowerShell console, with lossless WebRTC tiles.
- **Edel Satellite** — Linux/amd64 satellite for remote console (PTY) and Edel Drive/file access; one static binary, two panels, no screen capture.
- **Edel Droid** — Android satellite (Drive & Desktop) published as a dev APK on the install page: file sync and remote access to the Android device.
- **Edel AI** (in development) — your own local AI agent layer over Edel World: own Go core/orchestrator, direct HTTP API tools, `toolcall_mode` without PIN, audit, kill switch, loopback web UI/PWA and optional data-only adapters; preview builds on the Edel AI page.

There is **no native iOS app and none is planned**. iPhone users stay in Safari with the web client/PWA; macOS uses the web client; Android uses Edel Chat (APK/PWA) and optionally Edel Droid (dev APK); Linux uses the web client or Edel Satellite for console and file access.

## Verifiability

- Signed web manifest: [`/manifest.json`](https://edel.world/manifest.json) and [`/manifest.sig`](https://edel.world/manifest.sig).
- Installer version, size, and SHA-256: [`/api/v2/system/download/version`](https://edel.world/api/v2/system/download/version) (includes `edelsatellite-linux`).
- Claim → artifact matrix: [edel.world/verification.html](https://edel.world/verification.html).
- Server health and build: [`/api/v2/system/health`](https://edel.world/api/v2/system/health).

## Security model (short)

Ed25519 + X25519 + XChaCha20-Poly1305, Argon2id for the master password, and a signed envelope checked before decryption. The transport is HTTP long-poll with an ECDH-derived session key and a pinned server key; TLS is an optional additional layer. Two layers of post-quantum encryption (`XChaCha20-Poly1305` inside `AES-256-GCM`) are enabled in all clients. The session key is established with a hybrid `X25519 + ML-KEM-768` exchange (FIPS 203), and long-lived prekey bundles are signed with `ML-DSA-44`; per-message signatures stay Ed25519.

The project does not claim what it cannot prove: there is no external audit, no public source repository, and no bug bounty. Known limits are listed honestly in [`audit.md`](https://edel.world/verification.html).

## Buy access and invitations

Access is by code only — paid or by invitation. Packages are one-time purchases, not a subscription.

- **Buy access:** [edel.world/#access](https://edel.world/#access)
- **Buy invitations:** [edel.world/#access](https://edel.world/#access)

Payment is accepted in USDC or USDT on Base. The exact packages and live prices are shown on the website.

## Links

- Website — [edel.world](https://edel.world)
- Verify — [edel.world/verification.html](https://edel.world/verification.html)
- About — [edel.world/about.html](https://edel.world/about.html)

## Contact

**Contact   EDEL CHAT : support@edel**

## Status

The source code is private. This repository is the public distribution and verification surface: release binaries, checksums, the Edel Satellite manual, and the official download links. No source code is published here.