# Validation Register

I use this register to separate observations I recorded during maintenance from checks I still need to run. See the [runbook](runbook.md) for the proposed test sequence.

| Project / checkpoint | Evidence available | Status |
|---|---|---|
| Physical installation | Original repository documents six client drops, two AP runs, two initial camera runs; connectivity/adoption checks | Historical implementation |
| ISP passthrough | Original repository and later WAN discussion describe BGW320 passthrough and Ethernet WAN | Current design recorded |
| VLAN segmentation | UniFi logical configuration reviewed; scoped ICMP test and recovery observed | Partial validation; full allow/deny matrix pending |
| 10GbE recovery | Link negotiation reported 10 Gb/s full duplex; active bridge restored | Verified December 22, 2026 |
| HDD pool health | ZFS status online, zero read/write/checksum errors; prior scrub zero errors | Verified checkpoint |
| Thermal improvement | TrueNAS reporting graphs; original 45.5°C average and initial post-upgrade 30.7°C | Recorded initial comparison; sustained-load baseline pending |
| SSD identification and health | Model inventory and SMART checks | Verified before migration |
| Power baseline | UPS load and combined estimated draw; 16 logical EPP policies read | Preliminary; server-only metering not established |
| PostgreSQL backup archives | Two archive files checked before migration | Archive validated, restore not tested |
| App storage migration | ZFS dataset mount output; 11 new managed datasets mounted, original retained | Verified December 23, 2026 |
| App service health | Container report showed 11/11 healthy | Verified December 23, 2026, not end-to-end data test |
| Initial replication | First task run reported successful by operator | Reported first-run success |
| Periodic replication | Task enabled; no later scheduled result recorded | Pending |
| Recovery destination | Destination dataset, properties and snapshots require additional inspection | Pending |
| Isolated restore | No full isolated recovery test recorded | Pending |
| Tailscale | Remote overlay address worked; exit-node configuration reported success | Historical tested outcome; current policies pending |
| Uptime Kuma | 15 checks initially created; switch monitor recovered | Partially verified |
| Notification delivery | Outbound HTTP accepted; no phone notification at checkpoint | Pending |
| UPS | Device detection/telemetry restored; earlier shutdown hook issue investigated | Automatic shutdown not verified |
| IoT discovery | Historical thermostat/mDNS troubleshooting | Resolution not established |

## Evidence that would strengthen this repository

Add sanitized screenshots or command excerpts for topology/device inventory, link speed, ZFS pool health, thermal trends, migration health, scheduled replication and isolated restore. Each should include a date, test conditions and a short result caption. Omit all exact network addressing, household or camera information, credentials, sensitive dataset names, logs with user data and device identifiers.

Illustrative diagrams and reconstructed metric tables are labeled as such; they must not be passed off as raw screenshots or synthetic command outputs. The project pages do not claim testing that was only proposed.
