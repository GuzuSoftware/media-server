# Reference architecture

A reference model for a personal media server. Adapt components and access profiles to your environment.

## System boundaries

![System architecture](../diagrams/architecture.svg)

```mermaid
flowchart TB
    U["User devices"]
    A["Authorized administrator"]
    P["Authorized torrent peers"]
    LAN["Trusted local network"]
    VPN["Optional private VPN"]
    EDGE["Optional authenticated HTTPS gateway"]
    subgraph HOST["Ubuntu Server LTS"]
      J["Jellyfin / media delivery"]
      Q["qBittorrent / download management"]
      SYS["systemd / service lifecycle"]
      M["Verified media mount"]
      D["Download staging"]
      L["Media libraries"]
      SYS --> J
      SYS --> Q
      Q --> D
      D -->|"Independent copy (default)"| L
      L -->|"Read; deletion only if authorized"| J
      M --- D
      M --- L
    end
    U --> LAN
    A --> LAN
    U --> VPN
    A --> VPN
    A --> EDGE
    LAN --> J
    LAN --> Q
    Q <-->|"BitTorrent payload, including seeding"| P
    VPN --> J
    VPN --> Q
    EDGE -->|"Protected admin route"| Q
```

Arrows show logical access or data flow, not an instruction to expose ports. LAN-only is the default. Remote media delivery is a distinct optional profile and must comply with provider terms; the administrative HTTPS gateway is not a blanket recommendation for video streaming.

## Storage and media lifecycle

![Media lifecycle](../diagrams/media-workflow.svg)

![Storage and permission boundaries](../diagrams/storage-architecture.svg)

```mermaid
flowchart LR
    T["Authorized torrent input"] --> Q["qBittorrent"]
    Q --> S["Completed seed payload on media volume"]
    S -->|"Read original payload"| Q
    Q -->|"Continue seeding"| PEER["Authorized peers"]
    Q -.->|"Tracker announces"| TR["Tracker records seed credit"]
    S --> V["Verify download and category"]
    V --> R["Copy and organize (default)"]
    R --> F["Canonical movie or series library"]
    F --> J["Jellyfin scan"]
    J --> P["Client playback"]
    F --> B["Independent backup"]
```

Staging and library directories should be on the verified media volume. [Seeding and tracker requirements](seeding.md) describes the default copy model and optional client-managed relocation or hard links. The original seed data and task are retained until applicable tracker obligations are confirmed.

![Seeding and library access models](../diagrams/seeding-models.svg)

 Direct category destinations may be chosen when supported and tested; incomplete downloads must not be scanned as finished media. Do not manually move active torrent data without coordinating qBittorrent's storage location. Redundancy is not a backup.

## Single-payload alternative

![Client-managed relocation and metadata identification](../diagrams/managed-relocation.svg)

qBittorrent can move the finished data from the incomplete directory to its final library destination, updating its own mapping. Jellyfin reads that same payload and identifies display metadata without physically renaming it. Use [seeding](seeding.md) for the required permission and retention checks and [metadata](metadata.md) for identification and season layout correction.

## AI installation workflow

![AI-assisted installation](../diagrams/ai-installation.svg)

```mermaid
flowchart TD
    A["Discover user requirements"] --> B["Read-only environment inspection"]
    B --> C["Select deployment profile"]
    C --> D["Plan with risks and rollback"]
    D --> E{"Owner approves?"}
    E -->|No| C
    E -->|Yes| F["Apply one verified step at a time"]
    F --> G{"Expected result?"}
    G -->|No| H["Stop and diagnose safely"]
    H --> D
    G -->|Yes| I["Acceptance and negative tests"]
    I --> K{"Required tests pass?"}
    K -->|No| H
    K -->|Yes| L["Local recovery record and handover"]
```

The assistant must not confuse a successful static check with a successful runtime test.

## Access profiles

![Network access profiles](../diagrams/network-access.svg)

| Profile | Media delivery | Administration |
| --- | --- | --- |
| LAN-only (default) | Local clients | Authorized LAN clients |
| Private VPN | Authorized VPN clients | Authorized VPN clients |
| Authenticated HTTPS administration | Separate approved media route or local/VPN media | Authenticated gateway plus native login |
| HTTPS media reverse proxy | Explicit opt-in; reviewed provider terms and TLS | Never publish qBittorrent without an additional access control layer |

All deployment-specific values remain local. The design diagrams are deliberately free of real network coordinates, accounts and identifiers.
