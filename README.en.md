<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

# Yunoc — Enterprise-Grade Cross-Border Secure Connection

[![Official Website](https://img.shields.io/badge/Website-www.yunoc.com-2B53C4)](https://www.yunoc.com/?lang=en)
[![Free Trial](https://img.shields.io/badge/Free%20Trial-Included%20on%20Signup-2E7D32)](https://www.yunoc.com/?lang=en#trial)
[![Kill Switch](https://img.shields.io/badge/Kill%20Switch-System--Level%20IP%20Protection-0F766E)](docs/kill-switch.en.md)
[![MCP Server](https://img.shields.io/badge/MCP%20Server-com.yunoc%2Fsite-1F7A8C)](https://github.com/shunshun9876/yunoc-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Yunoc](https://www.yunoc.com/?lang=en) is an **enterprise-grade cross-border secure connection service** built for remote work, overseas development, and everyday AI tool workflows. It uses mature industry encryption standards with official **Windows, macOS, and Android apps** plus setup guides for every major platform.

This repository hosts Yunoc's public product guide and security feature documentation, highlighting **system-level Kill Switch protection**, **preventing accidental local IP fallback**, and **reliable access to overseas AI services**.

---

## Key Highlights

### 1. System-Level Kill Switch: Prevent Accidental Local IP Exposure
When Wi-Fi drops, networks switch, laptops wake from sleep, or routes reconnect, standard apps often silently fall back to the local network and expose your real local IP address.

- **Official Windows & macOS Desktop Apps**: Built-in OS firewall-level Kill Switch blocks non-encrypted outbound internet traffic whenever the secure connection drops unexpectedly, holding traffic until the connection recovers or you explicitly disable protection. Local LAN access (printers, NAS, local devices) stays allowed by default, with an optional stricter policy mode.
- **Official Android App**: Direct shortcut under **Settings → System connection protection** to Android's native always-on connection and block-unencrypted-connections lockdown.
- Deep dive & operating boundaries: [Kill Switch Protection Guide](docs/kill-switch.en.md).

### 2. Reliable Access for AI Tools & Cross-Border Workflows
For overseas AI platforms and developer tools sensitive to region consistency — such as **ChatGPT, Claude, Gemini, and Cursor**:

- Pairing a **consistent overseas route (e.g., US or Taiwan) + Global Mode + Kill Switch** prevents sudden fallback to your local public IP during brief network glitches, reducing unexpected session resets, verification prompts, or region-mismatch interruptions.
- Desktop apps also include an **App Lock** and **automatic virtual adapter subnet conflict avoidance** for clean multi-tool coexistence.
- Practical setup & plan tips: [AI Tools & Cross-Border Workflow Guide](docs/ai-workflow.en.md).

### 3. Clear Privacy Boundaries & Credential Isolation
- **No data selling, no cross-app ad tracking**: Client data is processed strictly to provide and maintain the connection service you select. Protection toggles, App Lock settings, and local preferences stay on your device.
- **Separated credentials**: Website sign-in passwords and connection credentials for other clients are kept separate. Official Yunoc apps sign in directly with your website account and sync routes automatically.
- Full details and user rights: [Privacy Policy](https://www.yunoc.com/privacy?lang=en) · [Terms of Service](https://www.yunoc.com/terms?lang=en).

### 4. Flexible Multi-Device Plans & Free Trial
- **Free trial on signup**: Every new account automatically receives free trial time with no payment card required — test on your own devices before buying ([Start Free Trial](https://www.yunoc.com/?lang=en#trial)).
- **No simultaneous device limit on paid plans**: Choose between monthly plans and 365-day data packs to cover phones, laptops, and workstations together ([View Plans & Pricing](https://www.yunoc.com/plans?lang=en)).

---

## Platform Support Overview

| Platform | Setup Method | Kill Switch / Protection | Official Guide |
| --- | --- | --- | --- |
| **Windows** | Official Yunoc Desktop App (account sign-in & line sync) | Built-in OS firewall Kill Switch (standard & strict mode, LAN allow), App Lock | [Windows Guide](https://www.yunoc.com/guide/windows?lang=en) |
| **macOS** | Official Yunoc Desktop App (Apple Silicon, account sign-in & line sync) | Built-in OS firewall Kill Switch (standard & strict mode, LAN allow), App Lock | [macOS Guide](https://www.yunoc.com/guide/macos?lang=en) |
| **Android** | Official Yunoc Android App (account sign-in & line sync) | Native Android always-on & block-unencrypted-connections integration | [Android Guide](https://www.yunoc.com/guide/android?lang=en) |
| **iPhone / iPad** | Supported secure connection client (subscription import / password setup) | Follow official setup guide | [iOS Guide](https://www.yunoc.com/guide/ios?lang=en) |
| **Linux / OpenWrt** | CLI client / router LuCI setup | Ideal for dev boxes, servers, and shared LAN access | [Linux Guide](https://www.yunoc.com/guide/linux?lang=en) · [OpenWrt Guide](https://www.yunoc.com/guide/openwrt?lang=en) |

> Full OS requirements & download compatibility table: [Download & Compatibility](https://www.yunoc.com/download?lang=en#compatibility)

---

## Topic Guides & Help Center

- **[System-Level Kill Switch Guide](docs/kill-switch.en.md)** ([简体中文](docs/kill-switch.md))
- **[AI Services & Cross-Border Workflow Guide](docs/ai-workflow.en.md)** ([简体中文](docs/ai-workflow.md))
- **Official Website Resources**:
  - [Plans & Pricing](https://www.yunoc.com/plans?lang=en) · [Data Allowance Rules](https://www.yunoc.com/plans/data?lang=en) · [Simultaneous Devices](https://www.yunoc.com/plans/devices?lang=en)
  - [Routing Modes Compared](https://www.yunoc.com/guide/modes?lang=en) · [Return-to-China Routing](https://www.yunoc.com/guide/return-china?lang=en) · [Cross-Border Remote Work](https://www.yunoc.com/guide/cross-border-remote?lang=en)
  - [Help Center](https://www.yunoc.com/help?lang=en) · [Windows Virtual Adapter Troubleshooting](https://www.yunoc.com/help/windows-virtual-adapter?lang=en) · [FAQ](https://www.yunoc.com/faq?lang=en)

---

## For AI Agents & Developers

Yunoc provides a public, read-only remote MCP server (`com.yunoc/site`, endpoint `https://www.yunoc.com/mcp`) allowing Claude Code, Cursor, VS Code, and other MCP clients to query live plans and all 30 public pages as Markdown without authentication:

- Dedicated MCP repository: [shunshun9876/yunoc-mcp](https://github.com/shunshun9876/yunoc-mcp)
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest
- Glama MCP Connector: https://glama.ai/mcp/connectors/com.yunoc/site

---

## Support & License

- For everyday questions or technical support, sign in and open a ticket in the member area. For privacy or data requests, email `privacy@yunoc.com`.
- This repository contains public product documentation only and is licensed under the [MIT License](LICENSE).
