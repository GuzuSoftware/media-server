# Secure media server configuration

## Access boundaries

Start with LAN-only access. Restrict administrative interfaces to trusted clients and keep the system firewall enabled. For remote administration, prefer a private VPN or a properly authenticated HTTPS gateway. Do not forward the qBittorrent Web UI directly to the internet. Configure gateway authentication and origin restrictions before enabling external DNS or routing. Keep native application authentication enabled and verify both successful access and unauthorized denial.

Treat remote media playback as a separate decision: consider client compatibility, bandwidth, TLS and provider terms. Do not assume that a service designed for administrative web traffic permits video streaming.

## Credentials and service identities

Use unique strong passwords and MFA where supported. Enter credentials locally in the appropriate application or provider interface. Keep recovery codes, tokens and tunnel credentials in a protected secret store. Do not share real configuration files or raw browser captures. Private tracker announce URLs, passkeys, .torrent files and resume data can contain identifying or credential material; treat them as private. Use trusted local access for credentials; prefer HTTPS or a protected SSH/VPN connection rather than cleartext on an untrusted LAN.

Run each application under its intended non-root service account. Grant shared storage access only as needed. Keep download staging separate from completed libraries; avoid broad world-writable permissions. If media deletion is requested, grant it only to authorized application users and the selected libraries, and confirm the consequences of permanent deletion. For directly shared torrent payloads, keep deletion disabled until retention obligations are confirmed; hard-linked content shares inode permissions and must not be modified in place. See [seeding](seeding.md).

## Storage protection and maintenance

Check that the intended media volume is mounted before starting services that write to it. Maintain independent, preferably versioned backups of important media and configurations; disk mirroring does not protect against accidental deletion. Verify restores using disposable data. Install supported security updates and review application and firewall settings after upgrades.

## Proxy troubleshooting

Preserve CSRF protection, host header checks and native authentication. If an authenticated proxy produces an Unauthorized response, compare the local and proxied requests and inspect relevant headers without disclosing cookies or tokens. Any request-header modification must be justified by observed behavior and limited to the exact safe navigation case. Never broadly remove Origin or Referer checks or disable authentication to make an interface reachable.

## Private deployment records

Keep your individual hostnames, addresses, ports, account identifiers, passwords, configuration backups, logs and recovery records in your own private environment. This repository is a read-only reference, not a place to store installation records. If credentials are accidentally disclosed, revoke or rotate them immediately and review access logs. Removing a published file alone does not undo disclosure.
