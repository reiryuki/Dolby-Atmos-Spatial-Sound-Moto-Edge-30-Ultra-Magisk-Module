# Dolby Atmos and Spatial Sound Moto Edge 30 Ultra Magisk Module

## DISCLAIMER
- Motorola & Dolby apps and blobs are owned by Motorola™ & Dolby™.
- The MIT license specified here is for the Magisk Module only, not for Motorola & Dolby apps and blobs.

## Description
- Equalizers global type sound effects ported from Motorola Edge 30 Ultra (eqs) and integrated as a Magisk Module for all supported and rooted devices with Magisk
- Dolby Atmos and Spatial Sound
- Dolby Atmos conflicted with `vendor.dolby_v3_6.hardware.dms360@2.0-service`, `vendor.dolby_sp.hardware.dmssp@2.0-service`, & `vendor.dolby.hardware.dms@1.0-service`

## Sources
- https://dumps.tadiphone.dev/dumps/motorola/eqs user-13-T1SQ33.15-11-137-10-71a49-release-keys
- libsqlite.so: https://dumps.tadiphone.dev/dumps/zte/p855a01 msmnile-user-11-RKQ1.201221.002-20211215.223102-release-keys
- /system/vendor: https://dumps.tadiphone.dev/dumps/motorola/cancunf user-15-V1TD35H.83-20-5-c7172e-release-keys
- libswvqe.so: LENOVO TB-J606F https://t.me/c/1331480009/94136
- libstagefrightdolby.so, libstagefright_soft_ddpdec.so, libstagefright_soft_ac4dec.so, libdeccfg.so, & media_codecs_dolby_audio.xml: https://dumps.tadiphone.dev/dumps/motorola/rhode user-12-S1SR32.38-124-3-a8403-release-keys
- libhidlbase.so & libbase.so: CrDroid ROM Android 13
- libutils.so: LineageOS 23 Android 16 BP2A.250605.031.A2 1758630651
- android.hardware.audio.effect@*-impl.so: https://dumps.tadiphone.dev/dumps/oneplus/op594dl1 qssi-user-14-UKQ1.230924.001-1701915639192-release-keys--US
- libswdap.so modified by @ShadoV90
- LunarisDolby.apk by @Bobbyishere7
- libmagiskpolicy.so: Magisk (debug) 31.0 (31000)

## Screenshots
- Original UI: https://t.me/androidryukimods/1527
- Lunaris UI: https://t.me/ryukimodsscreenshots/141

## Requirements
- arm64-v8a architecture for Dolby Atmos
- Android 11 and up for Dolby Atmos
- arm64-v8a or armeabi-v7a architecture for Spatial Sound
- Android 8 and up for Spatial Sound in Original UI
- Android 8.1 and up for Spatial Sound in Lunaris UI
- HIDL audio service
- Magisk or Kitsune Mask or KernelSU or Apatch installed (Recommended to use Magisk Delta/Kitsune Mask for systemless early init mount manifest.xml if your ROM is Read-Only https://t.me/ryukinotes/49)
- For original UI variant, Moto Core Magisk Module is required https://github.com/reiryuki/Moto-Core-Magisk-Module except you are in Motorola ROM
- For Lunaris UI variant, Moto Core Magisk Module is not required

## Download Links and Changelog

v4.6 Original UI https://github.com/reiryuki/Dolby-Atmos-Spatial-Sound-Moto-Edge-30-Ultra-Magisk-Module

v4.6 Lunaris UI https://github.com/reiryuki/Dolby-Atmos-Spatial-Sound-Moto-Edge-30-Ultra-Magisk-Module

- Fix sepolicy denials in Android 17
- LunarisDolby.apk:
  - Fix auto profile switch cannot be turned off
  - Fix master switch bug
  - Each profile has their separate GEQ save
  - Shows connected device

v4.5 Original UI https://move2link.co/ba03c12

v4.5 Lunaris UI https://move2link.co/48d0c02

- Add a new optional dolby.bass_freq to change bass-enhancer-cutoff-frequency values. Please read Optionals below.
- LunarisDolby.apk: Fix Bass/Middle/Treble enhancer conflict with GEQ

v4.4 Original UI https://move2link.co/3ebab52

v4.4 Lunaris UI https://move2link.co/2bd652d

- Add a new optional dolby.mod_xml to let users to use any modified/custom dax-default.xml. Please read Optionals below.
- LunarisDolby.apk:
  - Does not hide Spatial Audio if Dolby Atmos toggle is off
  - Fix wrong music_stream parameters
  - Fix permission

v4.3 Original UI https://move2link.co/d0c70fd

v4.3 Lunaris UI https://move2link.co/a9cd285

- MotoDolbyDax3.apk: Fix Spatial Sound post process mode: Bypass release method if using stream.mode=m optional
- Update libmagiskpolicy.so from Magisk (debug) 31.0 (31000)
- Prepare /storage/emulated/"$UID"/Android/data/$PKG/ directories
- Add Lunaris UI variant
- No longer changes/spoofs ro.product.brand to motorola

v4.2 https://move2link.co/3f97783
- Dolby Atmos:
  - Fix manifest.xml detection bug in some ROMs
  - Fix sepolicy denial

v4.1
- Dolby Atmos:
  - Check functions in mirror /apex files instead of mirror /system if exist
  - Remove hardware services conflict restart (Use this instead: https://github.com/reiryuki/Hardware-Services-Restarter-Magisk-Module)
  - Fix sepolicy denial

v4.0
- Support NoMount metamodule
- Resets module folders/files permissions at post-fs-data
- Move _uninstall.log to /data/adb/logs/
- Dolby Atmos: Hides in-bulit LunarisDolby.apk
- Removes conflicted weird modules

v3.9
- Does not disable raw playback (You can use Audio Compatibility Patch Reborn Magisk Module instead)
- Update libmagiskpolicy.so from Magisk (stable) 30.7 (30700)

v3.8
- Fix wrong target in latest KernelSU
- Improve detections

v3.7
- Update Spatial Sound libraries from https://dumps.tadiphone.dev/dumps/motorola/cancunf user-15-V1TD35H.83-20-5-c7172e-release-keys
- Dolby Atmos: Fix wrong manifest.xml location patch target in latest Magisk version

## Download Tutorial
https://t.me/ryukinotes/97

## WARNING!!!
Possibility of bootloop or even softbrick or a service failure on Read-Only ROM if you don't use Magisk Delta/Kitsune Mask.

## Installation Guide
- Recommended to use Magisk Delta/Kitsune Mask https://t.me/ryukinotes/49
- Remove any other else Dolby MAGISK MODULE with different name (no need to remove if it's the same name)
- Reboot
- If you are using KernelSU, you need to disable Unmount Modules by Default in KernelSU app settings and install https://github.com/KernelSU-Modules-Repo/meta-overlayfs or https://github.com/KernelSU-Modules-Repo/magic_mount_rs or https://github.com/KernelSU-Modules-Repo/hybrid_mount or https://github.com/maxsteeel/nomount first depending on ROM compatibility
- Install Moto Core Magisk Module first if using the original UI variant: https://github.com/reiryuki/Moto-Core-Magisk-Module except you are in Motorola ROM
- If you have Dolby in-built in your ROM, then you need to activate data.cleanup=1 at the first time install (READ Optionals below!)
- Install this module via Magisk app or Kitsune Mask app or KernelSU app or Apatch app or Recovery if Magisk or Kitsune Mask installed
- Install AML Magisk Module https://t.me/ryukinotes/34 only if using any other else audio mod module
- Reboot
- If you are using KernelSU, you need to allow superuser list manually all package name listed in package.txt (and your home launcher app also) (enable show system apps) and reboot afterwards
- If you are using SUList, you need to allow list manually your home launcher app (enable show system apps) and reboot afterwards
- If options doesn't show up in Bluetooth audio, try disconnect and reconnect the Bluetooth and restart the app
- If you have vibrator, camera, charging/USB, SIM card/RIL, display, brightness, WiFi, thermal, and sensors issues (fingerprint, proximity, gyroscope, etc.), then install https://github.com/reiryuki/Hardware-Services-Restarter-Magisk-Module also

## Optionals
- https://t.me/ryukinotes/8
- https://t.me/ryukinotes/101
- Global: https://t.me/ryukinotes/35
- Stream: https://t.me/ryukinotes/52

## Troubleshootings
- https://t.me/ryukinotes/10
- https://t.me/ryukinotes/11
- Global: https://t.me/ryukinotes/34

## Support and Bug Report
- https://t.me/ryukinotes/54
- If you don't do above, issues will be closed immediately

## Credits and Contributors
- @HuskyDG
- @HELLBOY017
- @ShadoV90
- @Bobbyishere7
- https://t.me/viperatmos
- https://t.me/androidryukimodsdiscussions
- https://t.me/androidappsportdevelopment

## Sponsors and Donation
https://t.me/ryukinotes/25


