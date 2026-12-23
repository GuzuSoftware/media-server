# Advanced remote access — secure hybrid setup

Keep [local access](networking.md) working while adding only the routes you need. The server examples use Ubuntu Server 24.04 with systemd and one Ethernet interface. The admin device needs an SSH client and Tailscale. The client commands below use Windows PowerShell. On other platforms, adapt the shell syntax and key paths. Viewers need only a Jellyfin account and access to the playback endpoint.

![Three independent connections for SSH, private Web UI administration and media playback](../diagrams/hybrid-access.svg)

| Who | Entry point | Required controls |
| --- | --- | --- |
| Administrator using an enrolled device | OpenSSH over Tailscale | Restricted tailnet policy and SSH key |
| Administrator in a browser | `https://torrent.example.com` | Cloudflare Access, validated tunnel and qBittorrent login |
| Viewer | `https://stream.example.com` or private VPN | Jellyfin account with playback permissions only |
| Trusted LAN client | Current local address | Scoped firewall rules and application login |

Use your own values privately. Replace every angle-bracket placeholder before running a command. Keep a working session open. Before changing networking, arrange a local console or independent recovery path. A VPN cannot rescue a host that has lost connectivity.

## 1. Establish a baseline

On Ubuntu, check the routes, listeners, network configuration and current policy. Save results privately. Identify the interface, actual SSH and application ports, trusted subnet, DHCP server and owner of the network configuration. Check router forwarding, UPnP mappings and IPv6 separately.

```sh
ip -br address
ip route
sudo netplan get
sudo ss -lntup
sudo ufw status verbose
sudo ufw status numbered
systemctl is-active ssh jellyfin qbittorrent
```

Confirm a fresh LAN login and start playback. Back up the active Netplan, SSH, firewall and application configurations outside the repository. Record the server host key fingerprint from a trusted console or established session with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`.

## 2. Verify an SSH key on the LAN

In Windows PowerShell, check for an existing key before creating a dedicated one. Reuse an appropriate protected key or choose a new filename if either file exists. Set a passphrase. Compare the host fingerprint before accepting a new host.

```powershell
$key = "$env:USERPROFILE\.ssh\media_admin"
Get-Item -LiteralPath $key, "$key.pub" -ErrorAction SilentlyContinue
# Only for a new key at an unused path
ssh-keygen -t ed25519 -f $key
```

With a working LAN login, append only the public key once. Use the same non-root Ubuntu account throughout. These examples assume the default SSH port.

```powershell
$lan = '<USER>@<SERVER_LAN_IP>'
Get-Content -Raw "$key.pub" | ssh $lan 'umask 077 && mkdir -p ~/.ssh && tr -d "\r" >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys'
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i $key $lan
```

Run the test in a separate session. Enter the key passphrase only on the admin device. Keep the existing fallback until both LAN and remote key logins work.

## 3. Add a private SSH route

This uses the existing OpenSSH daemon over Tailscale. Leave the separate Tailscale SSH feature off for this procedure. Review [tailnet access controls](https://tailscale.com/docs/features/access-control) first. Allow only the intended admin identity and devices to reach the server on TCP 22. Review other grants and broad defaults since permissions can accumulate.

For a new Ubuntu 24.04 LTS (Noble) installation with curl and no existing Tailscale repository, follow the [signed package instructions](https://pkgs.tailscale.com/stable/#ubuntu-noble). Run one command at a time and stop on error. If already enrolled, inspect `tailscale status` before changing anything.

```sh
work=$(mktemp -d)
curl -fsSLo "$work"/tailscale-noble.gpg https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg
curl -fsSLo "$work"/tailscale-noble.list https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list
sudo install -m 0644 "$work"/tailscale-noble.gpg /usr/share/keyrings/tailscale-archive-keyring.gpg
sudo install -m 0644 "$work"/tailscale-noble.list /etc/apt/sources.list.d/tailscale.list
sudo apt update
sudo apt install tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale ip -4
```

Complete enrollment privately. On Windows, install the [client](https://tailscale.com/download/windows), select the matching tailnet and check the server identity. From PowerShell, compare the SSH host key with the LAN fingerprint.

```powershell
tailscale status
$vpn = '<TAILSCALE_IP>'
tailscale ping $vpn
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i $key "<USER>@$vpn"
```

Disconnect the admin device from the server’s LAN and use an independent network, such as a mobile hotspot. Keep Tailscale active on the server and admin device. The hotspot only provides internet access. Open a new SSH session to verify authentication, then confirm that a device outside the permitted group cannot connect.

## 4. Scope the firewall

The following example assumes UFW, a trusted IPv4 LAN, standard ports and a local tunnel connector. Narrow the admin subnet to a trusted device where practical. Skip direct LAN Web UI rules for loopback-only services. Adapt for existing services and IPv6. Never reset a working firewall blindly.

```sh
sudo ufw allow in on <LAN_INTERFACE> from <ADMIN_SUBNET> to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow in on <LAN_INTERFACE> from <ADMIN_SUBNET> to any port 8080 proto tcp
sudo ufw allow in on <LAN_INTERFACE> from <TRUSTED_SUBNET> to any port 8096 proto tcp
sudo ufw status numbered
```

On a fresh system, after reviewing every required service and confirming recovery access, set `sudo ufw default deny incoming`, then `sudo ufw default allow outgoing` and `sudo ufw enable`. On an existing system, reconcile the current policy first. Test fresh SSH sessions on both routes. Remove only confirmed redundant broad rules with `sudo ufw delete <RULE_NUMBER>`. List again after each deletion because numbers shift. Retest after each removal, including IPv6.

[Tailscale can evaluate firewall rules early](https://tailscale.com/docs/reference/netfilter-modes). Verify policy with actual allowed and denied clients, including ports 8080 and 8096. Never forward SSH or the Web UI from the router. Keep the optional torrent peer port separate and check its configured TCP/UDP listeners before opening it.

## 5. Add hostnames independently

**Download manager.** Follow the [Access and tunnel procedure](remote-access.md) and [connector template](../templates/cloudflared.example.yml). Protect the entire hostname first, allow only approved identities, validate the Access token at the connector and retain application authentication. Route `torrent.example.com` to `http://127.0.0.1:8080` on the same host if that listener works. Preserve other routes and the final 404 fallback. Verify an unauthorized account is rejected before signing in with the approved account.

**Media.** Prefer VPN playback when supported. For clients without VPN support, use the [HTTPS media proxy guidance](remote-access.md#https-media-reverse-proxy) with a provider that permits the intended traffic. For example, with a dedicated [Caddy site](https://jellyfin.org/docs/general/post-install/networking/reverse-proxy/caddy/) on the same host, a minimal site block is

```caddyfile
stream.example.com {
    reverse_proxy 127.0.0.1:8096
}
```

This optional route requires public DNS, certificate issuance and renewal, reachable HTTPS and an explicit inbound policy for the proxy. Use DNS-only records for direct hosting. Plan certificate challenges before changing the router. Keep the application ports private. In Jellyfin, trust only the actual proxy address and verify remote user permissions, WebSockets and playback. The media hostname can also serve the Jellyfin dashboard to an administrator. A separate name alone cannot isolate administrative functions. Keep the download manager off this public proxy.

## 6. Prepare for a router change

If DHCP already works, leave it in place. Otherwise confirm a working DHCP server on the segment first. Record the wired MAC privately for an optional router reservation. Check every Netplan file and its owner. On cloud-init-managed systems, change the authoritative source or deliberately transfer network management before editing generated files. Preserve unrelated interfaces, DNS requirements and routes.

For a single DHCP interface, replace obsolete static addresses, gateway and DNS settings in the owning configuration. An extra YAML file may merge with old settings. Substitute the actual interface name below.

```yaml
network:
  version: 2
  ethernets:
    <LAN_INTERFACE>:
      dhcp4: true
```

From a console with a backup, run `sudo netplan generate` then `sudo netplan try --timeout 180`. Check the lease, gateway, DNS and new SSH sessions before confirming. After a [timeout or cancellation](https://netplan.readthedocs.io/en/stable/netplan-try/), verify both live routes and saved files. Restore the backup from the console if they disagree. Do not reboot until they match.

After a reset, restore internet service and DHCP first. Find the new lease by MAC, or reconnect through the enrolled VPN if online. Check the actual subnet before updating LAN rules. Add and test the new scoped rules before retiring the old ones. Recheck reservations, local bookmarks, any public media DNS and proxy forwarding. Same-host loopback targets survive LAN address changes. If neither route works, use the local console to inspect the link, lease, routes and firewall.

## 7. Diagnose login failures

| Symptom | Next check |
| --- | --- |
| Access rejects the identity | Check the selected account and policy decision. Leave the application password unchanged. |
| First navigation fails after Access | Review [redirect diagnostics](remote-access.md#authentication-redirect-problems). A root GET exception cannot repair a failed login POST. |
| Login POST returns 403 with an explicit IP ban | Stop retries. Check the [Web API response](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-(qBittorrent-4.1)), configured ban duration and local logs. Wait for expiry, then try once. |
| Web UI loads without the list | Inspect failed assets and API requests. Compare another device and check HTTPS inspection before changing the server. |

A proxy may make multiple clients appear under one address. Confirm this from logs before changing trusted proxies. Keep CSRF, host checks and ban protection enabled. If a maintenance restart is necessary, verify the unit name and schedule the brief transfer interruption. On a native installation using this unit, run `sudo systemctl restart qbittorrent` and check `systemctl is-active qbittorrent`. A successful retry after restart does not identify the original cause.

## 8. Acceptance and recovery record

Record outcomes privately as passed, failed or untested. Repeat after a planned reboot and again after a router change.

- On the LAN, open a fresh SSH session and verify local playback and Web UI access as intended.
- From an external network, verify SSH key authentication, start playback in Jellyfin and check the torrent list after signing in through Access and qBittorrent. Test uploads with a .torrent file for content you have permission to share.
- From a separate unauthorized identity, verify denial. Confirm no direct WAN access to the internal listeners over IPv4 or IPv6.
- Check `systemctl is-enabled ssh.socket tailscaled cloudflared jellyfin qbittorrent` and actual service health. Adapt unit names for socket or service activation. Allow time for network enrollment after boot.
- Keep a private record of the working paths, host fingerprint, policy, key expiry, current lease, backup locations, last test and console fallback. Store secrets separately. A reboot test does not verify a full restore.
