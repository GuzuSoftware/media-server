# Installation workflow for humans and AI assistants

The reference uses native Linux services. For an existing installation, do not repeat provisioning steps blindly; inspect the actual state and adapt only the necessary steps.

## Ordered procedure

1. Read [AGENTS.md](../AGENTS.md), gather [requirements](requirements-discovery.md) and select the [configuration decisions](configuration-decisions.md). Obtain approval for the plan.
2. Prepare or inspect [Ubuntu](../docs/operating-system.md), establish safe administration, and plan [local networking](../docs/networking.md) before starting application listeners.
3. Identify and mount [media storage](../docs/storage.md). Verify the filesystem identity and mount before proceeding.
4. Install the qBittorrent package and prepare its dedicated service identity using the first section of [qBittorrent](../docs/qbittorrent.md), without starting a download service yet.
5. Apply [permissions](../docs/permissions.md) and create the selected directories. Confirm the operator's new login session and real directory access.
6. Continue qBittorrent first-run setup, authentication and persistent service configuration. Confirm the actual download paths, group and creation mask.
7. Install and configure [Jellyfin](../docs/jellyfin.md), set the mount dependency and scoped library permissions, and add finished libraries. Configure [metadata providers and identification](../docs/metadata.md) without physical renaming of any shared active torrent payload.
8. Test the [media workflow](../docs/media-management.md) with authorized disposable content. Verify recognition and client playback, and verify [seeding continuity](../docs/seeding.md) against the selected storage model and tracker obligations.
9. Only if explicitly selected, configure [remote access](../docs/remote-access.md) after authentication and origin restrictions are ready. For a hybrid deployment, follow the [staged guide](../docs/hybrid-access.md) and verify each route separately before moving on.
10. Complete applicable [verification checks](../docs/verification.md), establish [backup and recovery](../docs/backup-and-recovery.md), and explain [maintenance](../docs/maintenance.md).

For beginners, present one command or interface action at a time; wait for its result. Do not send a long shell script that combines disk changes, network changes and installation. Explain whether a command is read-only, needs approval or can affect data.

## Local handover

Provide the user with a recovery record in their preferred language, including confirmed settings, deployment-specific paths, software versions and restoration instructions. Record secret-store references, not passwords or tokens in the document. A failed or untested check must not be described as successful. The public reference is read-only; the installation record belongs in the user's private environment.
