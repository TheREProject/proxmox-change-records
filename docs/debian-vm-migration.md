# Debian VM Migration from VMware Workstation to Proxmox

**Change:** move the Debian VM that renews internal certificates onto the Proxmox host, reducing its virtual disk from 64 GB to 12 GB

**Why:** run it beside the services that use its certificates, and include it in Proxmox Backup Server (PBS) jobs

**Risk:** medium, because it moves partitions on the OS disk. A full image was taken first

**Completed:** December 2026

## Method

Image backup and restore with Rescuezilla. Rescuezilla doesn't shrink partitions to fit a smaller disk, so they were shrunk and packed to the start of the disk before imaging.

| Alternative | Why not |
|---|---|
| Import the VMware disk directly | Keeps the original size, and Proxmox can't shrink a virtual disk |
| Rebuild from scratch | More work, with a higher chance of missing a setting |

## Procedure

### 1. Take an untouched image

Boot the VM from the Rescuezilla ISO, back up the whole disk to network storage and verify the image. This is the rollback point.

### 2. Shrink and repack the partitions

The disk had root on `sda1`, and swap on `sda5` inside the extended partition `sda2`. Shrinking root leaves a gap **in front of** the extended partition, so the free space has to be moved to the end of the disk.

In GParted, click **Apply after each step**. Queued together, the steps fail with an error about a logical partition outside its extended partition.

1. Shrink `sda1`, leaving room for logs and updates.
2. Grow `sda2` to the left, into the gap.
3. Move `sda5` to the far left of `sda2`.
4. Shrink `sda2` from the right.

Moving swap instead of recreating it keeps its UUID, so `/etc/fstab` still matches.

### 3. Test, then image again

Boot the VM on VMware and check swap and the certificate service. Then take and verify a second image.

### 4. Restore on Proxmox

Create a VM with the same firmware type, a VirtIO SCSI disk at least as large as the end of the last partition, and a VirtIO network adapter. Boot Rescuezilla and restore the second image.

### 5. Fix up the restored VM

1. Check the interface name with `ip a` and update `/etc/network/interfaces` if it changed.
2. Update the DHCP reservation for the new MAC address, or confirm the static address.
3. Replace `open-vm-tools` with `qemu-guest-agent`.
4. Keep the old VM powered off, so the two never run together.
5. Add the VM to the PBS backup job.

## Validation

| Test | Result |
|---|---|
| VM runs on Proxmox from the 12 GB disk | Pass |
| Network working after the move, with a new IP address and interface name | Pass |
| Certificate renewal | Pass |
| PBS backup completes | Pass |
| Test restore from PBS | Pass |
| VMware Workstation and Rescuezilla versions | Not recorded |

## Rollback

Power the VMware VM back on, or restore the first image to it. Remove the old VM and images only after validation, a completed backup and a restore test.

## Security

Disk images and backups of a certificate VM may contain private keys. Keep them on restricted storage and delete the migration images once they're no longer needed.

## Lessons

- Imaging tools copy the partition layout as it is. Pack partitions to the start of the disk before imaging if the target is smaller.
- Apply changes to extended and logical partitions one at a time.
- Take an untouched image before any partition work.

## Limitations

A single VM moved from a desktop hypervisor, not an ESXi or vSphere migration.
