# Prebuilt kernel parts for ruan (Linux 6.6 builds)

For the Redmi Pad Pro 5G / POCO Pad 5G (ruan) with the Linux 6.6 kernel from
[kernel_xiaomi_ruan-6.6](https://github.com/noble6/kernel_xiaomi_ruan-6.6).
Used by the `axion` branch of
[device_xiaomi_ruan-6.6](https://github.com/noble6/device_xiaomi_ruan-6.6)
at `device/xiaomi/ruan-kernel`.

| File | What it is |
|---|---|
| `modules/vendor_dlkm/` | Stock 5.10 vendor modules, as on the `axion` branch of device_xiaomi_ruan-kernel |
| `dtbo.img` | Stock dtbo (the device tree ships its own `prebuilts/dtbo.img`, which is the one used) |
| `Image` | Linux 6.6.57 Image, kernel_xiaomi_ruan-6.6 `axion` 77e891032 |
| `dtb/ruan.dtb` | Its device tree, `arch/arm64/boot/dts/ruan/ruan.dtb` |

## Why the 5.10 modules are still here

The 6.6 kernel is monolithic, so it loads none of these. The ROM's vendor
init still loads them from vendor_dlkm and waits for that to finish, and
the kernel (booted with `module.ignore_loads=1`) makes those loads succeed
without loading anything. Wi-Fi also starts at the point where vendor init
loads `qca_cld3_qca6750.ko`, so the file has to be there. The vendor
ramdisk gets no modules.

## Image and dtb

The ROM build compiles the kernel and the dtb from source by default.
`Image` and `dtb/ruan.dtb` are a prebuilt fallback for
`RUAN_PREBUILT_KERNEL=true`. To refresh them, build the kernel
(`ruan/build66.sh` in the kernel tree) and copy
`arch/arm64/boot/Image` and `arch/arm64/boot/dts/ruan/ruan.dtb` here.
