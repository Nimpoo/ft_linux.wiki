# Introduction

[**Link to of where I am in the process - `III. Building the LFS Cross Toolchain and Temporary Tools`**](https://www.linuxfromscratch.org/lfs/view/systemd/part3.html)

It's really important to know what is **cross-compilation**. In this section, we will build a cross toolchain that will be used to compile the LFS system. This toolchain will allow us to compile software for the LFS system while running on the host system (Ubuntu in our case).

I redirect you to the LFS book for more details on the cross toolchain and temporary tools it's explained in detail there : [Linux From Scratch - Version r12.3-86-systemd Important Preliminary Material](https://www.linuxfromscratch.org/lfs/view/systemd/partintro/toolchaintechnotes.html)

# 1 - Compiling a Cross-Toolchain

"_This chapter shows how to build a cross-compiler and its associated tools. Although here cross-compilation is faked, the principles are the same as for a real cross-toolchain. The libraries, on the other hand, are installed into their final place, since they pertain to the system we want to build._" Gerard Beekmans, LFS book.

Before continuing, check these important points:
- `bash` is the shell in use.
- `sh` is a symbolic link to `bash`.
- `/usr/bin/awk` is a symbolic link to `gawk`.
- `/usr/bin/yacc` is a symbolic link to `bison`, or to a small script that executes `bison`.
- The environment variable `LFS` and `LFS_TGT` are set correctly.
- Ensure that all the sources tarballs are in the `/mnt/lfs/sources/` directory.
- The directory `/mnt/lfs/tools/` exists and is empty.

You have 2 options here :
- **Option 1**: Use the LFS book to build the cross toolchain. This is the recommended way as it ensures that you follow the steps correctly and have a working toolchain. [Linux From Scratch - Version r12.3-86-systemd Important Preliminary Material](https://www.linuxfromscratch.org/lfs/view/systemd/partintro/generalinstructions.html) At this link you found all the general instructions for compilation on your own. It says you change to the `/mnt/lfs/sources/` and for each package you will compile following these steps:
  1. Using the `tar` program, extract the package to be built
  2. Change to the directory created when the package was extracted
  3. Follow the instructions for building the package
  4. Change back to the sources directory when the build is complete
  5. Delete the extracted source directory unless instructed otherwise

- **Option 2**: Use the script provided in this repository to build the cross toolchain. This is a simplified version of the LFS book instructions and will automate the process for you. The script will handle the extraction, building, and installation of the cross toolchain packages BUT you need to confirm to continue before processing each package. This is useful for checking any errors during the compilation process. The script is located in the `scripts/` directory of this repository : [`compiling_cross-toolchain.sh`](https://github.com/Nimpoo/ft_linux/blob/main/scripts/packages_compilation/compiling_cross-toolchain.sh). You can run it with the following command:

```bash
curl -sL https://raw.githubusercontent.com/Nimpoo/ft_linux/refs/heads/main/scripts/packages_compilation/compiling_cross-toolchain.sh | bash
```

After assuring that the cross toolchain is built correctly, we can proceed to the next step of building the temporary tools.

# 2 - Cross Compiling Temporary Tools

"_This chapter shows how to cross-compile basic utilities using the just built cross-toolchain. Those utilities are installed into their final location, but cannot be used yet. Basic tasks still rely on the host's tools. Nevertheless, the installed libraries are used when linking_.

_Using the utilities will be possible in the next chapter after entering the “chroot” environment. But all the packages built in the present chapter need to be built before we do that. Therefore we cannot be independent of the host system yet._

_Once again, let us recall that improper setting of LFS together with building as root, may render your computer unusable. This whole chapter must be done as user lfs, with the environment._" Gerard Beekmans, LFS book.

Same here, 2 options:
- **Option 1**: Use the LFS book to build the temporary tools. This is the recommended way as it ensures that you follow the steps correctly and have a working temporary tools. Again, process to decompile as described before [Linux From Scratch - Version r12.3-86-systemd Chapter 6. Cross Compiling Temporary Tools](https://www.linuxfromscratch.org/lfs/view/systemd/chapter06/m4.html)

- **Option 2**: Use my script that works like the previous one, it will automate the process for you and you confirm before continue. The script is located in the `scripts/` directory of this repository : [`cross_compiling_temporary_tools-tools.sh`](https://raw.githubusercontent.com/Nimpoo/ft_linux/refs/heads/main/scripts/packages_compilation/cross_compiling_temporary_tools.sh)

You can run it with the following command:

```bash
curl -sL https://raw.githubusercontent.com/Nimpoo/ft_linux/refs/heads/main/scripts/packages_compilation/cross_compiling_temporary_tools.sh | bash
```

Ensure that all compiled packages are installed correctly and that the environment variables are set correctly. After this step, we will be able to use the temporary tools in the next chapter, If you have any issues, please refer to the LFS book for troubleshooting (or retry from the beginning if it's very critical).

# 3 - Entering Chroot and Building Additional Temporary Tools

"_This chapter shows how to build the last missing bits of the temporary system: the tools needed to build the various packages. Now that all circular dependencies have been resolved, a “chroot” environment, completely isolated from the host operating system (except for the running kernel), can be used for the build._

_For proper operation of the isolated environment, some communication with the running kernel must be established. This is done via the so-called Virtual Kernel File Systems, which will be mounted before entering the chroot environment. You may want to verify that they are mounted by issuing the findmnt command._

_Until Section “Entering the Chroot Environment”, the commands must be run as root, with the LFS variable set. After entering chroot, all commands are run as root, fortunately without access to the OS of the computer you built LFS on. Be careful anyway, as it is easy to destroy the whole LFS system with bad commands._" Gerard Beekmans, LFS book.

> NOW, the commands must be performed while logged in as user `root` and no longer as user `lfs`. Also, double check that `$LFS` and `$LFS_TGT` is set in root's environment.

## 3.1 - Change Ownership of LFS Directories

First of all, change the ownership of `$LFS/*` directories to user `root` by running the following command:

```bash
chown --from lfs -R root:root $LFS/{usr,var,etc,tools}
case $(uname -m) in
  x86_64) chown --from lfs -R root:root $LFS/lib64 ;;
esac
```

## 3.2 - Preparing Virtual Kernel File Systems

"_Applications running in userspace utilize various file systems created by the kernel to communicate with the kernel itself. These file systems are virtual: no disk space is used for them. The content of these file systems resides in memory. These file systems must be mounted in the $LFS directory tree so the applications can find them in the chroot environment._" Gerard Beekmans, LFS book.
