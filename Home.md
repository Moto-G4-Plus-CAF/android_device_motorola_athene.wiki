## Debian 11
Due to some package errors on ubuntu and archlinux, the only stable OS for building AOSP is debian

### Establish build environment
```
sudo apt-get install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 libncurses5 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig python-is-python3 adb fastboot
```

### Repo tool
```
mkdir -p ~/.bin
PATH="${HOME}/.bin:${PATH}"
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+rx ~/.bin/repo
```

## Arrow OS 10.0

### Syncing sources
```
mkdir arrow
cd arrow
repo init --depth=1 --groups=all,-darwin -u https://github.com/ArrowOS/android_manifest.git -b arrow-10.0
repo sync -j2 -c -v --force-sync --no-clone-bundle --no-tags
```

### Getting _athene_ sources
```
git clone https://github.com/Moto-G4-Plus-CAF/android_device_motorola_athene -b arrow device/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_vendor_motorola_athene -b arrow vendor/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_kernel_motorola_athene kernel/motorola/msm8952
```

### Finally build
```
. build/envsetup.sh
lunch arrow_athene-userdebug
mka bacon -j$(nproc --all)
```

The output zip file will be in __out/target/product/athene__

## LineageOS 17.1

### Syncing sources
```
mkdir arrow
cd arrow
repo init --depth=1 --groups=all,-darwin -u https://github.com/LineageOS/android.git -b lineage-17.1
repo sync -j2 -c -v --force-sync --no-clone-bundle --no-tags
```

### Getting _athene_ sources
```
git clone https://github.com/Moto-G4-Plus-CAF/android_device_motorola_athene -b lineage-17.1 device/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_vendor_motorola_athene -b lineage-17.1 vendor/motorola/athene
git clone https://github.com/Moto-G4-Plus-CAF/android_kernel_motorola_athene kernel/motorola/athene
```

### Finally build
```
. build/envsetup.sh
lunch lineage_athene-userdebug
mka bacon -j$(nproc --all)
```

The output zip file will be in __out/target/product/athene__