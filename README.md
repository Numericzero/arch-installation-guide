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

### 1. Set the keyboard layout

If you are using a keyboard with a US layout you can skip this step as the default console keymap is US. To view the current keyboard configuration use:

```
# localectl status
```

> [!NOTE]  
> The pound sign (#) in the code block indicates that the command should be run with root privileges.
> By default, the Arch Linux live installation is logged in as 'root' so no additional steps are necessary.
> In later commands you will see the usage of the dollar sign ($) which indicate the command is being run as a regular user.

For a list of all the available keymaps, use the command:

```
# localectl list-keymaps
```

The naming convention is somewhat arbitrary, but it is generally based on country codes, language codes, and unique keyboard layouts. Visit the ArchWiki [linked here](https://wiki.archlinux.org/title/Linux_console/Keyboard_configuration#Listing_keymaps) for how to find the keymap for your keyboard.

To set the keyboard layout, pass the keymap name to `loadkeys`. For example, to set a US keyboard layout:

```
# loadkeys us
```

### 2. Verify the boot mode

When you power on a PC the first thing that runs is the firmware, whether it be UEFI or BIOS. The firmware scans all attached devices in order to look for an operating system bootloader such as GRUB. The bootloader is what launches the kernel and eventually the operating system.

In modern PCs which use UEFI, every program, whether it be the OS or utility software, is an EFI application corresponding to the UEFI firmware bitness. Firmware bitness describes the architecture those programs use, such as IA32 (32-bit) or x64 (64-bit). An x64 UEFI firmware does not include support for launching 32-bit EFI applications. Therefore, the EFI application must be compiled for that specific firmware processor bitness/architecture.

> [!NOTE]  
> You may be confused about how x64 UEFI firmware not supporting 32-bit applications.
> This sentence strictly refers to firmware compatibility.
> While 64-bit Linux and Windows operating systems include backwards compatibility and are able to run 32-bit applications, the firmware does not natively support 32-bit applications.

To verify the boot mode, check the UEFI bitness:

```
# cat /sys/firmware/efi/fw_platform_size
```

- If the command returns *64*, the system is booted in UEFI mode and has a 64-bit x64 UEFI.
- If the command returns *32*, the system is booted in UEFI mode and has a 32-bit IA32 UEFI.
- If it returns *No such file or directory*, the system may be booted in BIOS (or CSM) mode.

### 3. Connect to the internet

Make sure your network interface is listed and open using the command:

```
# ip link
```

If you are using a physical connection, simply plug in the Ethernet cable.

If you are using WiFi, connect to the network by opening the interactive prompt with the command:

```
# iwctl
```

List the names of all Wi-Fi devices on your system with the command:

```
[iwd]# device list
```

If the device or its corresponding adapter is turned off, turn it on:

<pre>
[iwd]# device <em>name</em> set-property Powered on
</pre>

<pre>
[iwd]# adapter <em>adapter</em> set-property Powered on
</pre>

Here and in the following commands, *name* and *adapter* refer to the device name and its corresponding adapter's name respectively.

Next, scan for networks with the command:

<pre>
[iwd]# station <em>name</em> scan
</pre>

Afterwards, list all available networks:

<pre>
[iwd]# station <em>name</em> get-networks
</pre>

Finally, connect to a network:

<pre>
[iwd]# station <em>name</em> connect <em>SSID</em>
</pre>

Replace *SSID* with the name of the network.

If the network is secured by a password you will be prompted to enter it.

Once you have finished connecting to the network, exit the interactive prompt and test the connection with `ping`:

<pre>
[iwd]# quit
</pre>

```
# ping -c 3 ping.archlinux.org
```

### 4. Update the system clock

The live system needs accurate time to prevent package signature verification failures and TLS certificate errors.

Use the following command to ensure the system clock is synchronized:

```
# timedatectl
```

### 5. Partition the disks

To identify the names of the storage devices that need to be partitioned, use the command:

```
# fdisk -l
```

Typically, the disk to be partitioned will be named **/dev/sda**, **/dev/nvme0n1** or **/dev/mmcblk0**.

> [!WARNING]  
> Results ending in *rom*, *loop* or *airootfs* should be ignored.
> mmcblk\* devices ending in *rpmb*, *boot0* and *boot1* should also be ignored.
> These devices are either the bootable USB (or other media) that you inserted, the filesystem of the Arch Linux live environment itself, optical disk drives, eMMC’s Replay Protected Memory Block (RPMB), eMMC's boot partitions, or eMMC's backup boot partition.
> Partitioning the devices mentioned above can severly impact your installation and may even ruin your PC.

For more information about each storage device, you can also use the command:

```
# lsblk
```

For the remainder of this guide, I will use **/dev/nvme0n1** as the disk being partitioned.

Use `fdisk` to modify the partition tables on the disk:

```
# fdisk /dev/nvme0n1
```

Create a new empty partition table for a system using UEFI firmware:

> [!WARNING]  
> Modern PCs tend to support UEFI, but, if you discovered the system is booted using BIOS from step 2, the command to create the partition table will be different.
> Use the `help` command for a list of the commands and a brief decripton on what they do.

```
: g
```

> [!NOTE]  
> The colon symbol (:) in the code block indicates that the commands are being entered in the fdisk command mode for the selected device (/dev/nvme0n1 in this case).

> [!NOTE]  
> If your system is booted using BIOS you do not need to create an EFI system partition.

Create the EFI system partition:

```
: n
```

Set the EFI system partition number:

```
: 1
```

Set the first sector of the hard drive the EFI system partition will use:

```
: [PRESS ENTER]
```

> [!NOTE]  
> Whenever you see the command `[PRESS ENTER]`, simply press the Enter key on the keyboard as we will be using the default value suggested by fdisk.

Set the last sector of the hard drive the EFI system partition will use:

```
: +1G
```

> [!NOTE]  
> The last sector will determine the size of the partition.
> The EFI partition does not need to be very large and so we will keep the size of the partition to 1 GB.

> [!NOTE]  
> You may receive a notification to confirm removing the signature of the partition.
> This warning means that there is an existing partition on the selected portion of the device and you will overwriting it.
> You can go ahead and agree to remove the signature.

Create the swap partition:

```
: n
```

Set the swap partition number:

```
: 2
```

Set the first sector of the hard drive the swap partition will use:

```
: [PRESS ENTER]
```

Set the last sector of the hard drive the swap partition will use:

```
: +4G
```

> [!NOTE]  
> The swap partition is what Linux uses when the RAM is limited and the system needs a temporary location to move what is in the RAM to disk so as to create space.
> Typically 4 GB of swap space is enough for a regular user.
> However, if you decide that you will want to hibernate your PC, then it will need to be able to move the entire contents of the RAM to the swap space.
> If you want to be able to properly hibernate your PC set the size of the swap partition to 1.5\*RAM size.
> For example, if you have 16 GB of RAM, the swap partiton should be 1.5\*16 = 24 GB in size.
> There are security concerns with hibernating your PC but the typical user will not really have to worry about it.

Create the root partition:

```
: n
```

Set the root partition number:

```
: 3
```

Set the first sector of the hard drive the root partition will use:

```
: [PRESS ENTER]
```

Set the last sector of the hard drive the root partition will use:

```
: [PRESS ENTER]
```

> [!NOTE]  
> The reason we press the Enter key for the last sector of the root partition is because we want to use the remaining disk space.

Set the partition type for the EFI system partition:

```
: t
```

```
: 1
```

```
: uefi
```

Set the partition type for the swap partition:

```
: t
```

```
: 2
```

```
: swap
```

Set the partition type for the root partition:

```
: t
```

```
: 3
```

```
: linux
```

Verify the partition table with the command:

```
: p
```

The output of the command should look similar to the table below. You may have different values for the sectors and sizes.

|Device          |Start      |End          |Sectors     |Size     |Type               |
|----------------|----------:|------------:|-----------:|--------:|-------------------|
|/dev/nvme0n1p1  |2048       |2099199      |2097152     |1G       |EFI System
|/dev/nvme0n1p2  |2099200    |10487807     |8388608     |4G       |Linux swap
|/dev/nvme0n1p3  |10487808   |1000214527   |989726720   |471.9G   |Linux root (x86-64)

> [!WARNING]  
> Make sure that the partition table for the device is correct and complete.
> Once the disk is partitioned all the data on it will be erased.
> The above partition table is an example of an installation where Arch Linux will be the only OS on a system with 512 GB of space.
> If you plan to dual boot Arch Linux with Windows you will need to take the time plan a different partition layout.
> Refer to the ArchWiki [linked here](https://wiki.archlinux.org/title/Dual_boot_with_Windows) for more information on how to dual boot Arch Linux with Windows.

This is the point of no return. If all looks good to you, partition the disk using the command:

```
: w
```

Now that the disk has been partitioned, you can verify it using:

```
# lsblk
```

### 6. Format the partitions

Once the partitions have been created, each newly created partition must be formatted with an appropriate file system.

In computing, a file system or filesystem controls how data is stored and retrieved. Without a file system, information placed in a storage medium would be one large body of data with no way to tell where one piece of information stops and the next begins. By separating the data into pieces and giving each piece a name, the information is easily isolated and identified. Taking its name from the way paper-based information systems are named, each group of data is called a "file". The structure and logic rules used to manage the groups of information and their names is called a "file system".

Create an Ext4 file system on the root partition (/dev/nvme0n1p3), run:

```
# mkfs.ext4 /dev/nvme0n1p3
```

> [!NOTE]  
> The ext4 file system is the most popular file system for the Linux OS.
> It has support for very large disk sizes, upto 64 zettabytes or 1 billion terrabytes in size.
> Furthermore, it supports large individual file sizes, upto 16 terabytes in size.
> There are other file systems you can use depending on your needs, but, ext4 should suffice for the average user.
> A list of available file systems can be found in the ArchWiki [linked here](https://wiki.archlinux.org/title/File_systems#Types_of_file_systems)

> [!NOTE]  
> If your partitions are named differently, use the name for you corresponding partition in the command.
> If you forgot the name of your partitions, you can list them using the command `lsblk`.

Initialize the swap partition with the command:

```
# mkswap /dev/nvme0n1p2
```

If you created an EFI system partition, format it to FAT32 using:

```
# mkfs.fat -F 32 /dev/nvme0n1p1
```

### 7. Mount the partitions

Mounting attaches a file system to a selected directory making the contents of the file system visible and accessible.

To mount the root partition, use:

```
# mount /dev/nvme0n1p3 /mnt
```

For UEFI systems, mount the EFI system partition with the command:

```
# mount --mkdir /dev/nvme0n1p1 /mnt/boot
```

To mount and enable the swap partition, use:

```
# swapon /dev/nvme0n1p2
```

<h2 align="center">Section 2: Installation</h2>

