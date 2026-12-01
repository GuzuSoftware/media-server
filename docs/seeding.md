# Seeding, relocation and tracker requirements

A torrent consists of metadata and actual payload bytes. Retaining a .torrent file or resume-state file alone cannot seed a download. qBittorrent must retain the torrent task, know the actual storage location and be able to read the unchanged payload, including any required companion files.

Use only content you are authorized to distribute. A private tracker's hit-and-run (H&R) policy may require a minimum seed time, a minimum upload ratio, or other conditions. The policy and tracker accounting are authoritative; there is no universal threshold. A local ratio or a Seeding label does not guarantee tracker credit.

![Seeding and library access models](../diagrams/seeding-models.svg)

## Select a storage model before downloading

For a space-efficient single-payload installation, use client-managed relocation when the existing torrent names and layout are compatible with Jellyfin. Independent copying is the isolation-first default; it is not required for continued seeding. Review [metadata identification](metadata.md) before considering any physical rename.

| Model | qBittorrent data | Jellyfin data | Consequences |
| --- | --- | --- | --- |
| Separate import (default) | Original payload stays in the managed download directory | Independent copy, organized and renamed by the operator | Simple least-privilege separation; additional disk space while both copies exist |
| Client-managed relocation | qBittorrent moves the complete torrent to a confirmed final location and updates its own paths | Same payload, exposed to the chosen library | One payload; qBittorrent needs appropriate write and traversal rights at the destination; deletion must be coordinated |
| Hard links (advanced) | Original names and paths stay unchanged | Additional directory entries for the same file in the finished library | One payload on a compatible filesystem; inode permissions and content are shared |

Do not move or rename active torrent files with a shell or file manager behind qBittorrent's back. Correcting a Jellyfin display title or refreshing application-managed metadata is not the same as renaming a file. Moving a metadata file does not update the payload location. A category label alone is not evidence that a relocation occurred.

### Separate import

Follow [media management](media-management.md). Copy the completed payload to a new operator-owned import directory; organize and normalize the copy independently. Leave the original data and task in place while seeding is required. Check available disk space and retain companion files in the original torrent structure. Only remove the original through qBittorrent once the applicable retention obligation has been confirmed on the tracker. If the task is removed without deleting its data, that orphaned payload may still occupy storage.

### Client-managed relocation

![Managed relocation and metadata identification](../diagrams/managed-relocation.svg)

For a new installation, first select the shared-payload access model and its matching service group and creation mask. Configure a separate incomplete-download location under the verified media mount, then choose the final category save paths in the completed Movies and Shows libraries. Confirm automatic torrent management and relocation settings in the installed qBittorrent version, and inspect the resolved paths for each test torrent. The client must perform the completed-file move itself; do not substitute a shell move. Ensure the incomplete area is outside all Jellyfin libraries. If a torrent layout is unsuitable for Jellyfin or completion behavior cannot be safely confirmed, select the separate-copy model instead.


Choose this model only after reviewing [permissions](permissions.md) and [storage](storage.md). qBittorrent needs access to the destination and enough space if the move crosses filesystems. In the Web UI, select one completed authorized test torrent and use Set Location (or the equivalent command in the installed version). Alternatively use verified automatic torrent management and category paths. Inspect the resolved save path and the content file list; do not assume completion of a background move.

Preserve the complete torrent payload. Use qBittorrent's own supported file or folder rename function when renaming managed content is necessary. A canonical Jellyfin hierarchy must not silently break the torrent's internal file mapping. Correct display titles with Jellyfin's metadata providers, Identify or Edit Metadata before changing paths. Multi-season packages may require more work; use supported client-managed file/folder operations or create an independent library copy or a verified hard link. Never assume metadata lookup can repair every physical season hierarchy. See [metadata](metadata.md). Avoid overlapping torrents targeting the same files unless the lifecycle is explicitly managed. Keep Jellyfin deletion disabled for a shared active payload until the tracker obligation is confirmed and the user deliberately coordinates removal.

### Hard links

Hard links are separate directory entries referring to the same inode, not duplicate file contents or symbolic links. Both directories must be on the same compatible mounted filesystem. Check the actual device and inode of source and destination; the same path prefix does not prove they are on the same filesystem. The destination directory must already exist and the target name must be unused.

For a single completed authorized sample, first confirm the chosen service and operator permissions and link support. Then, with the authorized operator identity and after replacing all placeholders:

```sh
ln -- '<SEED_FILE>' '<UNUSED_LIBRARY_FILE>'
stat -c 'device=%d inode=%i links=%h size=%s' -- '<SEED_FILE>' '<UNUSED_LIBRARY_FILE>'
```

The device and inode numbers must match. Verify both application identities can read their intended path. Do not disable Linux protected-hardlink restrictions or use privileged linking as a generic workaround. If the operator lacks the required rights, select copying or explicitly design a scoped shared group/ACL and validate it first.

Changing ownership, permissions, ACLs or file contents through either hard link changes the shared inode. Never apply the separate-copy import chmod/chgrp routine to hard-linked media; do not edit, tag, transcode or replace the shared content in place. Use a copy for content modifications. Renaming or unlinking one directory entry normally leaves the other intact, but recursive application deletion or shared-path operations may have broader effects. Test on disposable content. Disk space is not reclaimed while another hard link or open reference remains.

## Verify the ability to seed

For each representative completed torrent, check the following:

1. In qBittorrent, inspect the General/Information view and Content tab for the actual save path, complete file list, completion and state. A stalled upload state can simply mean no peer is requesting data.
2. Confirm all required files exist at their mapped paths with expected sizes and that the actual qBittorrent service identity can read them. Do not assume a missing file is harmless because its .torrent metadata remains.
3. For an authorized disposable test torrent, perform Force Recheck after relocation or import, then confirm completion and resume seeding if needed. Rechecking production torrents can temporarily interrupt seeding; obtain approval and avoid mass rechecks.
4. Observe the torrent's uploaded byte counter before and after a period with a requesting peer, or use a controlled authorized second client. A counter increase after import or relocation is evidence of real payload upload. Zero traffic without requesting peers is inconclusive, not a failure by itself.
5. Check the intended tracker is responding and the tracker's own seed-time, ratio and H&R records reflect the obligation. Do not publish tracker URLs or passkeys.
6. Review global and per-torrent share limits, queueing, schedule, bandwidth and actions at the limit. Avoid automatic deletion or stopping before the tracker's actual requirements are met. Peer connectivity, NAT, upload bandwidth and tracker availability also matter.

The [verification checklist](verification.md) includes these checks. If a file is missing, do not delete the task or restart the download blindly: identify the actual payload and use the supported qBittorrent relocation/recovery procedure, then verify the content.

References: [qBittorrent Web API (4.1+)](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-%28qBittorrent-4.1%29), [qBittorrent Web API (5.0+)](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-%28qBittorrent-5.0%29), [libtorrent torrent handle](https://libtorrent.org/reference-Torrent_Handle.html), [Linux hard and symbolic links](https://man7.org/linux/man-pages/man7/symlink.7.html).
