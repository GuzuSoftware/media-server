# Ubuntu Server preparation

## Before installation

Back up existing data and identify the system disk independently of all media disks. Use the official [Ubuntu Server documentation](https://documentation.ubuntu.com/server/) and a supported LTS image compatible with both applications. Verify the image using the distribution's published instructions. Disconnect valuable media drives during fresh OS installation if practical.

Install Ubuntu Server on the intended system drive, create a non-root administrator with sudo privileges, and select OpenSSH if remote administration is required. Do not format existing media storage. A monitor and keyboard or equivalent console access provide a fallback if network configuration fails.

## Inspect and update

For a fresh, supported Ubuntu system:

```sh
cat /etc/os-release
uname -m
id
sudo apt update
apt list --upgradable
```

Review available updates before applying:

```sh
sudo apt upgrade
```

Reboot if required, after confirming access and stopping any existing workload safely. Do not perform a distribution release upgrade as an incidental installation step.

## Local administration and networking

Obtain the LAN address with `ip -br address` and inspect the route with `ip route`. Prefer a router DHCP reservation for a stable server address rather than guessing an unused static address. Keep the reservation and host identifiers in your private recovery record.

From an authorized client, the SSH command is:

```sh
ssh <ADMIN_USER>@<SERVER_LAN_ADDRESS>
```

Replace angle-bracket placeholders before running commands; they are not shell syntax to paste literally. For custom SSH ports, add the locally confirmed port option. Verify the host key independently when connecting for the first time. Prefer SSH key authentication, retain console access and test a second session before disabling password login. Never copy a private SSH key to an AI conversation or repository.

Inspect existing firewall rules and listening services:

```sh
sudo ufw status verbose
sudo ss -lntup
```

If UFW is not installed or another firewall is used, determine the active firewall before changing anything. Permit only authorized administration and application traffic; confirm SSH access before enabling or tightening a firewall. Do not expose application administration through router port forwarding.

## Next steps

Proceed to [storage](storage.md), [permissions](permissions.md), [qBittorrent](qbittorrent.md) and [Jellyfin](jellyfin.md). Use a dedicated media volume rather than placing downloads on the system drive.
