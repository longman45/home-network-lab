# Project 04 — TrueNAS and ZFS Storage

**Status:** Pool layout and health checked during December 2026 maintenance.

## Objective

Build and maintain a central storage and application server that supports household services and large media datasets while providing a practical environment for Linux, network storage, ZFS and systems administration.

## Hardware and pool design

| Component | Specification |
|---|---|
| Chassis | Fractal Design Node 804 |
| CPU | AMD Ryzen 7 7700X, 8 cores / 16 threads |
| Board | ASRock B650M Pro RS |
| Memory | 32 GB installed |
| Data drives | Four Seagate Exos HDDs, reported as 22 TB per drive |
| Boot drive | Patriot P300 256 GB NVMe |
| Application SSD | Samsung 990 PRO 2 TB NVMe (added December 2026) |
| Network | Intel X520 10GbE |
| OS | TrueNAS SCALE 25.10.9 at latest confirmed checkpoint |

```mermaid
flowchart TD
    NAS["TrueNAS host"]
    NAS --> B["Separate boot pool<br/>256 GB NVMe"]
    NAS --> H["Bulk data pool<br/>4 HDD • RAIDZ2"]
    NAS --> A["Managed app pool<br/>2 TB NVMe"]
    H --> D["Media, user files,<br/>remaining host-path data"]
    H --> R["Local recovery copies"]
    A --> X["Managed app datasets<br/>configs and container engine"]
    A -.->|"snapshot replication"| R
```

The data pool was measured at approximately 38.6 TiB usable, 23.6 TiB consumed and 15 TiB available before the latest migration. Decimal drive labels and binary pool capacity are different units; ZFS redundancy and overhead consume additional raw capacity.

## Configuration and deployment

- Organized bulk data, app-specific host-path datasets, and VM-related storage as separate datasets.
- Used RAIDZ2 for redundancy across the four HDDs.
- Kept TrueNAS on its original independent boot SSD.
- Established weekly recursive data-pool snapshots with two-week retention and scheduled scrubs.
- Installed a separate application pool on NVMe rather than using it as a cache or modifying the existing HDD vdev.
- Maintained high-throughput LAN connectivity via the bridged 10GbE interface.

## Validation

The pre-upgrade ZFS audit reported both data and boot pools ONLINE and zero read, write or checksum errors. The last recorded data-pool scrub completed without reported errors. SSD health was checked with SMART before use. All six drives were recognized during the maintenance session.

The distinction between managed app storage and manually mounted app datasets is important: only the managed storage was migrated in the first stage. Bulk media and original files remain on HDDs; further individual app host-path migration is still planned.

Representative read-only inventory commands:

```bash
midclt call system.version
lsblk -d -o NAME,SIZE,MODEL
zpool status
zfs list -o name,used,avail,refer,mountpoint
zfs list -t snapshot -o name,creation
```

## Risk and lessons learned

- RAIDZ2 tolerates certain drive failures; it is not a backup and does not protect against pool loss, accidental deletion or site-wide damage.
- Snapshots on the source pool help rollback but do not provide independent recovery.
- A single-drive app pool is not redundant. Local replication to separate disks mitigates an SSD failure but shares the same host and site.
- Confirm actual dataset mounts rather than inferring usage from dataset names alone.
- Capacity, health and temperature measurements are checkpoint readings, not live telemetry.

See [Project 09](../09-nvme-migration-and-recovery/README.md) for the staged migration and recovery workflow.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
