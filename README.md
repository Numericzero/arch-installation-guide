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

