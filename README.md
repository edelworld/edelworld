# Edel World

Private, code-only communication in one place: **end-to-end encrypted chat**, an **encrypted drive**, and **remote access to your own PC and Linux servers**. One account and one key ring across four surfaces: **Edel Chat**, **Edel Drive**, **Edel Desktop**, and **Edel Satellite**.

**Website: [edel.world](https://edel.world)**

The server relays opaque envelopes and opaque blobs; it never holds your private keys and cannot read messages, file names, or file contents. Offline messages are deleted after the recipient confirms delivery.

## Download

Every release is published here, in **[Releases](https://github.com/edelworld/edelworld/releases/latest)**. The links below always point to the latest published build:

| Product | Platform | Download |
|---|---|---|
| **Edel World** (chat) | Android 7+ (APK) | [EdelWorld.apk](https://github.com/edelworld/edelworld/releases/latest/download/EdelWorld.apk) |
| **Edel Drive** | Windows 10/11 | [EdelDrive-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelDrive-setup.exe) |
| **Edel Desktop** | Windows 10/11 | [EdelDesktop-setup.exe](https://github.com/edelworld/edelworld/releases/latest/download/EdelDesktop-setup.exe) |
| **Edel Satellite** | Linux amd64 (console + files) | [edel-satellite-linux-amd64](https://github.com/edelworld/edelworld/releases/latest/download/edel-satellite-linux-amd64) |

Release notes list the exact version and SHA-256 of every asset. The same metadata is available at [`https://edel.world/api/download/version`](https://edel.world/api/download/version) (Drive/Desktop/Satellite) and [`https://edel.world/api/apk/version`](https://edel.world/api/apk/version) (Android).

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

The pairing code is created in the web hub under **Add devices**. Then open the Linux device card and use **Console** or **Files**. Full guide: **[EDEL-SATELLITE.md](EDEL-SATELLITE.md)**. Server fallback for the binary: [`/api/download/edelsatellite-linux`](https://edel.world/api/download/edelsatellite-linux).

## Surfaces

- **Edel Chat** — browser and Android APK; no Google Play Services. Text, images, files, voice messages, and 1:1 calls.
- **Edel Drive** — Windows app that mounts an encrypted drive as a folder. Names and content are sealed on the device.
- **Edel Desktop** — Windows satellite for browser-based remote access to your own PC, with lossless WebRTC tiles.
- **Edel Satellite** — Linux/amd64 satellite for remote console and Edel Drive/file access; one static binary, no screen capture.

There is **no iOS app and none is planned**. iPhone users stay in Safari with the web client; macOS uses the web client, and Linux uses the web client or Edel Satellite for console and file access.

## Verifiability

- Signed web manifest: [`/manifest.json`](https://edel.world/manifest.json) and [`/manifest.sig`](https://edel.world/manifest.sig).
- APK version, size, and SHA-256: [`/api/apk/version`](https://edel.world/api/apk/version).
- Installer version, size, and SHA-256: [`/api/download/version`](https://edel.world/api/download/version) (includes `edelsatellite-linux`).
- Claim → artifact matrix: [edel.world/verification.html](https://edel.world/verification.html).
- Server health and build: [`/api/health`](https://edel.world/api/health).

## Security model (short)

Ed25519 + X25519 + XChaCha20-Poly1305, Argon2id for the master password, and a signed envelope checked before decryption. The transport is HTTP long-poll with an ECDH-derived session key and a pinned server key; TLS is an optional additional layer. Double encryption (`XChaCha20-Poly1305` inside `AES-256-GCM`) is enabled in all clients.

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

**Contact   EDEL CHAT : ed1qx3808gg2jy2z2dndd7cutanfejm6sq2fq0zzzc3**

## Status

The source code is private. This repository is the public distribution and verification surface: release binaries, checksums, the Edel Satellite manual, and the official download links. No source code is published here.