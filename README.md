# Project Zendroid

<img src="./assets/zendroid-logo.png" alt="Zendroid logo" width="560">

**Native Android for x86_64 PCs, laptops, and tablets, built on AOSP and Project Celadon.**

Zendroid brings the Android device architecture to PC hardware. It uses Android’s standard partition layout, a UEFI Android bootloader, and a slot-aware update stack as the foundation for a Pixel-like tablet experience or GoogleBook's desktop experience on real tablets and desktops.

[Build from source](#build-from-source) · [Devices](#devices) · [Releases](https://github.com/SamsungBest/Zendroid/releases) · [Report an issue](https://github.com/SamsungBest/Zendroid/issues)

## Why Celadon?

The traditional Android-x86 installation workflow puts Android on a PC filesystem and offers GRUB for booting it. Celadon brings an Android-specific boot and storage model to the PC. UEFI starts Kernelflinger, the Android framework and hardware implementation live in distinct images, and the update stack coordinates with the bootloader to select which system to start. [Android-x86 installation guide](https://www.android-x86.org/installhowto.html)

That foundation gives Zendroid standard boundaries for platform and device work, a place to enforce image integrity in the boot chain, and a path back to a bootable slot when an update fails. It also makes a PC useful as an Android development device. You can work on a vendor HAL, rebuild a product, or experiment with Android images using the platform’s own build and flashing tools.

## Features

- **Standard Android partition layout.** &nbsp;Zendroid contains multiple partitions on an installed hard disk. Dedicated `boot`, `vendor_boot`, and `vbmeta` partitions sit alongside a dynamic `super` partition containing logical images such as `system`, `vendor`, `product`, `odm`, and kernel module partitions. The layout gives platform code, hardware support, product customizations, and user data distinct places on disk.
- **Project Treble and seamless A/B update support.** &nbsp;Zendroid fully supports Project Treble. Treble keeps the framework and vendor implementation behind defined interfaces. The Android update stack can stage an update in the background and activate it on reboot. Virtual A/B uses snapshots for dynamic partitions, while boot slot metadata supports fallback if the updated system fails to boot. Public update availability and validation depend on the build and target.
- **Full Android bootloader on UEFI.** &nbsp;Instead of GRUB on traditional Android-x86 distributions, Zendroid boots up with a complete bootloader, formally [Kernelflinger](https://github.com/Project-Zendroid/kernelflinger/tree/zendroid16). It loads Android boot images, manages boot slots and retry state, and provides bootloader Fastboot. The build integrates Android Verified Boot (AVB) metadata and a verification path. Development builds use test signing keys. Production boot integrity depends on release signing and the device’s enforcement policy.
- **Pixel-like experience.** &nbsp;The tablet version, which originally targeted for Latitude 7350 Detachable, builds integrate Pixel Launcher and selected Pixel features through the separate GApps package. Zendroid also provides a general-purpose PC target alongside its tablet configuration.
- **Hardware integration for real PCs.** &nbsp;Zendroid adapts the Intel Linux 6.12 LTS kernel, Android HALs, and device configuration for laptop and tablet hardware. Work includes a smart thermal and CPU frequency scheduling system, HDA and SoundWire audio, graphics and video acceleration, sensors, and DMI-based device identification. Coverage varies by model.

## Devices

| Build target | Intended hardware |
| --- | --- |
| `zendroid` | General-purpose x86_64 UEFI PCs and laptops |
| `zendroid_tablet` | General-purpose x86_64 UEFI tablets and convertibles |
| `pvhk4` | Dell Latitude 7350 Detachable **(specific)** |
| `hp_89c3` | HP ZBook Studio 16 inch G9 Mobile Workstation **(specific)** |

The generic targets are a starting point for additional hardware. Check graphics, Wi-Fi, audio, touch, battery reporting, and suspend on your exact model. Internal camera support for the Latitude 7350 Detachable is in development.

The ThinkPad X1 Tablet Gen 3 (`nmb271`) was the legacy Android 11 bring-up target. See the [NMB271 validation report](Project_Zendroid_NMB271_Validation_Report.pdf) for  earlier work.

## Try or Install Zendroid

### Try Zendroid from a Live USB

~~Check [GitHub Releases](https://github.com/SamsungBest/Zendroid/releases) for published images and target-specific notes.~~ The Android 16 source tree includes [Live USB tools](https://github.com/Project-Zendroid/device-intel-build/tree/zendroid16/live_usb) for packaging and flashing a UEFI-bootable build.

The Live USB flasher requires Linux, Python 3, and a USB drive with 512-byte logical sectors and at least 8 GiB of actual capacity. Follow the instructions for your package and preview the target with `--dry-run`. **Flashing erases the selected USB drive.**

After flashing, choose the USB drive from your PC's UEFI boot menu to try Zendroid.

### Install Zendroid on an NVMe drive

1. Use the Zendroid installer image for your build target. If it comes in an archive, extract the `*-flashfile-*.iso`. Write the ISO directly to a spare USB drive in raw image mode, then start it from the PC's UEFI boot menu. **Writing the image erases the USB drive.**
2. If the installer lists multiple NVMe drives, enter the number of the target drive and press **Enter**. Check its model, capacity, and serial number suffix before proceeding.
3. Choose an installation mode.
   - **Use unallocated space.** Prepare one contiguous block of unallocated space **larger than 64 GiB** on a GPT disk. Enter the number of a region marked **Available**, press **Enter**, review the layout, and press **Y** to confirm. This mode keeps existing partitions.
   - **Erase the entire disk.** On a drive of **64 GiB or larger**, enter **0** and press **Enter**. Press **Y** at the first warning, then type `ERASE` in uppercase and press **Enter** at the final warning. **This removes every partition, operating system, and file on the selected drive.**
4. When **Installation Complete** appears, press any key to return to the menu. Press **Esc** to reboot, remove the installer USB, and boot from the installed NVMe drive.

![Zendroid Installer showing existing partitions and an available 87.72 GiB region](./assets/zendroid-installer.png)

*Zendroid Installer running in a UEFI virtual machine.* [View the installation confirmation screen](./assets/zendroid-installer-confirm.png).

## Build from source

Use a Linux build host with [Android build prerequisites](https://source.android.com/docs/setup/start/requirements) and the `repo` tool, and we highly recommend [Ubuntu 22.04](https://releases.ubuntu.com/jammy/). The [Zendroid 16 manifest](https://github.com/SamsungBest/Zendroid/blob/zendroid16/default.xml) assembles the AOSP Android 16 base, Celadon BSP, and Zendroid projects into one checkout.

```bash
mkdir zendroid16
cd zendroid16
repo init -u https://github.com/SamsungBest/Zendroid.git -b zendroid16
repo sync -c -j$(nproc)
```

The current product targets require GApps prebuilts. Follow the [Zendroid AVD GApps instructions](https://github.com/SamsungBest/zendroid-avd-gapps#installation) to obtain the matching archive. Place it in `vendor/google/gapps/`, which the manifest already checks out, and run the extraction script from the source root.

```bash
bash vendor/google/gapps/extract-gapps.sh
```

Select a product and build its flash package. This example uses the generic tablet target. To build for another target from the table, replace `zendroid_tablet` in the `lunch` command.

```bash
source build/envsetup.sh
lunch zendroid_tablet-userdebug
make flashfiles BASE_LINUX_INTEL_LTS2024_KERNEL=true ENABLE_AVF=false -j"$(nproc)"
```

The build writes its output under `out/target/product/<target>/`. Select an installation or Live USB procedure that matches the target and package type. The public manifest tracks development branches. Full sync and build validation from a clean checkout is pending.

## Source map

| Area | Repository |
| --- | --- |
| Product definitions and device configuration | [device-androidia](https://github.com/Project-Zendroid/device-androidia/tree/zendroid16) |
| Product and hardware configuration templates | [zendroid-mixins](https://github.com/SamsungBest/zendroid-mixins/tree/zendroid16) |
| Vendor HALs and thermal policy | [zendroid-hardware-interfaces](https://github.com/SamsungBest/zendroid-hardware-interfaces/tree/zendroid16) |
| PC kernel and drivers | [linux-intel-lts](https://github.com/Project-Zendroid/linux-intel-lts/tree/zendroid16) |
| Android framework | [platform_frameworks_base_zendroid](https://github.com/Project-Zendroid/platform_frameworks_base_zendroid/tree/zendroid16) |
| Flash and Live USB tools | [device-intel-build](https://github.com/Project-Zendroid/device-intel-build/tree/zendroid16) |
| All Zendroid project overrides | [zendroid-projects.xml](https://github.com/SamsungBest/Zendroid/blob/zendroid16/manifests/zendroid-projects.xml) |

## Contributing

Use [Issues](https://github.com/SamsungBest/Zendroid/issues) for device reports and project-wide bugs. Include the exact hardware model, build target and version, boot method, and steps to reproduce. Relevant logs help. Send code changes to the repository that owns the affected component.

Zendroid is an independent project built with the work of the AOSP and Project Celadon communities. Source components retain their respective licenses.
