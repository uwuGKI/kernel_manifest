# uwuGKI Kernel Manifest (android13-5.15 / SDM845)

## Sync

```bash
repo init -u https://github.com/uwuGKI/kernel_manifest -b android13-5.15
repo sync -c --no-tags -j$(nproc)
```

## Build

OnePlus 6T (`fajita`):

```bash
BUILD_CONFIG=device/oneplus/sdm845/build.config.oneplus.fajita \
  ./build/kernel/build.sh
```

OnePlus 6 (`enchilada`):

```bash
BUILD_CONFIG=device/oneplus/sdm845/build.config.oneplus.enchilada \
  ./build/kernel/build.sh
```

Optional environment variables:
- `SDM845_GPU=legacy|native` (default: `legacy`)
- `SDM845_BASE_BOOT_IMG=/path/to/base-boot.img` (packs a 64 MiB appended-DTB `boot.img` into `out/.../dist/boot.img`)
