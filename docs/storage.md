# Dedicated media storage

## Layout

Use one verified mount point with separate directories for temporary downloads, completed downloads and finished media. Directory names are recommendations, not a required private path.

```text
<MEDIA_ROOT>/
  downloads/
    incomplete/
    movies/
    series/
  import/
  movies/
  series/
  music/        (optional)
```

Only finished libraries should be added to Jellyfin. Keep application databases and caches on the system volume unless a different protected location is explicitly chosen.

## Identify and mount a volume

Read-only discovery:

```sh
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS
sudo blkid
findmnt
df -h
```

These outputs contain private deployment information. Keep them locally. Confirm the filesystem UUID, device capacity and existing data independently. Do not format a disk to fix a mount or permission issue. Formatting a new disk requires explicit authorization and separate device identification; follow the distribution's storage tools. The example below assumes an existing ext4 filesystem on a dedicated volume.

Substitute all angle-bracket placeholders before execution. Use an absolute, simple mount path without whitespace for this example. Create the empty underlying directory only after confirming that it is not already mounted and contains no data; keep it root-owned and non-writable by service users. Do not change ownership of a mounted volume by accident. Choose a new backup name if the example name already exists, so that the original fstab backup is not overwritten.

```sh
sudo install -d -o root -g root -m 0755 '<MEDIA_ROOT>'
sudo cp -a /etc/fstab /etc/fstab.before-media
sudoedit /etc/fstab
```

Keep the original fstab backup in a protected location. Add one entry using the verified filesystem identifier (do not duplicate an existing entry):

```fstab
UUID=<MEDIA_UUID> <MEDIA_ROOT> ext4 defaults,nofail 0 2
```

For another filesystem, choose appropriate options and verification semantics; this ext4 example is not interchangeable with NTFS, exFAT or network storage. The optional-media policy allows the OS to boot without the disk, but does not permit the media applications to write to the bare mount directory.

```sh
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount '<MEDIA_ROOT>'
findmnt --mountpoint '<MEDIA_ROOT>' -o SOURCE,TARGET,FSTYPE,OPTIONS
df -h '<MEDIA_ROOT>'
```

Verify the exact mount point, expected source and writable filesystem before creating media directories. A command that only finds the containing filesystem can mistakenly report the system partition. If any check fails, stop and repair the mount, not the application paths.

## Service protection

Apply the mount guard to qBittorrent and any Jellyfin service configured to use the media volume. Use a systemd drop-in for each actual service, not a duplicate service:

```ini
[Unit]
RequiresMountsFor=<MEDIA_ROOT>
ConditionPathIsMountPoint=<MEDIA_ROOT>
ConditionPathIsReadWrite=<MEDIA_ROOT>
```

Generate the name of the mount unit locally with `systemd-escape --path --suffix=mount '<MEDIA_ROOT>'`. For a dedicated mount, add a `BindsTo=` dependency and matching `After=` to that exact unit so the services stop when systemd observes that mount becoming inactive. This cannot detect every physical I/O failure; monitor device health. For a service that is intentionally read-only, consider whether the writable-mount condition is appropriate. Inspect the resulting dependencies and validate the syntax against the installed systemd version.

This startup guard checks mount presence, not the identity or health of a substituted disk. Confirm the filesystem UUID and monitor runtime I/O errors; do not hot-unplug a mounted disk. The root-owned underlying mount directory provides an additional barrier against accidental writes when no volume is mounted.

Validate the actual unit configuration before applying it, then run `sudo systemctl daemon-reload` after modifying unit files. Restart affected services only after validating their configuration and current workload.

See [permissions](permissions.md) before granting access to the mounted directories.

References: [fstab](https://man7.org/linux/man-pages/man5/fstab.5.html), [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html), [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html).
