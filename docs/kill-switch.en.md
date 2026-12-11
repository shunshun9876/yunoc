<p align="center">
  <a href="kill-switch.md">简体中文</a> · <strong>English</strong>
</p>

# Kill Switch: Preventing Accidental Local IP Fallback on Drops

During cross-border remote work, software development, or daily AI tool usage, the most common cause of unintended local IP exposure is not forgetting to connect — it is **brief interruptions while already connected**:

- Wi-Fi hiccups or roaming between access points;
- Laptop sleep and wake transitions;
- Automatic reconnects under congested networks;
- Switching between regional routes.

Without system-level Kill Switch protection, browsers, desktop AI apps, and background sync clients immediately fall back to your physical network interface during those few seconds, sending requests directly from your real local IP.

---

## How Yunoc's Kill Switch Works

Yunoc enforces disconnect protection at the **operating-system network protection layer**, rather than relying solely on browser extensions or per-app proxy flags:

### 1. Official Windows & macOS Desktop Apps
- **OS firewall-level blocking**: When Kill Switch is enabled and a connection is active, the client manages native OS firewall policies. If the encrypted connection drops unexpectedly, outbound public-internet traffic outside the secure channel is blocked immediately until the connection recovers or you explicitly turn protection off.
- **LAN access kept practical**: Local-network traffic (such as printers, routers, and home/office NAS devices) remains allowed by default so everyday local tools keep working; a stricter policy option is also available when tighter isolation is needed.
- **IPv6 leak prevention**: In Global Mode, outbound traffic does not silently bypass the encrypted channel over local IPv6.
- **Clean recovery without manual tweaks**: While protection is actively holding traffic, reconnecting restores access without dropping the shield; turning off Kill Switch or disconnecting to restore local network immediately restores regular internet access.

### 2. Official Android App
- Under **Settings → System connection protection**, the Yunoc Android app links directly to Android's native **Always-on connection** and **Block unencrypted connections** settings.
- Once enabled, Android itself blocks non-channel internet traffic system-wide even across background app restarts or network switches.

---

## When Should You Enable Kill Switch?

| Scenario | Why Kill Switch Helps |
| --- | --- |
| **ChatGPT, Claude, Gemini, Cursor & overseas AI apps** | Stops background API calls and open tabs from falling back to your local IP during sleep/wake or short drops, reducing sudden verification prompts or region-mismatch disconnects. |
| **Public Wi-Fi (hotels, transit lounges, cafes)** | Prevents traffic from silently reverting to an untrusted wireless network if the connection drops. |
| **Cross-border remote work & admin consoles** | Keeps your outbound exit consistent without abrupt flips between local and remote IPs. |
| **Privacy-conscious daily browsing** | Enforces a clear fail-closed boundary: either traffic goes through the encrypted channel, or outbound internet pauses until reconnected. |

---

## Practical Boundaries to Keep in Mind

1. **Best paired with Global Mode**: If you use split routing, sites assigned to local direct access intentionally use your local network. When your goal is zero local-IP fallback (for example with overseas AI platforms), use **Global Mode + a fixed overseas route + Kill Switch**.
2. **Paused browsing while disconnected is expected**: If the channel drops while Kill Switch is armed, web pages stopping is confirmation that the shield is blocking direct local traffic. Reconnect in the app or turn off Kill Switch to resume direct local browsing.
3. **Device-local preferences**: Kill Switch settings, App Lock, and connection preferences stay stored locally on your device.

---

## Related Official Pages

- [Download Yunoc Clients & Compatibility](https://www.yunoc.com/download?lang=en#compatibility)
- [Routing Modes Compared](https://www.yunoc.com/guide/modes?lang=en)
- [Drops, Sleep & Reconnecting Help](https://www.yunoc.com/help/drops?lang=en)
- [Windows Virtual Adapter Troubleshooting](https://www.yunoc.com/help/windows-virtual-adapter?lang=en)
- [Privacy Policy](https://www.yunoc.com/privacy?lang=en)
