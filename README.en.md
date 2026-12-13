# Tailscale for Metrix.Bar

[简体中文](README.md) | English

A native Tailscale dashboard for [Metrix.Bar](https://metrix.bar): the menu bar shows how many devices in your tailnet are online, the panel leads with the online ratio, and every device gets one line (name + IP). Click a row to expand details and copy the IP.

Queries the official Tailscale management API (`api.tailscale.com`) with read-only access. Tailscale does **not** need to be installed on the machine running the dashboard. Your API key is stored in the system keychain — never in the source, never in logs.

## Preview

Panel in light and dark themes, plus the expanded detail state (sample data):

| Light | Dark |
| --- | --- |
| ![Light panel](previews/preview-1.png) | ![Dark panel](previews/preview-2.png) |

![Expanded device details](previews/preview-3.png)

## Features

**Menu bar**

- Shows `T 8/9` (online/total), or `T !` when everything is offline
- Icon-only mode available
- Hover for a summary: self status, online count, MagicDNS domain, last update time
- Right-click menu: refresh now (⌘R), open the Tailscale admin console

**Panel**

- Hero: big online count (`8 / 9`), an online-ratio progress bar, and a one-line summary (OS distribution Linux 5 · macOS 1 …, key warning count)
- Opening the panel force-refreshes data older than 1 minute, so what you see is always fresh
- One line per device: status dot (green = online, gray = offline) + name + badges + right-aligned IP; offline devices show "offline · 17 min ago"
- Online devices first, this machine first of all
- Badges: self, exit node, external node, unauthorized, update available, key expiry warning (expires in N days / expired N days ago)
- **Click a device row to expand details** (selected row is highlighted): IPv4 / IPv6 / MagicDNS name / OS & client version / owner / tags / key expiry date / last seen
- One-click copy buttons for IPv4, IPv6 and the MagicDNS name (with toast feedback); the button row wraps automatically
- **Admin console** jumps straight to that device's admin page
- **Approve device** for unauthorized devices (requires an API key with write scope; read-only keys get a clear hint to upgrade)
- The tailnet's MagicDNS domain and last update time are shown at the top

**Alerts**

- Optional system notifications when a device comes online or goes offline
- Device key expiry warnings: start N days before expiry (default 7, configurable, 0 disables)

**Stability & rate-limit safety**

- Background polling at the configured interval (default 5 min, 1–60), instant refresh when the panel opens
- After 3 consecutive failures the dashboard pauses retrying to avoid Tailscale API rate limits; click refresh once credentials or the network recover
- Changing the key clears the paused state and re-queries immediately
- Errors like 401/429 surface a concrete reason instead of a blank panel

## Install

Download [`tailscale.bar`](tailscale.bar) from this repo and open it with Metrix.Bar.

> Registry listing (awesome.metrix.bar) is in progress; once listed you can search for "Tailscale" in the dashboard gallery for one-click install.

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
