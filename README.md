# Project Zendroid

<img src="./assets/zendroid-logo.png" alt="Zendroid logo" width="560">

**Native Android for x86_64 PCs, laptops, and tablets, built on AOSP and Project Celadon.**

Zendroid brings the Android device architecture to PC hardware. It uses Android’s standard partition layout, a UEFI Android bootloader, and a slot-aware update stack as the foundation for a tablet experience or desktop experience on real tablets and desktops.

[Demonstration](#zendroid-in-action) · [Features](#features) · [Partition layout](#android-partition-layout) · [Devices](#devices) · [Installation](#try-or-install-zendroid) · [Build from source](#build-from-source) · [Releases](https://github.com/SamsungBest/Zendroid/releases) · [Issues](https://github.com/SamsungBest/Zendroid/issues)

## Zendroid in action

| Dell Latitude 7350 Detachable | HP ZBook Studio G9 |
| :---: | :---: |
| [![Dell tablet running Zendroid with the Latitude 7350 Detachable model and Android 16 visible in Settings](./assets/zendroid-latitude-7350.jpg)](./assets/zendroid-latitude-7350.jpg) | [![HP mobile workstation running Zendroid with Android 16, a mouse pointer, and the taskbar visible](./assets/zendroid-zbook-studio-g9.jpg)](./assets/zendroid-zbook-studio-g9.jpg) |
| Tablet Version | Desktop Version |

Both photos show **Settings → About tablet** on physical hardware. The Dell tablet uses gesture navigation. The HP shows the Android taskbar and three-button navigation. Select either photo for a closer look.

## Why Celadon?

The traditional Android-x86 installation workflow puts Android on a PC filesystem and offers GRUB for booting it. Celadon brings an Android-specific boot and storage model to the PC. UEFI starts Kernelflinger, the Android framework and hardware implementation live in distinct images, and the update stack coordinates with the bootloader to select which system to start. [Android-x86 installation guide](https://www.android-x86.org/installhowto.html)

That foundation gives Zendroid standard boundaries for platform and device work, a place to enforce image integrity in the boot chain, and a path back to a bootable slot when an update fails. It also makes a PC useful as an Android development device. You can work on a vendor HAL, rebuild a product, or experiment with Android images using the platform’s own build and flashing tools.

## Features

- **Standard Android partition layout.** The current installer creates 17 GPT partitions, with separate space for boot images, the operating system, and user data. [Explore the partition layout](#android-partition-layout).
- **Project Treble and seamless updates.** Treble defines the interfaces between the Android framework and vendor software. Virtual A/B lets Android stage updates in the background and switch slots at reboot. OTA availability and testing vary by build and device.

![System Information with Project Treble Support](./assets/Zendroid_System_Specs.png)
<p align="center"><em>System Information with Project Treble Support</em></p>

- **Full Android bootloader on UEFI.** [Kernelflinger](https://github.com/Project-Zendroid/kernelflinger/tree/zendroid16) loads Android boot images, tracks boot attempts, selects slots, and provides Fastboot. Zendroid builds include Android Verified Boot (AVB) metadata. Development images use test keys. Boot integrity depends on the signing keys and the device’s verification policy.
- **Pixel-like tablet experience.** The generic tablet and Dell Latitude 7350 Detachable builds integrate Pixel Launcher and selected Pixel features through the [GApps package](https://github.com/SamsungBest/zendroid-avd-gapps), while future releases will bring the Android desktop user interface into Zendroid desktop variants.  

![Zendroid desktop with Pixel launcher and themed icons](./assets/Zendroid_Desktop_UI.png)
<p align="center"><em>Zendroid desktop with Pixel launcher and themed icons</em></p>  

![Zendroid quick settings UI matching latest Material 3 Expressive design](./assets/Zendroid_Quicksettings_UI.png)
<p align="center"><em>Zendroid quick settings UI matching latest Material 3 Expressive design</em></p>  

![Zendroid settings app UI with latest M3e new look](./assets/Zendroid_M3E.png)
<p align="center"><em>Zendroid settings app UI with latest M3e new look</em></p>  

- **PC hardware integration.** Zendroid adapts the Intel Linux 6.12 LTS kernel and Android hardware abstraction layers (HALs) for battery reporting, temperature-based CPU frequency limits, HDA and SoundWire audio, graphics, video acceleration, and sensors. It also uses DMI data to identify the machine.
- **Native UEFI installer.** Install alongside an existing operating system in unallocated space on a GPT disk, or dedicate an entire NVMe drive to Zendroid. The installer calculates the space available for user data before you confirm.

![Zendroid native installer, supporting dual-boot or multiple systems.](./assets/zendroid-installer.png)
<p align="center"><em>Zendroid native installer, supporting dual-boot or multiple systems.</em></p>  

## Android partition layout

The four Android 16 targets share the same disk layout. The installer creates **17 physical partitions** within the selected region. The 16 fixed-size partitions occupy **6,302 MiB** in total, including **6,000 MiB** for `super`. The remaining aligned space goes to `userdata`.

```mermaid
flowchart TD
    region["Space allocated to Zendroid"] --> boot["Boot and firmware"]
    region --> superpart["super · 6,000 MiB"]
    region --> state["Data and platform state"]
    boot --> firmware["bootloader · bootloader2"]
    boot --> slots["Slots A and B<br/>boot · vendor_boot<br/>vbmeta · acpio"]
    superpart --> os["Android images<br/>system · vendor<br/>product · odm"]
    superpart --> modules["Kernel modules<br/>system_dlkm<br/>vendor_dlkm · odm_dlkm"]
    state --> data["userdata<br/>Remaining space"]
    state --> other["misc · metadata<br/>persistent · teedata<br/>config"]
```

<details>
<summary>View all 17 GPT partitions in disk order</summary>

| # | GPT label | Size | Purpose |
| ---: | --- | ---: | --- |
| 1 | `bootloader` | 33 MiB | EFI System Partition containing Kernelflinger |
| 2 | `bootloader2` | 33 MiB | Secondary bootloader partition |
| 3 | `boot_a` | 45 MiB | Android boot image for slot A |
| 4 | `boot_b` | 45 MiB | Android boot image for slot B |
| 5 | `misc` | 1 MiB | Communication between Android and the bootloader |
| 6 | `metadata` | 64 MiB | Storage and encryption metadata |
| 7 | `acpio_a` | 2 MiB | ACPI overlay for slot A |
| 8 | `acpio_b` | 2 MiB | ACPI overlay for slot B |
| 9 | `super` | 6,000 MiB | Shared space for dynamic partitions |
| 10 | `userdata` | Remaining | Apps, settings, and personal files |
| 11 | `persistent` | 1 MiB | Persistent platform data |
| 12 | `teedata` | 32 MiB | Reserved storage for the trusted execution environment |
| 13 | `vbmeta_a` | 2 MiB | AVB metadata for slot A |
| 14 | `vbmeta_b` | 2 MiB | AVB metadata for slot B |
| 15 | `vendor_boot_a` | 16 MiB | Vendor boot image for slot A |
| 16 | `vendor_boot_b` | 16 MiB | Vendor boot image for slot B |
| 17 | `config` | 8 MiB | Platform configuration |

[GPT layout in the device tree](https://github.com/Project-Zendroid/device-androidia/blob/zendroid16/zendroid_tablet/gpt.ini)

</details>

### Dynamic partitions

A PC partition manager shows a single `super` partition. Android manages seven logical partitions inside it and can resize them during updates without rewriting the disk’s GPT.

| Logical partition | Contents |
| --- | --- |
| `system` | Android operating system and framework |
| `vendor` | Hardware abstraction layers and vendor software |
| `product` | Product-specific apps and customizations |
| `odm` | Device-specific hardware configuration |
| `system_dlkm` | System kernel modules |
| `vendor_dlkm` | Vendor kernel modules |
| `odm_dlkm` | Device-specific kernel modules |

[Dynamic partition configuration](https://github.com/Project-Zendroid/device-androidia/blob/zendroid16/zendroid_tablet/BoardConfig.mk)

### How Virtual A/B works

Why does a two-slot system have only one `super` partition? [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab) keeps separate copies of boot-critical images and uses snapshots for changes to the logical partitions.

1. While Android is running, the update engine writes new boot images to the inactive slot and stages changes to dynamic partitions in snapshots.
2. At reboot, Kernelflinger selects the updated slot. If it fails to boot after the allowed attempts, the bootloader can fall back to the previous slot.
3. Once Android marks the new boot successful, it merges the snapshots into the underlying logical partitions.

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
