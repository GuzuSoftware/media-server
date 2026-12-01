# Media organization and import

The default workflow separates active torrent data from finished libraries. [Seeding and tracker requirements](seeding.md) explains the alternative single-payload models, including client-managed relocation and hard links. The operator decides what content is imported, retained for seeding or deleted. Use only material you are entitled to store and distribute.

## Download and import workflow

1. Add an authorized torrent to qBittorrent with the appropriate category. Check the resolved save path and completion status.
2. Keep the downloaded payload at its managed save location while seeding. Copy finished media into the operator-only import directory when continued seeding is required. Allow space for both copies.
3. Inspect the files and organize them into the final library hierarchy. Normalize permissions on the imported copy, not on unrelated files or an active torrent payload.
4. Move the completed, checked import into the finished library on the same filesystem. Check for name collisions first; do not overwrite existing titles unintentionally.
5. Trigger a Jellyfin scan if automatic discovery does not occur. Check identification and playback.
6. Only after verifying the applicable tracker retention requirements, if the original torrent data is no longer needed, use qBittorrent's own removal controls. Confirm whether the selected action removes the task only or also deletes data.

If the same data must be moved rather than copied, use qBittorrent's location-management function under the separately approved shared-payload access model. Account for any temporary seeding interruption and verify after relocation. Do not move or rename its files behind its back while expecting uninterrupted seeding. Recheck the torrent and its resolved path afterward. Hard linking and direct library destinations are advanced alternatives that require an explicit shared-file lifecycle and permissions design.

## Normalize an import

This normalization applies only to independent copies, never to hard-linked data or the actively seeded source. Use a fresh operator-owned import directory and inspect its contents before granting access. For a single completed torrent directory, the operator can create a new empty import destination and copy the finished files into it. If using rsync, install it from the distribution package source when needed. Inspect the dry-run result before performing the actual copy; the trailing slash copies directory contents. Do not preserve the download service's ownership or group. Execute the following commands separately, not as a single pasted block. Confirm the source is complete and the destination is a newly created empty operator-owned directory.

```sh
rsync -rlt --dry-run -- '<COMPLETED_TORRENT_DIR>/' '<IMPORT_ITEM>/'
rsync -rlt -- '<COMPLETED_TORRENT_DIR>/' '<IMPORT_ITEM>/'
```

Confirm the destination is new and verify the copied content. Stop if unexpected files, symlinks or insufficient space are found. The following example applies to a single imported directory containing ordinary media files. Replace placeholders, confirm the import is not a symlink or an existing library, and run as the trusted operator. Do not use these commands on a disk root.

```sh
chgrp -R -- '<LIBRARY_GROUP>' '<IMPORT_ITEM>'
find '<IMPORT_ITEM>' -type d -exec chmod 2750 {} +
find '<IMPORT_ITEM>' -type f -exec chmod 0640 {} +
```

For libraries with authorized Jellyfin deletion or metadata writing, use the selected writable library group and corresponding directory/file modes instead. Keep the import parent private until the content is ready. Ensure no symlinks or special files are present before importing. A same-filesystem move preserves the item's mode and group, which is why the normalization step precedes the move.

Check the final target, then move the item using a non-overwriting operation and verify the actual destination. If moving across filesystems, treat it as a copy-and-verify operation before deleting the source.

## Identify media before renaming

In a shared-payload installation, the names below describe a desirable library layout, not permission to rename active torrent files with a shell. First use Jellyfin's metadata providers and Identify/Edit Metadata to correct visible titles. If a season is misidentified or physically misorganized, follow [metadata and identification](metadata.md) and [seeding](seeding.md). Only independent library copies may be freely reorganized. Client-managed changes must preserve qBittorrent's mapping, and hard links must preserve original seed entries and bytes.

## Naming conventions

```text
movies/
  Example Film (2024)/
    Example Film (2024).mkv
series/
  Example Show (2024)/
    Season 01/
      Example Show (2024) S01E01.mkv
      Example Show (2024) S01E02.mkv
    Season 02/
      Example Show (2024) S02E01.mkv
```

The titles above are illustrative. Keep films in individual title folders and episodes under the same show and season hierarchy. Use supported provider identifiers when necessary to resolve ambiguous matches. Do not place separate season folders at the root of the Shows library if they belong to the same show.

See upstream [movie organization](https://jellyfin.org/docs/general/server/media/movies/) and [show organization](https://jellyfin.org/docs/general/server/media/shows/) for special cases, extras, subtitles and multiple versions.
