# U-Boot chainload port for Realme C51 (RMX3830 / UMS9230 hulk)

This repository carries the C51-specific overlay for the pinned
[`ums9230-mainline/u-boot`](https://codeberg.org/ums9230-mainline/u-boot)
fork (branch `ums9230`, commit
`c92e1b8524374036dfae542c15391ef84e791cbd`), plus a CI workflow that
builds it and wraps `u-boot.bin` in an Android header-v4 `boot_a` image
with a 4 KiB dummy initramfs.

It is a small overlay repo, not a fork of the full U-Boot tree.  The
files mirror `uboot/` in
[`CodeVortax/kernel-port`](https://github.com/CodeVortax/kernel-port),
where the full port log and testing docs live.

## Files

| Path | Purpose |
|---|---|
| `arch/arm/dts/ums9230-hulk.dts` | C51 U-Boot control DT: eMMC `sdio3` (`mmc0`), SD `sdio0` (`mmc1`), WCN `sdio1` (`mmc2`), UART1 `serial1:921600n8`, memory `0x80000000..0xfffff000`, simplefb `720x1600` `r8g8b8` at `0x9caa8000` |
| `configs/ums9230-hulk_defconfig` | C51 defconfig, no Reeder UFS/`prodnv` logic, no `OF_BOARD_SETUP`, 64 MiB `SYS_BOOTM_LEN`, `VIDEO_BPP24` |
| `board/unisoc/ums9230-hulk/Makefile` | Empty board object list; mach-sprd `board.c` supplies board init |
| `board/unisoc/ums9230-hulk/ums9230-hulk.env` | `preboot=sspi 0 00` (SPI-ADI rails), SD-first `bootcmd`, dual serial/vidconsole, load addresses |
| `patches/0001-video-add-24bpp-framebuffer-support.patch` | Adds 24bpp simplefb/console support (`VIDEO_BPP24`, `r8g8b8`, 3-byte pixels) |
| `extlinux/extlinux.conf` | Sample `/boot/extlinux/extlinux.conf` for bootflow/extlinux |
| `scripts/prepare-uboot-tree.sh` | Copies overlay + applies the 24bpp patch to a pinned U-Boot checkout |
| `scripts/build-uboot-chainload.sh` | Creates `dummy-initramfs` (4096 zero bytes) and `boot_a.img` via `mkbootimg.py --header_version 4 --pagesize 4096` |
| `scripts/verify-uboot-chainload.py` | Verifies header v4, kernel payload, 4096-byte zero dummy initramfs and exact image size |
| `scripts/tools/mkbootimg.py` | AOSP-derived header-v4 boot image builder |
| `.github/workflows/build-uboot.yml` | Cross-builds with `ARCH=arm CROSS_COMPILE=aarch64-linux-gnu-` and uploads the chainload artifact |

## Build locally

```sh
git clone https://codeberg.org/ums9230-mainline/u-boot uboot-src
git -C uboot-src checkout c92e1b8524374036dfae542c15391ef84e791cbd
scripts/prepare-uboot-tree.sh "$PWD/uboot-src"
make -C uboot-src ARCH=arm CROSS_COMPILE=aarch64-linux-gnu- ums9230-hulk_defconfig
make -C uboot-src ARCH=arm CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)"
scripts/build-uboot-chainload.sh --uboot-bin uboot-src/u-boot.bin --out out/uboot-chainload
python3 scripts/verify-uboot-chainload.py \
  --image out/uboot-chainload/boot_a.img \
  --uboot-bin out/uboot-chainload/u-boot.bin
```

The workflow uploads `u-boot.bin`, `u-boot.dtb`, `boot_a.img`,
`dummy-initramfs`, `extlinux.conf`, `SHA256SUMS` and `uboot-build.log`.

## Important facts and limits

- **Verified static on 2026-12-18:** U-Boot hulk DTS compiles with `dtc`;
  `fdtget` sees `stdout-path=serial1:921600n8`, simplefb format `r8g8b8`
  size `0x34bc00` at `0x9caa8000`, aliases `mmc0`/`mmc1`, memory
  `0x80000000/0xfffff000`, and SPI-ADI compatible
  `sprd,ums9230-adi sprd,ums512-adi`.  The overlay patch applies cleanly to
  pinned U-Boot files; chainload image builder/verifier pass with a fake
  payload.
- **Not yet verified:** CI build, C51 stock bootloader chainloading this
  image, SD/eMMC detection under U-Boot, 24bpp framebuffer console,
  extlinux boot, USB/fastboot gadget.
- **EL2 caveat:** the 2026-12-17 C51 WCN-readback attempt stopped after
  `vbmeta_a: VERIFICATION_DISABLED` with an EL2 instruction abort at PC `0x0`
  before Linux.  This chainload still goes through the stock bootloader and
  is not claimed to fix that abort (Q48 in `kernel-port/PROGRESS.md`).
- **Flashing slot:** the artifact is named `boot_a.img` after the Nura/Jolla
  C2 reference, but the live C51 boots slot `_b` (`sprdboot.slot_suffix=_b`).
  The tester should flash the active slot (`fastboot flash boot_b boot_a.img`
  on the current C51, or `boot_a` if slot A is active).  See
  `kernel-port/docs/TESTING.md` for exact steps and recovery.
- **Do not flash** raw `u-boot.bin` to a partition, `spl_a/spl_b`, or any
  Reeder/Jolla signed SPL/splloader firmware.
- 5.15 GKI vendor modules and firmware blobs are not included here; see
  `kernel-port/firmware/manifest.json` and
  `kernel-port/docs/FIRMWARE-MANIFEST.md`.
