# Skills and evidence

These are the decisions I can walk through in an interview. Each link leads to the observations behind the decision.

| Skill | Evidence | Interview talking point |
|---|---|---|
| Structured cabling | [Physical build](../projects/01-network-infastructure-build/README.md#installation) | Why I reused the openings when the coax would not move, and how I checked each type of connection |
| Layer 2 troubleshooting | [NAS outage](../projects/03-high-speed-networking/README.md#network-loss-after-maintenance) | Why an inactive bridge led me to check carrier before changing routes or application settings |
| Firewall policy | [Monitoring exception](../projects/02-network-segmentation/README.md#validation-and-limits) | How a single ICMP exception restored monitoring and why it says little about other traffic |
| Container operations | [Service inventory](../projects/05-self-hosted-services/README.md#reading-container-and-proxy-status) | How I distinguish a completed upgrade job from a failed service and check for conflicting host bindings |
| ZFS change management | [NVMe migration](../projects/09-nvme-migration-and-recovery/README.md#implementation-sequence) | Why I kept the source unmounted and how I distinguished managed datasets from host paths |
| Recovery planning | [Replication limits](../projects/09-nvme-migration-and-recovery/README.md#risk-management-and-recovery-limits) | What an archive listing and a successful transfer establish, and what I still need to restore |
| Measurement | [Cooling observations](../projects/08-thermal-and-power/README.md#recorded-thermal-checkpoints) | How the choice of baseline changes the apparent improvement and which conditions I would hold constant next time |

[Portfolio](../README.md) · [Validation register](validation-register.md) · [Proposed maintenance checks](runbook.md)
