# Proxmox Change Records

Changes to a self-hosted Proxmox VE host, each planned with backups, a rollback path and validation.

| Change | Summary |
|---|---|
| [Storage reallocation](docs/storage-reallocation.md) | Shrinking the root filesystem from 100 GB to 50 GB and extending the LVM thin pool, after a full dry run |
| [Debian VM migration](docs/debian-vm-migration.md) | Moving a VM from VMware Workstation to Proxmox and from a 64 GB disk to a 12 GB one |

Self-hosted environment, not enterprise change management. Hostnames, addresses and IDs are left out or replaced with placeholders.
