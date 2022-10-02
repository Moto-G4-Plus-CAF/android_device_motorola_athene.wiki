## Debian 11
Due to some package errors on ubuntu and archlinux, the only stable OS for building AOSP is debian

### Establish build environment
```
sudo apt-get install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 libncurses5 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig python adb fastboot
```

### Repo tool
```
mkdir -p ~/.bin
PATH="${HOME}/.bin:${PATH}"
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+rx ~/.bin/repo
```

### Syncing sources - Arrow OS 10.0
```
mkdir arrow
cd arrow
repo init --depth=1 --groups=all,-darwin -u https://github.com/ArrowOS/android_manifest.git -b arrow-10.0
repo sync -j2 -c -v --force-sync --no-clone-bundle --no-tags
```

### Getting _athene_ sources
```
git clone https://github.com/Moto-G4-Plus-CAF/android_device_motorola_athene device/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_kernel_motorola_athene kernel/motorola/msm8952
git clone https://github.com/Moto-G4-Plus-CAF/android_vendor_motorola_athene vendor/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_vendor_motorola_msm8952-common vendor/motorola/msm8952-common
```

### Finally build
```
. build/envsetup.sh
lunch arrow_athene-userdebug
mka bacon -j6
```

The output zip file will be in __out/target/product/athene__