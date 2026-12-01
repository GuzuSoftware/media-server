# Local network access

A local-only server needs no public domain, public DNS entry or router port forwarding. A stable LAN address and access to the application listeners are sufficient.

## Establish local connectivity

Inspect the server's interfaces, routes and listeners:

```sh
ip -br address
ip route
sudo ss -lntup
sudo ufw status verbose
```

Record the LAN subnet, server address, interface, SSH port and actual application ports privately. Prefer a DHCP reservation in the router. Avoid assigning an arbitrary static address that may conflict with DHCP or existing devices.

Use the local URLs `http://<SERVER_LAN_ADDRESS>:<JELLYFIN_PORT>` and `http://<SERVER_LAN_ADDRESS>:<QBIT_WEBUI_PORT>` only if the corresponding listener and firewall permit trusted clients. Replace placeholders before use. Local DNS can provide easier names, but is optional.

## Firewall

Allow administration from the smallest practical trusted network or specific client. On Ubuntu using UFW, a scoped TCP rule has the form:

```sh
sudo ufw allow from '<TRUSTED_SUBNET>' to any port '<APP_PORT>' proto tcp
```

This is a template for an approved rule, not a command to run indiscriminately for every service. Confirm the current firewall, SSH access, interface and address family. Review existing broad rules and keep a working console or second SSH session before changing default policies. Do not mix firewall management systems without understanding their interaction. Verify allowed and denied access from the appropriate networks.

On a fresh system with no other firewall policy, explicitly permit the required trusted SSH access first, confirm that rule, then enable UFW using its documented procedure. Prefer deny-by-default inbound access and permit only the selected applications from trusted sources; check effective rules and actual reachability before continuing. On an existing server, do not reset the firewall or change defaults blindly.

The qBittorrent peer listener is separate from the administrative Web UI. Incoming peer connections are optional for this reference design and may improve peer connectivity, but must be considered separately. Do not enable automatic router mappings by default. Never forward the administrative Web UI to the internet.

## Remote access decision

If all clients are local, stop here. Otherwise read [remote access](remote-access.md) and choose an access profile. Validate IPv4 and IPv6 exposure, any alternate network interfaces, and the router configuration. A private IP address alone does not establish a safe access boundary.

References: [Ubuntu firewall](https://documentation.ubuntu.com/security/security-features/network/firewall/), [Jellyfin networking](https://jellyfin.org/docs/general/post-install/networking/).
