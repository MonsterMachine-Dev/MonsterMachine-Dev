# Nicolas Yammouny — MMC-DEV Lab

Self-taught full-stack developer and solo founder. I design, build, and personally operate **Freemise** — a subscription-only, ad-free, algorithm-free ecosystem of live platforms spanning social, streaming, and AI — end to end: data model, backend, auth, infrastructure, and deployment.

Before software: over a decade running telecom rollouts (GSM, Motorola) and heavy industrial operations (power generation, pump systems) across Africa and Iraq. Different domain, same instinct — understand every layer of a system well enough to be the one who fixes it when it breaks.

---

## What I'm building — the Freemise ecosystem

| Project | What it is |
|---|---|
| **The Castle** | Live multi-room social platform — custom auth, friend/DM systems, multilingual (EN/FR/AR) onboarding, full admin panel |
| **The Rooms** | Real-time streaming server — Python/FFmpeg HLS pipeline, room management, admin tooling |
| **Ask Your Way (AYW)** | Offline multi-model AI router — orchestrates several local LLMs with zero cloud dependency ([architecture write-up](https://github.com/MonsterMachine-Dev/ai-engineering-reports/blob/main/docs/03-ask-your-way-router.md)) |
| **Play Your Way** | Live IPTV streaming platform, thousands of channels, self-provisioned infrastructure |
| **7darwchouf** | Lebanese-market streaming platform |
| **Cook Your Way** | Recipe/inventory/mood-first cooking app (FastAPI + SQLite) |
| **Build With Bricks** | Godot-based brick-building game |
| **Haifa Tarot** | Trilingual AI tarot reading app |

These platforms are live, commercial products — source stays private, but the
engineering behind them is documented publicly in
**[ai-engineering-reports](https://github.com/MonsterMachine-Dev/ai-engineering-reports)**
and **[freemise-prior-art](https://github.com/MonsterMachine-Dev/freemise-prior-art)**.

---

## AI infrastructure & quantization

I run local open-weight models on consumer hardware (no dedicated GPU) as my daily driver — for coding, benchmarking, and inference work — alongside Claude for development.

Recent work: quantized and benchmarked large open-weight models (Hermes-4.3-36B dense, Qwen3-Coder-Next 80B MoE) entirely from clean full-precision sources, using custom-built imatrix calibration corpora built from real project data. The self-built quant **outperformed a professional reference build (Unsloth) by +10% prompt-processing and +7% generation speed** on identical hardware.

Also built and validated a multimodal (text/vision/voice) AI backend on the Gemma 4 model family, debugging real integration issues (chat-template handling, multimodal projector setup) through the full production API path.

Full write-ups, including the dead ends and real debugging incidents, not just the final numbers:
- **[From Hermes to Qwen: A Local AI Quantization Journey](https://github.com/MonsterMachine-Dev/ai-engineering-reports/blob/main/docs/01-quantization-hermes-qwen.md)**
- **[Building a Multimodal Marketing AI Agent on Gemma 4](https://github.com/MonsterMachine-Dev/ai-engineering-reports/blob/main/docs/02-multimodal-gemma4-agent.md)**

---

## Stack

**Languages/Frameworks:** Python (FastAPI), JavaScript/TypeScript, Kotlin, SQL/SQLite
**Systems:** Linux (Manjaro/Arch, Ubuntu), Docker, systemd, Cloudflare Tunnels, Hetzner VPS
**AI/LLM:** llama.cpp, GGUF quantization, imatrix calibration, multi-model routing, multimodal integration

---

## Contact

📧 nyammouni@proton.me
🤗 [huggingface.co/Nicolasy1979](https://huggingface.co/Nicolasy1979)
