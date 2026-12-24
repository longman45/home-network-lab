# Infrastructure Change Log

This is a reconstructed engineering history. Exact deployment dates are used only where recorded; dates of observations are not treated as installation dates.

| Period | Milestone | Validation / follow-up |
|---|---|---|
| By March 2026 | Physical build: structured CAT6, UniFi gateway, wired APs and PoE devices; ISP passthrough | Original project records wiring/adoption/connectivity checks |
| March 2026 | USB UPS troubleshooting; initial detection restored after reboot | Automatic shutdown issue investigated, successful shutdown not established |
| 2026, before December baseline | Upgraded managed switch and 10GbE link, deployed VLAN segmentation and storage services | Physical design and logical role history documented; latest link checked later |
| August 2026 baseline | TrueNAS on dedicated NAS network; HDD RAIDZ2 and boot NVMe; existing self-hosted services | Historical configuration, later superseded |
| October 2026 | Reviewed UniFi device inventory | Two U7 Lite APs, two G6 Turret cameras and one wireless G6 Instant |
| October 2026 | Tested Tailscale remote overlay access and resolved exit-node UI limitation through container CLI | Reported working; ACL and persistence audit pending |
| December 12, 2026 | Updated TrueNAS and UniFi baseline: NAS now bridged on Trusted; data pool ~61% used | Pool healthy, recursive snapshots confirmed; old NAS policy references identified |
| December 12, 2026 | Uptime Kuma deployed with 15 initial monitors | Narrow ICMP exception restored switch monitor; internal HTTPS and phone notifications pending |
| December 22, 2026 | Installed new Noctua chassis fans and Samsung 2 TB NVMe | Drives recognized; physical DAC/bridge startup issue diagnosed and recovered |
| December 23, 2026, daytime | Reviewed thermal graphs and UPS/CPU power baseline | Initial Noctua overnight HDD average 30.7°C vs original 45.5°C; combined draw estimated ~153 W |
| December 23, 2026, evening | Created independent NVMe application pool, validated database archives, preserved rollback snapshots and migrated managed app storage | 11 managed datasets mounted on NVMe; 11/11 containers healthy |
| December 23, 2026, evening | Configured recurring app snapshots and local ZFS replication | First run reported successful; scheduled run and isolated restore pending |

See [Current State](docs/current-state.md) for the latest documented architecture and [Roadmap](docs/roadmap.md) for work not yet completed.
