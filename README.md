# PS4_aio_initramfs_builder
A simple tool that allows you to extract, recompile, edit, and update the PlayStation 4's initramfs.cpio.gz.

# WIP: New Multiboot Initramfs System

I'm working on a new `initramfs.cpio.gz` system designed to support both internal and external storage, with support for multiple Linux distributions and internal/external multiboot configurations.

## Features

- Support for internal and external drives
- Support for multiple Linux distributions
- Support for internal and external multiboot
- Backward compatibility with existing paths and filenames
- Support for new flexible paths and naming schemes

## Distribution Naming

Renaming distributions to `psxitarch.tar.gz` or `psxitarch.tar.xz` is no longer required.

Users can keep multiple distributions using their original filenames:
debian.tar.gz
fedora.tar.xz
arch.tar.xz
psxitarch.tar.gz
cachyos_lxqt.tar.gz
cachyos_niri-noclalia.tar.xz
alpinelinux_ultralite.tar.xz
winesapos.tar.gz
steamos2.8_mod.tar.xz
bazzite.tar.gz
etc


The system will detect and load distributions without requiring a forced naming convention.

## Script Changes

The installation and boot scripts have been simplified:

### Before
install-linux-hdd.sh
install-psxitarch.sh

start-psxitarch.sh
resume-boot

## Now
setup.sh
boot.sh


The goal is to make testing, installing, and managing multiple Linux distributions easier and more straightforward.

---

**Status:** WIP

## License and Credits

This project is distributed under the **MIT License**, as detailed in the `LICENSE` file.

**Important Note:** The `init` file contained in this repository is a derivative work based on the [better-initramfs](https://bitbucket.org/piotrkarbowski/better-initramfs) project, which is licensed under the **BSD 3-Clause License**. The conditions regarding usage, redistribution, and the retention of the original copyright notice described in that file's header must be respected.
