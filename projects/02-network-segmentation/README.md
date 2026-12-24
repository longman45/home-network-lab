# Project 02 — VLAN Segmentation and Firewall Policy

**Status:** Configured. A full test of allowed and denied traffic remains open.

## Objective

Separate device classes into logical networks to reduce unnecessary access and practice Layer 2/Layer 3 configuration. Maintain enough access for intended applications without weakening isolation.

## Architecture

| Role | Intended function | Access intent |
|---|---|---|
| Management | Infrastructure administration | Restricted access from approved administrative clients |
| Trusted | Personal workstations and approved devices | Access to intended internal services |
| IoT | Consumer connected devices | Restrict lateral access; permit required services only |
| Cameras | Surveillance devices | Limit to required management and recording communication |
| Guest | Visitor connectivity | Internet access; no intended internal access |
| NAS VLAN | Dedicated storage segment still configured | Host moved to Trusted |

Actual VLAN identifiers, addressing and individual firewall entries are withheld. This documents the logical design, not a claim that every access path has been independently audited.

## Implementation

In December 2026 the gateway provided routing, DHCP and firewall enforcement. The managed switch operated at Layer 2 with STP enabled and a 10GbE SFP+ uplink. Traffic between clients and the NAS on Trusted can stay on the switch, so gateway policy alone cannot demonstrate isolation.

- Defined separate UniFi networks and mapped wireless SSIDs and wired-port profiles to the appropriate roles.
- Applied gateway policy for inter-network routing, including restrictions on IoT, guest and management access.
- Enabled IDS/IPS and geographic blocking as described in the earlier project baseline.
- Reviewed switch port configuration after the NAS moved from its dedicated network to Trusted. The storage host now uses a Linux bridge on an active 10GbE interface.
- Inspected legacy policy references when the NAS address changed; an audit is still needed before removing or rewriting them.

### A narrow exception for monitoring

Uptime Kuma showed the managed switch offline even though the UniFi controller showed it online. Host-level ICMP testing reproduced the failure. The route was present, so the investigation moved from the monitoring application to inter-network policy.

I configured a source/destination-specific ICMP allowance from the monitoring host to the switch, placed it before the applicable blocking rules, and left existing restrictions in place. The switch monitor recovered. This confirmed the intended monitoring path rather than establishing broader administrative access.

## Validation and limits

| Check | Result |
|---|---|
| Managed networks and SSID mapping | Recorded as implemented |
| Switch reachability from monitoring host | Recovered after narrow exception |
| General IoT and guest isolation | Intended policy recorded; fresh end-to-end deny matrix pending |
| Management restrictions | Existing restrictions retained; not a complete security audit |
| NAS placement | Current Trusted network placement verified during December review |

Traffic between clients on the same Layer 2 network generally does not pass through the gateway firewall. Moving a NAS onto Trusted therefore changes the enforcement boundary. Re-evaluating that design and removing stale references are follow-up engineering tasks, not unexplained changes made during troubleshooting.

## Lessons learned

- Rule order matters; the existence of an allow rule alone is not proof it takes effect.
- Start with the smallest protocol and endpoint scope that serves the use case.
- An unreachable monitoring target is not necessarily offline.
- Maintain a positive/negative traffic test matrix with the policy change history.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
