# Project 10 — Troubleshooting and Incident Notes

**Status:** The table records the last observed outcome for each incident.

## Approach

I treat troubleshooting as a structured process: reproduce the symptom, identify the affected layer, gather a baseline, change the smallest necessary variable, validate the result and record unresolved questions. These are home-lab cases, not professional service-desk incident claims.

| Incident | Diagnostic path | Outcome |
|---|---|---|
| Coax path could not be used to pull CAT6 | Physical inspection revealed cable stapled to framing | Reused existing wall openings and installed structured drops (resolved) |
| NAS unavailable after maintenance | Cable/carrier → interface → bridge → app startup | Correct DAC port restored 10GbE; apps recovered with restart (resolved) |
| Core switch monitor down while controller showed device online | Host-level ping, route inspection, inter-network firewall, policy order | Scoped ICMP exception restored monitor (resolved) |
| Legacy budget route still listed | Compared the proxy entry with running services | No active backend. Route status alone did not establish availability. |
| Internal app HTTPS monitor failed | Compared internal vs public DNS lookup, considered proxy and TLS path separately | Internal resolver difference identified; monitor paused (pending) |
| ntfy message not appearing on phone | Tested outbound HTTP and confirmed server acceptance | Mobile delivery not verified (pending) |
| First replication showed pending and target was absent | Checked eligible source snapshot and task behavior | Matching snapshot/first replication successful; destination and restore validation pending |
| USB UPS initially undetected | Service/device inspection and reboot | Detection restored; shutdown behavior needs controlled validation |
| Automatic UPS shutdown not triggering at configured delay | Inspected NUT event configuration and missing command handler | Root-cause investigation recorded; later successful shutdown not established |
| IoT thermostat discovery/connectivity between networks | Reviewed VLAN isolation and multicast discovery (mDNS/Bonjour) | Historical issue documented; final validation not available |
| Tailscale exit-node control unavailable in app UI | Checked running application and CLI advertisement | Remote overlay access and exit-node use reported working; ACL/persistence audit pending |

Each case helps distinguish connectivity, application health, data integrity and operational recovery. Refer to the individual [project pages](../../README.md#all-ten-projects) for full context.

## Reusable incident record

- Date / scope
- Symptom and expected behavior
- Relevant baseline and recent change
- Evidence by network/application/storage layer
- Minimal corrective action
- Validation and remaining risk
- Lessons for a future change window

Do not publish raw logs or screenshots with live identifiers, session information, access keys, residential layout or private records.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
