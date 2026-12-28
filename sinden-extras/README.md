# Sinden Lightgun Extras for PS5 Batocera Butterfly (v45)

This directory contains everything needed to get **Sinden Lightguns** running smoothly on PS5 Batocera Butterfly (v45) — from kernel UVC drivers and Mono runtime fixes to hotkey chords and automatic per-game Single Shot vs. Machine Gun recoil switching.

---

## Contents

| File / Folder | Purpose | Destination on Batocera |
|---|---|---|
| [`install_uvc_modules.sh`](install_uvc_modules.sh) | Hot-installs `ps5-uvc-modules-7.3.3.tar.gz` (from [Release `v1.0.0`](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0)) + applies the 3 runtime fixes (`S00ps5runexec`, `libCameraInterface.so` `0755`, `LD_PRELOAD=/usr/lib/libjpeg.so.8`) on an already-booted `7.3.3` image | Run once on PS5 as `root` |
| [`hotkeys.keys`](hotkeys.keys) | Balanced P1 + P2 Sinden chord shortcuts (`evmapy`) while keeping gamepad hotkeys intact | `/userdata/system/configs/hotkeys.keys` |
| [`evmapy/wine.keys`](evmapy/wine.keys) | Wine / TeknoParrot hotkey override (`KEY_ESC`, `KEY_P`) | `/userdata/system/configs/evmapy/wine.keys` |
| [`LightgunMono.exe.config`](LightgunMono.exe.config) | Fixes offscreen `ButtonFrontRightOffscreen=10` (`2`) and `ButtonRearRightOffscreen=9` (`1`), keeps `OffscreenReload=0` | `/usr/share/sinden/LightgunMono.exe.config` |
| [`batocera_sinden_recommended.conf`](batocera_sinden_recommended.conf) | Reference `controllers.guns.*` border, camera (`contrast=60`, `brightness=120`, `exposure=-7`), and recoil settings | Merge into `/userdata/system/batocera.conf` |
| [`SINDEN_CHEATSHEET.md`](SINDEN_CHEATSHEET.md) | Full physical button & chord reference table | Reference doc |
| [`recoil/`](recoil/) | Upgrade-safe per-game **Single Shot vs. Machine Gun vs. Off** recoil switcher (`sinden_recoil.py` + `sinden_recoil.sh`) | `/userdata/system/sinden_recoil/` + `/userdata/system/scripts/` |

---

## Which Setup Do You Need?

- **Built a new image using all 3 [`patches/`](../patches/)?**
  `uvcvideo.ko`, `S00ps5runexec`, `libCameraInterface.so` `0755`, and `LD_PRELOAD=/usr/lib/libjpeg.so.8` are **already baked into your image**. You only need the optional configs above (`hotkeys.keys`, `LightgunMono.exe.config`, `recoil/`).
- **Already flashed a PS5 Batocera `7.3.3` image without Sinden UVC modules?**
  Download [`ps5-uvc-modules-7.3.3.tar.gz`](https://github.com/Cheese-oOo/ps5-batocera-butterfly-sinden/releases/tag/v1.0.0) from Release `v1.0.0`, copy it and `install_uvc_modules.sh` to the PS5, and run:
  ```sh
  sh install_uvc_modules.sh /path/to/ps5-uvc-modules-7.3.3.tar.gz
  ```
- **Want automatic per-game Single Shot vs. Machine Gun recoil?**
  See [`recoil/README.md`](recoil/README.md) and **Prompt 3** in [`AI_PROMPT.md`](../AI_PROMPT.md).
