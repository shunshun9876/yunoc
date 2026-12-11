<p align="center">
  <a href="ai-workflow.md">简体中文</a> · <strong>English</strong>
</p>

# AI Services & Cross-Border Development Workflow Guide

Whether you use web apps, IDEs, CLIs, or desktop clients with **ChatGPT, Claude, Gemini, Cursor, or GitHub Copilot**, three network issues account for most day-to-day friction: **frequent region changes, brief disconnects falling back to your local IP, and juggling multiple work devices**.

Here is a practical Yunoc setup designed for stable, predictable AI workflows.

---

## Recommended 3-Step Setup

1. **Stick to One Consistent Overseas Route**
   - Pick an overseas line supported by your target AI tools (for example US, Taiwan, Japan, or Singapore — US and Taiwan lines broadly cover mainstream overseas AI platforms) and keep it consistent during your work session instead of hopping regions frequently.
2. **Use Global Mode During Heavy AI Sessions**
   - Modern AI platforms split authentication, model endpoints, telemetry, and desktop app traffic across multiple domains. With partial split routing, one request may go over the remote route while an auth or API call goes out locally.
   - Switching to **Global Mode** ensures your browser, desktop apps, and terminal tools all exit through the same encrypted channel consistently.
3. **Enable Kill Switch Protection**
   - Turn on **Kill Switch** in the official Windows or macOS Yunoc client (on Android, enable system-level protection via **Settings → System connection protection**).
   - If your laptop wakes from sleep, Wi-Fi fluctuates, or the line reconnects, Kill Switch blocks outbound public traffic outside the secure channel so open AI tabs and IDE plugins do not leak your real local IP during the gap.

> Learn more: [Kill Switch Protection Guide](kill-switch.en.md)

---

## Why This Setup Fits AI & Developer Workflows

- **Fewer region-mismatch interruptions**: Keeping outbound traffic unified and blocking local-IP fallback on drops reduces unexpected session resets, repeated verification prompts, and region warnings (note: always follow each AI provider's own terms of service and account policies).
- **No simultaneous device limit on paid plans**: All paid Yunoc plans (both monthly plans and 365-day data packs) place no limit on simultaneous online devices, letting your desktop, laptop, phone, and tablet stay connected together ([Simultaneous Device Rules](https://www.yunoc.com/plans/devices?lang=en)).
- **Test before buying**: Every new account includes automatic free trial time with no payment required so you can verify your own devices and workflows first ([Start Free Trial](https://www.yunoc.com/?lang=en#trial)).

---

## Quick Plan Selection

- **Daily remote work & heavy AI / dev usage**: Monthly plans with recurring data allowance resets ([Compare Plans](https://www.yunoc.com/plans?lang=en)).
- **Lighter, travel, or backup usage**: **365-day data packs** with a single annual allowance that does not reset monthly ([Data Allowance Rules](https://www.yunoc.com/plans/data?lang=en)).

---

## Related Official Links

- [Can I use it with ChatGPT and other overseas AI tools? (FAQ)](https://www.yunoc.com/faq?lang=en#faq-ai)
- [Cross-Border Remote Work & Dev Guide](https://www.yunoc.com/guide/cross-border-remote?lang=en)
- [Return-to-China Routing Guide](https://www.yunoc.com/guide/return-china?lang=en)
- [Local Routing, Access & Speed Troubleshooting](https://www.yunoc.com/help/routing?lang=en)
- [Sign-In, Line Sync & Connection Troubleshooting](https://www.yunoc.com/help/connect?lang=en)
