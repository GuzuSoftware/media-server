# Backup and disaster recovery

A mirrored disk helps availability but does not restore accidentally deleted or corrupted files. Keep independent, versioned backups appropriate to the user's data value and acceptable recovery time.

## What to preserve

| Component | Backup scope |
| --- | --- |
| Media | Selected irreplaceable files and library hierarchy |
| Jellyfin | Database, configuration, metadata and user settings using a supported backup procedure |
| qBittorrent | Actual application profile, configuration, torrent metadata, resume state and required retained seed payload |
| Linux | Mount configuration, custom service units/drop-ins, users/groups, package versions and firewall configuration |
| Remote access | Private DNS, access-policy and connector configuration; secret material stored securely |
| Recovery record | Host and storage identifiers, configuration choices, tested restore sequence and secret-store references |

Discover actual application state locations from the running services rather than relying on a guessed path. A package deployment and a custom profile may use different directories.

Use the [Jellyfin backup and restore guide](https://jellyfin.org/docs/general/administration/backup-and-restore/) for the installed version. Where built-in backups are supported, verify their scope; otherwise stop the service before copying live database files. For qBittorrent, stop the service gracefully before copying profile and resume data. Retain ownership, modes and timestamps. Protect torrent metadata and resume backups because private tracker passkeys may be embedded. Preserve required hard-link topology when backing up and restoring a hard-link model, or budget space for independent copies. Do not back up incomplete temporary files unless necessary for recovery.

Store backups on a separate protected destination. Encrypt sensitive configuration backups and keep recovery keys separately. Verify that archives can be read and restored, not just that a scheduled job reports success.

## Recovery sequence

1. Confirm backups and the intended target host and disks. Do not format a surviving media drive.
2. Install a supported OS and compatible application versions. Recreate required local identities, groups and mount configuration; confirm numeric ownership if recovering a previous disk.
3. Mount and verify the media filesystem before enabling dependent services.
4. Restore application state with the services stopped, following version-compatible upstream procedures. Correct only the relevant ownership and access permissions.
5. Restore local networking and firewall configuration carefully; do not activate external routes prematurely.
6. Start services one at a time. Confirm media locations, torrent resume paths, user access and playback. Check sample restore integrity and [seeding continuity](seeding.md) before relying on resumed torrent tasks.
7. Restore optional remote access last and verify denied and authorized access before leaving it enabled.

Test recovery using disposable files or a separate environment where possible. Do not overwrite a working production database just to demonstrate a restore.

## Private recovery record

Record the confirmed OS and package versions, physical disks and identifiers, mounts, service identities, unit names, application paths, access profile, domains, local addresses, ports, authorization policies, backup destination and recovery steps. Keep passwords and tokens in a protected local secret store and record references rather than plaintext copies. Never commit this record or backups to the reference repository.
