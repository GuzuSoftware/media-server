# Troubleshooting

Start with read-only checks. Identify the affected layer before changing settings. Keep the original configuration and redact private identifiers, credentials, query strings and logs before sharing diagnostic information.

| Symptom | First checks |
| --- | --- |
| Media disk missing or system disk filling | Exact mount point, filesystem UUID, free space, download path and service dependencies. Stop affected writers if the wrong volume is used. |
| qBittorrent not reachable | Process and unit status, actual listening address/port, firewall and network path. |
| qBittorrent files saved in an unexpected folder | Actual torrent save path, management mode, category settings, incomplete path and disk mount. |
| Seeding stopped after file movement | Check the actual save path and mapped payload filenames, file permissions, completion, upload counters, share limits and tracker status. Preserve the task; use supported relocation and a scoped recheck. See [seeding](seeding.md). |
| Jellyfin library empty | Library type and folder, mount presence, parent traversal and service-account read rights, scan status and naming. |
| New media cannot be deleted | Application user deletion permission, parent-directory write/traverse rights, group inheritance, actual new file creation modes and import process. |
| Disk space not released after deletion | Open deleted files, hard links, snapshots, trash and torrent payload copies. |
| Wrong movie/show title or separate season entries | Check library type, metadata language, Identify, provider ID and episode ordering. Do not physically rename actively seeded files outside the torrent client. See [metadata](metadata.md). |
| Unexpected transcoding or buffering | Client compatibility, actual playback information, bandwidth, subtitles, CPU/GPU usage and cache free space. |
| Remote login returns Unauthorized | Determine whether the gateway or origin returned the error; inspect a sanitized first navigation and native login. See [remote access](remote-access.md). |
| Service does not start after reboot | Mount availability, unit dependencies, actual service identity, version compatibility and local journal. |

## Diagnostic commands

```sh
findmnt --mountpoint '<MEDIA_ROOT>'
df -h
systemctl --failed
systemctl status '<SERVICE_UNIT>' --no-pager
systemctl show '<SERVICE_UNIT>' -p User -p Group -p UMask
namei -l '<AFFECTED_PATH>'
sudo ss -lntup
sudo journalctl -u '<SERVICE_UNIT>' -n 50 --no-pager
```

Read journals locally; initial administrator passwords, paths, usernames or other private information may appear. If diagnosing unreleased space, `sudo lsof +L1` (when installed) can identify deleted files still held open. Do not kill processes blindly; first determine ownership and consequences.

Use `sudo -u '<SERVICE_USER>' test -r '<FILE>'` for read rights and `sudo -u '<SERVICE_USER>' test -w '<PARENT_DIRECTORY>'` for directory write rights. Inspect exit status and traversal permissions. On Linux, removing a directory entry primarily depends on its parent directory's permissions, not just the file's write bit. Application restrictions, ACLs, sticky bits and filesystem conditions can impose additional constraints.

Do not use recursive world-writable permissions, disable security controls, delete a database or format a disk as a generic troubleshooting step. Restore the smallest affected configuration, verify real behavior and retain a local recovery record.
