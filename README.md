## Petr Draxler

Systems & hardware engineer in Seattle. Most of my time lives where bare metal, firmware, Linux, and automation meet — keeping large fleets of servers and edge machines predictable by day, and breaking a three-server home lab on evenings and weekends.

I also tinker heavily with local LLMs and embedded hardware, mostly trying to figure out how to put models next to real infrastructure without trusting them to grade their own homework.

---

### Public repos

- **[rusty-commander](https://github.com/DrakTheDude/rusty-commander)** — Two-panel Linux terminal workspace in pure Rust (`ratatui`, zero async runtime, zero OpenSSL/C deps, static `musl` binary that degrades cleanly down to 7-bit ASCII over serial/IPMI). Files, durable background jobs, `systemd`, Docker, Kubernetes, network/SSH, AMD/NVIDIA GPU telemetry, `/proc` processes, and a local LLM agent with 30 Rust-enforced tools, ephemeral approval gates, and a built-in model benchmark suite.
- **[zipline](https://github.com/DrakTheDude/zipline)** — Deterministic safeguards, claim checks, and typed human signatures for agentic CLI workflows (Claude Code). Built around a simple rule: risky actions stop outside the model until a human signs off, and every safeguard is proven able to fail.
- **[stackchan-local-llm](https://github.com/DrakTheDude/stackchan-local-llm)** — Local-first ESP32 firmware and server kit that turns an M5Stack StackChan into a fully offline voice/vision assistant with MCP tools and published tool-calling benchmarks across desktop and mobile GPUs.
- **[driftwood-pong](https://github.com/DrakTheDude/driftwood-pong)** — Playable Pong where every frame is generated live by a diffusion model (41 ms/frame on an RTX 4090) — mostly an experiment to find where live-inference-as-renderer actually breaks down.

### In the lab (private)

- **AgentDrax** — Self-hosted bare-metal and fleet operations appliance running daily on a dedicated Framework Desktop against a 3-server home lab (Supermicro, k3s, 3-OS PXE/iPXE stack, direct `efivarfs` UEFI boot automation, static Go installer, local `llama.cpp` routing, and signed human gates for anything destructive).

---

### What I tinker with

Bare-metal PXE/UEFI · Out-of-band management (Intel vPro/AMT, HPE iLO, Dell iDRAC, Supermicro BMC) · Linux (Ubuntu, Kairos) & Windows internals · k3s & QEMU/VMs · Rust, Python, Go, PowerShell, C#/.NET, C++ · Local LLMs (`llama.cpp` / `llama-swap`) · Hardware bring-up & an RC flight-data recorder designed to be physically incapable of interfering with the aircraft it monitors.

📍 Seattle, WA · ✉️ PetrDraxler@gmail.com
