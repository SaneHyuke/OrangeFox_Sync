## Submitting Patches ##
Our project is open source, and patches are always welcome!
You can send patches by using:

Pull request, right here on git.

Contact us at https://rebrand.ly/teamwin-recovery-zulip-community

## Maintaining Authorship ##
Maintaining authorship is a very important aspect of working with Open Source code. If you wish to submit a patch/fix
from anywhere else (another ROM, project, etc.), it is imperative that you maintain the ownership of the person whose
work you are seeking to include. Doing so will ensure that credit is given where it is deserved, and
the [principles of open source](http://opensource.org/docs/osd)
are upheld. Your contribution to the project will still be recognized as you will forever be listed as the committer.

If you manually cherry pick a patch/fix then you will need to add the original author prior to pushing to
our [gerrit](https://gerrit.twrp.me). This is a very easy task to perform, and is usually done after you commit a
patch/fix locally. This is accomplished after you type in `git commit -a` , type in the commit message and save. You
would then do the following:

```bash
git commit --amend --author "Author <email@address.com>"
```

So it should look like this once you get all of the author's information:

```bash
git commit --amend --author "Spencer McGillicuddy <spencer.the.bestest@gmail.com>"
```

Alternatively, adding as part of the original `git commit` message is preferred and done like the following:

```bash
git commit --author="Author <email@address.com>" -m "[commit message]"
```

This saves time, and when part of your normal routine, prevents the infamous "ermahgerd I forgot to add authorship - let
me fix it because I was found out!" message.


## Getting Started ##
This branch builds OrangeFox Recovery on the Android 16 base. Set up a Linux
Android build environment and install [Git and Repo](https://source.android.com/source/using-repo.html)
before syncing.

The manifest manages the recovery, vendor trees, build-system forks, foxcli and
its Rust dependencies, libvterm, and the Mondrian device and shared platform trees.
All source remotes use public HTTPS: no private GitLab access, SSH keys, manual
clones, or post-sync patches are required.

### Sync the sources ###

Start in an empty source directory:

```bash
mkdir orangefox_16
cd orangefox_16
repo init -u https://gitlab.com/OrangeFox/Manifest.git -b fox_16.0
repo sync
```

For a shallow checkout, add `--depth=1` to `repo init`. Subsequent source updates
use `repo sync`.

### Build for Mondrian ###

From the source directory, use Bash and select the included Mondrian product:

```bash
export FOX_BUILD_DEVICE=mondrian
source build/envsetup.sh
lunch twrp_mondrian-bp2a-eng
mka recoveryimage
```

The recovery image is `out/target/product/mondrian/recovery.img` with the default
output directory. Mondrian has a dedicated recovery partition; do not substitute
`bootimage` or `vendorbootimage` for this target.

This branch has no WLAN, web terminal, or NAS/cloud backup integration. The
on-device terminal, foxcli, and USB video support are retained. Do not enable
WLAN build variables or add the former network-service repositories.

### Other devices ###

Add the device tree and all its dependencies through a local manifest, then run
`repo sync`. Set `FOX_BUILD_DEVICE` to the device codename before sourcing the
build environment and use `lunch twrp_<device>-bp2a-eng`. The image target depends
on where that device stores its recovery ramdisk:

- Recovery partition: `mka recoveryimage`
- Boot image ramdisk: `mka bootimage`
- Vendor_boot image ramdisk: `mka vendorbootimage`

### Special Notes for this branch ###
- Device product names must use the `twrp` prefix.
- FDE decryption is not presently supported in this branch.
