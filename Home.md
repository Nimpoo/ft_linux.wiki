# `ft_linux` - Creation of our own Linux From Scratch

You can find here my full documentation and walkthroughs for the `ft_linux` project.

# What you will find here

- A complete walkthrough of the _Linux From Scratch_ project
- The scripts I used to build my _Linux From Scratch_ system
- The difficulties I encountered and how I solved them

# Information to know

Here's my environment of development and my configuration:
- My **host system architecture** is <code style="color : green"><u>x86_64</u></code> (under Linux Ubuntu 24.04 LTS)
- I work on a <code style="color : green"><u>Virtual Machine</u></code> using <code style="color : green"><u>QEMU</u></code> (you may understand why later)
- The distribution of my **Virtual Machine** is <code style="color : green"><u>Ubuntu 24.04 LTS</u></code>
- The **Virtual Machine** is configured with <code style="color : green"><u>16GB of RAM</u></code> and <code style="color : green"><u>16 CPU cores</u></code> (It's very excessive, I use the benefit of the powerful PC of my school. For the minimal requirements, go [see here](https://www.linuxfromscratch.org/lfs/view/systemd/prologue/architecture.html))
- For **virtualisation**, I use <code style="color : green"><u>QEMU</u></code>
- The version of _Linux From Scratch_ I follow : <code style="color : green"><u>[Linux From Scratch Version r12.3-86-systemd](https://www.linuxfromscratch.org/lfs/view/systemd/index.html)</u></code>
- The **`tree`** of my working directory is as follows:
```zsh
lfs_workdir/
├── lfs.qcow2
├── start_lfs_efi.sh
├── start_ubuntu.sh
└── ubuntu-proud.qcow2
```
1. `lfs.qcow2` : the disk image of my _Linux From Scratch_ system 
2. `start_lfs_efi.sh` : the script to start the _Linux From Scratch_ system in EFI mode on a Virtual Machine (we will see that a far later)
3. `start_ubuntu.sh` : the script to start my _Ubuntu_ in Virtual Machine
4. `ubuntu-proud.qcow2` : the disk image of my _Ubuntu_ system

# Important

All of the <u>work is done in the `ubuntu-proud.qcow2` disk image with `lfs.qcow2` as the secondary disk `hdb`</u>. This disk image (`ubuntu-proud.qcow2`) is considered as the <u>host system</u>, and I work in it to build the _Linux From Scratch_ system.

And you will notice that I skip all all the steps specified on the _Linux From Scratch_ documentation and stay focused on the main important steps. For each chapter, I will give you the link to the official documentation of were I am in the process.
