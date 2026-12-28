# PS5 Linux Patches for Batocera Butterfly (v45) & Sinden Lightgun

All patches in this folder apply cleanly in sequence (`01` -> `02` -> `03`) on top of [`ps5-linux/ps5-linux-image`](https://github.com/ps5-linux/ps5-linux-image) (tested against commit `7ce4aa3`, `PATCHES_REF=kernel-7.3.3-846e182`).

## Included Patches

1. **[`01-kernel-uvc-sinden.patch`](01-kernel-uvc-sinden.patch)** (`docker/kernel-builder/build.sh`)
   - Runs `./scripts/config` before `make olddefconfig` to enable Linux V4L2 + UVC camera kernel modules (`MEDIA_SUPPORT=m`, `MEDIA_SUPPORT_FILTER=y`, `MEDIA_CAMERA_SUPPORT=y`, `MEDIA_USB_SUPPORT=y`, `MEDIA_CONTROLLER=y`, `VIDEO_DEV=m`, `USB_VIDEO_CLASS=m`, `USB_VIDEO_CLASS_INPUT_EVDEV=y`).
   - Required for Sinden Lightgun IR camera enumeration (`/dev/video*`) and USB webcams on the PS5 Linux `7.3.3` kernel.

2. **[`02-batocera-butterfly-ps5-sinden.patch`](02-batocera-butterfly-ps5-sinden.patch)** (`distros/batocera/build-rootfs.sh`)
   - Creates `/dev/loopN` nodes with `mknod` if missing inside privileged Docker containers.
   - Extracts Batocera Butterfly's secondary `/boot/rufomaculata` squashfs on top of `$CHROOT` so `/usr/lib/libretro/` cores and `mame` are present.
   - Installs PS5 `linux-ps5` kernel `7.3.3`, NXP IW620 Wi-Fi (`moal`/`mlan`), host `mkinitramfs` (`MODULES=most`), `amdgpu dpm=0 gpu_recovery=0`, and `uinput` autoload.
   - Patches `batocera_launch_libretro/emulator.py` (Batocera 44/45+) as well as legacy `configgen/libretroControllers.py` to bind gamepad hotkey combos (`start`, `select`, `pageup`, `pagedown`).
   - Writes Batocera 45 virtual-filesystem `/etc/fstab` (`/proc`, `/dev/pts`, `/dev/shm`, `/tmp`, `/var`, `/run`, `/media`, `/sys`) and sets `#autoresize=true` disabled so `S07ps5share` / `ps5-share-init` can safely create the `SHARE` partition on first boot.
   - Fixes BusyBox SysVinit Wi-Fi/BT initialization (`S06ps5firmware`, `S33ps5bt`, `S08connman` `mlan` + 25s timeout, `S65values4boot` `/boot` guard, `S13ps5wifi`).
   - Patches `/usr/bin/batocera-storage-manager` for M.2 bind-mounted `/userdata` and external `SHARE` (`part_label=userdata`) drives.
   - Applies Sinden runtime fixes: `/etc/init.d/S00ps5runexec` (`mount -o remount,exec /run`), `chmod 0755 /usr/share/sinden/libCameraInterface.so`, and `LD_PRELOAD=/usr/lib/libjpeg.so.8` in `/usr/bin/virtual-sindenlightgun-add`.

3. **[`03-default-butterfly-channel.patch`](03-default-butterfly-channel.patch)** (`build_image.sh`, `distros/batocera/build-rootfs.sh`)
   - Changes the default `BATOCERA_INDEX_URL` in `distros/batocera/build-rootfs.sh` from `x86_64/stable/last/` to `x86_64/butterfly/last/`.
   - Forwards `BATOCERA_INDEX_URL` and `BATOCERA_URL` environment variables into the `docker run` container in `build_image.sh`.

## Applying the Patches

```bash
git clone https://github.com/ps5-linux/ps5-linux-image.git
cd ps5-linux-image
git checkout 7ce4aa3

git apply --check /path/to/ps5-batocera-butterfly-sinden/patches/*.patch
git apply /path/to/ps5-batocera-butterfly-sinden/patches/*.patch

./build_image.sh --distro batocera
```
