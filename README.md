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

## Other devices

Add the device tree and its dependencies to a local manifest, then run `repo sync`.
Use the build helper with `--lunch twrp_<device>-bp2a-eng`. Select
`recoveryimage`, `bootimage`, or `vendorbootimage` according to the device's
recovery partition layout.
