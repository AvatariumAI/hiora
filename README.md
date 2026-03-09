# Hiora: Real-time 3D AI Avatar for OpenClaw 🦞

> Your AI, face to face. A lightweight desktop companion with a real-time 3D avatar that talks, listens, and thinks.

[![Download](https://img.shields.io/badge/Download-hiora.app-6366F1?style=flat-square)](https://hiora.app)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-lightgrey?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)]()

Hiora is a free desktop app that brings a live AI avatar to your screen. It connects to [Avatarium](https://avatarium.ai) for the 3D avatar and to OpenClaw (or any compatible AI agent) for the brain. The result: a floating companion you can talk to, anytime.

<p align="center">
  <img src="hiora-screenshot.png" width="304" alt="Hiora app screenshot" />
</p>

---

## Download

Head to **[hiora.app](https://hiora.app)** to download the latest version.

| Platform | Requirement |
|----------|-------------|
| macOS    | macOS 12 or later (Apple Silicon + Intel) |
| Windows  | Windows 10 or later (64-bit) |

---

## Getting Started

### 1. Create a free Avatarium account

Go to [dashboard.avatarium.ai](https://dashboard.avatarium.ai) and sign up for free. The free plan includes 20 minutes of voice conversation per month.

### 2. Create your avatar

1. Click **New Avatar** in the dashboard
2. Pick a name, appearance, and voice
3. Open the avatar's **Settings** tab
4. Scroll down to **Voice Renderer** and toggle it **ON**

> **Important:** Voice Renderer must be enabled for Hiora to work. Without it, the avatar will not respond.

5. Copy your **Avatar ID** from the URL bar or the Overview tab (it looks like `abc1def2ghi`)

### 3. Install and open Hiora

Download from [hiora.app](https://hiora.app) and install it on your machine. Open the app and you will see a floating 360x640 window.

### 4. Connect your AI agent (OpenClaw / ZeroClaw)

Hiora needs an AI brain to power conversations. It connects to any OpenClaw-compatible gateway running locally or remotely.

**If you use OpenClaw or ZeroClaw:**

1. Make sure your agent is running (`openclaw start` or equivalent)
2. Find your Gateway URL – usually `http://localhost:18789`
3. Find your Gateway Token – in `~/.openclaw/openclaw.json` under the `token` field

### 5. Configure Hiora

Click the **gear icon** (or click the title bar) to open Settings:

| Setting | What to enter |
|---------|---------------|
| Avatar ID | The ID you copied from the Avatarium dashboard |
| OpenClaw URL | Your gateway URL (e.g. `http://localhost:18789`) |
| Gateway Token | Your token from `~/.openclaw/openclaw.json` |
| Display Name | Optional – shown in the title bar |
| Always on Top | Keep Hiora floating above other windows |

Click **Save**. The avatar should appear and greet you.

---

## Using Hiora

| Action | How |
|--------|-----|
| Start a voice conversation | Click the **microphone** button |
| Type a message | Use the chat input at the bottom |
| Show / hide chat history | Click the **chat bubble** icon |
| Toggle avatar video on/off | Click the **video** icon |
| Adjust volume / speed | Use the sliders in Settings |

---

## Voice Renderer

Voice Renderer is an Avatarium feature that enables real-time lip-synced speech on your avatar. It must be switched **ON** in your avatar's Settings tab on the dashboard before using Hiora. If your avatar is silent or unresponsive, this is the first thing to check.

---

## Using Hiora Across Devices with Tailscale

You can run OpenClaw on one machine and use Hiora on another – for example, running your AI agent on a home server or desktop and connecting to it from a laptop or a second computer.

[Tailscale](https://tailscale.com) (or any similar tool like ZeroTier or Cloudflare Tunnel) creates a secure private network between your devices, so Hiora can reach your OpenClaw gateway from anywhere.

### Setup

1. **Install Tailscale** on both machines and sign in with the same account
2. **Find your machine's Tailscale IP or hostname** – shown in the Tailscale app or at [login.tailscale.com](https://login.tailscale.com). It looks like `100.x.x.x` or `your-machine-name.tail1234.ts.net`
3. **Make sure OpenClaw listens on all interfaces**, not just localhost. Check your OpenClaw config and set the host to `0.0.0.0` if needed (some versions default to `127.0.0.1`, which blocks remote connections)
4. In Hiora Settings on the second machine, enter your Tailscale URL as the OpenClaw URL:

```
http://100.x.x.x:18789
```
or
```
http://your-machine-name.tail1234.ts.net:18789
```

5. Use the same **Gateway Token** from your main machine's `~/.openclaw/openclaw.json`

The 3D avatar renders from Avatarium's cloud, so only the AI brain traffic goes through Tailscale. Latency is typically very low on the same Tailscale network.

---

## Links

- [hiora.app](https://hiora.app) – Download Hiora
- [avatarium.ai](https://avatarium.ai) – Avatarium platform
- [dashboard.avatarium.ai](https://dashboard.avatarium.ai) – Manage your avatars
- [openclaw.ai](https://openclaw.ai) – OpenClaw AI agent
- [tailscale.com](https://tailscale.com) – Secure networking between devices

---

## License

MIT
