# uwuGKI Kernel Manifest (android17-6.18 / SM8550)

## Sync

```bash
repo init -u https://github.com/uwuGKI/kernel_manifest -b android17-6.18
repo sync -c --no-tags -j$(nproc)
```

## Build (SM8550 / OnePlus Ace 3 `aston`)

```bash
tools/bazel run //device/oneplus/aston:aston_dist
```

Outputs are installed to `out/aston_618/dist/`:
- `boot.img`, `vendor_boot.img`, `dtbo.img`, `dtb.img`
- `vendor_dlkm.img`, `system_dlkm.erofs.img`, `initramfs.img`
- `Image`, `Image.lz4`, `System.map`, and all 290 kernel modules
