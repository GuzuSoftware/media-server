# Media identification without breaking seeding

Jellyfin library titles and physical file names are separate. A metadata provider can identify a movie or show and supply the title, year, synopsis, artwork, episode names and other information for display. It does not need to rename the torrent payload. Use this separation to retain qBittorrent's file mapping while maintaining a clean media library.

## Configure metadata providers

In the Jellyfin administration dashboard, open the relevant library settings. Choose the correct content type (Movies or Shows), preferred metadata language and region, and supported metadata downloaders and image providers. Review their priority and privacy implications. Jellyfin includes TMDb, OMDb and local NFO metadata support; optional providers such as TheTVDB may be available through the official plugin catalog. Availability and configuration depend on the installed version.

Install only a required, compatible provider from a trusted source. Check whether it requires a separate account or API credential and enter secrets locally. The standard metadata providers are sufficient for many installations; a file-renaming plugin is not required. Do not install an automated file organizer or enable destructive media actions merely to improve display titles.

Scan the library and inspect a representative film and a multi-season show. Verify display title, year, artwork, episode numbering and playback.

## Correct a wrong identification

1. Inspect the item's actual path and existing metadata without renaming any media.
2. Use Jellyfin's Identify option where available (normally for movies or the parent show) and search for the correct title/year or enter the correct provider identifier. Select the matching result.
3. Edit incorrect display metadata or refresh the item's metadata when appropriate; understand any overwrite options before applying them. Check the show's ordering and season/episode numbering against the chosen provider.
4. Scan again if necessary and verify the result. A corrected display title is not proof that the underlying file was renamed, and no physical rename is needed for a metadata-only correction.

Metadata cannot reliably repair every incorrect physical folder structure or episode mapping. For example, separately downloaded season folders may be interpreted as different shows; an ambiguous filename may lack the information required to identify an episode. Check the supported [TV show naming conventions](https://jellyfin.org/docs/general/server/media/shows/) and provider's ordering. Provider identifiers can also be used in filenames, but do not modify an actively seeded path outside qBittorrent to add one.

## When physical reorganization is necessary

- **Independent copy:** rename or reorganize only the library copy. Leave the entire original torrent payload in qBittorrent's managed location.
- **Client-managed single payload:** preserve the original mapped names and folder hierarchy by default. If changes are necessary, use qBittorrent's supported Set Location and Content file/folder rename operations, not a Linux file manager or shell rename. Confirm version support, check for collisions or overlapping torrents, and recheck a disposable sample. Renaming the torrent's display label alone does not rename its files.
- **Hard-link model:** keep the original seed path and add or rename a separate library directory entry on the same compatible filesystem. Never alter the shared file bytes, ownership or modes merely for library naming. Review [hard-link restrictions and verification](seeding.md#hard-links).

If the required layout cannot be represented safely by qBittorrent's path operations, use an independent copy or a tested hard-link design. Do not force a multi-season series into a new hierarchy by moving individual files outside the torrent client. A missing mapped file can stop seeding even when Jellyfin plays the renamed file perfectly.

## Safe metadata settings for shared payloads

Keep media-file renaming, in-place tagging, re-encoding and automatic deletion disabled while an active torrent relies on the payload. Prefer application-managed metadata and artwork rather than writing into shared torrent directories unless a scoped write policy has been explicitly selected. Optional local NFO and artwork files are distinct from the original media bytes; do not overwrite a sidecar that belongs to the torrent payload. Metadata plugins that modify physical files are not equivalent to read-only metadata providers.

After any physical change, verify the torrent's actual save path and Content mapping, file integrity, continued upload and tracker accounting according to [seeding](seeding.md). Metadata-only edits should leave the torrent's files and mapping unchanged.

References: [Jellyfin metadata providers](https://jellyfin.org/docs/general/server/metadata/), [provider identifiers](https://jellyfin.org/docs/general/server/metadata/identifiers/), [plugins](https://jellyfin.org/docs/general/server/plugins/), [movies](https://jellyfin.org/docs/general/server/media/movies/), [shows](https://jellyfin.org/docs/general/server/media/shows/), [qBittorrent Web API (4.1+)](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-%28qBittorrent-4.1%29).
