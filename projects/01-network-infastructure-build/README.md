# Project 01 — Physical Network Infrastructure

**Status:** Installed and checked by March 2026. Cable certification was outside the scope of the build.

## Objective

Build a centrally managed wired and wireless network from the ground up. Replace reliance on the ISP gateway's routing and wireless functions, establish structured cabling, and create a reliable physical base for future network and systems labs.

## Design and equipment

| Component | Role |
|---|---|
| AT&T BGW320 gateway | Fiber termination and IP passthrough |
| UniFi Dream Machine Pro | Primary routing, firewall, controller and device management |
| UniFi Switch Pro Max 16 PoE | Managed switching and PoE distribution (current core) |
| Two UniFi U7 Lite access points | Wired wireless access; placement designed for coverage |
| Two G6 Turret cameras | Wired PoE cameras managed through UniFi Protect |
| CAT6 and keystone terminations | Structured cabling to clients and network devices |

The initial network used a compact PoE switch before the later Pro Max upgrade. See [Project 03](../03-high-speed-networking/README.md). The original ISP gateway remains in the path; physical removal was researched but has not been completed.

## Installation

1. Modeled coverage with UniFi Design Center before committing to AP positions and cable routes.
2. Planned a central termination point for the gateway and switch.
3. Ran and terminated six client drops using CAT6, keystone jacks, and wall plates.
4. Added two wired AP runs and two PoE camera runs in the initial build, for ten runs total.
5. Adopted APs into UniFi Network and cameras into UniFi Protect.
6. Configured IP passthrough so the UDM Pro performs primary routing and policy enforcement.

### Reusing the coax openings

The original plan was to use existing coaxial cable as a guide for CAT6. On inspection, it was stapled to the framing and could not be used as a pull guide. I removed the obsolete drops and reused existing wall openings instead. This avoided unnecessary new penetrations and provided a cleaner permanent installation.

## October 2026 inventory

UniFi listed two U7 Lite access points, two G6 Turret cameras and one additional G6 Instant. The G6 Instant uses Wi-Fi, so the original 10 CAT6 runs still account for six client drops, two access points and two cameras.

## Validation

| Test | Recorded result |
|---|---|
| Six wired drops | Connectivity and negotiated link speed checked after termination |
| AP adoption | Both initial APs adopted; wireless coverage checked |
| Camera adoption | Initial camera live feeds verified in Protect |
| ISP routing | IP passthrough confirmed in original project; UDM received the WAN address |
| Device inventory | Initial devices visible in controller |

These are historical installation checks recorded in the original project, not fresh independent cable certification measurements. No claim is made about measured signal levels or cable test certification.

## Lessons learned

- Plan coverage and cable routes before installation, but inspect physical routing before assuming an existing cable can serve as a pull guide.
- A wired PoE backhaul simplifies device power and reduces wireless backhaul dependencies.
- Establish a physical baseline before changing VLAN, firewall or routing configuration.
- Separate an ISP passthrough configuration from a true gateway replacement; they are different projects.

## Evidence and next steps

Initial installation records are summarized above. A sanitized cable test report or annotated equipment photograph could strengthen the case study in the future. Location-specific layout and camera placement are intentionally omitted.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
