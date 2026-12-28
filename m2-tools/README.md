# PS5 Batocera Butterfly (v45) — M.2 NVMe SSD Installer Tools

These scripts transfer a booted USB **PS5 Batocera Butterfly (v45)** installation onto the PS5's internal **M.2 NVMe expansion SSD** (`/dev/nvme0n1`) while keeping the small USB drive plugged in as `/boot`.

> **Warning:** Running `ps5-m2-install` (`m2_init`) **permanently erases `/dev/nvme0n1`**. Back up any PS5 games or data on the M.2 SSD first. Your original USB rootfs is left intact with `.usb` boot backups so you can switch back anytime.

---

## Included Scripts vs. Release Archive

- This folder in Git tracks the clean POSIX shell scripts:
  - [`install-tools.sh`](install-tools.sh)
  - [`scripts/ps5-m2-install`](scripts/ps5-m2-install)
  - [`scripts/m2_exec.sh`](scripts/m2_exec.sh)
  - [`scripts/ps5-boot-target`](scripts/ps5-boot-target)
  - [`scripts/ps5-share-init`](scripts/ps5-share-init) *(NVMe-safe first-boot `SHARE` creator)*
- The ready-to-drop bundles with the compiled `bin/{m2_init,ps5_control,kexec}` utilities are attached to [**GitHub Release `v1.0.0`**](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0):
  - `ps5-batocera-m2-tools.zip` (for Windows File Explorer `\\BATOCERA\share\system\`)
  - `ps5-batocera-m2-tools.tar.gz` (for `scp` / Linux)

---

## Quick Usage

### 1. Copy the Release Bundle to the Booted PS5 Batocera

- **Option A — Windows File Explorer:** Extract `ps5-batocera-m2-tools.zip` so `ps5-batocera-m2-tools` sits at:
  `\\BATOCERA\share\system\ps5-batocera-m2-tools`
- **Option B — `scp` over SSH (default root password is `ps5`):**
  ```bash
  scp ps5-batocera-m2-tools.tar.gz root@<PS5-IP>:/userdata/system/
  ```

### 2. Install into `/usr/local/sbin`

SSH in (`ssh root@<PS5-IP>`) or open a terminal (`Ctrl+Alt+F3` with a USB keyboard):

```sh
cd /userdata/system/ps5-batocera-m2-tools
sh install-tools.sh
```

*(If using `.tar.gz`, run `cd /userdata/system && tar -xzf ps5-batocera-m2-tools.tar.gz` first.)*

### 3. Transfer Batocera onto the M.2 SSD

```sh
lsblk
ps5-m2-install
```

Type **`YES`** (uppercase) to confirm. `ps5-m2-install`:
1. Initializes `/dev/nvme0n1` with `m2_init` (PS5-safe GPT layout).
2. Formats `/dev/nvme0n1p1` as `ext4` (`LABEL=batocera-m2`).
3. Copies the Batocera rootfs + `/userdata` to M.2 (`/batocera/`).
4. Writes Batocera 45's `/etc/fstab` onto the M.2 rootfs.
5. Saves `/boot/cmdline.txt.usb` & `/boot/batocera-boot.conf.usb`, then sets `/boot` to boot `root=LABEL=batocera-m2` with `sharedevice=DEV <M2-UUID>`.

*(Optional flags: `--skip-userdata` to copy OS only, `--yes` to skip prompt.)*

### 4. Switch Immediately or Manage Boot Target

```sh
# Immediate kexec switch into M.2 without a full PS5 exploit reboot:
m2_exec.sh

# Check active mounts and boot config:
ps5-boot-target status

# Toggle /boot between USB and M.2 anytime:
ps5-boot-target usb
ps5-boot-target m2

# Fan / boost control (from ps5_control):
ps5_control --fan on
ps5_control --boost on
```
