# Routine maintenance

## Regular checks

- Confirm the media mount, free space on system and media volumes, disk health indicators, service status and backup completion.
- Review Jellyfin transcoding cache growth and qBittorrent incomplete or stalled downloads. Check retained seed payloads, actual upload activity, tracker credit and share limits before removing completed tasks. Review disk usage separately for copied and hard-linked imports.
- Check download and library paths after changing categories, storage or service identities.
- Verify that new media has the intended group and access permissions. Test deletion only on disposable items.
- Review authorized users, VPN devices, external access policies and unexpected login failures.
- Check the operating system and application security updates; read release notes before upgrades that may migrate data.

Useful local read-only checks:

```sh
df -h
findmnt --mountpoint '<MEDIA_ROOT>'
systemctl is-active '<QBIT_SERVICE_UNIT>' '<JELLYFIN_UNIT>'
systemctl --failed
sudo ss -lntup
sudo apt update
apt list --upgradable
```

The package index refresh requires network access. Other commands may reveal private configuration; do not publish their raw output.

## Update safely

Make a verified configuration backup before significant upgrades. Stop active transfers or schedule downtime when appropriate. Review the actual upgrade plan, update only through trusted sources, and verify service startup, mount dependencies, playback and authentication afterward. Do not downgrade migrated application databases without a compatible backup. Keep rollback steps and recovery records current.

## Storage changes

Treat a replacement disk, new mount path or migration as a separate planned operation. Stop dependent services, verify source and destination, preserve permissions and validate copied data before removing the source. Update paths in every affected service. Never unplug an active mounted disk as a routine test.

See [backup and recovery](backup-and-recovery.md) and [verification](verification.md).
