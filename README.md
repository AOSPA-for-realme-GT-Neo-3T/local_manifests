# Local manifest for the realme GT Neo 3T (spartan)

Brings everything the phone needs with the normal `repo sync`: device and vendor tree, kernel
source, and our forks. One branch per ROM: `celerity` for PenguinOS, `calcite` for AOSPA.

```bash
mkdir rom && cd rom
repo init -u https://github.com/Project-PenguinOS/manifest -b celerity --git-lfs
git clone https://github.com/AOSPA-for-realme-GT-Neo-3T/local_manifests -b celerity .repo/local_manifests
repo sync -c -j8 --no-tags

source build/envsetup.sh          # also applies our patches to the ROM
lunch aospa_spartan-userdebug
m otapackage superimage
```

Later: `git -C .repo/local_manifests pull && repo sync -c -j8 --no-tags`.

The device tree holds a prebuilt kernel, so the source in `kernel/realme/spartan` is only needed
to change it. More about both is in `device/realme/spartan/BUILD.md`.
