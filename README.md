# preseed-raid0

An Ubuntu [debian-installer preseed](https://wiki.debian.org/DebianInstaller/Preseed)
configuration for a fully unattended install that sets up **software RAID0**
across two disks. It's intended for automated provisioning (e.g. an iPXE/netboot
startup script, as referenced in the install's `late_command`).

## What it does

- Installs Ubuntu non-interactively with Australian locale and a US keyboard layout.
- Pulls packages from `us.archive.ubuntu.com`.
- Wipes any existing LVM/RAID setup and creates a single RAID0 array (`/dev/md0`)
  spanning `/dev/sda` and `/dev/sdb`, mounted at `/` as ext4.
- Creates **root only** (no regular user) with password login disabled — access is
  via the SSH public key added in the `late_command`.
- Installs `openssh-server`, sets the timezone to `Australia/Perth`, and installs
  GRUB to both disks so the system can boot from either.
- Drops an `/etc/ipxe-preseed.flag` marker so the provisioning script doesn't re-run
  and wipe the system on the next reboot.

## ⚠️ Warning

This preseed is **destructive**: it removes existing RAID/LVM and repartitions both
`/dev/sda` and `/dev/sdb` without confirmation. Only use it on a machine whose disks
you intend to erase.

## Usage

1. Replace the SSH public key on the `preseed/late_command` line with your own.
2. Adjust the disk names, locale, timezone, and mirror to match your environment.
3. Point your installer at this file (e.g. via the `auto url=...` boot parameter or
   an iPXE/netboot script).

> RAID0 provides no redundancy — a failure of either disk loses all data.
