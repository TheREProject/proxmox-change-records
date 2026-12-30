# Proxmox Storage Reallocation

**Change:** shrink the root filesystem (`local`) from 100 GB to 50 GB and add the space to the `local-lvm` thin pool

**Why:** give `local-lvm` more room for guests

**Risk:** high, because a mistake can destroy the root filesystem

**Completed:** 2026-12-03

## Pre-change checks

| Check | Command |
|---|---|
| Root filesystem is ext4 (XFS can't be shrunk) | `df -T /` |
| Used space is well under 50 GB | `df -h /` |
| LVM layout recorded | `lvs -a`, `vgs`, `pvs`, `lsblk` |
| Every `fstab` entry points to a real device | `findmnt --verify --verbose` |
| Passthrough settings recorded for each VM | `qm config <vmid>` |
| Rescue media boots, and console access works without the network | Tested by hand |

## Backups

- Guests: Proxmox Backup Server (PBS), with a sandbox restore test on 2026-12-01.
- Host configuration: backed up separately, because PBS guest jobs don't include it.
- Passthrough disks aren't part of guest backups. They have to be reattached from the recorded settings after a restore.

## Dry run

The whole change was rehearsed on a restored copy of the host.

| Step | Result |
|---|---|
| Shrink the root filesystem | Worked |
| First reboot | **Failed**, waiting for a disk that didn't exist |
| Cause | `/etc/fstab` had been restored from the real host and pointed at its EFI partition |
| Fix | Copied the correct UUID from `blkid` |
| Extend the thin pool | Failed at first, then worked after more reboots and a rerun. LVM's view of the disks was probably stale |

The rehearsal added the `findmnt --verify` check, an LVM refresh step and a rule never to restore `/etc` wholesale.

## Procedure

1. Shut down all guests.
2. Boot the rescue media and **leave it connected** until the host is back in Proxmox.
3. Activate the volume group: `vgchange -ay pve`
4. Check the filesystem: `e2fsck -f /dev/pve/root`
5. Shrink the filesystem and volume together: `lvreduce --resizefs -L 50G /dev/pve/root`
6. Reboot into Proxmox and run `findmnt --verify`.
7. Extend the thin pool: `lvextend -l +100%FREE pve/data`. If it fails, run `pvscan --cache && vgscan && vgchange -ay` and retry.
8. Check thin pool metadata: `lvs -a -o+lv_metadata_size,metadata_percent pve`
9. Start the guests and validate.

## What happened on the real host

1. The rescue USB was removed too early, on the assumption that the live system ran from memory. It crashed. The shrink hadn't started, so no data was affected.
2. The screen stayed black at the firmware stage until the monitor was power-cycled.
3. The procedure was run again with the USB left in place and finished without errors.

## Validation

| Test | Result |
|---|---|
| Host boots normally | Pass |
| `local` is 50 GB and the freed space is in `local-lvm` | Pass |
| All guests start | Pass |
| TrueNAS pools online and apps running | Pass |
| Networks work normally | Pass |
| Grafana receives data | Pass |
| Thin pool metadata use after the change | Not recorded |

## Rollback

- **Before the shrink:** reboot; nothing has changed.
- **If the host won't boot:** check the volume and filesystem from rescue media. If it can't be recovered, reinstall Proxmox and restore the host configuration **selectively**. Keep the new install's own `/etc/fstab`, `/etc/kernel/proxmox-boot-uuids`, `/etc/machine-id` and `/etc/hostid`. Then restore the guests from PBS and reattach passthrough disks.
- **If only the thin pool step fails:** the host still works with the old pool size.

## Lessons

- The dry run found the real risks, and they were in the boot path, not the shrink.
- Leave rescue media connected unless it was started with a load-to-memory option.
- Starting with `e2fsck -f` makes the procedure safer to rerun after an interruption.
