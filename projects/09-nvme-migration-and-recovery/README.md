# Project 09 — Managed-App NVMe Migration and Recovery

**Status:** Managed storage moved on December 23, 2026. First local replication succeeded. Restore testing remains open.

## Objective

Separate latency-sensitive managed application storage from bulk HDD data, preserve recoverability through a staged change, and demonstrate storage administration, backup validation, controlled migration and post-change verification.

## Initial state and change plan

The original HDD RAIDZ2 pool held bulk data, manually managed application datasets and TrueNAS-managed app infrastructure. A new 2 TB NVMe SSD was added as an independent application pool. The existing boot SSD and HDD pool were preserved; the SSD was not used as L2ARC or a special vdev, avoiding a change to the original pool geometry.

The distinction between managed app storage and host-path storage determined migration scope. Large original media/photos and manually mounted application datasets stayed on the HDD pool for the first phase. Moving those incrementally requires verifying each actual mount and backing up the relevant application first.

## Implementation sequence

1. Reviewed pool health, installed hardware, verified SSD identity and SMART status.
2. Inventoried running containers and persistent dataset mounts.
3. Created logical PostgreSQL backups for database-backed applications; checked the format and contents listing of both archives.
4. Established a final pre-migration snapshot while applications were stopped; retained source datasets and prior recovery snapshots.
5. Created the new single-drive NVMe pool and used TrueNAS's managed-app migration workflow.
6. Checked the resulting mount source and restarted managed applications.
7. Verified all 11 running containers were healthy and source datasets retained but unmounted.
8. Configured recurring snapshots and storage replication to a separate HDD pool.
9. Diagnosed the initial replication's pending state as a scheduling/eligible-snapshot issue; created a matching recovery point and ran the replication.
10. Observed the first successful replication result.

```mermaid
flowchart TD
    OLD["HDD pool: original managed app storage"] --> PRE["Database archive checks<br/>rollback snapshots retained"]
    PRE --> STOP["Controlled maintenance window"]
    STOP --> MOVE["TrueNAS managed-app migration<br/>NVMe application pool"]
    MOVE --> HEALTH["Validate mounts<br/>11/11 containers healthy"]
    OLD -.->|"source retained"| ROLL["Rollback source"]
    HEALTH --> SNAP["Scheduled app pool snapshots"]
    SNAP --> REP["Local replication<br/>to separate HDD pool"]
    REP --> TEST["Restore test and recurring verification<br/>PENDING"]
```

## Measured results

| Measure | Result |
|---|---|
| Applications | 7 started |
| Container health | 11 of 11 healthy |
| Managed datasets | 11 mounted on new pool; originals retained and unmounted |
| App-pool usable capacity | ~1.76 TiB |
| App-pool usage after migration | ~13 GiB |
| Original managed app storage | ~66 GiB retained on HDD |
| Pre-migration recovery snapshots | Retained |
| First local ZFS replication | Reported successful |

The smaller managed-storage footprint is consistent with rebuilding container images rather than copying historical Docker storage. It is not proof of identical app-level data or a measured speed improvement.

### Snapshot and replication design

The existing HDD pool has weekly recursive snapshots with two-week retention. The new app pool has a recurring six-hour snapshot task. A local replication task is configured for the app pool to a backup dataset on separate HDDs; the planned regular cadence is daily. The first manual run reported success. Verify the first scheduled run, actual retention, destination properties and recovery-point freshness before relying on the schedule.

Representative read-only checks used to validate the migration:

```bash
zpool status
zfs list -r -o name,used,refer,mountpoint "${APP_POOL:?Set APP_POOL locally}"
zfs get -r mounted "${APP_POOL:?Set APP_POOL locally}" "${SOURCE_DATASET:?Set SOURCE_DATASET locally}"
zfs list -t snapshot -o name,creation
findmnt /mnt/.ix-apps
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
```

The next verification step is to inspect replicated dataset and snapshot presence, expected destination properties and task timestamps. A planned isolated recovery exercise should test application data and functional recovery without overwriting live services.

## Risk management and recovery limits

- The application SSD is a single disk, not a mirrored vdev.
- Both source and local backup share a server and location; this is not an independent or off-site backup.
- Validated PostgreSQL archive format/listing is not a proven database restore.
- A successful replication confirms a transfer result, not recoverability of all services.
- Container health and mounted datasets are necessary but insufficient for full application data validation.
- Keep rollback data until app-specific recovery and retention requirements are demonstrated.

## Follow-up

Use the [recovery checklist](../../docs/runbook.md#verify-recovery-points) to record scheduled transfers and test recovery separately. The single NVMe drive has no mirror. Both pools share one host, so local replication still leaves a common failure domain.

## Lessons learned

Prepare recovery points before changing live storage, verify actual mounts, keep source data intact, and separate hardware checks, storage validation, container health, application workflows and recovery testing. When replication is pending, determine whether an eligible snapshot exists before rebuilding the task.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
