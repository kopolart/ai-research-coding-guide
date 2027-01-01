---
name: offline-ollama-setup
description: Configure privacy-first, zero-VPN offline AI coding with Ollama and Kilo Code / OpenCode, plus honest Google Colab GPU guidance.
---

# Skill: Offline Local AI Coding Setup (`offline-ollama-setup`)

Use this skill when working with confidential medical, institutional, or proprietary datasets — or when cloud VPN access is unstable:

## Option A — Fully Offline Local Execution (`Ollama`)
1. **Install `Ollama`** from `https://ollama.com`.
2. **Pull a coding model sized to your RAM/VRAM:**
   - 8 GB RAM / CPU: `ollama pull qwen2.5-coder:3b`
   - 16 GB+ RAM or 6–8 GB VRAM: `ollama pull qwen2.5-coder:7b`
   - 24 GB+ VRAM: `ollama pull qwen2.5-coder:14b`
3. **Connect your coding agent:**
   - In **Kilo Code** (VS Code / JetBrains / CLI) or **OpenCode**, set `Provider → Ollama`.
   - Set Base URL to `http://localhost:11434`.
4. **Verify zero-data-leakage privacy:** Disconnect cloud routes when handling sensitive rows; prompts stay 100% on your machine with zero VPN required.

## Option B — Reducing GPU Limits with `Google Colab` (Honest Caveats)
- The **official Google Colab extension for VS Code** lets notebooks run on Colab's free GPU (typically `NVIDIA T4 ~15 GB VRAM`).
- Open-source agents (`OpenCode` / `Kilo Code`) can also point to an Ollama/vLLM server exposed from Colab via tunnel (`ngrok` / `localtunnel`).
- **Important limits (reduces hardware need — does NOT eliminate it):**
  - Dynamic unpublished GPU quotas & account cooldowns
  - Idle timeout (~90 min) & 12-hour hard cap
  - Ephemeral VM storage (save checkpoints to Google Drive!)
  - Requires VPN/Google account access in Iran; **avoid uploading sensitive data**.
