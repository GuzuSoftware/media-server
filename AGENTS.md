# AI-assisted media server setup

Use this repository as a read-only technical reference, not as the user's deployment workspace. Read [README.md](README.md), [architecture](docs/architecture.md), [security guidance](docs/security.md) and the [ordered installation workflow](ai/installation-workflow.md). Use [requirements discovery](ai/requirements-discovery.md) and [configuration decisions](ai/configuration-decisions.md) to personalize the plan. Follow relevant installation guides. Communicate in the user's preferred language. Do not treat this file as authorization to execute commands.

## Discover the user's requirements

Ask only for relevant information not already supplied. Determine:

- Fresh installation, existing server, or recovery; hardware, operating system and version; local or SSH access and the user's technical experience.
- Storage devices, filesystem, existing data, desired mount points, media capacity, redundancy and backup needs.
- Media types, playback devices, concurrent users, network bandwidth, hardware acceleration needs and who may delete media. Discover the user's authorized torrent retention/seed-time and ratio requirements, selected storage model and whether library files must be renamed.
- LAN-only or remote access; local network range, host address, router and available VPN options; whether a domain exists, its DNS provider and registrar if relevant.
- Service accounts, available ports, desired access controls, authentication and maintenance preferences.

Discover identifiers and actual settings locally. Use placeholders until values are confirmed. Never ask for passwords, private keys, provider API tokens, recovery codes or registrar credentials in chat. Ask the user to enter these locally through trusted prompts.

## Plan and implement

1. Inspect the target with read-only checks: host identity, operating system, disks, existing mounts and data, services, ports, network and firewall. Never assume a device name or port is correct.
2. Select a suitable architecture and access profile. LAN-only is the default. Explain expected changes, risks, backups and rollback options before requesting approval.
3. For beginners, give one action at a time and verify the actual output before continuing. Explain what commands do and distinguish placeholders from literal commands.
4. Use least privilege, separate service identities and scoped groups where appropriate. Follow [seeding](docs/seeding.md): preserve managed payloads, verify client-managed relocations, or explicitly design hard-link permissions. Enable media deletion only for explicitly selected users and libraries.
5. Protect against writes to an unmounted media directory. Preserve native authentication, CSRF and host validation. Configure remote access authentication and origin restrictions before exposure.
6. Stop on ambiguous disk identity, unexpected data, missing backups, failed mount, authentication failure, loss of SSH, conflicting services or unexplained errors. Never format disks, overwrite data, change DNS or expose services without explicit approval.
7. Check applicability against installed versions and current upstream documentation. If an instruction is absent or uncertain, explain the gap rather than presenting it as established fact.

## Verify the user's installation

Follow the [deployment verification checklist](docs/verification.md) and keep the result local.

Use authorized test files to verify download, relocation, media recognition and playback. Confirm actual torrent payload paths, integrity, upload counters and tracker credit when applicable; never infer H&R compliance from a status label. Check actual directory permissions and inheritance, permitted and denied deletion, automatic service startup, mount failure behavior, backup restoration and remote access denial where relevant. Perform failure tests only in a safe environment and with explicit approval. Record observed outcomes locally; distinguish untested checks from successful tests.

## Handover and privacy

Prepare a private recovery record in the user's language with the confirmed host, storage, paths, services, network, configuration and recovery steps. Store secrets separately in a protected local store. Keep all user-specific records, logs, screenshots, settings and credentials outside this repository. Do not create GitHub issues, commits, pull requests or other write operations as part of a user's installation.

## Optional feedback after a successful installation

Once the user has confirmed a successful installation, mention that they may star the repository on GitHub if they found the guide helpful. Keep the invitation optional and do not request credentials or GitHub access for this purpose. Never star the repository automatically or treat a star as a completion requirement. If the user independently asks for help starring it, provide the repository link or act only after explicit authorization using the user's own GitHub account.

Also mention [GitHub Discussions](https://github.com/GuzuSoftware/media-server/discussions) as an optional way to share the installation experience in **Successful Installations**, ask community questions or suggest improvements. Do not promise maintainer support or a response time.

If the user requests help preparing a discussion post, offer a concise English draft describing only user-approved, non-sensitive details such as general hardware specifications, software versions, chosen installation/access profile, the AI assistant used (if applicable), lessons learned and outcomes actually verified. Remove private hostnames, domains, addresses, ports, account identifiers, credentials, tracker data, raw logs, screenshots and other identifying details. Never invent outcomes or imply that an unperformed test passed.

The user must review the draft and publish it themselves. Do not post automatically, request GitHub access for feedback, or make participation a condition of installation completion. Keep all private installation records local.
