# Lev (`@LevRa7`)

**AI Infrastructure & Systems Engineer** · Rust · Python · Linux  
Building **Model Context Protocol (MCP)** servers, local LLM tooling, and cross-platform DevOps automation.

**Open to:** Remote B2B / Contractor roles worldwide (`UTC+5:30`, EU & US overlap)  
**Contact:** [levra772@gmail.com](mailto:levra772@gmail.com) · Telegram `@levra7`

---

### What I Build

I bridge low-level **Linux / Windows / Android systems engineering** with modern **AI agent workflows** — focusing on fast, secure, self-hosted execution nodes that run without heavy cloud lock-in.

### Featured Open-Source Projects

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| **[`remote-harness-mcp-rs`](https://github.com/LevRa7/remote-harness-mcp-rs)** | `Rust` · `Axum` · `Tokio` · `SQLite FTS5` | Single-binary cross-platform MCP server (Windows, Linux, macOS, Android) with built-in Tailscale Funnel / Cloudflare Tunnel, native UIA/DXGI/X11 automation, and sub-millisecond search (`10.6 MB` idle RAM, `2,342 RPS`). |
| **[`LiveUSBAgent-mcp`](https://github.com/LevRa7/LiveUSBAgent-mcp)** | `Debian 13` · `Linux` · `MCP` | Bootable LiveUSB rescue OS that connects bare-metal or broken PCs to Claude, ChatGPT, or Gemini via QR code — read-only hardware/SMART triage, dry-run recovery actions, and cross-OS filesystems (`NTFS`, `BitLocker`, `LUKS`, `ZFS`, `APFS`). |
| **[`remote-harness-mcp`](https://github.com/LevRa7/remote-harness-mcp)** | `Python` · `asyncio` · `OAuth 2.1` | Original Python MCP execution node turning PCs, servers, and Android devices into remote AI agent nodes (succeeded by the Rust port). |

### Core Stack

- **Languages:** Rust, Python (`asyncio`, `FastAPI`), Bash, TypeScript
- **AI & Agent Infrastructure:** Model Context Protocol (MCP), `llama.cpp`, Ollama, local quantized LLMs, CLI agent orchestration
- **Systems & DevOps:** Linux (Debian), Docker, Kubernetes, Proxmox / QEMU-KVM, GitHub Actions CI/CD, security hardening (`cargo audit`, workspace sandboxing)
- **Networking:** Tailscale (`tsnet` / Funnel), WireGuard, VLESS/Reality (Xray), `mitmproxy`, TLS / OAuth 2.1 PKCE
