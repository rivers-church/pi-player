# Pi-Player

A remotely controlled video and image player for Linux kiosk deployments. Runs on Arch Linux with Hyprland and exposes a web interface at `:8080` for control, playback, and settings.

---

## Provisioning a new device

Provisioning is a two-stage process: a scripted Arch install from the live ISO, followed by an automatic first-boot Ansible run that installs and configures pi-player.

### Stage 1 — Base install (from the live ISO)

Boot the target machine from an Arch Linux ISO **in UEFI mode**, connect it to ethernet (automatic), then run:

```bash
curl -fsSL pp.rivers.church/install | bash
```

The installer prompts for everything that varies per device:

| Prompt | Notes |
|---|---|
| Hostname | e.g. `pi-lounge` |
| Username + password | Used for login, sudo, and SMB credentials default |
| Root password | |
| DHCP or static IP | Static prompts pre-fill current DHCP values as defaults |
| SMB network mount | Optional — prompts for share address, credentials, domain, mount point |
| Target disk | Interactive list — all data on selected disk will be erased |

Auto-detected from your IP (no prompts needed): timezone, locale, console keymap, and fastest pacman mirrors via `reflector`.

Reboot when the installer finishes and remove the install media.

### Stage 2 — First-boot setup (automatic)

On the first boot the `pi-player-setup` systemd service runs automatically. It executes `ansible-pull` to install Hyprland, pi-player, and all dependencies from this repo, then reboots. No manual steps are required — watch progress with:

```bash
journalctl -u pi-player-setup.service -f
```

After the reboot the web interface is available at `http://<device-ip>:8080/control`.

### Working on the frontend

The pages are TypeScript, bundled by Deno into `pkg/piplayer/assets/dist/` and
baked into the binary by `go:embed`. Source lives in `frontend/`; `dist/` is
generated and not committed.

```bash
deno task build    # bundle - must run before `go build`
deno task dev      # rebundle on change
deno task check    # types
deno task lint
deno task test     # the DOM-free half of the frontend
```

`make build` and `make dev` bundle the frontend for you, and `make release-check`
bundles it before running the release checks. **`go:embed` resolves at compile
time**, so a `go build` run on its own produces a binary whose pages load
nothing — the server logs an error at startup when that has happened.

The control, settings, login and error pages use [Web
Awesome](https://webawesome.com); its icons are copied into the bundle at build
time rather than fetched from a CDN, since the players have no route to one.
The viewer deliberately uses no component library — it is a fullscreen media
surface, and the display should not be able to break because a library changed.

### Media cues

Dropping a `presentation.json` in the media directory attaches cues to items:

```json
{
  "Items": [
    {"Visual": "opening-.*", "Cues": {"timeout": "10"}},
    {"Visual": "announcement.jpg", "Cues": {"clear": "audio"}}
  ]
}
```

`Visual` is matched as a regular expression against file names, falling back to
an exact name match when it isn't a valid one. The file is re-read whenever the
playlist is scanned, so it is kept to 1 MiB, 1000 entries and 256 characters per
pattern — a real cue file is a few kilobytes, and anything past a limit is
logged and ignored rather than failing the page.

### Thumbnails

The control page and the viewer's playlist overlay show a thumbnail per item,
generated with **ffmpeg** — one frame, scaled to 320px wide, for videos and
images alike. They are made lazily on the first request for each file, at most
two at a time, and cached under `~/.cache/pi-player/thumbs`. Never in the media
directory: that is a share other people write to, and a JPEG dropped there
would come back as a playable item.

A cache entry is keyed by the file's name, size and modification time, so
replacing a file under the same name produces a new thumbnail rather than
yesterday's frame. Entries no longer matching anything in the media directory
are swept after a rescan, at most once every ten minutes.

Without ffmpeg on the device — or with `PIPLAYER_NO_THUMBS=1` set in the
systemd unit, which turns the feature off for a device too slow to enjoy it —
the pages fall back to the type icons, which is what they showed before. A file
ffmpeg cannot read does the same, and is not retried for an hour.

The viewer does not fetch thumbnails until the playlist overlay is opened. The
display is the one machine that should never be doing unnecessary work while it
is playing.

### Logging in

The first login is `admin` / `admin`; change it on the settings page. Session
cookies are signed with a key generated on first run and kept in
`~/.config/pi-player/config.json`, so a cookie from one player is worthless on
another, and replacing that file logs everyone out.

Every route needs a session except the login page and static assets. The ones
the kiosk browser needs — `/viewer`, `/ws/viewer`, `/content/`, `/thumb/`,
`/api` and `/api/dircheck` — also accept a request from localhost without one,
which is how the local Chromium reaches the viewer, fetches its playlist and
waits for the media directory to come back. Nothing else on the network can
read the media directory or take the display's websocket.

After five failed attempts a client is refused for a minute, and each further
attempt extends that. This is mostly about cost rather than guessing: checking
a password takes about a second of CPU on a slow device, so unlimited attempts
are a cheap way to keep it busy.

Traffic is plain HTTP, so treat the player's network as trusted: the password
and session cookie cross it in the clear.

The media directory is stored as a plain path in the same file. A config
written by a version that stored it as a URL falls back to the default
(`~/Documents/pi-player`) on first start; re-enter a custom one on the settings
page.

### Testing the installer in a VM

[`scripts/test-vm.sh`](scripts/test-vm.sh) wraps QEMU with UEFI firmware, a blank virtio disk, the Arch ISO, and SSH forwarding (`localhost:2222 → :22`):

```bash
# Requires: qemu-full, edk2-ovmf
scripts/test-vm.sh            # boot the VM (downloads ISO + creates disk on first run)
scripts/test-vm.sh --fresh    # wipe the disk first, for a clean install test
scripts/test-vm.sh --no-cdrom # boot the installed system without the ISO attached
```

- The target disk inside the VM is `/dev/vda` — enter that at the disk prompt.
- After install, reboot with `--no-cdrom` to boot the installed system.
- SSH into the guest with `ssh -p 2222 <username>@localhost`.
- VM artifacts (ISO, disk image, UEFI NVRAM) live under `.vm/` (gitignored).
- Tunables: `RAM`, `CPUS`, `DISK_SIZE`, `SSH_PORT` (e.g. `DISK_SIZE=40G scripts/test-vm.sh`).

For a verbose install run:

```bash
curl -fsSL pp.rivers.church/install | DEBUG=1 bash
```

#### Testing network mounts in the VM

The VM uses QEMU user-mode NAT — it cannot reach your LAN directly. However, `10.0.2.2` is always the host machine's address as seen from inside the VM, so you can expose a Samba share on your host and mount it from the VM without any networking changes.

**1. Create a test share on your host** (one-time setup):

```bash
mkdir -p /tmp/pi-player-test

# Create a Samba password for your current host user.
# Use this same password when install.sh prompts for the share password.
sudo smbpasswd -a $USER
```

Add to `/etc/samba/smb.conf`:
```ini
[pi-player-test]
    path = /tmp/pi-player-test
    read only = no
    browsable = yes
    valid users = YOUR_HOST_USERNAME
```

Then start Samba:
```bash
sudo systemctl start smb
```

**2. During the VM install**, when `install.sh` asks for the share details:
- Share address: `//10.0.2.2/pi-player-test`
- Username: your host machine username (the one you ran `smbpasswd -a` for)
- Password: the Samba password you set above

`10.0.2.2` is QEMU's fixed gateway address — it always points to the host regardless of your LAN subnet, so this works on any machine running the VM.

**Stop the test share when done:**
```bash
sudo systemctl stop smb
```

---

## Fleet maintenance

Once devices are provisioned, use the push-mode maintenance playbook to make changes across your fleet from a control machine (laptop or server).

### Setup (once per control machine)

1. **Install Ansible:**
   ```bash
   # Arch
   sudo pacman -S ansible
   # macOS
   brew install ansible
   ```

2. **Create your inventory** from the example:
   ```bash
   cp ansible/inventory.example.yml ansible/inventory.yml
   ```
   Edit `ansible/inventory.yml` to add your device IPs grouped by location. This file is gitignored — it stays on your machine.

3. **Create your secrets file** from the example:
   ```bash
   cp ansible/secrets.example.yml ansible/secrets.yml
   ```
   Edit `ansible/secrets.yml` with the values you want to change. This file is also gitignored.

### Running maintenance

All Ansible commands must be run from the `ansible/` directory so that `ansible.cfg` is picked up automatically.

Include only the sections in `secrets.yml` for changes you want to apply — omitted sections are skipped entirely.

```bash
cd ansible

# Apply to all devices
ansible-playbook -i inventory.yml maintenance.yml \
  --extra-vars "@secrets.yml" -K

# Apply to a single location only
ansible-playbook -i inventory.yml maintenance.yml \
  --extra-vars "@secrets.yml" -K --limit lounge
```

`-K` prompts for the sudo password on the target devices.

### Available maintenance tasks

| Variable in `secrets.yml` | Effect |
|---|---|
| `mount_what`, `mount_where`, `mount_user`, `mount_password`, `mount_domain` | Add or update the SMB network mount |
| `update_hyprland_config` | On by default: replaces `~/.config/hypr/hyprland.lua` with `scripts/hyprland.lua`, keeping a backup of the old file. Applies after a reboot |
| `dns_servers` | Replace the DNS servers of statically configured devices (a list) |
| `device_location` | Update the location label in the pi-player web interface |
| `new_hostname` | Change the device hostname |
| `user_password` | Rotate the user account password |

See [`ansible/secrets.example.yml`](ansible/secrets.example.yml) for the full format and comments.

---

## Documentation

- [`docs/INSTALL.md`](docs/INSTALL.md) — Detailed installation and troubleshooting guide
- [`docs/REMOTE_ADMIN.md`](docs/REMOTE_ADMIN.md) — SSH-based remote administration commands
- [`docs/DEBUG.md`](docs/DEBUG.md) — Local and remote debugging with Neovim/VSCode

## Releasing locally

GitHub Actions are off; run `make release-check` locally.
From a clean `master` matching `origin/master`, run `make release VERSION=vX.Y.Z CONFIRM=1` with an authenticated `gh` CLI.
It checks and builds `pi-player`, then pushes an annotated tag and publishes the binary; add `DRY_RUN=1` to preview the commands.
Provisioning and maintenance download the stable release as `latest`; `-rcN` builds are published as prereleases and do not replace it.
