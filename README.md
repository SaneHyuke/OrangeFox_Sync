# OrangeFox Recovery — Android 16

Requires a Linux Android build environment, Git, and [Repo](https://source.android.com/source/using-repo.html).

## Sync

```bash
mkdir orangefox_16
cd orangefox_16
repo init -u https://gitlab.com/OrangeFox/Manifest.git -b fox_16.0_experimental
repo sync
```

This branch uses the recovery and emulator Testing repositories. Configure a
GitLab SSH key with access to `OrangeFox/Testing` before syncing. Recovery, the
emulator, `vendor/recovery`, `system/core`, `external/fox-cargo`, and
`external/rclone` select `fox_16.0-new`. Other projects retain their selected
release branches. The `fox` client is built from `bootable/recovery/fox_crates/foxcli`;
there is no separate `external/foxcli` project.

Add `--depth=1` to `repo init` for a smaller shallow checkout.

## Build for Mondrian

Use Bash:

```bash
python3 bootable/recovery/dev/build_support.py --lunch twrp_mondrian-bp2a-eng recoveryimage
```

Output: `out/target/product/mondrian/recovery.img`.

## Build for the emulator

Run these commands from the Android source root on an x86_64 Linux host.
Use the synced `device/orangefox/fox_emulator` tree and pinned toolchains.
The launcher sets the display geometry, prepares the kernel modules, and selects
an independent build output directory.

Install the Android build prerequisites, Python 3, kmod, zstd, curl, unzip, and
cpio. To run the VM, also install QEMU x86 with virtio-vga, ADB, parted, and
e2fsprogs. The windowed VM needs QEMU's GTK display support. Your normal user
must have read/write access to `/dev/kvm`.

Supply a readable x86_64 Linux kernel and its matching configuration and
installed modules. The default kernel is `/boot/vmlinuz-$(uname -r)`, with
modules from the same release. The guest needs virtio, DRM, ext4, and uinput;
Wi-Fi also needs mac80211 and mac80211_hwsim. The launcher checks the required
inputs. Use `--kernel`, `--kernel-release`, and `--kernel-config` if the defaults
do not match your installed kernel.

Build without starting the VM:

```bash
python3 bootable/recovery/dev/run.py --lunch twrp_fox_emulator-bp2a-eng --build-only
```

Output: `out/fox-emulator/target/product/fox_emulator/recovery.img`.
Prepared kernel and module files are in `out/fox-emulator-assets`.

Build and start the VM with a display window:

```bash
python3 bootable/recovery/dev/run.py --lunch twrp_fox_emulator-bp2a-eng --build
```

Add `--headless` to run without a display window. To start the existing VM
without rebuilding, omit `--build`. A build with `--build` updates recovery and
retains the VM's userdata. VM disks and logs are in `out/fox-emulator-vm`.

Connect to recovery through the default host ADB port:

```bash
adb connect 127.0.0.1:5556
adb -s 127.0.0.1:5556 shell fox status
```

Use `python3 bootable/recovery/dev/run.py --help` for kernel, display, storage,
and port options. See `bootable/recovery/docs/emulator.md` for Wi-Fi, test disks,
logs, and emulator verification procedures.

## Other devices

Add the device tree and its dependencies to a local manifest, then run `repo sync`.
Use the build helper with `--lunch twrp_<device>-bp2a-eng`. Select
`recoveryimage`, `bootimage`, or `vendorbootimage` according to the device's
recovery partition layout.
