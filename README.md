# OneDrive for Linux — Comprehensive Setup & Examples

WARNING: this repository contains example files and installation instructions.

Contents
- `config.sample`: example client configuration (copy to `~/.config/onedrive/config`).
- `sync_list.sample`: example `sync_list` usable by the client.
- `bin/`: helper scripts to install into `~/.local/bin`.
- `systemd/onedrive.service`: user-level `systemd` unit template.

Overview of `%h` in `systemd` units
%h expands to the user's home directory when the unit runs as a user unit.
For example, for user `alice` with home `/home/alice`, `%h/.local/bin/...`
becomes `/home/alice/.local/bin/...`.

Quick example (conventions used below)
- example user: `alice` (home: `/home/alice`)
- example device: `/dev/sdb2`
- mapper name: `sec`
- example mount point: `/home/alice/sec`
- example config dir: `/home/alice/.config/onedrive`

Step-by-step installation

1) Prepare configuration and example sync list

```bash
# as user alice (do not run as root)
mkdir -p /home/alice/.config/onedrive
cp config.sample /home/alice/.config/onedrive/config
cp sync_list.sample /home/alice/.config/onedrive/sync_list
```

2) Install helper scripts to user's local bin

```bash
mkdir -p /home/alice/.local/bin
cp bin/* /home/alice/.local/bin/
chmod +x /home/alice/.local/bin/*
```
  
this implies that you have ~/.local/bin in your $PATH variables, instead the commands will not work from your terminal.


3) Create mount point with `.nosync` guard, then mount LUKS volume

```bash
# Create the mount point directory
mkdir -p /home/alice/sec

# Create the critical .nosync guard file BEFORE mounting
# This prevents OneDrive sync when the volume is unmounted
touch /home/alice/sec/.nosync

# Now mount the LUKS volume at this point
mount-sec /dev/sdb2 sec /home/alice/sec

# When mounted, the volume contents override the directory.
# The .nosync file is hidden while the volume is active.
# When unmounted, .nosync reappears automatically, blocking sync.

# after this, the sync_dir (example) could be /home/alice/sec/OneDrive
```

4) Example manual auth + sync

```bash
# start the authentication flow (opens the browser prompts)
onedrive --confdir=/home/alice/.config/onedrive

# run a manual sync
sync-onedrive /home/alice/.config/onedrive
```

6) Install and enable user systemd service 

5) Example monitor mode (run from terminal)

```bash
# The monitor checks for $HOME/.nosync
# If present, sync pauses and retries in 5 minutes
sync-onedrive-monitor /home/alice/.config/onedrive
```


```bash
# install unit into the user's systemd directory
mkdir -p /home/alice/.config/systemd/user
cp systemd/onedrive.service /home/alice/.config/systemd/user/onedrive.service

# reload and enable the service (run as alice)
systemctl --user daemon-reload
systemctl --user enable --now onedrive.service
```

Examples for the LUKS unmount helper (with `.nosync` protection)

```bash
# Simply unmount and close the LUKS volume
# The .nosync file automatically reappears when the volume is unmounted,
# preventing the OneDrive client from syncing deleted files
umount-sec /home/alice/sec sec

# To remount later:
mount-sec /dev/sdb2 sec /home/alice/sec
```

Notes and rationale
- The `.nosync` file must be created once in the mount point directory before
  the first mount (step 3 above). When the volume is unmounted, this file
  reappears, causing the monitor to pause and wait 5 minutes
  before retrying. This prevents the client from interpreting the missing files
  (due to unmount) as deletions, which would cause catastrophic data loss.
- The monitor script checks `$HOME/.nosync` (a separate guard at home level)
  to control pause/resume behavior independently if needed.
- Use `%h` in the `systemd` unit to keep the unit user-portable: it expands to
  the running user's home directory, so the unit works for any user without
  modification.
- Keep multiple account setups separate by creating different config
  directories (for example `/home/alice/.config/onedrive-work` and
  `/home/alice/.config/onedrive-personal`) and pass `--confdir` when invoking
  the scripts.

Security
- The provided LUKS scripts call `sudo` for cryptsetup and mount operations.
  Review them before use and ensure the device and mapper names are correct.

Upstream documentation
- https://github.com/abraunegg/onedrive
