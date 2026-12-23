# Media Server

A technical knowledge base for building, configuring, securing and maintaining a personal self-hosted media server using Ubuntu Server LTS, Jellyfin, qBittorrent, systemd and dedicated media storage.

![System architecture: controlled local and optional remote access, separate services and storage](diagrams/architecture.svg)

## Choose your approach

**Manual installation:** follow the [ordered installation workflow](ai/installation-workflow.md), adapting each step to your hardware and requirements.

**AI-assisted installation:** share this repository with your preferred assistant and use the [installation prompt](ai/installation-prompt.md). Ask it to follow [AGENTS.md](AGENTS.md), discover your requirements and guide you in your preferred language.

This is a read-only technical reference, not an unattended installer or a place to store personal deployment data. Your configuration, credentials, backups and recovery records remain in your own private environment. Confirm all placeholder values and software-version compatibility before applying commands.

### Advanced remote access — secure hybrid setup

Already running locally? [Add remote access one route at a time](docs/hybrid-access.md). Use OpenSSH over Tailscale, protect qBittorrent with Cloudflare Access and choose VPN or HTTPS for Jellyfin playback. The guide includes firewall examples, external network tests and recovery after a router change. LAN-only remains the default.

![Hybrid access routes for administration and media playback](diagrams/hybrid-access.svg)

## What your media server can look like

Jellyfin provides a graphical media library for browsing movies and TV shows, with cover artwork, search, filters, favorites and collections.

### Browse your media library

![Jellyfin movie library with illustrative demo posters](screenshots/jellyfin-movies-showcase.webp)

### Explore movie details

Individual media pages can display descriptions, genres, artwork and selectable audio and subtitle tracks.

![Jellyfin movie detail page with illustrative demo metadata](screenshots/jellyfin-item-details-showcase.webp)

### Discover cast and related titles

Cast and crew information and related-title recommendations help you explore your library.

![Jellyfin cast and crew and related-title recommendations with illustrative demo content](screenshots/jellyfin-cast-and-recommendations-showcase.webp)

### Manage your media server

A separate web-based administration interface allows you to manage media libraries, scan for new content, configure display and metadata preferences, and manage users and playback settings.

![Jellyfin administration: movie and television library management](screenshots/jellyfin-admin-libraries-overview.webp)

![Jellyfin administration: library display settings](screenshots/jellyfin-admin-display-settings.webp)

*The examples above are AI-edited illustrations based on Jellyfin interfaces with fictional demonstration media and metadata. They are not unmodified screenshots, bundled media or installation steps. The actual appearance depends on the client, Jellyfin version, theme and available metadata.*

## Installation guides

| Guide | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, access profiles and data flow |
| [Hardware requirements](docs/hardware-requirements.md) | Select and inspect the server |
| [Operating system](docs/operating-system.md) | Prepare Ubuntu Server and administration |
| [Storage](docs/storage.md) | Mount and protect the media volume |
| [Permissions](docs/permissions.md) | Separate identities, group access and persistent inheritance |
| [qBittorrent](docs/qbittorrent.md) | Headless download service and categories |
| [Jellyfin](docs/jellyfin.md) | Media libraries, playback and user access |
| [Metadata and identification](docs/metadata.md) | Recognize movies and multi-season shows without breaking torrent paths |
| [Media management](docs/media-management.md) | Import, naming, seeding and library organization |
| [Seeding and tracker requirements](docs/seeding.md) | Keep torrents available after import or relocation; verify actual uploads |
| [Networking](docs/networking.md) | Local access and firewall |
| [Remote access](docs/remote-access.md) | VPN, authenticated tunnel and optional HTTPS media proxy |
| [Security](docs/security.md) | Authentication, privileges and privacy |
| [Verification](docs/verification.md) | Check the user's installed system |
| [Backup and recovery](docs/backup-and-recovery.md) | Protect and restore data and settings |
| [Maintenance](docs/maintenance.md) | Updates and regular operation |
| [Troubleshooting](docs/troubleshooting.md) | Diagnose common symptoms safely |
| [References](docs/references.md) | Upstream technical documentation |

## How media reaches your clients

![Media workflow from authorized downloads through seeding and independent library import to playback](diagrams/media-workflow.svg)

Seeding can continue independently of library playback. With client-managed relocation, qBittorrent and Jellyfin can use one completed payload without a second copy. Prefer metadata identification over physical file renaming. Choose a [storage and seeding model](docs/seeding.md) and verify the actual tracker requirements before removing the original payload.

![Three ways to preserve seeding during library organization](diagrams/seeding-models.svg)

![Single-payload workflow with qBittorrent-managed relocation and Jellyfin metadata identification](diagrams/managed-relocation.svg)

## AI-assisted setup

![AI installation workflow: discovery, inspection, planning, approval, execution, verification and private handover](diagrams/ai-installation.svg)

| AI resource | Purpose |
| --- | --- |
| [Agent instructions](AGENTS.md) | Behavior, safety and deployment boundaries |
| [Installation prompt](ai/installation-prompt.md) | Start a conversation with an assistant |
| [Requirements discovery](ai/requirements-discovery.md) | Gather only the information relevant to the deployment |
| [Configuration decisions](ai/configuration-decisions.md) | Choose storage, access and permission profiles |
| [Installation workflow](ai/installation-workflow.md) | Ordered implementation and local handover |

## Configuration examples

| Template | Purpose |
| --- | --- |
| [Server profile](templates/server-profile.example.yaml) | A private local record of confirmed settings |
| [fstab](templates/fstab.example) | Dedicated ext4 media mount |
| [qBittorrent systemd unit](templates/qbittorrent.service.example) | Service identity and mount guard |
| [Cloudflare tunnel](templates/cloudflared.example.yml) | Optional protected administrative origin |

These are examples, not ready-to-deploy configurations. Replace every placeholder in a private local copy and review it against your environment. Do not copy real values back to the repository.

## More architecture diagrams

- [Network access profiles](diagrams/network-access.svg)
- [Storage and permissions](diagrams/storage-architecture.svg)

## Scope and license

The reference describes native Ubuntu services; it is not a Docker or NAS distribution guide. It does not redistribute software packages or media. Consult upstream documentation for version-specific or hardware-specific behavior. Use only content you are authorized to store and distribute.

The original materials are free for non-commercial use under the [license](LICENSE). No source attribution is required. Third-party software, services and materials retain their own licenses and terms.

## Support this project

If this guide helped you successfully set up your media server, consider giving this repository a star on GitHub. Your feedback helps us understand whether the documentation is useful and helps others discover it. Thank you for your support!

Starring is entirely optional and is not a condition of using the guide.

## Community discussions

Visit [GitHub Discussions](https://github.com/GuzuSoftware/media-server/discussions) to share successful installations, ask questions, exchange practical advice or suggest improvements to the documentation.

If you have completed a setup, consider sharing your general hardware specifications, operating system, chosen installation and access profiles, and AI-assisted installation experience in **Successful Installations**. Share only information you are comfortable making public.

Discussions are community-driven. Individual technical support and response times are not guaranteed. Please use English where possible, respect other participants, and never publish credentials, private network details, domains used by your server, tracker passkeys, private configuration files, unredacted logs or other identifying deployment data. Do not share unauthorized media or links to unauthorized copies.

Participation is entirely optional and is not required to use this guide.
