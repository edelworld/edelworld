# Edel Satellite — Linux amd64 manual

Edel Satellite is a single static binary that connects a headless Linux server to your Edel World account. From the web hub you get:

- **Console** — a real PTY session with `bash`, `sh`, `zsh`, `fish`, or `pwsh` (only shells actually installed).
- **Files / Edel Drive** — a two-panel file manager with **Local**, **Edel Drive**, and **Remote** sources. Remote is the server filesystem, restricted to the configured roots.

There is no GUI, no X11/Wayland dependency, no `.so` files, and no screen capture or mouse input. The binary is statically linked (`CGO_ENABLED=0`) and is distributed with a SHA-256 checksum.

- Product page: <https://edel.world/#linux>
- Releases: <https://github.com/edelworld/edelworld/releases/latest>
- Server fallback: <https://edel.world/api/download/edelsatellite-linux>

## 1. Requirements

- Linux **amd64** (x86_64).
- `systemd` for the recommended autostart (system or user mode).
- Outbound HTTPS to your Edel server (`https://edel.world` by default) and WebRTC connectivity (UDP/TCP, TURN is used when direct connectivity is not possible).
- A `devpts` PTY (`/dev/ptmx`); present on standard Debian/Ubuntu/RHEL systems.
- No extra packages: the binary is static. `curl`, `sha256sum`, and `systemctl` are used by the commands below.

## 2. Install

### From GitHub Releases

```bash
curl -fL https://github.com/edelworld/edelworld/releases/latest/download/edel-satellite-linux-amd64 \
  -o edel-satellite
chmod +x edel-satellite
sudo install -m 0755 edel-satellite /usr/local/bin/edel-satellite
```

### From the Edel server

```bash
curl -fL https://edel.world/api/download/edelsatellite-linux -o edel-satellite
chmod +x edel-satellite
sudo install -m 0755 edel-satellite /usr/local/bin/edel-satellite
```

### Verify the checksum (recommended)

```bash
curl -fL https://github.com/edelworld/edelworld/releases/latest/download/SHA256SUMS.txt \
  -o SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing
```

The same version, size, and SHA-256 are published at <https://edel.world/api/download/version> under `edelsatellite-linux`.

### Service account

The system service runs as a dedicated unprivileged user named `edel`. Create it once if it does not exist:

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin edel
```

## 3. Pair the server

1. Open the web hub and choose **Add devices** (Edel Desktop → Add devices).
2. The browser shows a **9-digit code**. It is single-use and expires quickly.
3. On the server, redeem the code:

```bash
sudo edel-satellite pair --code 123456789
```

Add `--yes` for a non-interactive script; without it the command asks you to confirm the account name shown on screen.

4. Approve the device in the browser when prompted.

After pairing, the hub lists the machine as a **Linux** device with **Console** and **Files** actions.

Notes:

- A device can be paired once. To pair it to another account, remove it in the web hub first.
- The pairing key (`satKey`) is stored only on the server, in `state.json` with mode `0600`.
- If the clock is far off, pairing fails; the agent retries after syncing time with the server.

## 4. Autostart with systemd

### System service (recommended)

Pair first (as root, as shown above), then install the unit:

```bash
sudo edel-satellite service install
sudo edel-satellite doctor
sudo systemctl status edel-satellite
```

`service install` creates:

- `/etc/edel/satellite/config.json` if missing;
- `/var/lib/edel/satellite/` and `/var/log/edel/satellite/`;
- `/etc/systemd/system/edel-satellite.service`;
- hands the config, state, and directories to the `edel` user.

The unit starts on boot (`WantedBy=multi-user.target`), restarts on failure (`Restart=always`, `RestartSec=3`), and runs with `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=read-only`, `PrivateTmp=yes`. Only the state/log directories and the configured roots are writable.

### User service (no root)

For a single-user machine you can run everything as your own account:

```bash
edel-satellite pair --code 123456789
edel-satellite service install --user-mode
edel-satellite doctor
```

This writes a unit to `~/.config/systemd/user/edel-satellite.service` and enables lingering so the agent keeps running without an open session. State lives in `~/.local/state/edel/satellite/`.

## 5. Use it from the browser

Open the hub, find the Linux device card, and choose **Console** or **Files**.

### Console

- Pick one of the shells reported by the server. Only installed shells are offered.
- Window resizing is propagated to the PTY (20–400 columns, 5–200 rows).
- Reconnecting attaches to the same running session and replays up to 256 KiB of recent output.
- **Stop** terminates the shell and its process group. Closing the browser tab only detaches; the process keeps running.
- One console session is active at a time.

### Files and Edel Drive

The two panels can show:

- **Local** — files from the browser's device.
- **Edel Drive** — your encrypted drive in the account.
- **Remote** — the Linux server, restricted to the configured roots.

Supported operations: open folder, upload/download, create folder, create file, rename, copy, move, delete (to trash), search, and open with the desktop handler when a display is available.

Remote paths are POSIX paths (`/home`, `/srv/data`). Symlinks and `..` cannot escape the configured roots.

## 6. Configuration

`/etc/edel/satellite/config.json` (mode `0600`):

```json
{
  "server": "https://edel.world",
  "name": "srv-1",
  "console": true,
  "files": true,
  "roots": ["/home", "/srv"],
  "log_level": "info"
}
```

| Field | Meaning |
|---|---|
| `server` | Edel server base URL. |
| `name` | Device name shown in the hub. Defaults to the hostname. |
| `console` | Enable the remote console. Default `true`. |
| `files` | Enable the file/Edel Drive surface. Default `true`. |
| `roots` | Absolute directories the Remote panel may access. Default `/home`. |
| `log_level` | `debug`, `info`, `warn`, or `error`. |

`roots` is the security boundary: list only the directories the operator should see. Do not add `/` unless you really intend to expose the whole filesystem.

Apply changes:

```bash
sudo systemctl restart edel-satellite
```

## 7. Command line

```text
edel-satellite run [--config PATH] [--server URL] [--name NAME]
                   [--console=true|false] [--files=true|false]
                   [--roots /home:/srv] [--log-level LEVEL] [--json]

edel-satellite pair --code 123456789 [--yes] [--config PATH]
edel-satellite status [--json]
edel-satellite doctor [--json]
edel-satellite service install|uninstall|start|stop|restart|status [--user-mode] [--purge]
edel-satellite update check|apply [--json]
edel-satellite version
```

`run` is what systemd executes; normally you do not start it by hand. `status` shows pairing state, server, and version. `doctor` checks the binary, permissions, pairing, state/log writability, roots, `/dev/ptmx`, available shells, server health, clock skew, and the systemd unit.

## 8. Files and paths

| Purpose | Path |
|---|---|
| Binary | `/usr/local/bin/edel-satellite` |
| Configuration | `/etc/edel/satellite/config.json` |
| State, including `satKey` | `/var/lib/edel/satellite/state.json` |
| Logs (5 daily files kept) | `/var/log/edel/satellite/` |
| systemd unit | `/etc/systemd/system/edel-satellite.service` |
| Trash for deleted files | `/var/lib/edel/satellite/trash/` |

User-mode paths use `~/.config/edel/satellite/` and `~/.local/state/edel/satellite/`.

Environment overrides (used by the generated units): `EDEL_SATELLITE_CONFIG`, `EDEL_SATELLITE_STATE`, `EDEL_SATELLITE_LOG_DIR`.

## 9. Updates

```bash
sudo edel-satellite update check
sudo edel-satellite update apply
```

The update metadata is signed and the downloaded binary is verified by size and SHA-256 before it atomically replaces the current executable. If the systemd unit is active, it is restarted automatically; otherwise restart the agent manually.

You can also reinstall a new release with the commands from section 2 and `sudo systemctl restart edel-satellite`.

## 10. Security model

- Only the paired operator can connect: signaling is signed and the DataChannel is end-to-end encrypted with a key derived during pairing.
- The web client cannot send arbitrary command lines. The console only starts an allowlisted, installed shell.
- File operations are confined to `roots`; `..` and symlink escapes are rejected.
- Delete moves files to the agent's trash directory; permanent deletion requires an explicit request.
- Command output, file contents, and keys are not written to logs.
- The service runs as the unprivileged `edel` user. Running it as root would give the remote console a root shell; this is not recommended and is not the default.
- The binary does not include screen capture, input injection, or a GUI stack.

## 11. Troubleshooting

Start with:

```bash
sudo edel-satellite doctor
sudo systemctl status edel-satellite
sudo journalctl -u edel-satellite -n 100 --no-pager
```

Common cases:

- **`service install` says the `edel` user does not exist** — create it with the `useradd` command in section 2.
- **The device is offline in the hub** — check `systemctl status`, outbound HTTPS, DNS, and the clock (`timedatectl`).
- **No shells in the console picker** — install at least one of `bash`, `sh`, `zsh`, `fish`, `pwsh`.
- **A directory is not visible in Remote** — add its absolute path to `roots` and restart the service.
- **Permission denied inside a root** — the `edel` user must be able to read the directory. Adjust ownership or ACLs; do not run the service as root just to bypass permissions.
- **Pairing code rejected** — codes are single-use and short-lived; create a new one in the hub. If the device was already paired, remove it in the hub first.

## 12. Uninstall

```bash
sudo edel-satellite service uninstall          # stop, disable, remove the unit
sudo edel-satellite service uninstall --purge  # also remove state and logs
sudo rm -f /usr/local/bin/edel-satellite
```

Remove the `edel` user only if nothing else uses it. Also remove the device from the web hub so the account no longer lists it.

## 13. Verification

- Release checksums: `SHA256SUMS.txt` on the Releases page.
- Live metadata: <https://edel.world/api/download/version>.
- Binary download: <https://github.com/edelworld/edelworld/releases/latest/download/edel-satellite-linux-amd64>.
- Server fallback: <https://edel.world/api/download/edelsatellite-linux>.

The source code is private; this repository is the public distribution and verification surface.
