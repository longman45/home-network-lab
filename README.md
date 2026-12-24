# Home network and cybersecurity lab

I’m Adam, an athletic trainer moving into IT and cybersecurity. I wired my home network, configured UniFi routing and switching, and run seven applications on TrueNAS. When the NAS disappeared after maintenance, I traced the outage from a missing link to the Linux bridge that applications depended on.

Clinical work taught me to triage problems, document decisions and explain what changed. These projects show how I apply those habits in my own home lab. They describe personal projects, separate from paid IT experience.

## Three case studies

| Start here | What I did | How I checked it |
|---|---|---|
| [Building the network](projects/01-network-infastructure-build/README.md) | Pulled 10 CAT6 runs after finding the old coax stapled in place | Checked six wired drops, adopted both access points and verified the two wired camera feeds |
| [Recovering a 10GbE link](projects/03-high-speed-networking/README.md#network-loss-after-maintenance) | Traced an inactive bridge to the wrong socket on a dual-port adapter | Confirmed carrier, 10 Gb/s full duplex, an active bridge and application recovery |
| [Moving app storage to NVMe](projects/09-nvme-migration-and-recovery/README.md) | Preserved rollback snapshots and moved 11 managed datasets while leaving bulk data on HDDs | Verified mounts and 11 healthy running containers across seven apps. First local replication succeeded. Restore testing is pending. |

**December 23, 2026 checkpoint** · [Skills and evidence](docs/skills.md) · [Maintenance runbook](docs/runbook.md) · [Validation register](docs/validation-register.md)

## Architecture evolution

| Milestone | Change | What remains open |
|---|---|---|
| By March 2026 | ISP passthrough, UniFi gateway, compact PoE switch and wired access points | Historical connectivity checks only |
| October 2026 inventory | Two U7 Lite access points, two G6 Turret cameras and a wireless G6 Instant | Wireless camera added no cable run |
| December 2026 network review | Gateway handles routing, DHCP and firewall policy. The Layer 2 switch carries a 10GbE SFP+ uplink. The NAS moved to Trusted and its former VLAN still exists. | Retest permitted and denied paths |
| December 22–23, 2026 | Recovered the NAS link after fan and SSD installation, then migrated managed app storage | Verify recurring replication and test an isolated restore before moving more data |

[Network diagrams](network-diagrams/README.md) · [Hardware and services](docs/current-state.md) · [Change log](CHANGELOG.md)

## All ten projects

| Project | Evidence and current status |
|---|---|
| [01 · Physical infrastructure](projects/01-network-infastructure-build/README.md) | Implemented: structured cabling, PoE, wireless design, ISP passthrough |
| [02 · Segmentation and firewall](projects/02-network-segmentation/README.md) | Implemented with ongoing policy audit; scoped monitoring exception validated |
| [03 · Switching and 10GbE](projects/03-high-speed-networking/README.md) | Implemented: switch and NIC upgrade, physical-link/bridge troubleshooting |
| [04 · NAS and ZFS architecture](projects/04-truenas-storage/README.md) | Operating: RAIDZ2, independent boot pool, dataset hierarchy; backup limitations documented |
| [05 · Self-hosted applications and DNS](projects/05-self-hosted-services/README.md) | Seven applications, 11 healthy running containers; host-path migration remains |
| [06 · Remote access](projects/06-secure-remote-access/README.md) | Tested Tailscale remote access and exit-node operation; current ACL audit pending |
| [07 · Monitoring](projects/07-observability/README.md) | Initial monitor deployment; ICMP fix confirmed; notification delivery not yet verified |
| [08 · Thermal and energy optimization](projects/08-thermal-and-power/README.md) | Hardware upgrade and initial thermal measurements complete; tuning planned |
| [09 · NVMe migration and recovery](projects/09-nvme-migration-and-recovery/README.md) | Initial managed-app migration and replication successful; restore test outstanding |
| [10 · Troubleshooting log](projects/10-troubleshooting/README.md) | Evidence-based incident records, including unresolved or partially verified items |

## What I measured

The first overnight HDD average with the new fans at full speed was **30.7°C**, compared with **40.8°C** immediately before replacement and **45.5°C** at the original baseline. Workloads and conditions varied. [See the thermal measurements](projects/08-thermal-and-power/README.md#recorded-thermal-checkpoints).

I also configured **15 initial monitors**. A narrow firewall exception restored the switch check. Phone notification delivery still needs an end-to-end test.

## About my training

My background includes cyber defense analyst training at UWF. My training history also includes CompTIA Security+ and ISC2 Certified in Cybersecurity (CC). Current certification status is unverified.

[Planned work](docs/roadmap.md) · [Case study guide](docs/project-template.md)

Public examples omit addresses, VLAN IDs, port assignments, physical locations, private names, credentials and policy exports. The measurements describe recorded checks, not live telemetry.
