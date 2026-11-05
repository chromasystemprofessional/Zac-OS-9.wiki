# Classic Mac and Old Dog

**Old Dog** runs classic Mac OS in a window using the SheepShaver emulator, so
programs written for Mac OS 7.5–9 keep working.

## What you need

ZacOS 9 does **not** ship Apple software. You supply, from a Mac you own:

- a compatible Macintosh ROM file (an Old World Power Mac ROM, or the
  “Mac OS ROM” file from a Mac OS 9 CD);
- an installed Mac OS system disk image, or a Mac OS install CD image.

Keep that material legal and private. Do not upload ROMs or Mac OS installers
to this wiki or the issue tracker.

## Setting it up

1. Make a folder named `Classic` in your home folder.
2. Put the ROM file in it. File names do not matter; Old Dog recognises the
   ROM.
3. Put the disk image in it: `.dsk` or `.hfv` for an installed system, or
   `.iso`, `.toast` or `.cdr` for an install CD.
4. Choose **Zac menu ▸ Old Dog**.

If you only have a CD image, Old Dog makes a blank 2 GB hard disk beside it
for the installation. The Mac OS installer offers to initialise it.

## Starting from the right disk

Open **Control Panels ▸ Startup Disk** and choose a disk under **Old Dog
starts up with:**. Only disks with a System Folder are listed. A hard disk
with a System Folder is preferred over a CD.

## Sharing files

- Your home folder appears on the old Mac's desktop as a disk named `Unix`.
- If you turn on File Sharing inside Mac OS, ZacOS can connect to it: in
  **Neighbourhood**, connect to `127.0.0.1:5548`.
- The guest reaches this computer at `10.0.2.2`.

## Old Mac disks and disk images

Mac HFS and HFS+ disks and disk images open read-only, so nothing is changed
by accident. Drag what you need onto Zacintosh HD. See
[Mac disks](https://github.com/chromasystemprofessional/Zac-OS-9/blob/main/docs/mac-disks.md).

## More

- [Old Dog setup details](https://github.com/chromasystemprofessional/Zac-OS-9/blob/main/docs/installer.md)
- [Networking](Networking-Sharing-and-Printing)
- [Troubleshooting](Troubleshooting)
