<div align="center">

# Veyro Router

**Local AI Gateway & Multi-Provider Router for Coding Agents**

[![Latest Release](https://img.shields.io/github/v/release/distantguy-h/Veyro-router?style=for-the-badge&color=18181b)](https://github.com/distantguy-h/Veyro-router/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-27272a?style=for-the-badge)](#download)
[![Status](https://img.shields.io/badge/Cloud%20Status-Online-22c55e?style=for-the-badge)](https://api.dgaijb.dpdns.org/health)

</div>

---

## Overview

**Veyro Router** is a fast, lightweight local AI gateway that unifies multiple AI subscriptions and providers behind a single OpenAI / Anthropic-compatible endpoint (`http://127.0.0.1:3425/v1`), built for modern coding agents and IDEs.

### Key Features

- **Unified Multi-Provider Routing** — Connect Google Gemini, Anthropic Claude, OpenAI / Codex, DeepSeek, GLM, and more under one local gateway with automatic failover and load balancing.
- **Built-in Cloudflare Tunnel** — Share your local gateway securely over HTTPS (`*.trycloudflare.com` or custom Zero Trust domain) right from the **Gateway** tab.
- **Gateway Keys & Remote Sync** — Create isolated `sk-veyro-key-...` keys per device/client and connect secondary machines via **Another Veyro**.
- **Privacy & Security** — Local-first execution, Ed25519-signed license verification, and per-device protection.

---

## Download

| Platform | Architecture | Download |
|---|---|---|
| Windows 10 / 11 | `x64` (`amd64`) | [**veyro-local-release.exe (v1.0.0)**](https://github.com/distantguy-h/Veyro-router/releases/download/v1.0.0/veyro-local-release.exe) |

> **Note:** On first launch, Windows SmartScreen may show a prompt for unsigned binaries. Click **More info** → **Run anyway** to start Veyro.

---

## Quick Start

1. **Download & Run** `veyro-local-release.exe` — Veyro starts in the System Tray and opens the dashboard.
2. **Activate License** — Enter your Veyro License Key to enable cloud features.
3. **Add Providers** — Go to **Providers** and sign in to your AI accounts.
4. **Connect Your IDE / Agent** — Point your client to `http://127.0.0.1:3425/v1` (or enable **Gateway → Cloudflare Tunnel** + **Gateway keys** for remote access).

---

## Remote Access (Cloudflare Tunnel)

1. Open **Settings → Network and sharing** and enable **Share on local network**.
2. Open **Gateway → Gateway keys** and create a key (`sk-veyro-key-...`).
3. Open **Gateway → Cloudflare Tunnel** and click **Start Tunnel** (leave Token blank for a free Quick Tunnel, or paste your Cloudflare Zero Trust token for a custom domain).
4. Copy the **Public API Base URL** and use it with your Gateway key on any remote machine.

---

## Links

- **Cloud Status:** [api.dgaijb.dpdns.org/health](https://api.dgaijb.dpdns.org/health)
- **Releases:** [github.com/distantguy-h/Veyro-router/releases](https://github.com/distantguy-h/Veyro-router/releases)