# Project 03 — Managed Switching, 10GbE and Interface Recovery

**Status:** Link and bridge recovery verified on December 22, 2026.

## Objective

Remove a potential LAN bottleneck for large storage transfers and learn managed-switch uplinks, physical media diagnostics, interface configuration and Linux bridging.

## Technology

UniFi Dream Machine Pro, Switch Pro Max 16 PoE (upgrade from Switch Lite 8 PoE), Intel X520 10GbE adapter, SFP+, direct-attach copper (DAC), Linux bridge, Ethernet link negotiation and managed port profiles.

The gateway-to-core uplink and core-to-NAS link use 10 Gb/s connections. The ISP gateway-to-router WAN remains an Ethernet connection for the existing 1 Gb/s service. LAN link speed does not imply faster internet access or 10 Gb/s application throughput.

## Implementation and validation

1. Replaced the original compact PoE switch with the managed Pro Max core switch.
2. Installed the 10GbE adapter in the NAS and established the DAC link.
3. Assigned the intended port profile and verified negotiated speed and duplex.
4. Configured the storage host's active link as a Linux bridge member.
5. Verified the NAS was reachable and had working applications.

## Network loss after maintenance

After installing new cooling and an NVMe drive, the NAS came up without the expected network connectivity. A temporary Ethernet connection aided diagnostics.

| Layer | Observation |
|---|---|
| Physical | DAC was connected to the incorrect port on the dual-port adapter |
| Link | Intended interface lacked carrier until the physical connection was corrected |
| Interface | Active bridge depended on the correct 10GbE interface |
| Application | Startup had failed because the default bridge was inactive |

The correction was to reconnect the DAC to the provisioned adapter port, restore the existing bridge link and verify connectivity. Application infrastructure recovered following a restart after the network issue was resolved. I did not reconfigure the storage pool or rebuild the apps to fix a physical-link problem.

### Recorded evidence

- 10 Gb/s, full-duplex and carrier detected on the intended DAC interface.
- Active physical interface and bridge returned to UP state.
- Temporary Ethernet connection and unused adapter port were no longer active.
- Existing ZFS pools stayed online and the application stack returned 11/11 healthy containers.

Representative **read-only** inspection commands used in the troubleshooting workflow:

```bash
ip -br link
ip -br addr
ip route
bridge link
ethtool "${ACTIVE_INTERFACE:?Set ACTIVE_INTERFACE locally}"
zpool status
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
```

Set the interface variable locally before inspection. Output containing private network details is not published.

## Lessons learned

- Troubleshoot the lowest affected layer first; verify cable and carrier before diagnosing routing or rebuilding services.
- Document which physical interface belongs to a bridge before opening the system.
- Device names and assignments matter more than visually similar physical ports.
- A recovered network link does not prove the dependent application stack has recovered; check both.
- Measure actual transfer rates separately if a performance benchmark is needed; the validated result here is negotiated link speed.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
