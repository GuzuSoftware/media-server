# Jellyfin installation and configuration

Jellyfin serves finished media to browsers, mobile applications and compatible television clients. It does not need to administer the download service.

## Install from a supported source

Use the [official Linux installation guide](https://jellyfin.org/docs/general/installation/linux/) to confirm support for your distribution release and architecture. For Ubuntu, use the official APT repository instructions; do not assume the Jellyfin package exists in the default Ubuntu repositories. The upstream guide offers a repository setup script and manual alternatives.

If using the upstream script, download it and its published checksum, verify the checksum, inspect the script and run it only after approval. Do not pipe an unreviewed download directly into a privileged shell. Check package origin and installed version locally.

Restrict inbound traffic before installation because a package may start its service immediately. After installation, discover the actual unit, service identity and listener:

```sh
systemctl list-unit-files '*jellyfin*'
systemctl show '<JELLYFIN_UNIT>' -p User -p Group -p FragmentPath
sudo ss -lntup
```

For standard packaged installations the service is normally named `jellyfin.service`; confirm rather than assume. Add its actual user to the chosen library group (the dedicated shared library group if using client-managed relocation) and apply the mount guard from [storage](storage.md). Restart the affected service after updating group membership and dependencies.

```sh
sudo usermod -aG '<LIBRARY_GROUP>' '<JELLYFIN_USER>'
sudo systemctl daemon-reload
sudo systemctl restart '<JELLYFIN_UNIT>'
systemctl is-active '<JELLYFIN_UNIT>'
```

Do not add the service to the separate-copy download group. If using the shared-payload profile, substitute its dedicated shared library group for the example library group and verify group read-only access.

## First-run setup

From an authorized client, browse to the confirmed local Jellyfin address and port. Select the preferred interface and metadata languages. Create a strong administrator password locally. Create separate non-administrator accounts for everyday viewing.

Add libraries in the dashboard:

| Content type | Folder |
| --- | --- |
| Movies | `<MEDIA_ROOT>/movies` |
| Shows | `<MEDIA_ROOT>/series` |
| Music (optional) | `<MEDIA_ROOT>/music` |

Do not add incomplete or staging directories. Select metadata providers and languages based on the user's needs. Keep internet-based metadata behavior in mind if privacy is important. Verify that a sample file appears after scanning.

Disable external access until the chosen access profile is configured. Do not enable automatic router port mapping. Per-user remote access options are separate from network and proxy restrictions.

## Metadata and identification

Enable the applicable metadata and image providers in the library settings. Jellyfin includes TMDb, OMDb and local NFO support; official optional providers such as TheTVDB may be available through the plugin catalog. Prefer identifying and correcting displayed titles through metadata rather than renaming physical media. Follow [metadata and identification](metadata.md) for provider selection, misidentified movies and multi-season series. A metadata provider is not a file organizer; do not assume it physically renames files or repairs every directory hierarchy.

When qBittorrent still seeds the same physical files, never move or rename them outside the torrent client. Use metadata-only corrections first; if a physical change is necessary, follow [seeding](seeding.md). Check the original file mapping and seed availability after changes.

## Playback and transcoding

Test a representative client and media file. Direct Play uses the existing media streams when the client supports them. Direct Stream can remux compatible streams; transcoding may be required for unsupported codecs, bandwidth limitations or subtitles. Inspect the active session and playback information before changing settings.

Choose streaming quality from measured network throughput, client capabilities and concurrent stream requirements; do not impose a universal bitrate. On compatible hardware, follow the [hardware acceleration guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) for the actual GPU and drivers, verify device permissions and test an intentionally transcoded sample. Do not claim acceleration is active merely because a setting is selected.

Keep transcoding cache on a suitably sized local filesystem. Review free disk space and resource use during playback.

## Media deletion and metadata writing

Keep media deletion disabled for ordinary viewers. If authorized users should delete media, enable the relevant library permission under their user settings and apply the scoped filesystem access described in [permissions](permissions.md). Test with a disposable media item. Writing subtitles, NFO files or artwork into media directories also requires write access; enable such features only if the selected permissions allow them.

References: [setup wizard](https://jellyfin.org/docs/general/post-install/setup-wizard/), [libraries](https://jellyfin.org/docs/general/server/libraries/), [user permissions](https://jellyfin.org/docs/general/server/users/adding-managing-users/), [networking](https://jellyfin.org/docs/general/post-install/networking/).
