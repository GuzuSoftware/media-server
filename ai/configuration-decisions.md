# Configuration decisions

Use the following decision table to choose a deployment. Do not make higher-risk changes merely to simplify installation.

| Question | Default | Alternative |
| --- | --- | --- |
| Existing data or server? | Inspect and preserve before changes | Fresh installation only on an explicitly identified system disk |
| Storage? | Dedicated mounted Linux-native filesystem | Other filesystems or network volumes require a separate permissions and failure analysis |
| Download flow and seeding? | Separate staging and independent copy while seed obligations remain | Client-managed relocation or same-filesystem hard links, after permissions, integrity and lifecycle checks; see [seeding](../docs/seeding.md) |
| Jellyfin writes? | Read-only library access | Scoped per-library deletion/metadata writing with application authorization |
| Access? | LAN-only | Private VPN; protected HTTPS admin route; separate HTTPS media proxy |
| Domain? | Not needed for LAN or VPN-address access | User-controlled DNS for an explicitly selected domain profile |
| Media identification? | Metadata-only identification and title correction | Physical changes only through client-managed operations or a separate copy / verified hard link; see [metadata](../docs/metadata.md) |
| Transcoding? | Test client playback first | Configure hardware acceleration only after checking codec, hardware and driver support |
| Backups? | Independent protected copies of important data and configuration | Redundancy may supplement but not replace backups |

For each selected alternative, explain its dependencies, risk and rollback. Record the chosen profile privately and let the user approve the plan before changing the environment.

If the user's network cannot safely support an external service, do not force a domain-based setup. If their storage cannot support the chosen Unix access model, stop and adapt the design rather than weakening permissions.
