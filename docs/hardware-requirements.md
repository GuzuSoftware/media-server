# Hardware requirements

A media server may run on a small computer, a repurposed desktop or a dedicated host. Select hardware according to workload rather than assuming a particular machine.

| Component | Considerations |
| --- | --- |
| CPU | Direct playback is comparatively light. Software transcoding, subtitle burn-in and multiple simultaneous streams increase CPU demand. |
| GPU | Check supported hardware decoding and encoding formats, drivers and access to render devices before relying on acceleration. |
| RAM | Leave headroom for the OS, both applications, library scans and filesystem cache. Observe real memory use before expanding. |
| System storage | An SSD is preferable for application databases, thumbnails, cache and temporary transcoding. Reserve sufficient space. |
| Media storage | Size for finished media, incomplete downloads, temporary imports, seeding and growth. Prefer a Linux-native filesystem with ordinary ownership and permission semantics. |
| Network | Wired Ethernet is preferable for the server. Compare actual upload speed, client connection and source media bitrate, especially for remote playback. |
| Power and cooling | Consider reliable power, disk temperatures, ventilation, USB enclosure stability and automatic boot after power loss where appropriate. |

## Inspect an existing Linux host

Read-only commands:

```sh
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h
ip -br address
lspci
```

Install diagnostic packages only if needed. Record the results locally and redact hardware serial numbers, network addresses and device identifiers before sharing.

Choose a supported Ubuntu Server LTS release for which both applications have a compatible package source. A VM can be useful for experimentation, but GPU access, USB storage and network performance may differ from physical hardware.

Direct Play should be the preferred outcome where clients support the codecs, container, subtitles and bitrate. Do not select a fixed streaming bitrate or hardware acceleration mode without considering the device capabilities. See the [Jellyfin hardware selection guide](https://jellyfin.org/docs/general/administration/hardware-selection/) and [hardware acceleration guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/).
