# Dumpus

A GUI media dumper for macOS. Dufus in reverse: it dumps CD, DVD and USB media to files.

- **ISO**: raw copy of the unmounted media, like `sudo dd if=/dev/rdiskNs0 bs=1m | plzip -9`, saved as `name.iso.lz`.
  CDs use the data partition (`diskNs0` or the first data track), other media use the whole disk.
- **TAR**, **RAR**, **ZIP**: the files of the mounted volume (`tar`, `rar`, `zip`).
  TAR is compressed with `plzip -9`, saved as `name.tar.lz`.
  RAR uses best compression (`-m5`), a 16 GB dictionary (`-md16g`), solid mode (`-s`) and a recovery record (`-rr`).
  If macOS cannot mount the file system (for example EFS or UFS), only ISO is possible.

Dumpus mounts and unmounts the media as each format needs, then puts it back as it was.
On the first read error it stops, with no retries, deletes the incomplete file and shows a big error sign.
Clean the disc and dump it again.
Only exception: CD-Rs burned Track-At-Once end in 2 run-out sectors that no drive can read.
If only these fail, and the ISO 9660 file system ends before them, the ISO ends there.
Reading the raw device needs root: Dumpus asks for an admin password, like Dufus.

## Password prompts

To stop the password prompts, choose **Dumpus > Install Disk Helper…** once. It installs a small setuid
helper in `/Library/PrivilegedHelperTools` that opens disks for Dumpus without a prompt.
The helper opens disks **read-only** and cannot write anything. It only opens removable media
(CD, DVD, SD card, most USB sticks) with no mounted volumes, and only for admin users running the signed
Dumpus app. Fixed disks (internal, external HDD/SSD) and disk images still ask for the password.
Remove it with **Uninstall Disk Helper…**.

RAR needs `rar` from [rarlab.com](https://www.rarlab.com) in `/opt/homebrew/bin`, `/usr/local/bin` or `~/bin`.
ISO and TAR look for `plzip`, else `lzip` (`brew install plzip`), in the same folders.
Without them, ISO and TAR use `gzip -9`: `name.iso.gz` and `name.tar.gz`.

Build: `make app` (or `make` for a DMG).
Release: `git tag 1.2.3`, then `make release`. The app version comes from the git tag.
