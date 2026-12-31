# Prebuilt kernel artifacts — Infinix NOTE 40 Pro 5G (X6851)

Prebuilt DTB, DTBO and stock kernel modules for **X6851** (MT6855 / Android 16,
kernel `6.12.58-android16-6-g59d87130986d-ab15472332-4k`).

Mapped to `device/infinix/X6851-kernel` in the LineageOS 23.0 device tree
(`android_device_infinix_X6851`).

## Isi

| Path | Isi | Sumber |
| --- | --- | --- |
| `dtb/x6851.dtb` | DT table 216.341 B (`d7b7ab1e`) | stock `vendor_boot.img` |
| `dtbo.img` | DTBO stock | stock `.160` OTA |
| `modules/vendor_ramdisk/` | modul `.ko` + `modules.load` + `modules.load.recovery` | stock `vendor_boot` ramdisk |
| `modules/vendor_dlkm/` | modul `.ko` + `modules.load` | stock `vendor_dlkm.img` |
| `modules/odm_dlkm/` | modul `.ko` + `modules.load` | stock `odm_dlkm.img` |
| `modules/system_dlkm/` | modul `.ko` + `modules.load` | stock `system_dlkm.img` |

Load list sudah difilter: entri yang modul `.ko`-nya tidak ada di dump stock
(mis. `reset-ti-syscon.ko`) dibuang agar `extract`/build tidak gagal.

Kernel image sendiri dibangun dari source GKI 6.12.58 di repo
`keiwxsh/kernel-x6851` (branch `staging`), bukan disimpan di repo ini.
