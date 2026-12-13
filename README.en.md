# Tailscale for Metrix.Bar

[简体中文](README.md) | English

A native Tailscale dashboard for [Metrix.Bar](https://metrix.bar): the menu bar shows how many devices in your tailnet are online, and the panel lists every device with its IP, OS/client version and key expiry status. Click a device card to copy its IP.

Queries the official Tailscale management API (`api.tailscale.com`) with read-only access. Tailscale does **not** need to be installed on the machine running the dashboard. Your API key is stored in the system keychain — never in the source, never in logs.

Available in the registry for one-click install:

```text
metrixbar://install/tailscale?registry_url=https%3A%2F%2Fawesome.metrix.bar%2Fdashboards%2Findex.json
```

Or hit "Install" on the dashboard page at [awesome.metrix.bar](https://awesome.metrix.bar/dashboards/tailscale).

## Preview

Panel in light and dark themes (sample data):

| Light | Dark |
| --- | --- |
| ![Light panel](previews/preview-1.png) | ![Dark panel](previews/preview-2.png) |

## Features

**Menu bar**

- Shows `T 8/9` (online/total), or `T !` when everything is offline
- Icon-only mode available
- Hover for a summary: self status, online count, MagicDNS domain, last update time
- Right-click menu: refresh now (⌘R), open the Tailscale admin console

**Panel**

- Stats row: total devices, OS distribution (Linux 5 · macOS 1 …), key warning count
- Opening the panel force-refreshes data older than 1 minute, so what you see is always fresh
- Online / offline sections, online devices first
- Each device: status dot (green = online, gray = offline), DNS name, Tailscale IP, OS & client version
- Badges: self, exit node, external node, unauthorized, update available, key expiry warning (expires in N days / expired N days ago)
- Offline devices show when they were last seen ("offline · 17 min ago")
- **Click a device card to expand details**: IPv4 / IPv6 / MagicDNS name / owner / tags / key expiry date / last seen
- One-click copy buttons for IPv4, IPv6 and the MagicDNS name (with toast feedback)
- **Open in admin console** jumps straight to that device's admin page
- **Approve unauthorized devices** right from the panel (requires an API key with write scope; read-only keys get a clear hint to upgrade)
- The tailnet's MagicDNS domain is shown at the top

**Alerts**

- Optional system notifications when a device comes online or goes offline
- Device key expiry warnings: start N days before expiry (default 7, configurable, 0 disables)

**Stability & rate-limit safety**

- Background polling at the configured interval (default 5 min, 1–60), instant refresh when the panel opens
- After 3 consecutive failures the dashboard pauses retrying to avoid Tailscale API rate limits; click refresh once credentials or the network recover
- Changing the key clears the paused state and re-queries immediately
- Errors like 401/429 surface a concrete reason instead of a blank panel

## Install

### From the registry (recommended)

Search for "Tailscale" in the Metrix.Bar dashboard gallery, or use the `metrixbar://` link above.

### Manual

Download [`tailscale.bar`](tailscale.bar) from this repo and open it with Metrix.Bar.

## Configuration

| Setting | Description |
| --- | --- |
| Tailscale API key | Generate at [login.tailscale.com/settings/keys](https://login.tailscale.com/settings/keys) under **API keys** (note: not Auth keys — `tskey-auth-` device login keys cannot call the API), read-only scope is enough |
| Refresh interval | Background polling interval in minutes, default 5 |
| Show offline devices | Hide offline devices when off |
| Show external nodes | Mullvad exit nodes and other external devices, hidden by default |
| Online/offline notifications | System notification on device transitions, off by default |
| Key expiry warning | Warn N days before device keys expire, default 7, 0 disables |
| Menu bar display | Online/total count or icon only |

## Privacy

- The API key is stored in the system keychain as a secret
- The only network traffic is read-only requests to `https://api.tailscale.com` (device list)
- No logs, no third-party services

## License

[MIT](LICENSE) © 2026 Somno
