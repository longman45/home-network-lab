# Network Architecture

**Public, sanitized view.** This diagram documents the actual roles and verified physical links, with logical security boundaries rather than live addressing or locations.

## Physical topology and services

```mermaid
flowchart TB
    Internet["Fiber ISP<br/>1 Gb/s subscribed service"] --> ONT["ISP gateway<br/>IP passthrough"]
    ONT -->|"Ethernet WAN"| Router["UniFi gateway<br/>Routing, DHCP and firewall"]
    Router <-->|"10 Gb/s LAN uplink"| Switch["Layer 2 PoE switch<br/>STP enabled"]
    Switch -->|"CAT6 / PoE"| APs["Wired APs"]
    APs -->|Wireless| Camera["Additional wireless camera"]
    Switch -->|"CAT6"| Endpoints["Wired endpoints"]
    Switch -->|"CAT6 / PoE"| Cameras["Two wired cameras"]
    Switch <-->|"10 Gb/s DAC"| NIC["Intel 10GbE adapter"]
    NIC --> Bridge["Linux bridge"]
    Bridge --> Host["TrueNAS host"]
    Host --> Apps["Self-hosted application stack"]
    Host --> Data["HDD RAIDZ2 data pool"]
    Host --> Active["NVMe managed app pool"]
    Active -.->|"Snapshots / local replication"| Data
    Remote["Authorized remote client"] -->|"Tailscale overlay"| Apps
```

## Logical segmentation (conceptual policy model)

```mermaid
flowchart LR
    subgraph Internal["Role-based LAN segments"]
        MGMT["Management"]
        TRUST["Trusted clients / NAS"]
        IOT["IoT"]
        CAM["Cameras"]
        GUEST["Guest"]
    end
    TRUST -->|"Approved administration / services"| Policy["Gateway policy"]
    IOT -->|"Required paths only"| Policy
    CAM -->|"Required paths only"| Policy
    GUEST -->|"Internet intended"| Policy
    MGMT --> Policy
    Policy --> WAN["Internet"]
    Policy -.->|"Monitoring exception"| MGMT
```

Role definitions and restrictions are described in [Project 02](../projects/02-network-segmentation/README.md). The diagram is a simplified design representation, not a complete or independently validated firewall rule matrix. Same-segment traffic normally stays at Layer 2. The present NAS placement is on Trusted, and the dedicated NAS VLAN remains configured.

## Service dependency view

```mermaid
flowchart LR
    C["Authorized client"] --> D["Internal DNS"]
    C --> P["Reverse proxy"]
    D -.->|"Private name lookup result"| C
    P --> Apps["Application backends"]
    Apps --> DB["Persistent configs / databases"]
    Apps --> Bulk["Bulk data where needed"]
    Monitor["Availability monitor"] --> Apps
    Monitor --> NET["Network devices"]
    Monitor -.->|"End-to-end push pending"| Notifications["Notification delivery"]
```

Diagrams omit actual addresses, VLAN numbers, camera locations, port maps, hostnames, identifiers, credentials and other private network data.
