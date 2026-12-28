# Batocera Butterfly (v45 Beta) on PlayStation 5 — Full Build, M.2 SSD & Sinden Lightgun Guide

Complete write-up, reproducible Docker build patches, M.2 NVMe transfer tools, Sinden Lightgun camera/Mono/recoil fixes, and ready-to-use AI coding agent prompts for running **Batocera Butterfly (v45 latest beta)** on a **PlayStation 5** (Fat / Slim / Pro).

> **Quick links:**
> - [AI Assistant Prompts (`AI_PROMPT.md`)](AI_PROMPT.md) — Copy-paste prompts for Antigravity, Claude Code, Codex, or Cursor (full build, SSH Sinden hotfix, and mass per-game recoil classification)
> - [Patches (`patches/`)](patches/) — Unified diffs against [`ps5-linux/ps5-linux-image`](https://github.com/ps5-linux/ps5-linux-image)
> - [M.2 SSD Tools (`m2-tools/`)](m2-tools/) — Hybrid USB `/boot` + PS5 M.2 NVMe installer & `kexec` switcher
> - [Sinden Extras (`sinden-extras/`)](sinden-extras/) — Hotkeys, offscreen button fix, UVC hot-installer, and [Per-Game Recoil Switcher (`recoil/`)](sinden-extras/recoil/)
> - [**GitHub Release `v1.0.0`**](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0) — Prebuilt `ps5-uvc-modules-7.3.3.tar.gz` & `ps5-batocera-m2-tools` bundles + `SHA256SUMS.txt`

---

## Table of Contents

1. [Why Batocera Butterfly (v45 Latest Beta) Is Important on PS5](#1-why-batocera-butterfly-v45-latest-beta-is-important-on-ps5)
2. [Architecture Overview](#2-architecture-overview)
3. [Prerequisites](#3-prerequisites)
4. [Building the PS5 Batocera Butterfly (v45) Image](#4-building-the-ps5-batocera-butterfly-v45-image)
5. [Flashing & First Boot on PS5](#5-flashing--first-boot-on-ps5)
6. [Optional: Transferring Batocera to the PS5 Internal M.2 SSD](#6-optional-transferring-batocera-to-the-ps5-internal-m2-ssd)
7. [Extra: Sinden Lightgun Setup + Per-Game Single/Machine-Gun Recoil](#7-extra-sinden-lightgun-setup--per-game-singlemachine-gun-recoil)
8. [Using an AI Coding Agent to Assist](#8-using-an-ai-coding-agent-to-assist)
9. [Troubleshooting](#9-troubleshooting)
10. [Credits & Legal Notice](#10-credits--legal-notice)

---

## 1. Why Batocera Butterfly (v45 Latest Beta) Is Important on PS5

Targeting Batocera's **Butterfly** channel (`https://mirrors.o2switch.fr/batocera/x86_64/butterfly/last/`, tested on **`batocera-x86_64-45-20261215.img.gz`**) instead of older stable builds matters on PS5 for four reasons:

1. **Newer Mesa / Vulkan (RADV) GPU Stack:** Crucial for Sony's custom AMD RDNA2 APU (PS5 Oberon / Oberon Plus) and PS5 Pro (Viola).
2. **Newer Native & Arcade Lightgun Emulators:** Butterfly v45 brings newer emulators and core updates including **OpenRaven** (*Halo: Fireteam Raven*), **Keisho** (Sega Model 2 & 3), **ArcadeDuck** (Namco System 10/12, Konami GV/GQ/573, ZN1), **PCSX2x6** (Namco System 246/256), updated **Lindbergh** & **xemu-chihiro**, plus upstream emulator fixes.
3. **Python 3.14 `batocera_launch` Architecture:** Older Batocera PS5 scripts patched `configgen/generators/libretro/libretroControllers.py`. Butterfly v45 replaced `configgen` with `batocera_launch` / `batocera_launch_libretro`, so gamepad hotkeys and launcher hooks must target `/usr/lib/python3.*/site-packages/batocera_launch_libretro/emulator.py`.
4. **Dual-Squashfs Layout (`/boot/batocera` + `/boot/rufomaculata`):** Butterfly splits core binaries/libretro cores/MAME into a second squashfs (`/boot/rufomaculata`). If you only extract `/boot/batocera`, EmulationStation boots with **zero libretro cores** and refuses to launch games — our updated `build-rootfs.sh` unsquashes both layers cleanly into the PS5 ext4 rootfs.

---

## 2. Architecture Overview

```mermaid
flowchart TD
    PS5["PS5 Exploit + ps5-linux-loader.elf"] --> USB_BOOT["USB FAT32 /boot (bzImage 7.3.3, initrd.img, cmdline.txt, vram.txt, batocera-boot.conf)"]
    USB_BOOT --> MODE{"Rootfs Location"}
    MODE -->|Default USB Boot| USB_ROOT["USB ext4 rootfs (LABEL=batocera) + S07ps5share carves SHARE"]
    MODE -->|After ps5-m2-install| M2_ROOT["PS5 Internal M.2 NVMe /dev/nvme0n1p1 (LABEL=batocera-m2)"]
    USB_ROOT --> OS["Batocera Butterfly v45 Unsquashed Rootfs"]
    M2_ROOT --> OS
    OS --> PS5_FIX["PS5 Runtime: amdgpu quirks, uinput, IW620 Wi-Fi (mlan0), BT quiet, DualSense hotkeys"]
    OS --> SINDEN["Sinden Lightgun: Linux 7.3.3 UVC + S00ps5runexec + libjpeg.so.8 preload + sinden_recoil.py"]
```

Unlike stock PC Batocera USB sticks (which mount read-only squashfs files plus a writeable `/boot/overlay`), **PS5 Batocera unsquashes Batocera onto a writable `ext4` root filesystem** (`16 GB` default GPT image, auto-grown on first boot, plus `SHARE` for `/userdata`). Notice that this also means:
- `/boot` (FAT32) **must be mounted at `/boot`** (not `/boot/efi`), because Batocera's `batocera-part` SHARE detector greps `/proc/mounts` for `/boot`.
- Any rootfs edits (such as `/etc/init.d/S00ps5runexec` or `/usr/share/sinden/LightgunMono.exe.config`) persist directly on `ext4` — **do not run `batocera-save-overlay`** on PS5 Batocera.

---

## 3. Prerequisites

- **Hardware:**
  - Exploited PlayStation 5 (Fat, Slim, or Pro) capable of running a `ps5-linux-loader` payload (`ps5-linux-loader.elf`).
  - USB 3.0 drive (`32 GB+` for full USB use, or any small USB stick for `/boot` if migrating root + ROMs to an internal **M.2 NVMe SSD** in the PS5 expansion slot).
  - Optional: **1 or 2 Sinden Lightguns** (standard or Recoil) + USB keyboard for initial troubleshooting if needed.
- **Build Machine (Linux or Windows WSL2 + Docker Desktop):**
  - Privileged Docker support (`--privileged`, `linux/amd64`).
  - ~35 GB free disk space (for kernel source, `batocera-x86_64-45-*.img.gz`, extracted chroot, and final `16 GB` `.img`).

---

## 4. Building the PS5 Batocera Butterfly (v45) Image

### Step 4.1 — Clone `ps5-linux-image` and apply the patches

All three patches in [`patches/`](patches/) are clean diffs tested against `ps5-linux/ps5-linux-image` commit `7ce4aa3` (`PATCHES_REF=kernel-7.3.3-846e182`):

```bash
git clone https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden.git
git clone https://github.com/ps5-linux/ps5-linux-image.git
cd ps5-linux-image
git checkout 7ce4aa3

git apply --check ../ps5-batocera-butterfly-sinden/patches/*.patch
git apply ../ps5-batocera-butterfly-sinden/patches/*.patch
```

### Step 4.2 — (Optional) Pre-stage the Batocera Butterfly `.img.gz`

Batocera's upstream mirror (`mirrors.o2switch.fr`) throttles sustained single-connection downloads (~250 KB/s). If you already downloaded `batocera-x86_64-45-YYYYMMDD.img.gz` (from `https://mirrors.o2switch.fr/batocera/x86_64/butterfly/last/`) or prefer downloading it with a faster tool, place it in:

```bash
mkdir -p work/cache
# Example:
# cp /path/to/batocera-x86_64-45-20261215.img.gz work/cache/batocera-45-20261215.img.gz
```

*(Note the filename inside `work/cache/` is normalized to `batocera-${BATOCERA_VER}-${BATOCERA_BUILD}.img.gz`, i.e. dropping `-x86_64`.)*

### Step 4.3 — Build Kernel + Rootfs + Disk Image

```bash
./build_image.sh --distro batocera
```

If you want to point at a specific channel or exact `.img.gz` URL cleanly at build time (enabled by `03-default-butterfly-channel.patch`):

```bash
BATOCERA_INDEX_URL="https://mirrors.o2switch.fr/batocera/x86_64/butterfly/last/" \
  ./build_image.sh --distro batocera
```

When finished, you get:
- `output/ps5-batocera.img` (`16000 MB` GPT image: Partition 1 = `ext4` `LABEL=batocera`, Partition 2 = `FAT32` `LABEL=boot`)
- `linux-bin/linux-ps5_7.3.3_amd64.deb` (PS5 Linux `7.3.3` kernel with Sinden UVC modules & NXP IW620 Wi-Fi)

### Summary of Everything Baked Into the PS5 Batocera Butterfly Build

| Component | Problem on PS5 + Butterfly v45 | Fix Applied in This Repo |
|---|---|---|
| **Kernel Camera Drivers** | Stock PS5 kernel config lacks V4L2/UVC modules, so Sinden cameras never create `/dev/video*` | [`01-kernel-uvc-sinden.patch`](patches/01-kernel-uvc-sinden.patch) enables `MEDIA_SUPPORT=m`, `MEDIA_CAMERA_SUPPORT=y`, `VIDEO_DEV=m`, `USB_VIDEO_CLASS=m`, `USB_VIDEO_CLASS_INPUT_EVDEV=y` |
| **Dual Squashfs Cores** | Butterfly v45 puts libretro cores & MAME in `/boot/rufomaculata`; extracting only `/boot/batocera` leaves zero emulators | `build-rootfs.sh` unsquashes `/boot/batocera` then `/boot/rufomaculata` on top of `$CHROOT` |
| **Docker Loop Devices** | Loop nodes don't auto-create inside build containers | `mknod` fallback before `losetup -Pf` + `kpartx` fallback |
| **Initramfs USB Boot** | Host `initramfs-tools` autodetects from the Docker host instead of PS5 USB 3 hardware | Forces `MODULES=most` with `xhci_pci`, `xhci_hcd`, `uas`, `usb_storage`, `ext4`, `vfat`, `usbhid`, `hid_generic` |
| **PS5 GPU & Input Quirks** | `amdgpu` DPM/recovery issues; `uinput` missing breaks `hotkeygen` | Writes `options amdgpu dpm=0 gpu_recovery=0` and `/etc/modules-load.d/uinput.conf` |
| **PS5 Wi-Fi (`mlan0`) & BT** | Batocera uses BusyBox SysVinit (not systemd); IW620 exposes `mlan0` ~12–15s into boot; stock `S08connman` only waits 15s for `wlan` and `S65values4boot` fails remounting `/boot` | Stages firmware + modules + `moal.conf`, adds `S06ps5firmware`, `S33ps5bt`, `S13ps5wifi`, patches `S08connman` (`(wlan|mlan)` + 25s), and guards `/boot` remount in `S65values4boot` |
| **DualSense Gamepad Hotkeys** | Batocera v45 uses `batocera_launch_libretro/emulator.py` and leaves `exit`/`menu`/`save`/`load` unbound on gamepad | Patches `batocera_launch_libretro/emulator.py` (with legacy `configgen` fallback) to bind `start`, `select`, `pageup`, `pagedown` |
| **`/userdata` (`SHARE`) Creation** | Shipping only rootfs + `/boot` leaves `/userdata` on a 256 MB tmpfs unless `SHARE` is created | Disables `#autoresize=true`, mounts FAT32 at `/boot`, and runs `S07ps5share` (`/usr/local/sbin/ps5-share-init`) before `S11share` |
| **Storage Manager Fix** | `batocera-storage-manager` flags bind-mounted M.2 `/userdata` or external Batocera `SHARE` drives (`part_label=userdata`) as Android/unknown or ejectable | Patches `is_system_disk()` (`_disk_from_mount`) and excludes `SHARE`/`userdata` from `android_regex` |
| **Sinden Runtime Blockers** | Debian initramfs mounts `/run` `noexec`; `libCameraInterface.so` lacks `0755`; Mono fails to resolve `libjpeg.so.8` | Adds `S00ps5runexec`, `chmod 0755 /usr/share/sinden/libCameraInterface.so`, and `LD_PRELOAD=/usr/lib/libjpeg.so.8` in `virtual-sindenlightgun-add` |

---

## 5. Flashing & First Boot on PS5

1. **Flash `output/ps5-batocera.img`** to a USB 3.0 drive:
   ```bash
   sudo dd if=output/ps5-batocera.img of=/dev/sdX bs=4M status=progress conv=fsync
   ```
   *(On Windows you can also use Rufus or balenaEtcher.)*

2. **Check the FAT32 `boot` partition** (`LABEL=boot`) before plugging into the PS5. It should contain:
   - `bzImage` (Linux `7.3.3`)
   - `initrd.img`
   - `cmdline.txt`: `root=LABEL=batocera rw rootwait console=ttyTitania0 console=tty0 video=DP-1:1920x1080@60 mitigations=off idle=halt preempt=full`
   - `vram.txt`: `0x20000000`
   - `batocera-boot.conf`
   - `boot/batocera.board` (`x86_64`)

3. **PS5 Pro note:** If running on a PS5 Pro with a `ps5-linux-loader` payload that dumps Viola GPU firmware (`viola_*.bin`) to `/boot/lib/firmware/amdgpu/`, note that the upstream `ps5-stage-gpu-firmware` systemd service assumes Debian/Arch initramfs tools rather than Batocera's BusyBox init; standard Fat/Slim PS5s do not need Viola staging.

4. **Boot via `ps5-linux-loader`:**
   - Plug the USB drive into a **rear USB 3.0** port on the PS5 and send your `ps5-linux-loader` payload.
   - First boot automatically runs `S07ps5share` to extend the GPT table and create the `SHARE` (`ext4`) partition for `/userdata` (unless you migrate to M.2 next).
   - Default credentials on the image: **`root` / `ps5`** and **`ps5` / `ps5`** (SSH is enabled once network/Wi-Fi is up).
   - First-boot default sets `display.empty=1` in `/userdata/system/batocera.conf` so systems remain visible even before adding ROMs.

---

## 6. Optional: Transferring Batocera to the PS5 Internal M.2 SSD

If you have an NVMe SSD installed in the PS5's M.2 expansion bay, you can run both the Batocera OS and `/userdata` at full NVMe speed while keeping just a small USB drive plugged in for `/boot`.

> **WARNING:** `ps5-m2-install` runs `m2_init` and **permanently erases everything on `/dev/nvme0n1`** (any PS5 games or data on that M.2 SSD will be wiped). Back up first!

1. Download **`ps5-batocera-m2-tools.zip`** (or `.tar.gz`) from [**Release `v1.0.0`**](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0).
2. Boot PS5 Batocera from USB and copy the extracted `ps5-batocera-m2-tools` folder to `/userdata/system/ps5-batocera-m2-tools` (via Windows File Explorer `\\BATOCERA\share\system\` or `scp` to `root@<PS5-IP>:/userdata/system/`).
3. SSH into the PS5 (password `ps5`) and install the tools:
   ```sh
   cd /userdata/system/ps5-batocera-m2-tools
   sh install-tools.sh
   ```
4. Verify `/dev/nvme0n1` is visible and run the installer:
   ```sh
   lsblk
   ps5-m2-install
   ```
   Type **`YES`** in uppercase when prompted. It creates the PS5-safe partition on `/dev/nvme0n1p1` (`LABEL=batocera-m2`), copies `/` and `/userdata`, writes Batocera 45's `/etc/fstab` onto M.2, saves `.usb` backups of `/boot/cmdline.txt` and `/boot/batocera-boot.conf`, and points `/boot` to `root=LABEL=batocera-m2` + `sharedevice=DEV <M2-UUID>`.
5. Boot into M.2 right away with **`m2_exec.sh`** (instant `kexec` switch without re-running the PS5 exploit), or reboot cleanly while keeping the small `/boot` USB stick plugged in.

Useful M.2 management commands (see [`m2-tools/README.md`](m2-tools/README.md)):
```sh
ps5-boot-target status   # Check active /, /boot, and /userdata mounts
ps5-boot-target usb      # Revert /boot back to the USB rootfs anytime
ps5-boot-target m2       # Switch /boot back to M.2 SSD
ps5_control --fan on     # Optional PS5 fan / boost controls
ps5_control --boost on
```

---

## 7. Extra: Sinden Lightgun Setup + Per-Game Single/Machine-Gun Recoil

### Part A — Why Sinden Guns Fail Out of the Box on PS5 Linux (and the 4 Fixes)

Even if Batocera's UI shows Sinden settings, four separate issues prevent Sinden Lightguns from working until fixed:

1. **Missing V4L2 + UVC Kernel Drivers (`uvcvideo.ko`):**
   - **Symptom:** Trigger/buttons appear as HID inputs (`Unknown SindenLightgun Keyboard/Mouse`), `/dev/ttyACM0` may appear, **but `/dev/video*` is missing** so the camera never tracks the white border.
   - **Fix:** Baked into kernel `7.3.3` by [`01-kernel-uvc-sinden.patch`](patches/01-kernel-uvc-sinden.patch), OR hot-installed onto a running `7.3.3` build using [`ps5-uvc-modules-7.3.3.tar.gz`](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0) + [`sinden-extras/install_uvc_modules.sh`](sinden-extras/install_uvc_modules.sh).
2. **`/run` Mounted `noexec`:**
   - **Symptom:** Batocera's `virtual-sindenlightgun-add` copies `/usr/share/sinden/` into `/var/run/sinden/p*/` (`/var/run` → `/run`), and Debian's initramfs mounts `/run` with `noexec`, preventing Mono from loading `libCameraInterface.so` out of `/var/run/sinden/`.
   - **Fix:** `/etc/init.d/S00ps5runexec` runs `mount -o remount,exec /run` early in boot.
3. **`libCameraInterface.so` Permissions (`0644` → `0755`):**
   - **Symptom:** Shared library cannot be mapped/executed by Mono (`DllNotFoundException` in `/var/log/virtual-sindenlightgun-devices.*.log2`).
   - **Fix:** `chmod 0755 /usr/share/sinden/libCameraInterface.so`.
4. **Missing `libjpeg.so.8` `DT_NEEDED` Linkage in `libCameraInterface.so`:**
   - **Symptom:** Mono fails loading `libCameraInterface.so` due to unresolved JPEG symbols (`jpeg_std_error`, etc.).
   - **Fix:** Launch `mono-service` with `LD_PRELOAD=/usr/lib/libjpeg.so.8` inside `/usr/bin/virtual-sindenlightgun-add`.

**Verify on the live PS5 after plugging in your Sinden Lightgun(s):**

```sh
ls -l /dev/video* /dev/ttyACM*
dmesg | grep -iE 'uvc|sinden' | tail -n 20
ps aux | grep LightgunMono
cat /var/log/virtual-sindenlightgun-devices.*.log2
batocera-guns
```

### Part B — Button Mapping, Offscreen Side Buttons & Safe Hotkeys

Ready-to-use configs live in [`sinden-extras/`](sinden-extras/) (full table in [`sinden-extras/SINDEN_CHEATSHEET.md`](sinden-extras/SINDEN_CHEATSHEET.md)):
- **`LightgunMono.exe.config`:** Fixes Batocera's off-screen side button codes (`ButtonFrontRightOffscreen=10`, `ButtonRearRightOffscreen=9`) while keeping `OffscreenReload=0` and preserving Sinden D-Pad firmware holds (**D-Pad Left 3–5s** = Global Center Calibration; **D-Pad Up 3–5s** = cycle recoil).
- **`hotkeys.keys` & `evmapy/wine.keys`:** Adds intuitive P1 + P2 hold chords (`Rear-Right + Rear-Left` = Exit, `Rear-Right + Front-Right` = Menu/`ESC`, `Rear-Right + Pump` = Pause/`P`, `Rear-Left + Front-Right` = Toggle Borders, `Rear-Right + D-Pad Up/Down` = Volume, plus P1-only Save/Load/Slot/Reset so P2 cannot accidentally overwrite saves).
- **`batocera_sinden_recommended.conf`:** Recommended baseline `controllers.guns.*` border and camera values (`contrast=60`, `brightness=120`, `exposure=-7`, `borderssize=medium`, `borderscolor=white`).

### Part C — Auto-Switching Per-Game Sinden Recoil (Single Shot vs. Machine Gun vs. Off)

Stock Batocera only supports one global `controllers.guns.recoil` mode at boot. [`sinden-extras/recoil/`](sinden-extras/recoil/) adds an upgrade-safe EmulationStation `gameStart` / `gameStop` hook completely inside `/userdata/system/` so every game automatically gets the right recoil behavior:

- **Global default (`gun`):** True single-shot kick @ strength `100` (`TriggerRecoilNormalOrRepeat=0`, `AutoRecoilStartDelay=150`) — covers pistols, shotguns, sniper rifles, westerns, and laserdisc games with zero extra config lines.
- **Full-auto machine gun games (`machinegun-quiet`):** Rapid automatic pulses @ strength `40` (`TriggerRecoilNormalOrRepeat=1`, `AutoRecoilStrength=40`, `AutoRecoilStartDelay=1`, `AutoRecoilDelayBetweenPulses=10`) — punchy full-auto feel without beating up your solenoid.
- **Non-gun titles (`off`) or custom strength (`gun-quiet`, `machinegun`, `mixed`):** Set per-game or per-system in `/userdata/system/batocera.conf`, audited against disk ROMs in one command:
  ```sh
  python3 /userdata/system/sinden_recoil/sinden_recoil.py audit
  python3 /userdata/system/sinden_recoil/sinden_recoil.py export
  ```

> **Note:** This recoil switcher was built and tested specifically for **Sinden Lightguns**. I do not know if it can be adapted for other recoil gun hardware.

---

## 8. Using an AI Coding Agent to Assist

You don't have to wire all of this up by hand — [`AI_PROMPT.md`](AI_PROMPT.md) includes three complete copy-paste prompts for **Antigravity** (or Claude Code, Codex, Cursor, etc.):

1. **Prompt 1:** Build the PS5 Batocera Butterfly (v45) image with Docker + apply all Sinden/PS5 patches from this repo.
2. **Prompt 2:** SSH into an already-booted PS5 Batocera `7.3.3` system, hot-install `ps5-uvc-modules-7.3.3.tar.gz`, apply the `/run`/Mono/`libjpeg` fixes, verify `/dev/video*` + `batocera-guns`, and optionally set up M.2 NVMe booting.
3. **Prompt 3:** Point the AI agent at your entire `/userdata/roms/` collection (over SSH or WSL) to install `sinden_recoil.py` + `sinden_recoil.sh`, classify all Single Shot vs. Machine Gun vs. Off games en masse, let you review the table, write verified overrides into `batocera.conf`, and audit `0` filename mismatches.

---

## 9. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| EmulationStation starts, **no games launch** | `/boot/rufomaculata` wasn't extracted | Rebuild using [`02-batocera-butterfly-ps5-sinden.patch`](patches/02-batocera-butterfly-ps5-sinden.patch) (`unsquashfs -f -d "$CHROOT" "$BAT_MNT/boot/rufomaculata"`) |
| `/userdata` is only `256 MB` tmpfs | FAT32 partition mounted at `/boot/efi` instead of `/boot`, or `#autoresize` conflicted | Ensure `/etc/fstab` mounts `LABEL=boot` at `/boot`, keep `#autoresize=true` disabled, and let `S07ps5share` create `SHARE` |
| No `/dev/video*` when Sinden is plugged in | Kernel lacks `uvcvideo.ko` / `videodev.ko` | Rebuild with [`01-kernel-uvc-sinden.patch`](patches/01-kernel-uvc-sinden.patch) or run `install_uvc_modules.sh` with `ps5-uvc-modules-7.3.3.tar.gz` |
| `/dev/video0` & `/dev/ttyACM0` exist, **gun triggers/aiming dead** or `LightgunMono` crashes | `/run` mounted `noexec`, `libCameraInterface.so` isn't `0755`, or missing `LD_PRELOAD=/usr/lib/libjpeg.so.8` | Check `/var/log/virtual-sindenlightgun-devices.*.log2` and run steps 2–3 of `install_uvc_modules.sh` |
| Wi-Fi doesn't connect on boot | IW620 (`mlan0`) finished probing after `S08connman`'s 15s wait | Verify `S08connman` 25s + `(wlan\|mlan)` patch and `S13ps5wifi` are installed |
| Controller cannot exit RetroArch (`hotkey + start`) | `batocera_launch_libretro/emulator.py` missing PS5 hotkey bindings | Ensure [`02-batocera-butterfly-ps5-sinden.patch`](patches/02-batocera-butterfly-ps5-sinden.patch) patched `batocera_launch_libretro/emulator.py` |
| M.2 install stops with `/dev/nvme0n1 not found` | M.2 slot empty or PS5 firmware/loader doesn't expose NVMe under Linux | Confirm SSD is seated and supported by your `ps5-linux-loader` version; continue booting from USB + `SHARE` |

---

## 10. Credits & Legal Notice

- Upstream PS5 kernel, patches, and image builder by **[`ps5-linux`](https://github.com/ps5-linux/ps5-linux-image)** (`ps5-linux-image`, `ps5-linux-patches`, `ps5-linux-mwifiex`, `m2_init`, `ps5_control`).
- **[Batocera.linux](https://batocera.org/)** (`Butterfly` x86_64 builds).
- **[Sinden Lightgun](https://sindenlightgun.com/)** (`LightgunMono`).
- **Disclaimer:** This repository contains **documentation, source patches, shell/Python configuration scripts, and compiled open-source/PS5 helper tools only** — **no copyrighted ROMs, BIOS files, console keys, Sony PUP firmware, or Batocera disk images are hosted here**. Modifying partitions (`ps5-m2-install`, `dd`) carries inherent risk of data loss; always back up first. Licensed under the [MIT License](LICENSE).
