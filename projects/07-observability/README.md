# Project 07 — Infrastructure Monitoring and Alerting

**Status:** Monitoring deployed. Phone delivery and some HTTPS checks remain open.

## Objective

Detect outages from service and network checks instead of discovering problems when a user reports them. Develop a repeatable workflow for availability monitoring, alert troubleshooting and fault isolation.

## Implementation

- Deployed Uptime Kuma as a TrueNAS application.
- Configured 15 initial network and service monitors using available reachability and application-level checks.
- Compared monitor states with independent host tests and UniFi device status.
- Identified an inter-network ICMP restriction blocking the core switch monitor.
- Applied a narrow rule and corrected policy precedence, restoring that monitor without broadly permitting management traffic.
- Diagnosed a DNS resolver mismatch affecting an internal application HTTPS monitor and paused it pending further work.

## Evidence

At the initial setup checkpoint, 12 of 15 monitors were working while three required investigation. The switch check recovered afterward. These observations are not a current 15/15 uptime claim. Notification testing reached the hosted ntfy endpoint with HTTP 200 from the NAS, but no message appeared on the phone at the time of testing. Server acceptance is not proof of push delivery.

| Monitoring area | Validation |
|---|---|
| Monitoring service | Running and container healthy December 23, 2026 |
| Core switch ICMP reachability | Recovered after scoped firewall exception |
| Internal app HTTPS resolver path | Deferred troubleshooting |
| Certificate-monitor resolution | Unconfirmed |
| Hosted notification endpoint | HTTP request accepted |
| Mobile notification delivery | Not verified |
| Off-host availability monitoring | Future work |

## Lessons learned

- Use a different source to confirm a monitor failure before assuming a device is down.
- Review policy order and DNS resolver context rather than removing security rules or making unnecessary global changes.
- Treat alert delivery as an end-to-end workflow: trigger, transport, subscriber and visible notification.
- A monitoring system running on the protected host cannot reliably report a complete host outage.

## Next steps

Review monitor inventory after migration, verify persistent data, resolve HTTPS/DNS checks, establish authenticated alert delivery, and eventually move critical reachability monitoring to an independent low-power node. No monitoring host or SIEM deployment is claimed until implemented.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
