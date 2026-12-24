# Project 05 — Self-Hosted Applications, DNS and Reverse Proxy

**Status:** Seven applications running on December 23, 2026. Workflow and recovery tests remain open.

## Objective

Operate practical self-hosted services, reduce scattered administration, and build experience with containerized applications, service dependencies, DNS, TLS, persistent storage and operational troubleshooting.

## Current confirmed applications

| Service | Technical purpose | Containers |
|---|---|---:|
| Plex | Media application and library metadata | 1 |
| Immich | Photo management, database/cache and ML services | 4 |
| Vaultwarden | Credential-management application and PostgreSQL backend | 2 |
| Pi-hole | Network DNS and filtering | 1 |
| Nginx Proxy Manager | Reverse-proxy routing and TLS | 1 |
| Tailscale | Remote private network access | 1 |
| Uptime Kuma | Infrastructure and application monitoring | 1 |
| **Total** | **Seven applications** | **11** |

All 11 containers reported healthy after the December 23 managed-app migration. A container health check alone is not an end-to-end test of every user workflow. Older Homepage and Actual Budget datasets were observed, but those apps were not present in the latest confirmed running stack; they are not represented here as running services.

## Implementation

- Separated bulk content from application configs and databases.
- Used TrueNAS-managed container deployments and host-path datasets where applicable.
- Set up Pi-hole for internal DNS and filtering. Local hostname records resolve to the NAS, with Nginx Proxy Manager routing requests to application backends.
- Used an internal DNS design rather than assuming every internal service name is published in public DNS.
- Recorded dependencies and health before maintenance and restored them after the storage change.
- Backed up database-backed services before migrating managed storage and kept existing host-path datasets until a separate migration is verified.

```mermaid
flowchart LR
    C["Authorized internal client"] --> D["Internal DNS resolver"]
    D --> N["Private service name"]
    C -->|"TLS request with service hostname"| R["Reverse proxy"]
    R --> B["Application backend"]
    B --> S["Persistent dataset or database"]
```

## Investigating an HTTPS monitor and internal DNS

An internal application hostname resolved using Pi-hole but not with the NAS's public DNS resolver. This created a plausible resolver mismatch for the monitoring container, even though the application was running. The HTTPS monitor was paused pending container-level DNS and certificate/route verification rather than changing the entire NAS's DNS configuration.

This is an example of split-horizon DNS and dependency-aware troubleshooting. The issue is not recorded as fixed. It is worth separating name resolution, TCP reachability, TLS certificate validation, and proxy upstream response into individual tests. Making a host depend exclusively on its own DNS container can also create startup dependencies.

## Reading container and proxy status

The December shell inventory showed healthy long-running services alongside initialization and upgrade jobs that exited with code zero. I check the job’s intended lifecycle before treating an exit as a crash. A one-time task can finish successfully. A persistent service that keeps exiting needs a log and restart-history review even if the last exit code was zero.

I compared each published host binding with its destination inside the container. Two containers can listen on the same internal port. The potential conflict with the NAS web interface is at the host address, protocol and port. Checking the host side of the mapping explained how the services could coexist.

The proxy dashboard still listed a legacy budget application mapping with no active backend. A status indicator can describe the mapping while the application is unavailable. I count a service as usable only after checking its upstream and completing a client request through the expected route.

## Validation checklist

| Check | Status |
|---|---|
| Running container count and health | 11/11 healthy on December 23, 2026 |
| Managed app storage active on NVMe | Verified |
| Bulk data preserved on HDD | Existing data retained; no bulk migration attempted |
| Internal application DNS records using Pi-hole | Demonstrated |
| Full internal HTTPS monitor path | Pending |
| Individual application data integrity and workflows | Spot checks/restore verification outstanding |
| Reverse-proxy inventory and exposed access review | Ongoing |

Credential data, DNS zones, hostnames, certificate details, actual port mappings and reverse-proxy configuration exports are intentionally omitted.

## Lessons learned

Container health, network reachability, DNS and application-level health are different layers. Record each separately. Verify persistence and backups before moving software that holds important data.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
