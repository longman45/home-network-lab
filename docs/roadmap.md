# Roadmap

**As of December 23, 2026.** Complete and validate foundational work before adding more apps or hardware.

| Priority | Work | Exit condition |
|---|---|---|
| 1 | Overnight thermal and application health check | Post-migration baseline, temperature/workload scope and healthy services recorded |
| 2 | Verify recurring snapshot and replication jobs | Latest scheduled successes, expected destination properties and recovery snapshots confirmed |
| 3 | Test recovery and assess independent backup | Isolated restore of representative critical app data demonstrated; off-site plan defined |
| 4 | Migrate remaining host-path application data in stages | Individual mounts, backups, permissions and app workflows validated after each change |
| 5 | Tune CPU energy preference and fan speed | Comparable before/after measurements, no storage thermal or service regression |
| 6 | Resolve monitoring DNS/TLS and notification issues | End-to-end alerts, internal hostname and certificate checks independently verified |
| 7 | Review network segmentation and stale NAS policy references | Document allow/deny matrix; retain necessary least-privilege exceptions |
| 8 | Deploy vehicle-maintenance application and other useful services | New service has explicit persistence, network access and backup validation |
| 9 | Independent low-power monitoring node / read-only integration | Monitoring remains available during NAS outage with controlled access |
| 10 | Add focused networking labs | Standalone CCNA-style labs with original configs, test outcomes and lessons |
| 11 | Expand virtualization and security tooling | Test environment established without risking production household services |
| 12 | Dedicated AI workstation or local security tooling | Consider only after core platform reliability and project budget justify it |

Gateway bypass, OTA media integration, SIEM, further virtualization and local AI are research/planned items, not complete deployments. Avoid changing multiple infrastructure variables in a single benchmark. Keep the living inventory and numbered projects updated after meaningful validated milestones.

## Portfolio next steps

- Collect sanitized evidence images or redacted command summaries.
- Add discrete CCNA practice labs (e.g. VLAN access/trunk behavior, inter-VLAN routing, spanning tree, ACLs, troubleshooting) only as they are actually performed.
- Update project status with results, not just intended work.
- Retain the distinction between real home-lab operations, practice labs and paid professional experience.
