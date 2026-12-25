# Fajita AGNOS install procedure

This procedure is for the OnePlus 6T (`fajita`) only. Do not use the `polaris`
images from the Xiaomi MIX 2S project.

## Observed device mapping

- Pixel Experience 13 currently boots from slot A (`ro.boot.slot_suffix=_a`).
- `system_a` maps to `/dev/block/sda13`; `system_b` maps to `/dev/block/sda14`.
- Fastboot reports each system slot as `0xB2C00000` and each boot slot as 64 MiB.
- `userdata` is a separate partition mounted by AGNOS at `/data`.
- ABL appends slot-specific `root=PARTUUID=...` and `init=/init` at runtime.
- The rootfs must provide `/init -> /sbin/init`.
- The fajita DTB is appended to `boot.img`; do not flash a separate DTBO image.

## Build

Run the working `build-fajita-agnos` workflow with `build_system=true` and
`vbus_variants=1`.
Use the boot and system images from the same successful run and verify
`SHA256SUMS.txt`. Do not use earlier boot artifacts that lack the new init and
SELinux checks.

## First boot test in slot B

This overwrites `system_b`, formats shared `userdata`, and temporarily boots
AGNOS without writing `boot_b`. Formatting userdata erases Android/Pixel
Experience user data. Back up anything needed first. Slot A's boot and system
are left untouched.

```powershell
$fb = 'C:\Users\burak\Desktop\fajita c3\platform-tools\fastboot.exe'
$boot = 'C:\Users\burak\Desktop\fajita c3\agnos-fajita-boot.img'
$system = 'C:\Users\burak\Desktop\fajita c3\agnos-fajita-system.img'

& $fb reboot bootloader
& $fb devices
& $fb getvar current-slot 2>&1
& $fb flash system_b $system
& $fb format:ext4 userdata
& $fb set_active b
& $fb boot $boot
```

After confirming AGNOS reaches userspace, enter bootloader again and make the
boot image permanent in B:

```powershell
& $fb flash boot_b $boot
& $fb set_active b
& $fb reboot
```

The USB host DT may disconnect ADB/fastboot while AGNOS runs; use the phone's
hardware keys to re-enter bootloader if needed. This procedure alone does not
validate OpenPilot camera, IMU, GPS, or Panda operation.
