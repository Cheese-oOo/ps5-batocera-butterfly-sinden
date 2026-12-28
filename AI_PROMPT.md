# AI Assistant Prompts (Antigravity / Claude Code / Codex / Cursor)

Copy and paste the prompt that matches where you are starting from into **Antigravity** or any terminal-capable AI coding agent. Every prompt instructs the agent to inspect read-only first, back up configs before editing, avoid modifying boot overlays unnecessarily, and run verification checks at the end.

---

## Prompt 1 — Full PS5 Batocera Butterfly (v45 Beta) + Sinden Lightgun Docker Build & Setup

Use this on Linux or Windows (WSL2 + Docker Desktop) to build the complete PS5 Batocera Butterfly (v45) image from source with Sinden UVC camera drivers, PS5 Wi-Fi/BT/GPU fixes, DualSense hotkeys, and M.2 tools.

```text
I want you to build a bootable Batocera Butterfly (v45 latest beta) image for a PlayStation 5 with full Sinden Lightgun support, using https://github.com/ps5-linux/ps5-linux-image and the patches/tools in https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden.

Important safety rules:
- Check disk space first (I need ~35 GB free for Docker kernel + Batocera build).
- Do NOT modify or wipe any drives automatically — tell me the exact flash command (`dd` / Rufus / BalenaEtcher) and wait for my confirmation before writing to any physical USB/NVMe device.
- Check if Docker is running and supports `--privileged` linux/amd64 containers before starting.

What I want you to do step by step:

1. Clone & verify patch prerequisites:
   - Clone `https://github.com/ps5-linux/ps5-linux-image.git` (and checkout/verify commit `7ce4aa3` with `PATCHES_REF=kernel-7.3.3-846e182`, or inspect if upstream moved cleanly).
   - Clone `https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden.git`.
   - Test applying all three patches in sequence using `git apply --check`:
     * `patches/01-kernel-uvc-sinden.patch` (enables `MEDIA_SUPPORT`, `MEDIA_CAMERA_SUPPORT`, `VIDEO_DEV`, `USB_VIDEO_CLASS`, `USB_VIDEO_CLASS_INPUT_EVDEV` in `docker/kernel-builder/build.sh`)
     * `patches/02-batocera-butterfly-ps5-sinden.patch` (Dual squashfs `batocera` + `rufomaculata` extraction, `mknod` loop fix, PS5 `7.3.3` kernel + NXP IW620 Wi-Fi `moal`/`mlan`, BusyBox SysVinit helpers `S06ps5firmware`/`S33ps5bt`/`S08connman`/`S13ps5wifi`/`S65values4boot`, `uinput` autoload, `amdgpu dpm=0 gpu_recovery=0`, `S07ps5share` first-boot SHARE partition, DualSense hotkey combos in `batocera_launch_libretro/emulator.py`, `batocera-storage-manager` M.2/SHARE fix, and Sinden runtime fixes: `S00ps5runexec` `/run` exec remount + `libCameraInterface.so` 0755 + `LD_PRELOAD=/usr/lib/libjpeg.so.8`)
     * `patches/03-default-butterfly-channel.patch` (points `distros/batocera/build-rootfs.sh` at `https://mirrors.o2switch.fr/batocera/x86_64/butterfly/last/` and forwards `BATOCERA_INDEX_URL`/`BATOCERA_URL` in `build_image.sh`)
   - If `git apply --check` has any conflict because upstream updated, inspect and adapt cleanly before proceeding.

2. Pre-check or pre-cache Batocera Butterfly v45 image:
   - Query `https://mirrors.o2switch.fr/batocera/x86_64/butterfly/last/` for the latest `batocera-x86_64-*.img.gz` filename. Note that o2switch throttles sustained downloads (~250 KB/s), so let me know the URL/filename if I want to pre-stage it into `work/cache/`.

3. Build the image:
   - Run `./build_image.sh --distro batocera` inside `ps5-linux-image` and monitor `build.log` until `output/ps5-batocera.img` is produced cleanly.
   - Verify inside `work/chroot` or the built `.deb`/`output/` that:
     * `uvcvideo.ko` is built for the kernel release (`lib/modules/*/kernel/drivers/media/usb/uvc/`)
     * `/etc/init.d/S00ps5runexec` is executable (`+x`)
     * `/usr/share/sinden/libCameraInterface.so` has `0755` permissions
     * `/usr/bin/virtual-sindenlightgun-add` invokes `mono-service` with `LD_PRELOAD=/usr/lib/libjpeg.so.8`

4. Help me flash, first-boot, and set up optional extras:
   - Show me how to flash `output/ps5-batocera.img` to USB and verify the FAT32 `/boot` partition (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`, `batocera-boot.conf`, `boot/batocera.board`).
   - Remind me of default PS5 Batocera SSH/login credentials (`root` / `ps5` and `ps5` / `ps5`).
   - Ask if I also want to transfer Batocera onto my internal PS5 M.2 NVMe SSD using `ps5-batocera-m2-tools` from Release `v1.0.0`, install `sinden-extras/` hotkeys/configs, or run Prompt 3 to configure per-game Sinden recoil across my ROMs.
```

---

## Prompt 2 — Hot-Install Sinden Lightgun Support + M.2 Tools on an Already-Booted PS5 Batocera (Over SSH)

Use this if you already have a running **Linux `7.3.3` PS5 Batocera Butterfly** build booted on your PS5 and want an agent to add Sinden UVC camera drivers, fix Mono `/run` execution + `libjpeg.so.8`, install hotkey chords, and verify live gun detection over SSH.

```text
I have an already-booted PS5 Batocera Butterfly (v45) installation on my PS5 reachable over SSH at `root@<PS5-IP>` (default password `ps5`). Help me get Sinden Lightguns (and optionally M.2 NVMe tools) working cleanly on it using https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden.

Important safety rules:
- Check `uname -a`, `/proc/mounts`, `/etc/fstab`, and existing Sinden files read-only BEFORE making any changes.
- Back up any system file you edit (`cp -p <file> <file>.bak`).
- On PS5 Batocera, `/` is a writable ext4 rootfs (NOT squashfs + overlay) — do NOT run `batocera-save-overlay`.
- Never run `ps5-m2-install` or `m2_init` without my explicit confirmation, because initializing `/dev/nvme0n1` wipes the PS5 M.2 SSD!

What I want you to do:

1. Inspect the running PS5 Batocera (read-only):
   - Check kernel version (`uname -r`, expected `7.3.3`), mount flags on `/run` (`mount | grep ' on /run '`), `/usr/share/sinden/libCameraInterface.so` permissions, `/usr/bin/virtual-sindenlightgun-add`, `lsmod | grep uvc`, `ls -l /dev/video* /dev/ttyACM*`, and `batocera-guns`.
   - Check if `/dev/nvme0n1` is present (`lsblk`).

2. Install Linux 7.3.3 Sinden UVC modules + runtime fixes:
   - Download `ps5-uvc-modules-7.3.3.tar.gz` from Release `v1.0.0` of `Cheese-oOo/ps5-batocera-butterfly-sinden` and `sinden-extras/install_uvc_modules.sh` (verify SHA256 against `SHA256SUMS.txt`).
   - Run `sh install_uvc_modules.sh /path/to/ps5-uvc-modules-7.3.3.tar.gz` on the PS5 so it:
     * Extracts V4L2/UVC modules into `/lib/modules/7.3.3/extra/uvc/` and runs `depmod -a`
     * Installs `/etc/init.d/S00ps5runexec` (`mount -o remount,exec /run`) and remounts `/run` executable immediately
     * Sets `chmod 0755 /usr/share/sinden/libCameraInterface.so`
     * Patches `/usr/bin/virtual-sindenlightgun-add` to launch `mono-service` with `LD_PRELOAD=/usr/lib/libjpeg.so.8`
     * Loads `videodev` and `uvcvideo`

3. Install optional Sinden configs (ask me first or apply cleanly):
   - Back up and install `/userdata/system/configs/hotkeys.keys` and `/userdata/system/configs/evmapy/wine.keys` from `sinden-extras/`.
   - Back up and install `/usr/share/sinden/LightgunMono.exe.config` to fix offscreen Front-Right and Rear-Right side buttons while keeping `OffscreenReload=0`.
   - Check `/userdata/system/batocera.conf` for recommended `controllers.guns.*` border/camera defaults without overwriting my existing game settings.

4. Verify live hardware:
   - Ask me to plug in (or replug) my Sinden Lightgun(s), run `/usr/bin/virtual-sindenlightgun-remap`, and verify:
     * `/dev/video*` and `/dev/ttyACM*` exist
     * `ps aux | grep LightgunMono` shows running `LightgunMono` daemons (one per plugged-in gun)
     * `/var/log/virtual-sindenlightgun-devices.*.log2` shows no `DllNotFoundException` or permission denied errors
     * `batocera-guns` lists the Sinden gun(s) cleanly

5. Optional M.2 SSD transfer:
   - Ask if I want to copy Batocera from USB to my PS5 M.2 NVMe SSD (`/dev/nvme0n1`). If yes, download `ps5-batocera-m2-tools.tar.gz` from Release `v1.0.0`, install into `/usr/local/sbin` with `install-tools.sh`, warn me clearly that `ps5-m2-install` wipes `/dev/nvme0n1`, and walk me through running `ps5-m2-install` and `m2_exec.sh`.
```

---

## Prompt 3 — Mass Auto-Classify Your Entire Batocera ROM Set for Per-Game Sinden Recoil (Single Shot vs. Machine Gun vs. Off)

Use this on **PS5 Batocera** (or **PC Batocera v43/v44/v45**) to automatically configure per-game Sinden Single Shot vs. Machine Gun recoil across your entire ROM library in one pass instead of manually editing hundreds of games.

*(Note: Built and tested specifically for **Sinden Lightguns** — it is unknown whether this can be adapted for other recoil lightgun brands.)*

```text
I want you to build and configure an automatic per-game Sinden Lightgun recoil switcher (Single Shot vs. Machine Gun vs. Off) across my entire Batocera lightgun ROM collection, based on `sinden-extras/recoil/` from https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden.

How to access my Batocera SHARE partition:
[PICK ONE AND DELETE THE OTHER]
- Live Batocera over SSH: root@<PS5-IP> (password `ps5`, userdata is at /userdata)
- Local WSL mount on Windows: /mnt/wsl/PHYSICALDRIVE<X>p2 (mounted in Windows Admin PowerShell via `wsl --mount \\.\PHYSICALDRIVE<X> --partition 2`)

What I want you to do:

1. Inspect first (read-only):
   - Check `/userdata/system/batocera.conf`, `/userdata/system/scripts/`, `/userdata/system/sinden/` (if present), `/etc/init.d/S00ps5runexec` (to detect PS5 Batocera), and `/usr/bin/virtual-sindenlightgun-add` so you match my exact Batocera setup and don't break existing border or gun scripts.
   - Scan EVERY ROM folder under `/userdata/roms/` (MAME, FBNeo, Model 2/3, Lindbergh, Chihiro, Raw Thrills, Global VR, RingWide/RingEdge/ALLS, Type X/X2, Namco 2x6/3xx/ES3, Arcade PC, Wii, PS1, PS2, PS3, Saturn, Dreamcast, 3DO, NES, SNES, Master System, Genesis, Atari 2600/7800/800, C64, Amstrad CPC, GX4000, MSX, Singe, etc.).

2. Install the upgrade-safe per-game recoil switcher under `/userdata/system/`:
   - Install `sinden-extras/recoil/sinden_recoil.py` to `/userdata/system/sinden_recoil/sinden_recoil.py` and `sinden-extras/recoil/sinden_recoil.sh` to `/userdata/system/scripts/sinden_recoil.sh` (`chmod +x` on both).
   - Keep everything inside `/userdata/system/` (do NOT touch `/boot/overlay` or run `batocera-save-overlay`) so it survives Batocera OS upgrades and M.2 transfers.
   - Confirm the switcher supports all 6 modes on the active `/var/run/sinden/p*/LightgunMono-*.exe.config` parameters (`EnableRecoil`, `RecoilStrength`, `TriggerRecoilNormalOrRepeat`, `AutoRecoilStrength`, `AutoRecoilStartDelay`, `AutoRecoilDelayBetweenPulses`) and preserves `LD_PRELOAD=/usr/lib/libjpeg.so.8` on PS5 Batocera when restarting `mono-service`:
     * `gun` (global default): true single shot @ strength `100` (`TriggerRecoilNormalOrRepeat=0`, `AutoRecoilStartDelay=150`)
     * `gun-quiet`: single shot @ strength `40` (`TriggerRecoilNormalOrRepeat=0`)
     * `machinegun-quiet`: full-auto rapid recoil @ strength `40` (`TriggerRecoilNormalOrRepeat=1`, `AutoRecoilStrength=40`, `AutoRecoilStartDelay=1`, `AutoRecoilDelayBetweenPulses=10`)
     * `machinegun`: full-auto rapid recoil @ strength `100`
     * `mixed`: strong single shot (`100`) on tap, quiet auto (`40`) if held past `25ms`
     * `off`: recoil disabled (`EnableRecoil=0`)
   - Ensure `gameStart` resolves `<system>["<rom_filename>"].sinden_recoil` (falling back to `<system>.sinden_recoil`, then global `gun`), and `gameStop` restores global `gun` cleanly (without fighting `/userdata/system/sinden/border.py` if that exists).

3. Classify my entire ROM set en masse:
   - Keep global `controllers.guns.recoil=gun` (Single Shot) so single-shot games (pistols, shotguns, sniper rifles, westerns, FMV/Laserdisc) need zero per-game override lines.
   - Identify every **full-auto / machine-gun / rapid-fire** lightgun title actually present on my drive (e.g., *Operation Wolf*, *Operation Thunderbolt*, *Alien 3*, *Terminator 2*, *Revolution X*, *Beast Busters*, *Gunblade NY*, *L.A. Machineguns*, *Ghost Squad*, *The House of the Dead 4*, *HOTD Scarlet Dawn*, *Let's Go Jungle*, *Let's Go Island*, *Rambo*, *Aliens Extermination*, *Aliens Armageddon*, *Terminator Salvation*, *Jurassic Park*, *Target Bravo / Operation G.H.O.S.T.*, *Sega Golden Gun*, *Crisis Zone*, *Razing Storm*, *Deadstorm Pirates*, *Heavy Fire* series, *Behind Enemy Lines*, *Lucky & Wild*, *Laser Ghost*, *Space Gun*, *El Equipo A*, *Jungle Warfare*, etc.) and prepare exact `<system>["<exact_filename_on_disk>"].sinden_recoil=machinegun-quiet` entries.
   - Flag any non-gun / melee / slice lightgun-menu games (such as *Fruit Ninja*) as `off`.
   - Before modifying `batocera.conf`, show me the grouped table (`Machine Gun`, `Off`, and any borderline titles) so I can review or adjust any game first.

4. Apply safely & verify:
   - Create a timestamped backup of `/userdata/system/batocera.conf` first (`cp -p`) and preserve `0600` permissions and Unix LF line endings.
   - Put the overrides inside clearly marked `# --- Per-game Sinden recoil overrides ---` comments.
   - Run `python3 /userdata/system/sinden_recoil/sinden_recoil.py audit` and confirm `0` missing/mismatched ROM filenames.
   - Run `python3 /userdata/system/sinden_recoil/sinden_recoil.py export` to generate readable `recoil_games_list.md` and `recoil_games_list.csv` inventories.
   - Run a `--dry-run` `gameStart` / `gameStop` test and run `sync`.
```
