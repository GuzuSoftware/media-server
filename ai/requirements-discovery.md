# Discover installation requirements

Use this guide conversationally. Do not make a beginner answer a long questionnaire when local inspection can establish the facts. Ask in the user's preferred language. Explain why each decision matters and accept unknown answers until they can be verified.

| Area | Information to establish |
| --- | --- |
| Objective | New installation, existing server assessment or recovery; intended media types and users |
| Hardware | CPU, architecture, RAM, GPU, system disk, media disks and enclosure |
| OS | Installed release, support status, admin access, local console or SSH |
| Storage | Filesystem, stable disk identifiers, mount point, existing data, space and backup |
| Network | LAN address/subnet, router or DHCP reservation, existing firewall and services |
| Applications | Existing package versions, service units, accounts and listener configuration |
| Playback | Client types, codecs, resolutions, simultaneous streams, upload bandwidth |
| Seeding | Tracker-specific minimum time/ratio, retention and naming needs; selected copy, managed relocation or hard-link model; never ask for tracker passkeys |
| Permissions | Who imports media, whether deletion or library metadata writes are allowed |
| Access | LAN only, private VPN, protected browser administration or HTTPS media access |
| DNS (only if needed) | Desired hostname, DNS provider, registrar, ability to manage records |
| Security | Authorized users/devices, login policy, MFA, secret storage, exposure constraints |
| Recovery | Backup destination, retention, recovery objective, existing recovery record |

Do not request DNS or registrar credentials, private keys, passwords, tokens or recovery codes. Ask the user to enter those into the relevant trusted local interface. Use placeholders until deployment values are established locally.

Inspect the target with read-only commands as appropriate; see [hardware](../docs/hardware-requirements.md), [OS](../docs/operating-system.md), [storage](../docs/storage.md) and [networking](../docs/networking.md). Ask the user to avoid pasting sensitive output. Distinguish confirmed values, decisions and unknowns. Keep the resulting [local profile](../templates/server-profile.example.yaml) outside this repository.
