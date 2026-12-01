# qBittorrent headless installation

qBittorrent-nox is the headless download service. Use it only for content you are authorized to download and distribute. Its peer-to-peer listener and administrative Web UI are different interfaces; never expose the administrative interface as a peer port.

## Install the package and prepare an identity

On a supported Ubuntu release, inspect the available package and installed services:

```sh
apt-cache policy qbittorrent-nox
systemctl list-unit-files '*qbittorrent*'
```

On an existing system, inspect the current package and unit first. Confirm the inbound firewall restrictions before installing. Then install only if needed:

```sh
sudo apt install qbittorrent-nox
qbittorrent-nox --version
qbittorrent-nox --help
command -v qbittorrent-nox
systemctl list-unit-files '*qbittorrent*'
```

Check whether a supported, maintained version is available and whether a package-provided service already exists. Do not start a second instance using an existing account or profile. Follow upstream security advisories and distribution updates.

For a new deployment, choose a dedicated account and private application state directory. Substitute placeholders; the home directory must be a new, appropriate location on the system volume.

```sh
sudo useradd --system --user-group --create-home --home-dir '<QBIT_HOME>' --shell /usr/sbin/nologin '<QBIT_USER>'
sudo chmod 0700 '<QBIT_HOME>'
```

Do not repeat account creation on an existing installation. Complete the [storage](storage.md) and [permissions](permissions.md) setup before starting the application.

## Initial configuration

Choose an unused Web UI port, verify that inbound access is restricted to the intended trusted client or local SSH-forwarded session before the first launch, and verify actual listeners with `sudo ss -lntup`, and configure a firewall or an isolated network before the first launch. Do not depend on default bind addresses or an initial password for protection. Do not add any torrents until paths, mount and authentication are confirmed. If using SSH forwarding, authorize SSH first and use a local browser; keep the administrative port inaccessible to untrusted clients. Do not enable router forwarding or UPnP/NAT-PMP for the Web UI.

Confirm the media mount, then run qBittorrent in the foreground as its service identity for the first setup. Check that the selected command-line option is supported by your installed version.

```sh
sudo -u '<QBIT_USER>' -H qbittorrent-nox --webui-port=<QBIT_WEBUI_PORT>
```

Read and accept the legal notice yourself. Versions that generate a temporary administrator password print it to the local terminal. If your version behaves differently, consult the matching upstream manual. Enter the initial credentials in the trusted local Web UI and immediately set a unique strong password. Do not share the console output or paste passwords into chat.

Configure the Web UI bind address for the selected access profile, keep authentication, host validation and CSRF protection enabled, and disable authentication bypasses. Use a private VPN or a protected gateway for remote administration. Confirm the settings remain effective after restart.

## Download settings

Set the default completed download directory to `<MEDIA_ROOT>/downloads`, enable the incomplete-download directory `<MEDIA_ROOT>/downloads/incomplete` if supported, and create categories:

| Category | Completed download location |
| --- | --- |
| movies | `<MEDIA_ROOT>/downloads/movies` |
| series | `<MEDIA_ROOT>/downloads/series` |

These locations are staging directories, not Jellyfin libraries. The completed payload remains available to qBittorrent for seeding while a separate copy can be imported. The optional exported .torrent file is metadata only; it is not the uploaded payload. Select Automatic Torrent Management if you want category paths to control destination changes, and inspect its relocation options before applying them to existing torrents. Check the actual save location of a disposable test torrent. Never assume a category label alone moves files.

Review [seeding and tracker requirements](seeding.md) before setting automatic share limits, queueing or removal actions. Keep the payload and task available until the tracker confirms applicable obligations. Do not configure automatic deletion as the default. Check actual resolved file paths and upload counters after any relocation.

Stop the foreground process gracefully using its terminal before switching to systemd. Ensure no torrents are active during this initial setup.

## Single-payload category destinations (optional)

To let both applications use the same completed data, keep the incomplete directory outside all libraries and set the completed movie and series category paths to the respective final library directories instead of the staging subdirectories above. Confirm the selected category and automatic torrent management behavior before adding torrents. qBittorrent must perform the relocation and maintain its own path mapping. Apply the alternative shared-payload permissions described in [permissions](permissions.md) first; test completed relocation and actual seed activity. Do not mix this setup with the independent-copy permission table without adapting it.

Leave the original mapped filenames intact unless changing them via the client itself. In Jellyfin, use [metadata identification](metadata.md) to correct display names without renaming media. Do not allow automatic library organizers to move seeded payloads outside the client's mapping.

## Persistent service

Prefer an appropriate package-provided systemd service if present. Inspect its actual unit and use drop-ins for mount and permission settings. If no suitable service exists, use the [example unit](../templates/qbittorrent.service.example). Substitute every placeholder, including the actual mount unit from the storage guide, check the installed binary path and use a new service unit name that does not conflict with existing units. Store the rendered service definition under the systemd system unit directory. On Ubuntu this is normally the local administrator's unit directory, not the package-owned directory. For a new custom unit, edit its confirmed destination with a privileged text editor. Do not overwrite an existing unit without saving it. The example uses a restrictive creation mask and a private home; if using a package-provided service, explicitly check its effective User, Group, home/profile and UMask, and apply the mount guard from the storage guide.

The service must use the same account and home/profile as the initial configuration, run in the foreground under systemd, and start only when the media volume is mounted. Use the shared download group and the agreed umask. Do not use the application's daemon flag in a simple foreground systemd unit.

```sh
sudo systemd-analyze verify '<UNIT_FILE_PATH>'
sudo systemctl daemon-reload
sudo systemctl enable --now '<QBIT_SERVICE_UNIT>'
systemctl status '<QBIT_SERVICE_UNIT>' --no-pager
systemctl show '<QBIT_SERVICE_UNIT>' -p User -p Group -p UMask
```

If service startup fails, inspect the local journal carefully; it may contain a temporary password or other private information. Never publish raw logs. Verify the Web UI login, save path and real download permissions before proceeding. A running process is not sufficient proof that storage or authentication is correct.

References: [headless setup](https://github.com/qbittorrent/qBittorrent/wiki/Running-qBittorrent-without-X-server-%28WebUI-only%29), [command-line manual](https://github.com/qbittorrent/qBittorrent/blob/master/doc/en/qbittorrent-nox.1.md), [Web UI login recovery](https://github.com/qbittorrent/qBittorrent/wiki/Web-UI-password-locked-on-qBittorrent-NO-X-%28qbittorrent-nox%29).
