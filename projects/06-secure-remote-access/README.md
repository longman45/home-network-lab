# Project 06 — Remote Access with Tailscale

**Status:** Remote access and exit-node operation tested in October 2026. Access rules and persistence need review.

## Objective

Access services remotely without relying on direct public administrative exposure, and learn overlay networking, routing, device authorization and troubleshooting.

## Design

Tailscale runs as an application on TrueNAS. Authorized remote devices connect to the same private overlay network. The NAS can be used as an exit node for an approved client when home connectivity is available. Exit-node Internet routing and access to private LAN subnets are distinct capabilities; subnet routing is not assumed configured.

```mermaid
flowchart LR
    REM["Authorized remote client"] <-->|"Encrypted overlay"| NAS["Tailscale on NAS"]
    NAS --> WAN["Home internet egress<br/>if exit node selected"]
    NAS --> SV["Permitted local services"]
```

## Implementation and troubleshooting

The NAS was already running Tailscale, but accessing the LAN address from a remote network did not initially work. Connecting via the overlay address succeeded. The application UI did not expose the needed exit-node control, so I identified the running container from the TrueNAS shell and enabled exit-node advertisement through its Tailscale CLI. The exit-node feature was then approved/tested for remote access.

A remote streaming-device scenario provided a practical test case. The recorded conversation confirms the configuration worked. The present application's container health is confirmed, but persistence through future upgrades and current access-control rules should be tested explicitly.

## What I learned

- Resolve whether a client is using an overlay address, a subnet route, or an Internet exit route before diagnosing connectivity.
- Container configuration, node advertisement and account-level approval are separate stages.
- A home exit node depends on the home server and Internet connection being available.
- Restrict permissions to the services and devices required. Do not publish node identities, overlay addresses, keys, ACL exports or account details.

## Next validation

Review device authorization and least-privilege rules, confirm remote access after upgrades, and verify intended subnet-exposure boundaries. No direct exposure of NAS administration is required for the portfolio demonstration.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
