# Tailscale for Metrix.Bar

简体中文 | [English](README.en.md)

一个为 [Metrix.Bar](https://metrix.bar) 做的 Tailscale 原生看板：菜单栏实时显示 tailnet 在线设备数，点开面板查看每台设备的 IP、系统版本与密钥到期状态，点一下设备卡片即可复制 IP。

通过 Tailscale 官方管理 API（`api.tailscale.com`）查询，只读权限即可。本机无需安装 Tailscale 也能查看整个 tailnet 的设备状态；API 密钥保存在系统钥匙串里，不写入源码、不产生日志。

已在注册表上架，可以直接安装：

```text
metrixbar://install/tailscale?registry_url=https%3A%2F%2Fawesome.metrix.bar%2Fdashboards%2Findex.json
```

也可以在 [awesome.metrix.bar](https://awesome.metrix.bar/dashboards/tailscale) 的详情页点「安装」。

## 预览

浅色与深色主题下的面板（图中为示例数据）：

| 浅色 | 深色 |
| --- | --- |
| ![浅色主题面板](previews/preview-1.png) | ![深色主题面板](previews/preview-2.png) |

## 特性

**菜单栏**

- 显示 `T 8/9`（在线数/总数），全部离线时显示 `T !`
- 可切换为仅显示图标
- 悬停查看摘要：本机在线状态、在线数、MagicDNS 域名、最近更新时间
- 右键菜单：立即刷新（⌘R）、打开 Tailscale 管理后台

**面板**

- 统计条：设备总数、系统分布（Linux 5 · macOS 1 …）、密钥警告数
- 打开面板时若数据超过 1 分钟自动强制刷新，看到的一定是新数据
- 在线/离线两个分区，在线设备排前面
- 每台设备：状态圆点（绿=在线，灰=离线）、DNS 名称、Tailscale IP、系统与客户端版本
- 徽章：本机、出口节点、外部节点、未授权、有更新、密钥到期提醒（N 天后到期 / 已过期 N 天）
- 离线设备显示最近上线时间（「离线 · 17 分钟前」）
- **点设备卡片展开详情**：IPv4 / IPv6 / MagicDNS 名称 / 所有者 / 标签 / 密钥到期日期 / 最近上线
- 详情内一键复制：IPv4、IPv6、MagicDNS 域名各有独立复制按钮（toast 反馈）
- **在管理后台打开**：直达该设备的管理页
- **批准未授权设备**：未授权设备详情里有「批准此设备」按钮（需要带写权限的 API key，普通只读密钥会提示升级权限）
- 顶部显示 tailnet 的 MagicDNS 域名

**提醒**

- 设备上下线系统通知（可开关）：设备上线或离线时各提醒一次
- 设备密钥到期提醒：到期前 N 天开始显示警告（默认 7 天，可调，0 关闭）

**稳定性与风控**

- 后台按设置间隔轮询（默认 5 分钟，可调 1–60 分钟），点开面板立即刷新
- 连续 3 次查询失败自动暂停重试（避免触发 Tailscale API 限流），更新密钥或网络恢复后点刷新即恢复
- 更换密钥自动解除暂停并立即重新查询
- 401/429 等错误都会给出具体原因，不会只显示一片空白

## 安装

### 从注册表安装（推荐）

在 Metrix.Bar 的看板库中搜索 "Tailscale"，或使用上面的 `metrixbar://` 链接。

### 手动安装

下载本仓库的 [`tailscale.bar`](tailscale.bar)，双击或拖入 Metrix.Bar 即可安装。

## 配置

| 设置 | 说明 |
| --- | --- |
| Tailscale API 密钥 | 在 [login.tailscale.com/settings/keys](https://login.tailscale.com/settings/keys) 选择 **API keys** → Generate API key（注意不是 Auth keys，`tskey-auth-` 开头的设备登录密钥无法调用 API），只读权限即可 |
| 自动刷新间隔 | 后台轮询间隔（分钟），默认 5 |
| 显示离线设备 | 关闭后只显示在线设备 |
| 显示外部节点 | Mullvad 出口节点等外部设备，默认隐藏 |
| 设备上下线通知 | 设备上线/离线时发送系统通知，默认关闭 |
| 密钥到期提醒 | 设备密钥到期前 N 天显示警告，默认 7 天，0 关闭 |
| 托盘显示 | 在线数/总数 或 仅图标 |

## 隐私

- API 密钥以 secret 形式存入系统钥匙串
- 仅向 `https://api.tailscale.com` 发起只读请求（设备列表），无任何其他网络通信
- 不写入日志，不经过第三方服务

## 许可

[MIT](LICENSE) © 2026 Somno
