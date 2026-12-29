<div align="center">
    <img src="./archlinux-logo.svg" alt="Arch Linux logo">
</div>

<h1 align="center">Arch Linux Installation Guide</h1>

<div align="center">
    <em>How to install Arch Linux as a regular user</em>
</div>

### Getting Started

Welcome to the Arch Linux installation guide.

This guide was designed for regular users who want to install Arch Linux without having to navigate through pages of documentation. This guide aims to provide you with the step-by-step instructions to make the installation process as simple and straightforward as possible.

As someone who has recently gone through the installation process myself, I understand that getting started can feel overwhelming. With this guide, newcomers to the Arch Linux distribution wil have a much smoother time installing and setting up the operating system for everyday home use.

Before you begin, a basic understanding of the Linux terminal is recommended as the installation involves entering command-line instructions. This guide assumes you have already created a bootable installation media for the Arch Linux.

> [!NOTE]  
> This guide was created based on personal installations of Arch Linux.
> Following this guide will result in an Arch Linux installation as preferred by me.
> It is encouraged to customize your own installation as needed.

<h2 align="center">Section 1: Pre-installation</h2>

Boot into the live installation environment. Additional help on how to boot into Arch Linux live installation medium can be found at the ArchWiki [linked here](https://wiki.archlinux.org/title/Installation_guide#Boot_the_live_environment).

> [!NOTE]  
> Arch Linux installation images do not support Secure Boot.
> You will need to disable Secure Boot to boot the installation medium.
> If desired, Secure Boot can be set up after completing the installation.

### 1. Set the console keyboard layout

If you are using a keyboard with a US layout you can skip this step as the default console keymap is US. To view the current keyboard configuration use:

```console
# localectl status
```

> [!NOTE]  
> The pound sign (#) in the code block indicates that the command should be run with root privileges.
> By default, the Arch Linux live installation is logged in as 'root' so no additional steps are necessary.
> In later commands you will see the usage of the dollar sign ($) which indicate the command is being run as a regular user.

### 3. Connect to the internet

Make sure your network interface is listed and open using the command:

```console
# ip link
```

If you are using a physical connection, simply plug in the Ethernet cable.

If you are using WiFi, connect to the network by opening the interactive prompt with the command:

```console
# iwctl
```

List the names of all Wi-Fi devices on your system with the command:

```
[iwd]# device list
```

If the device or its corresponding adapter is turned off, turn it on:

<pre lang="console">
[iwd]# device <i>name</i> set-property Powered on
</pre>

<pre>
[iwd]# adapter <em>adapter</em> set-property Powered on
</pre>

### 5. Partition the disks

To identify the names of the storage devices that need to be partitioned, use the command:

```
# fdisk -l
```

Typically, the disk to be partitioned will be named **/dev/sda**, **/dev/nvme0n1** or **/dev/mmcblk0**.

> [!WARNING]  
> **Results ending in *rom*, *loop* or *airootfs* should be ignored**.
> These devices are either the bootable USB (or other media) that you inserted, the filesystem of the Arch Linux live environment itself being run in RAM or disk, or optical disk drives.
> **mmcblk devices ending in *rpmb*, *boot0* and *boot1* should also be ignored**.
> These devices are either eMMC’s Replay Protected Memory Block (RPMB) for sensitive data that needs protection against tampering, eMMC's boot partitions, or eMMC's backup boot partition.
> **Partitioning these devices can severly impact your installation and may even ruin your PC**.

For more information about each storage device, you can also use the command:

```
# lsblk
```