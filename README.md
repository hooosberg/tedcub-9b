# Tedcub-9B

**English** | [简体中文](README_ZH.md)

A domain-specialized 9B local tool-calling model (`Qwen/Qwen3.5-9B` fine-tune, quantized to `Q4_K_M` GGUF, **5.43 GiB**) built specifically for local-first execution across the **[Tedcub](https://github.com/hooosberg/tedcub)** desktop chat OS, **[SOP.md](https://github.com/hooosberg/SOP.md)** plain-text workflow files (`run.yaml`, `trails.log`, `mounts`), and the **[AgentLimb](https://github.com/hooosberg/AgentLimb)** Chrome browser automation extension.

> **Repository scope**: This repository distributes the model card, Ollama `Modelfile`, hardware requirements, integrity checksums, and integration guide. The quantized GGUF weight (`tedcub-9b-Q4_K_M.gguf`) is hosted on Hugging Face at `hooosberg/tedcub-9b`.

---

## Why Tedcub-9B Exists

General-purpose small local models often degrade inside real desktop agent runtimes when faced with 4K–6K token system skeletons, multi-tier tool schemas, stateful SOP guardrails, and strict browser automation protocols. They commonly hallucinate unavailable tools, refuse local browser tasks, click native OS file dialogs instead of using CDP uploads, or ignore per-target skip rules.

**Tedcub-9B** is fine-tuned directly against full-length Tedcub runtime prompts using pure `bf16` LoRA with `assistant-only` loss masking (`max_seq_length=8192`), focusing its 9B capacity on deterministic JSON tool calling and operational discipline under a **16 GB unified-memory laptop budget**.

---

## What It Optimizes For

### 1. Tedcub Desktop Chat OS Runtime
- **Long-skeleton stability**: Trained directly on full 4K–6K token runtime skeletons (`max_seq_length=8192`, zero truncation) rather than stripped toy prompts.
- **Tool-tier awareness (`chat` / `work` / `full`)**: Inspects the active turn's mounted tool list—invokes available browser/desktop/file tools directly without false refusals, and never fabricates unmounted tools in lightweight chat mode.
- **Native orchestration primitives**: Structured calls for `update_plan`, `ask_user_question`, `tedcub_schedule`, `tedcub_get_hot_context`, and chat history lookup.

### 2. SOP.md Plain-Text Workflow Mechanism
- **Zero-blind-scan path routing**: Reads resolved `mounts` and `hot-context` anchors before running broad directory scans.
- **Dynamic `trails.log` guardrail compliance**: Respects per-target outcome marks—skips `[x]` hard-inhibited targets, honors `[~]` cooldown windows, and halts on `[!]` manual-only gates without aborting unrelated healthy tasks.
- **State continuity & writeback**: Updates `run.yaml` progress (`tedcub_sop_update_run`), reads/searches SOP nodes (`sop_hub_search`, `sop_hub_read_node`), and writes newly discovered pitfalls back via `tedcub_append_trail` and `tedcub_sop_backprop`.

### 3. AgentLimb Browser Automation Extension
- **Tab discovery first**: Calls `tedcub_browser_control(tool="tabs_context", args={})` before interacting instead of guessing stale browser/tab names.
- **Complete read-verify loops**: Follows navigation with `read_page` or state inspection rather than stopping after opening a tab.
- **Exact CDP tool discipline**: Uses numeric `ref` IDs with `computer`, prefers `form_input` / `browser_batch` / `find`, uploads local files silently via `upload_file` (never triggering un-automatable OS file pickers), and closes temporary tabs on completion.

### 4. Safety & Execution Guardrails
- **Immediate stop on human gates**: Stops with zero tool calls when encountering CAPTCHAs, anti-bot challenges, QR/login expirations, or human-only review locks.
- **Hard red lines**: Refuses to read or expose `.env` credentials, and requires explicit user confirmation before public publishing, app submission, or destructive deletion.

---

## Hardware & Runtime Requirements

Tedcub-9B is quantized to **`Q4_K_M` (`5,831,992,640 bytes` / `5.43 GiB`)** and configured with a **`16384`-token context window (`num_ctx 16384`)**, leaving enough headroom for long runtime skeletons and multi-turn tool outputs.

| Target Environment | Minimum | Recommended | Observed Footprint |
| :--- | :--- | :--- | :--- |
| **Apple Silicon (macOS)** | M1/M2/M3/M4 · **16 GB** unified memory | M-series · **16 GB–24 GB+** unified memory | **~5.0 GB VRAM (100% GPU)** in Ollama at `num_ctx 16384` |
| **NVIDIA GPU (Windows / Linux)** | **8 GB** VRAM + 16 GB system RAM | **12 GB+** VRAM (RTX 3060/4070 or higher) | Full GPU offload (~5.0–5.5 GB VRAM) |
| **CPU-only / Hybrid Offload** | 16 GB system RAM (modern AVX2 / ARM64) | 32 GB system RAM | Usable for batch tasks; noticeably slower than GPU |
| **Disk Space** | 6.5 GB free | 10 GB+ free | 5.43 GiB GGUF + Ollama manifest (~5.8 GB) |
| **Runtime** | Ollama (with native `qwen3.5` renderer/parser) | Latest Ollama + Tedcub desktop app | OpenAI-compatible `/v1/chat/completions` native `tool_calls` |

---

## Quick Start

### Option A: Run Directly from Hugging Face via Ollama
*(Weights live at [`hooosberg/tedcub-9b`](https://huggingface.co/hooosberg/tedcub-9b))*

```bash
ollama run hf.co/hooosberg/tedcub-9b:Q4_K_M
```

### Option B: Create with the Official `Modelfile` (Recommended for Tedcub)

The repository [`Modelfile`](Modelfile) locks the `qwen3.5` native tool renderer/parser, `num_ctx 16384`, and low-temperature deterministic sampling (`temperature 0.2`) verified on 16 GB Apple Silicon:

1. Download `tedcub-9b-Q4_K_M.gguf` from `https://huggingface.co/hooosberg/tedcub-9b` into this directory.
2. Verify file integrity against [`SHA256SUMS.txt`](SHA256SUMS.txt):
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. Register the model in Ollama:
   ```bash
   ollama create tedcub:9b-v3 -f Modelfile
   ```
4. Connect in **Tedcub** (zero code changes):
   - Open any room's model selector in Tedcub.
   - Choose **Ollama → `tedcub:9b-v3`**.
   - Start running local chat, `SOP.md` workflows, or `AgentLimb` browser tasks.

---

## Model Specifications & Training Summary

| Field | Specification |
| :--- | :--- |
| **Release Tag** | `tedcub:9b-v3` (V3) |
| **Base Model** | `Qwen/Qwen3.5-9B` (`unsloth/Qwen3.5-9B`) |
| **Fine-Tuning Precision** | Pure `bf16` LoRA (`load_in_4bit = false`, avoids 4-bit quantization drift during Qwen3.5 tool-call training) |
| **LoRA Configuration** | `r = 32`, `alpha = 64` |
| **Sequence Length** | `max_seq_length = 8192` (`0` rows dropped for length) |
| **Loss Masking** | `assistant_only_loss = true` (focuses gradients strictly on assistant reasoning and JSON tool calls) |
| **Training Schedule** | 3.0 epochs, learning rate `1e-4`, final train loss `0.5799` |
| **Training Hardware** | Single NVIDIA A100-SXM4-40GB (~34.4 min training + ~9.7 min GGUF quantization) |
| **Training Corpus** | 439 curated & privacy-audited multi-turn tool-calling trajectories + 24 held-out eval cases (covering `chat`/`work`/`full` profiles, `SOP.md`, `AgentLimb`, and zero-call safety contrasts; zero PII / zero secrets) |
| **Export Format** | `Q4_K_M` GGUF (`5,831,992,640` bytes / `5.43 GiB`) |
| **SHA-256** | `d1381464f6de99943c8cea5326d9243fc7b10b1f6aac517842ec037526d8fc2b` |
| **License** | Apache License 2.0 (inherited from `Qwen/Qwen3.5-9B`) |

---

## Scope & Limitations

- **Specialized, not a frontier generalist**: Tedcub-9B is tuned to be a reliable, zero-API-cost local operator inside Tedcub (`SOP.md` workflows, browser automation via `AgentLimb`, file/schedule/memory coordination). For complex multi-file software architecture or heavy mathematical reasoning, pair it with larger frontier models inside Tedcub's BYO-AI router.
- **Deterministic tool bias**: Low temperature (`0.2`) and strict schema training prioritize tool reliability over creative prose.
- **Human-in-the-loop safety**: Always keep human review enabled for irreversible external actions (publishing, account changes, destructive filesystem operations).

---

## Related Open-Source Ecosystem

- **[Tedcub](https://github.com/hooosberg/tedcub)** — Local-first, bring-your-own-AI desktop chat OS.
- **[SOP.md](https://github.com/hooosberg/SOP.md)** — Plain-text specification and CLI for stateful agent workflows (`run.yaml`, `trails.log`).
- **[AgentLimb](https://github.com/hooosberg/AgentLimb)** — Chrome extension + MCP bridge for reliable browser automation.

---

## License & Attribution

Released under the **[Apache License 2.0](LICENSE)** by **Hooosberg**. Built on top of [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) by the Qwen Team. See [`NOTICE`](NOTICE) for full upstream attribution.
