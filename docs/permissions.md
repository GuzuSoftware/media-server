# Storage access and permissions

Use distinct service identities. Jellyfin normally runs as the package-provided service user; qBittorrent should have a dedicated non-root account. Do not run both applications as the administrator.

## Recommended access model

| Area | Download service | Media operator | Jellyfin service |
| --- | --- | --- | --- |
| Download staging | Read/write | Read/write | No access required |
| Import staging | No access required | Read/write | No access required |
| Completed libraries | No access required | Read/write | Read-only by default |
| Completed libraries with deletion enabled | No access required | Read/write | Read/write only for selected libraries |

Use separate download and library groups; an operator may belong to both. For differing deletion policies, use a separate group or carefully scoped ACLs per library.

## Create groups and directories

Confirm the media filesystem is mounted first. The following commands illustrate a new ext4 deployment. Replace every placeholder with a confirmed local value, and check existing users/groups before creating them. `<OPERATOR>` is an existing trusted local account; `<QBIT_USER>` is a dedicated download account. Create that account as described in [qBittorrent](qbittorrent.md) before these commands.

```sh
getent group '<DOWNLOAD_GROUP>'
getent group '<LIBRARY_GROUP>'
```

If absent, create each distinct group. Add the operator and download service to the download group, and the operator to the library group:

```sh
sudo groupadd '<DOWNLOAD_GROUP>'
sudo groupadd '<LIBRARY_GROUP>'
sudo usermod -aG '<DOWNLOAD_GROUP>,<LIBRARY_GROUP>' '<OPERATOR>'
sudo usermod -aG '<DOWNLOAD_GROUP>' '<QBIT_USER>'
```

Create only confirmed new directories:

```sh
sudo install -d -o '<QBIT_USER>' -g '<DOWNLOAD_GROUP>' -m 2770 '<MEDIA_ROOT>/downloads'
sudo install -d -o '<QBIT_USER>' -g '<DOWNLOAD_GROUP>' -m 2770 '<MEDIA_ROOT>/downloads/incomplete' '<MEDIA_ROOT>/downloads/movies' '<MEDIA_ROOT>/downloads/series'
sudo install -d -o '<OPERATOR>' -g '<LIBRARY_GROUP>' -m 2700 '<MEDIA_ROOT>/import'
sudo install -d -o '<OPERATOR>' -g '<LIBRARY_GROUP>' -m 2750 '<MEDIA_ROOT>/movies' '<MEDIA_ROOT>/series'
```

Use the same library pattern for optional music. The mounted filesystem root and each ancestor must allow traversal by the appropriate accounts. Inspect with `namei -l`; on a new dedicated volume, choose scoped traversal permissions or ACLs rather than making the entire volume broadly writable. Verify that every required service account can traverse to its own directories. Once Jellyfin is installed, add its confirmed service user to the library group, then restart its service. The operator must start a new login session after group membership changes.

## Make permissions persistent

SetGID on directories makes newly created children inherit the directory group. For the download service set `UMask=0007` in its systemd service or drop-in. Normal application creation modes then allow group sharing while denying unrelated users. For operator-created library items, use directories with mode `2750` and regular media files with `0640` by default (or a suitable operator umask such as `0027`). A umask only removes permissions from the application's requested mode; it cannot force an application to grant a permission it never requested. A move within a filesystem may preserve the original file's owner, group and mode.

For every import, normalize the group, directory modes and file modes in the operator-owned import area before moving finished media into the library. Do not grant execution to ordinary video files. See [media management](media-management.md) for the import procedure.

## Alternative shared-payload models

The access table and provisioning commands above apply to separate-copy imports. Choose the alternative before creating directories. Do not mix the two group designs blindly.

### Client-managed relocation with read-only Jellyfin access

For a fresh, dedicated single-payload deployment, use a group dedicated to the selected shared libraries. The qBittorrent account owns the incomplete area and the completed library roots; Jellyfin is a member of the shared group, not the owner. The media operator can be a member for read-only inspection; administrative changes require a deliberately approved privileged operation. Do not grant the group write access by default.

After confirming the media mount, account names, directory absence and group availability, substitute placeholders in this fresh-install example. Do not apply it to existing active torrents or libraries without a separate migration plan.

```sh
sudo groupadd '<SHARED_LIBRARY_GROUP>'
sudo usermod -aG '<SHARED_LIBRARY_GROUP>' '<QBIT_USER>'
sudo usermod -aG '<SHARED_LIBRARY_GROUP>' '<OPERATOR>'
sudo install -d -o '<QBIT_USER>' -g '<SHARED_LIBRARY_GROUP>' -m 2700 '<MEDIA_ROOT>/downloads'
sudo install -d -o '<QBIT_USER>' -g '<SHARED_LIBRARY_GROUP>' -m 2700 '<MEDIA_ROOT>/downloads/incomplete'
sudo install -d -o '<QBIT_USER>' -g '<SHARED_LIBRARY_GROUP>' -m 2750 '<MEDIA_ROOT>/movies' '<MEDIA_ROOT>/series'
```

Add the actual Jellyfin account to the same group after installing Jellyfin and restart its service. Use this group instead of the separate-copy library group. Keep the staging parent private to qBittorrent; SetGID still makes new children inherit the group. Keep unclassified downloads in staging, not in a finished library.

Set the qBittorrent service's effective group to the selected shared group and use a drop-in or rendered example unit with this service creation mask:

```ini
[Service]
Group=<SHARED_LIBRARY_GROUP>
UMask=0027
```

A normal file creation request results in group-readable, non-group-writable files; a normal directory creation request results in group-readable/traversable, non-group-writable directories. A same-filesystem move preserves the original inode, group and mode, so a private staging parent and correct group/umask from the outset matter. Do not rely on destination SetGID to repair moved files. Some applications create more restrictive permissions explicitly; verify the actual results and use a narrowly scoped, reviewed correction if needed. If a whole incomplete root directory is moved rather than its children, verify traversal of the moved directory too.

Set the default save path to a private staging location for uncategorized downloads and configure category completed save paths to the intended finished libraries. Verify the incomplete directory and category behavior in qBittorrent; see [qBittorrent](qbittorrent.md) and [seeding](seeding.md).

Keep Jellyfin deletion and library-file writes disabled for active shared payloads. If the user needs independent operator write or Jellyfin deletion rights, design scoped ACLs or a separately approved writable group policy; read-only group access is no longer sufficient. Do not grant deletion of a still-required seed payload merely to enable library management.

### Hard links

Hard links share inode ownership, group, ACLs and modes; do not normalize the link as though it were a copy. Design a dedicated shared group or ACL that gives qBittorrent the required access, the linking identity the required source and destination permissions, and Jellyfin only the chosen access. Linux protected-hardlink rules may prevent a non-owner from linking a read-only source. Do not disable this protection. If a compatible permission design is not justified, choose independent copying instead.

Verify new file creation and both service identities against real sample files. See [seeding](seeding.md).

## Optional Jellyfin deletion

First confirm user intent and explain that deletion removes files from disk. For the selected library, allow the Jellyfin service account to write and traverse the parent directories (for example via a dedicated writable group, directories with `2770` and media files with `0660`). Ensure the operator's creation policy and imports retain that access. Jellyfin must also grant deletion in the selected user's application permissions. Filesystem access alone does not grant application-level permission, and application permission alone cannot override the filesystem.

Do not apply a recursive chmod or chown to an entire disk without inspecting existing files, other services, ACLs and symlinks. Scope any repair to the selected library and use a separate directory/file policy. Do not use world-writable permissions.

## Verify with actual identities

Inspect `id <SERVICE_USER>`, `namei -l '<LIBRARY_PATH>'`, `stat '<LIBRARY_PATH>'` and service settings with `systemctl show <SERVICE_UNIT> -p User -p Group -p UMask`. Use `sudo -u '<SERVICE_USER>' test -r '<SAMPLE_FILE>'` and `sudo -u '<SERVICE_USER>' test -w '<PARENT_DIRECTORY>'`; inspect the exit status. Test nested newly created directories and a disposable media file through the actual applications, including denied deletion when disabled.

References: [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html), [Jellyfin users](https://jellyfin.org/docs/general/server/users/adding-managing-users/).
