# Current State — December 23, 2026

This inventory captures the last verified project checkpoint, not a live scan. Physical and logical network details are abstracted for public documentation.

## Network infrastructure

| Component | Current role / state |
|---|---|
| Fiber service | 1 Gb/s service, ISP BGW320 remains in use via IP passthrough |
| UniFi Dream Machine Pro | Routing, DHCP, firewall, network controller and Protect |
| UniFi Switch Pro Max 16 PoE | Layer 2 switching with Spanning Tree Protocol (STP) enabled, upgraded from Switch Lite 8 PoE |
| Wireless access | Two wired U7 Lite APs, installed and adopted |
| Wired distribution | 10 CAT6 runs (six client, two AP, two camera) |
| Uplink | Gateway to core via 10 Gb/s SFP+ link |
| NAS attachment | Intel X520 to core over 10 Gb/s full-duplex DAC |
| Logical segmentation | Management, Trusted, IoT, Cameras, Guest; dedicated NAS VLAN retained |
| Security features | Firewall policy, IDS/IPS and geographic blocking recorded in earlier baseline; policy audit pending |
| ISP gateway bypass | Researched only; no ONT replacement installed |

The NAS currently resides on the Trusted network via a Linux bridge on the active 10GbE NIC. The dedicated NAS VLAN still exists. Actual policy reachability needs revalidation against the current design.

## TrueNAS server

| Component | Last known state |
|---|---|
| Platform | TrueNAS SCALE 25.10.9 |
| Chassis | Fractal Node 804 |
| Motherboard / CPU | ASRock B650M Pro RS / Ryzen 7 7700X |
| Memory | 32 GB installed |
| Boot pool | Separate 256 GB Patriot P300 NVMe |
| Data pool | Four Seagate Exos HDDs in RAIDZ2; ~38.6 TiB usable at pre-upgrade audit |
| Managed app pool | Samsung 990 PRO 2 TB NVMe; ~1.76 TiB usable, ~13 GiB consumed after migration |
| Network | 10GbE DAC; Linux bridge recovered and verified |
| Cooling | Six Noctua G2 PWM chassis fans, 100% during initial tests |
| External power | USB-connected UPS, telemetry available; automated shutdown test pending |
| Virtualization | No production VMs recorded at December 12 audit |

## Application inventory

| Application | December 23, 2026 container status | Important validation remaining |
|---|---|---|
| Plex | Healthy (1) | Individual host-path and metadata migration |
| Immich | Healthy (4) | App data checks, HTTPS monitor and backup restore |
| Vaultwarden | Healthy (2) | Application data and isolated recovery validation |
| Pi-hole | Healthy (1) | DNS dependency and configuration backup review |
| Nginx Proxy Manager | Healthy (1) | Proxy path and certificate checks |
| Tailscale | Healthy (1) | Remote access persistence and ACL review |
| Uptime Kuma | Healthy (1) | Alert delivery and monitor recertification |

**11 healthy running containers supported seven apps.** Completed setup jobs are excluded from this count. Homepage and Actual Budget had historical datasets; neither appears in the latest confirmed active app inventory. Services not present in the inventory are not represented as installed.

## Protection and monitoring

| Control | State |
|---|---|
| RAIDZ2 | Healthy at recorded check, zero read/write/checksum errors |
| Data-pool snapshots | Weekly recursive, two-week retention |
| Scrub | Scheduled; last reported completed without errors |
| Managed app snapshots | Six-hour schedule enabled |
| Local app replication | Configured; first run successful, scheduled-run evidence pending |
| Database archives | Two archive files validated before managed-app migration |
| Independent restore test | Not completed |
| Off-site backup | Not verified |
| Monitoring | 15 initial checks configured, switch ICMP fixed |
| Phone alert delivery | Not verified |
| Thermal | Initial overnight HDD average 30.7°C (original 45.5°C) |
| Power | Estimated combined infrastructure draw ~153 W at one checkpoint; CPU EPP remains performance |

The terms "verified," "recorded" and "pending" are deliberately distinguished in the [validation register](validation-register.md).
