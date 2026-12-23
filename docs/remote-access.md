# Optional remote access

Remote access is opt-in. Media playback and administration are separate services with different risks.

| Profile | Recommended use |
| --- | --- |
| LAN-only | Default; no external routes |
| Private VPN | Remote playback and administration from authorized devices |
| Identity-gated HTTPS tunnel | Browser-based administrative access without direct inbound router forwarding |
| HTTPS media reverse proxy | Users whose clients cannot join a VPN, subject to security and network requirements |

Never expose qBittorrent's Web UI directly to the internet. Keep native logins enabled for both applications.

For a worked example combining these profiles, follow the [hybrid setup and recovery guide](hybrid-access.md).

## Private VPN

Install a suitable private VPN on the server and authorized devices using current upstream instructions. A managed mesh VPN such as Tailscale is one option; a self-managed VPN is another. Confirm client support, service terms and bandwidth before selecting one. A domain is not required for access through a VPN address.

For a Tailscale deployment, follow its [Linux installation](https://tailscale.com/docs/install/linux), authenticate locally and enroll authorized clients. Restrict its policy to the required server and application ports; review the default policy instead of assuming it is restrictive. Confirm the host firewall and VPN-interface behavior, and test a permitted and a denied client. Do not enable public sharing, exit-node or subnet-router functionality unless separately required and approved. See [access control](https://tailscale.com/docs/features/access-control).

## Cloudflare Tunnel with Access for administrative Web UI

Use only if the user controls a suitable domain and Cloudflare DNS/Zero Trust account. Collect the desired hostname, DNS provider, identity provider, authorized identities and session policy privately. Registrar credentials are not required in chat. Check current provider terms and supported features.

1. Restrict the application's origin: prefer a loopback listener for a connector running on the same host, or a separately secured private origin if the connector runs elsewhere. Keep a safe local administration path.
2. Install a supported cloudflared release using the [official instructions](https://developers.cloudflare.com/tunnel/get-started/). Identify an existing connector before creating another one.
3. Create a self-hosted Access application for the exact administrative hostname before exposing the route. Apply an explicit allow policy for authorized identities only, choose an appropriate session lifetime, and enable MFA through the chosen identity provider where supported. Do not add a bypass policy.
4. Configure the tunnel route to the private origin. Enable Protect with Access or equivalent origin JWT validation for the exact application audience. The [example configuration](../templates/cloudflared.example.yml) shows a locally managed tunnel with per-route validation; remotely managed tunnels use the provider dashboard instead. Check installed-version support and the current [origin parameters](https://developers.cloudflare.com/tunnel/reference/origin-parameters/).
5. Validate the configuration and route matching before enabling DNS. If the connector already runs as a service, inspect its actual configuration path; editing a different home-directory copy will have no effect. Preserve unrelated ingress rules.
6. Create only the intended DNS route. Confirm the Access policy and origin restrictions, then activate the connector or reload it according to the supported service procedure.
7. Start a fresh browser session on an external network. Verify that Access blocks an unauthorized account. Sign in with an approved account, complete the qBittorrent login and upload a .torrent file for content you have permission to share. Confirm there is no alternate unprotected route, public origin access or unintended IPv6 exposure. Check that the selected origin address matches the actual IPv4/IPv6 listener; the example uses localhost, which may resolve to either family.

For a locally managed tunnel, use the actual configuration file:

```sh
sudo cloudflared --config '<CLOUDFLARED_CONFIG>' tunnel ingress validate
sudo cloudflared --config '<CLOUDFLARED_CONFIG>' tunnel ingress rule 'https://<ADMIN_HOSTNAME>/'
```

Inspect the installed service definition before restarting it. Preserve its credentials and back up the active configuration locally. Never publish tunnel credentials, application audience IDs or browser session cookies.

### Authentication redirect problems

An upstream Access login may succeed while the application's subsequent navigation returns an HTTP 401 response. Determine which layer rejected the request. Compare a clean local request and the first authenticated browser navigation; examine the status, method, path and sanitized Origin/Referer values using browser developer tools. Never share raw HAR captures, query strings, cookies or authorization headers.

If evidence confirms that qBittorrent rejects a cross-origin Referer on the initial authenticated root-page navigation, first review the upstream reverse-proxy guidance and installed version. A narrowly scoped request-header transformation may be a compatibility option, only after confirming that the root GET is non-mutating and Access plus native authentication remain enforced.

Illustrative Cloudflare expression (not a universal fix):

```text
(http.host eq "<ADMIN_HOSTNAME>"
 and http.request.method eq "GET"
 and http.request.uri.path eq "/"
 and http.referer eq "<OBSERVED_LOGIN_ORIGIN>/")
```

Use the exact observed Referer including its actual trailing slash, not a guessed identity-provider hostname. Referer can be forged and is not an authentication signal; this rule must never substitute for Access JWT validation, native authentication or origin restrictions. Prefer the upstream-supported proxy configuration and a private VPN over a header exception. If justified, remove only the Referer header on this matched request. Do not apply to API paths, POST requests, other hosts or arbitrary referrers. Test successful login, normal subsequent navigation, denied unauthenticated access and origin isolation. If the exception cannot be justified or verified, do not deploy it; choose a private VPN instead. Keep CSRF, host checks and native authentication enabled.

References: [self-hosted Access application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [local tunnel configuration](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/), [request header transformation](https://developers.cloudflare.com/rules/transform/request-header-modification/).

## HTTPS media reverse proxy

Do not assume the administrative tunnel profile is suitable for high-volume video delivery. Review the provider's [service-specific terms](https://www.cloudflare.com/service-specific-terms/) before routing video traffic through a third-party CDN or tunnel. A private VPN is usually a simpler choice for personal playback if clients support it.

For a direct HTTPS reverse proxy, confirm public reachability (including carrier-grade NAT), DNS, certificate renewal, firewall exposure, and the user's acceptance of a public-facing media service. Use current Jellyfin [reverse proxy documentation](https://jellyfin.org/docs/general/post-install/networking/reverse-proxy/) for a supported proxy such as Caddy or Nginx. Configure WebSocket forwarding, trusted proxy addresses and forwarded headers correctly; trust only the actual proxy. Block direct public access to the application's internal listener. Keep native authentication and verify client playback and unauthorized access.

Do not disable TLS certificate verification to resolve origin certificate errors. If the host cannot be exposed safely, use a VPN instead.
