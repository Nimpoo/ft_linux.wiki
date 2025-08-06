# Introduction

[**Link to of where I am in the process - `IV. Building the LFS System - 10. Making the LFS System Bootable`**](https://www.linuxfromscratch.org/lfs/view/systemd/chapter10/chapter10.html)

It's time to concrete all the work we have done so far. We will create el famoso `/etc/fstab` file, then `grub2` and the Linux kernel.

**And you're supposed to be in the `chroot` environment again, again.**

# 1 - Creating the `/etc/fstab` File

The `/etc/fstab` file is used to define how disk partitions, block devices, or remote filesystems are mounted into the filesystem. The bootloader uses this file to determine which partitions to mount at boot time, it's a really important file, if it is not configured correctly, your system may not boot and good luck to fix it.

You can create the `/etc/fstab` file with the following content for beginning:

```bash
cat > /etc/fstab << "EOF"
# Begin /etc/fstab

# file system	mount-point	type	options	dump	fsck
#                                             order

EOF
```

The format of the `/etc/fstab` file is as follows:

```bash
# <file system> <mount-point> <type> <options> <dump> <fsck order>
/dev/xxx	/	ext4	<fff>	defaults	1	1
/dev/yyy	swap	swap	pri=1	0	0
```

- `<file system>`: The device or partition to be mounted.
- `<mount-point>`: The directory where the filesystem will be mounted.
- `<type>`: The type of filesystem (e.g., `ext4`, `vfat`, `swap`).
- `<options>`: Mount options (e.g., `defaults`, `noatime`, `ro`, etc.).
- `<dump>`: Used by the `dump` command to determine if the filesystem should be backed up. `0` means no backup, `1` means yes.
- `<fsck order>`: Used by the `fsck` command to determine the order in which filesystems should be checked at boot time. `0` means no check, `1` means the root filesystem, and `2` means other filesystems.

The `/etc/fstab` file need to be configured correctly, like it mounts the root filesystem, the boot partition, the EFI partition, and the swap partition, and all that on the first partition of the disk. Add the following content to the `/etc/fstab` file:

```bash
cat >> /etc/fstab << "EOF"
/dev/sda1	/boot/efi	vfat	codepage=437,iocharset=iso8859-1	0	2
/dev/sda2	/boot	ext4	defaults	1	1
/dev/sda3	/	ext4	defaults	1	1
/dev/sda4	swap	swap	pri=1	0	0

# End /etc/fstab
EOF
```

# 2 - Installing `grub2` for EFI Systems

Like a normal package, install the tarball of `grub2` (as `root` in the sources directory):

```bash
wget https://ftp.gnu.org/gnu/grub/grub-2.12.tar.xz https://unifoundry.com/pub/unifont/unifont-16.0.01/font-builds/unifont-16.0.01.pcf.gz
```

After returning in the `chroot` environment, extract the tarball:

```bash
tar -xf grub-2.12.tar.xz
cd grub-2.12
```

If you want, you can install the `unifont` package, it is not required but it is useful for some languages, but you need to install [**`freetype-2.13.3`**](https://www.linuxfromscratch.org/blfs/view/systemd/general/freetype2.html) (good luck).

```bash
mkdir -pv /usr/share/fonts/unifont &&
gunzip -c ../unifont-16.0.01.pcf.gz > /usr/share/fonts/unifont/unifont.pcf
```

Before beginning the installation, make sure to unset any environment variables which may affect the build:

```bash
unset {C,CPP,CXX,LD}FLAGS
```

Add a file missing from the release tarball:

```bash
echo depends bli part_gpt > grub-core/extra_deps.lst
```

Now, configure and compile the package:

```bash
./configure --prefix=/usr        \
            --sysconfdir=/etc    \
            --disable-efiemu     \
            --with-platform=efi  \
            --target=x86_64      \
            --disable-werror     &&
make
```

Install GRUB:

```bash
make install &&
mv -v /etc/bash_completion.d/grub /usr/share/bash-completion/completions
```

And remove the source code:

```bash
cd ..
rm -rf grub-2.12
```

GRUB2 is now installed, but not configured yet. We need to compile the Linux kernel and create our el famoso `.config` file.

# 3 - Compiling the Linux Kernel

Okay, the big part one.

> If you want, you can add an extraversion to the kernel version, like `-lfs` or `-nimpoo`, so you can identify it later. Open the `Makefile` in the kernel source directory and change the line of where it says `EXTRAVERSION =` to something like:

```bash
EXTRAVERSION = -lfs
```

Begin by run this command to prepare the compilation of the Linux kernel (after extracting the tarball and entering the directory obviously):

```bash
make mrproper
```

This ensures that the kernel tree is absolutely clean. The kernel team recommends that this command be issued prior to each kernel compilation. Do not rely on the source tree being clean after un-tarring.

Now run this command who set a default configuration for the kernel:

```bash
make defconfig
```

And now, let's run the `menuconfig` command that display A WHOLE UI INTERFACE, BY A `make` COMMAND:

```bash
make menuconfig
```

And now, here's what you need to do, I copied the configuration from the LFS book ([Linux From Scratch - Version r12.3-95-systemd Chapter 10. Making the LFS System Bootable](https://www.linuxfromscratch.org/lfs/view/systemd/chapter10/kernel.html)):

```
General setup --->
  [ ] Compile the kernel with warnings as errors                        [WERROR]
  CPU/Task time and stats accounting --->
    [*] Pressure stall information tracking                                [PSI]
    [ ]   Require boot parameter to enable pressure stall information tracking
                                                     ...  [PSI_DEFAULT_DISABLED]
  < > Enable kernel headers through /sys/kernel/kheaders.tar.xz      [IKHEADERS]
  [*] Control Group support --->                                       [CGROUPS]
    [*]   Memory controller                                              [MEMCG]
    [ /*] CPU controller --->                                     [CGROUP_SCHED]
      # This may cause some systemd features malfunction:
      [ ] Group scheduling for SCHED_RR/FIFO                    [RT_GROUP_SCHED]
  [ ] Configure standard kernel features (expert users) --->            [EXPERT]

Processor type and features --->
  [*] Build a relocatable kernel                                   [RELOCATABLE]
  [*]   Randomize the address of the kernel image (KASLR)       [RANDOMIZE_BASE]

General architecture-dependent options --->
  [*] Stack Protector buffer overflow detection                 [STACKPROTECTOR]
  [*]   Strong Stack Protector                           [STACKPROTECTOR_STRONG]

[*] Networking support --->                                                [NET]
  Networking options --->
    [*] TCP/IP networking                                                 [INET]
    <*>   The IPv6 protocol --->                                          [IPV6]

Device Drivers --->
  Generic Driver Options --->
    [ ] Support for uevent helper                                [UEVENT_HELPER]
    [*] Maintain a devtmpfs filesystem to mount at /dev               [DEVTMPFS]
    [*]   Automount devtmpfs at /dev, after the kernel mounted the rootfs
                                                           ...  [DEVTMPFS_MOUNT]
    Firmware loader --->
      < /*> Firmware loading facility                                [FW_LOADER]
      [ ]     Enable the firmware sysfs fallback mechanism
                                                    ...  [FW_LOADER_USER_HELPER]
  Firmware Drivers --->
    [*] Export DMI identification via sysfs to userspace                 [DMIID]
    [*] Mark VGA/VBE/EFI FB as generic system framebuffer       [SYSFB_SIMPLEFB]
  Graphics support --->
    <*> Direct Rendering Manager (XFree86 4.1.0 and higher DRI support) --->
                                                                      ...  [DRM]
      [*]    Display a user-friendly message when a kernel panic occurs
                                                                ...  [DRM_PANIC]
      (kmsg)   Panic screen formatter                         [DRM_PANIC_SCREEN]
      Supported DRM clients --->
        [*] Enable legacy fbdev support for your modesetting driver
                                                      ...  [DRM_FBDEV_EMULATION]
      <*>    Simple framebuffer driver                           [DRM_SIMPLEDRM]
    Console display driver support --->
      [*] Framebuffer Console support                      [FRAMEBUFFER_CONSOLE]

File systems --->
  [*] Inotify support for userspace                               [INOTIFY_USER]
  Pseudo filesystems --->
    [*] Tmpfs virtual memory file system support (former shm fs)         [TMPFS]
    [*]   Tmpfs POSIX Access Control Lists                     [TMPFS_POSIX_ACL]
```

If you are building on a 64-bit system, enable some features:
```
Processor type and features --->
  [*] Support x2apic                                                [X86_X2APIC]

Device Drivers --->
  [*] PCI support --->                                                     [PCI]
    [*] Message Signaled Interrupts (MSI and MSI-X)                    [PCI_MSI]
  [*] IOMMU Hardware Support --->                                [IOMMU_SUPPORT]
    [*] Support for Interrupt Remapping                              [IRQ_REMAP]
```

The configuration for an EFI system:
```
Processor type and features --->
  [*] EFI runtime service support                                          [EFI]
  [*]   EFI stub support                                              [EFI_STUB]

-*- Enable the block layer --->                                          [BLOCK]
  Partition Types --->
    [ /*] Advanced partition selection                      [PARTITION_ADVANCED]
    [*]     EFI GUID Partition support                           [EFI_PARTITION]

File systems --->
  DOS/FAT/EXFAT/NT Filesystems --->
    <*/M> VFAT (Windows-95) fs support                                 [VFAT_FS]
  Pseudo filesystems --->
    <*/M> EFI Variable filesystem                                    [EFIVAR_FS]
  -*- Native language support --->                                         [NLS]
    <*/M> Codepage 437 (United States, Canada)                [NLS_CODEPAGE_437]
    <*/M> NLS ISO 8859-1  (Latin 1; Western European Languages)  [NLS_ISO8859_1]
```

And it's finished for the configuration, save it in the `.config` and exit the `menuconfig` interface. Make sure to review your settings before proceeding with the build process.

Okay, now you can compile the kernel:

```bash
make
```

Then install the modules:

```bash
make modules_install
```

And now, you have 3 importants files:
- **The kernel image** -> `arch/x86/boot/bzImage`: This is the kernel binary file that contains the compiled kernel code. GRUB2 will use this file to boot the system.
- **The System.map file** -> `System.map`: This file contains a symbol table that maps kernel symbols to their addresses. It is used for debugging and system analysis.
- **The configuration file** -> `.config`: This file contains the configuration options used to build the kernel. It is useful for future kernel builds or modifications, it was generated by the `make menuconfig` command.

You need to copy these files to the `/boot` directory:

**ENSURE THE `/boot` DIRECTORY IS MOUNTED.**

```bash
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-6.15.6-nimpo
cp -iv System.map /boot/System.map-6.15.6
cp -iv .config /boot/config-6.15.6-nimpo
```

If you want, you have the documentation files, you can copy them to the `/usr/share/doc/kernel-6.15.6` directory:

```bash
cp -r Documentation -T /usr/share/doc/linux-6.15.6
```

> If you're sure about your configuration, I suggest to you to copy your `.config` file where you can find it later, if you need to recompile the kernel, you don't need to reconfigure it again with `make menuconfig`, you just copy it in the source directory of the kernel and run `make`, `make modules_install` and copy the 3 files regenerated to the `/boot` directory. Only the linux binary and the System.map file will be updated, the configuration file will remain the same.

And you need to configure  Linux Module Load Order:

```bash
install -v -m755 -d /etc/modprobe.d
cat > /etc/modprobe.d/usb.conf << "EOF"
# Begin /etc/modprobe.d/usb.conf

install ohci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i ohci_hcd ; true
install uhci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i uhci_hcd ; true

# End /etc/modprobe.d/usb.conf
EOF
```

**Linux is now compiled and installed, it miss to configure GRUB2 to boot it.**

# 4 - Configuring GRUB2

Now, GRUB2 is the last thing to configure, it's not really complicated.

## 4.1 - What is GRUB2 ?

GRUB2 (GRand Unified Bootloader version 2) is a bootloader that allows you to select which operating system to boot when your computer starts. It is the successor to GRUB and provides more features and flexibility. It supports a wide range of filesystems, including ext4, btrfs, and XFS, and can boot from various devices, including hard drives, USB drives, and network devices. GRUB2 is highly configurable and can be used to boot multiple operating systems on the same machine.

## 4.2 - Create an Emergency Boot Disk

If you want to create an emergency boot disk, you can refer to the BLFS book ([Beyond Linux® From Scratch (systemd Edition) - Version r12.3-1144 Chapter 5. File Systems and Disk Management](https://www.linuxfromscratch.org/blfs/view/systemd/postlfs/grub-setup.html#uefi-kernel)).

## 4.3 - Installation and Configuration of GRUB2

To install GRUB with the EFI application in the hardcoded path `EFI/BOOT/BOOTX64.EFI`, first ensure the boot partition is mounted at `/boot` and the ESP is mounted at `/boot/efi`. Then, as the `root` user, run the command:

```bash
grub-install --target=x86_64-efi --removable
```

And it's time to create the `grub.cfg` configuration file. Gerard Beekmans creates it manually, but you have a command to generate it automatically `grub-mkconfig`, the good thing to do is to create it manually like Gerard Beekmans does.

**WHY ???**

You must know `grub` has a shell, and `grub` read the `grub.cfg` file at boot time, and it will execute the "`grub`" commands in it. So `grub` identify the disk image and its partitions. If you generate it manually, you can specify the disk image and its partitions, like this (and make this commande):

```bash
cat > /boot/grub/grub.cfg << EOF
# Begin /boot/grub/grub.cfg
set default=0
set timeout=5

insmod part_gpt
insmod ext2
set root=(hd0,2)

insmod efi_gop
insmod efi_uga
if loadfont /boot/grub/fonts/unicode.pf2; then
  terminal_output gfxterm
fi

menuentry "GNU/Linux, Linux 6.15.6-nimpo" {
  linux   /boot/vmlinuz-6.15.6-nimpo root=/dev/sda2 ro
}

menuentry "Firmware Setup" {
  fwsetup
}
EOF
```

This is a simply `grub.cfg` file, it contains the following:
- `set default=0`: This sets the default menu entry to the first one (index 0).
- `set timeout=5`: This sets the timeout for the menu to 5 seconds.
- `insmod part_gpt`: This loads the GPT partition module.
- `insmod ext2`: This loads the ext2 filesystem module.
- `set root=(hd0,2)`: This sets the root device to the **second partition** of **the first hard disk** (assuming `/boot` is on `/dev/sda2`).
- `insmod efi_gop` and `insmod efi_uga`: These load the EFI graphics output and UGA modules.
- `if loadfont /boot/grub/fonts/unicode.pf2; then terminal_output gfxterm`: This checks if the font file exists and sets the terminal output to graphics mode if it does.
- `menuentry "GNU/Linux, Linux 6.13.2-nimpo"`: This defines a menu entry for booting the Linux kernel. It specifies the kernel image and the root filesystem.
- `menuentry "Firmware Setup"`: This defines a menu entry for accessing the firmware setup utility (BIOS/UEFI).

If you generate it automatically with `grub-mkconfig`, it may be very long and complex, it's obviously better to use it instead of writing it manually, but the line setting the root device will be incorrect, it will be set to `(hd1,2)` (`(hd1,2)` means the **second partition** of the **second hard disk**) instead of `(hd0,2)` (`(hd0,2)` means the **second partition** of the **first hard disk**) because you run it in the `chroot` environment. The `grub-mkconfig` detects the root device as the second hard disk, which is not what we want. When we run later our LFS alone without our VM in the `chroot` environment, the root device will be the first hard disk, so it will be `(hd0,2)`.

## 4.4 - Some Additional Files

Gerard Beekmans suggests to create a `/etc/lfs-release` file to identify the LFS system, you can do it like this:

```bash
echo r12.3-95-systemd > /etc/lfs-release
```

Two files describing the installed system may be used by packages that can be installed on the system later, either in binary form or by building them.

The first one shows the status of your new system with respect to the Linux Standards Base (LSB). To create this file, run:

```bash
cat > /etc/lsb-release << "EOF"
DISTRIB_ID="Linux From Scratch"
DISTRIB_RELEASE="r12.3-95-systemd"
DISTRIB_CODENAME="Nimpo"
DISTRIB_DESCRIPTION="Linux From Scratch"
EOF
```

The second one contains roughly the same information, and is used by systemd and some graphical desktop environments. To create this file, run:

```bash
cat > /etc/os-release << "EOF"
NAME="Linux From Scratch"
VERSION="r12.3-95-systemd"
ID=lfs
PRETTY_NAME="Linux From Scratch r12.3-95-systemd"
VERSION_CODENAME="Nimpo"
HOME_URL="https://www.linuxfromscratch.org/lfs/"
RELEASE_TYPE="development"
EOF
```

Be sure to customize the fields 'DISTRIB_CODENAME' and 'VERSION_CODENAME' to make the system uniquely yours.

---

After making all that, it's time to test if our LFS system is bootable.
