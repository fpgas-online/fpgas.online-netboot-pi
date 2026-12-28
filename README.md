# fpgas.online-netboot-pi

Hand-run scripts that turned a Raspberry Pi OS image into a netboot NFS root for fpgas.online, from before the Ansible roles in [fpgas.online-infra](https://github.com/fpgas-online/fpgas.online-infra). They do not describe what the fleet runs. The fleet's root is built by CI and pulled by infra's `img` role ([Historical tooling](https://github.com/fpgas-online/fpgas.online-infra/blob/main/docs/netboot/history.md); [on docs.fpgas.online](https://docs.fpgas.online/en/latest/setup/netboot/history.html)).

## Overview

This repository contains scripts that an operator runs by hand (where each runs: [Usage](#usage)). They handle SD card image extraction, NFS root preparation, a chroot mount helper, maintenance/production mode switching, and TFTP symlink management for Pi serial numbers.

fpgas.online uses PoE-powered, network-booted Raspberry Pis. The root they boot is built by CI and pulled by infra's `img` role (`ansible/roles/img/tasks/main.yml`), not by these scripts.

## Key Scripts

### Image Extraction

- **`img/img2files.sh`** -- Extracts a Raspberry Pi OS SD card image into a filesystem tree suitable for NFS serving.

### NFS Root Preparation

- **`pinet/nbpi.sh`** and **`pinet/nbpi.tj.sh`** -- build a trixie NFS root under `/srv/nfs/rpi/` from a Raspberry Pi OS image. Both call `./pici/ansible/roles/img/files/img2files.sh`, a path from before this repository was split out, and `nbpi.tj.sh` also calls `./chroot-mount-nfs.bash`, which is not in this repository.
- **`pinet/cmdline.txt`** and **`pinet/fstab`** -- these describe a maintenance-mode root: `overlayroot=` is empty and both NFS mounts are read-write. The fleet boots a read-only root with the overlay.
- **`setup-nfs.sh`** -- "netboot setup: simple nfs-server to help debug" (its first line). It downloads a bullseye image, then runs `kpartx` on a buster image's file name, so it does not run as written.

### Mode Switching

- **`scripts/maintenance.sh`** -- Switches a Pi's netboot root to maintenance mode.
- **`scripts/production.sh`** -- Switches a Pi's netboot root to production mode.

### TFTP and Network

- **`scripts/mktftpln.sh`** -- Creates TFTP symlinks mapping Pi serial numbers to their boot directories.
- **`scripts/pipw.sh`** -- Generates Pi user passwords.

### Chroot

- **`qemu/chroot-mount-devices.bash.sh`** -- mounts a block device's partitions (its EFI partition at `/boot/efi`), a fake `/dev`, procfs and sysfs, for a chroot. Despite the directory's name, nothing in this repository uses QEMU.
- **`scripts/chroot-mount-pi-fs.bash`** -- mounts a Pi's NFS file systems for a chroot.

### SD Card

- **`mkpisd/`** -- Scripts for creating bootable SD cards.

### Pi 4 Updates

- **`update-pi4/`** -- `mksd.sh` makes an SD card that writes a new bootloader EEPROM image to a Pi 4 (`pieeprom.bin` with `recovery.bin`). The image also sets the boot order. The fleet's Pis have their EEPROM write-protected (`eeprom_write_protect=1`, infra `ansible/roles/fixpi/tasks/tweeks.yml`). Read [the EEPROM lock](https://docs.fpgas.online/en/latest/setup/bootloader-eeprom-lock.html) before you use it on one of them.

## Directory Structure

```
img/          SD card image extraction (img2files.sh)
pinet/        Root build scripts (nbpi.sh, nbpi.tj.sh) and the files they copy in
mkpisd/       SD card creation scripts
qemu/         A chroot mount helper for block devices (no QEMU)
scripts/      Operational scripts (maintenance, production, TFTP, passwords)
setup-nfs.sh  A debug NFS server setup (does not run as written)
update-pi4/   Pi 4-specific update scripts
```

## Usage

These scripts are run by hand. Most work on the server that holds the NFS roots and TFTP boot files. `mkpisd/` and `update-pi4/` work on an SD card mounted where they run. `scripts/pipw.sh` works by default on the machine it runs on (`/boot/firmware` and `/`).

The steps, as `pinet/nbpi.tj.sh` runs them:

1. It takes a Raspberry Pi OS image (`2025-12-04-raspios-trixie-armhf-lite.img.xz`) from `/var/cache/pib`.
2. It extracts it with `./pici/ansible/roles/img/files/img2files.sh`. This repository's copy is `img/img2files.sh`.
3. It copies `pinet/`'s boot files, `fstab` and `chroot.conf` into the root, and masks the resize and swap units.
4. It runs `./chroot-mount-nfs.bash`, which is not in this repository, and installs `nfs-common` in a chroot.

Then, by hand: create TFTP symlinks with `scripts/mktftpln.sh` for each Pi's serial number, and switch between maintenance and production modes as needed.

## Linting

- Shell: [shellcheck](https://www.shellcheck.net/)

## Related Repositories

- [fpgas.online-infra](https://github.com/fpgas-online/fpgas.online-infra) -- Ansible playbooks that orchestrate deployment
- [fpgas.online-setup-pi](https://github.com/fpgas-online/fpgas.online-setup-pi) -- On-Pi configuration (installed into the netboot root)
- [apt](https://github.com/fpgas-online/apt) -- APT repository for Pi packages

## License

See [LICENSE](LICENSE).
