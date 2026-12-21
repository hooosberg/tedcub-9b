---
language:
  - zh
  - en
license: apache-2.0
base_model: Qwen/Qwen3.5-9B
library_name: gguf
pipeline_tag: text-generation
tags:
  - qwen3.5
  - gguf
  - ollama
  - tool-calling
  - function-calling
  - agent
  - browser-automation
  - sop-md
  - tedcub
  - agentlimb
  - local-llm
  - lora
  - mcp
model-index:
  - name: tedcub-9b
    results: []
---

# Tedcub-9B (`Q4_K_M` GGUF)

**Tedcub-9B** is a specialized 9B local tool-calling model fine-tuned from [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) (`bf16` LoRA, `r=32`, `alpha=64`, `max_seq_length=8192`, `assistant_only_loss=true`) and quantized to **`Q4_K_M` GGUF (`5.43 GiB`)**.

It is engineered for local-first execution across three open-source components:
- **[Tedcub](https://github.com/hooosberg/tedcub)** — Local-first, bring-your-own-AI desktop chat OS (4K–6K live runtime skeletons and `chat` / `work` / `full` tool tiers).
- **[SOP.md](https://github.com/hooosberg/SOP.md)** — Plain-text stateful workflow specification (`mounts`, `run.yaml` resumable runs, and decaying `trails.log` guardrails).
- **[AgentLimb](https://github.com/hooosberg/AgentLimb)** — Chrome extension + MCP bridge for deterministic CDP browser automation (`tabs_context`, `read_page`, `computer`, `form_input`, `browser_batch`, silent `upload_file`).

GitHub project archive & documentation: [`https://github.com/hooosberg/tedcub-9b`](https://github.com/hooosberg/tedcub-9b)

---

## Key Capabilities

1. **Long-Skeleton Tool-Tier Discipline**: Trained directly on 4K–6K token live runtime prompts (`max_seq_length=8192`, zero truncation) so it uses mounted tools without false refusals and never hallucinates unmounted tools in lightweight chat mode.
2. **Native SOP.md Reflexes**: Uses resolved `mounts` and `hot-context` anchors instead of blind filesystem scans; respects `[x]` hard-inhibited, `[~]` cooldown, and `[!]` manual-only entries in `trails.log` without aborting unrelated healthy tasks; writes back operational lessons via `tedcub_append_trail` and `tedcub_sop_backprop`.
3. **AgentLimb Browser Automation Hygiene**: Probes active tabs with `tabs_context` first, always pairs navigation with `read_page`, passes numeric `ref` IDs to `computer`, uploads files silently via `upload_file` (never opening OS file dialogs), and cleans up temporary tabs.
4. **Hard Safety Guardrails**: Stops immediately (zero tool calls) on CAPTCHAs, anti-bot walls, expired logins, or human-signoff locks; refuses `.env` secret access and requires confirmation before irreversible actions.

---

## Hardware & Runtime Requirements

| Platform | Minimum | Recommended | Observed Usage (`num_ctx 16384`) |
| :--- | :--- | :--- | :--- |
| **Apple Silicon (macOS)** | M1+ · **16 GB** unified memory | 16–24 GB+ unified memory | **~5.0 GB VRAM (100% GPU)** in Ollama |
| **NVIDIA GPU (Windows / Linux)** | **8 GB** VRAM + 16 GB RAM | **12 GB+** VRAM | Full GPU offload (~5.0–5.5 GB VRAM) |
| **Disk Space** | 6.5 GB free | 10 GB+ free | 5.43 GiB GGUF (`5,831,992,640` bytes) |

---

## Quick Start with Ollama

### Direct pull from Hugging Face

```bash
ollama run hf.co/hooosberg/tedcub-9b:Q4_K_M
```

### Recommended: Import with the included `Modelfile`

Using the bundled `Modelfile` pins `RENDERER qwen3.5`, `PARSER qwen3.5`, `num_ctx 16384`, and deterministic low-temperature sampling (`temperature 0.2`):

```bash
# Verify integrity first
shasum -a 256 -c SHA256SUMS.txt

# Register into Ollama
ollama create tedcub:9b-v3 -f Modelfile
```

Then select **Ollama → `tedcub:9b-v3`** inside **Tedcub** (zero code changes required).

---

## Files in This Repository

- `tedcub-9b-Q4_K_M.gguf` — Quantized model weights (`5,831,992,640` bytes / `5.43 GiB`)
  - **SHA-256**: `d1381464f6de99943c8cea5326d9243fc7b10b1f6aac517842ec037526d8fc2b`
- `Modelfile` — Recommended Ollama runtime definition (`num_ctx 16384`, `qwen3.5` tool parser)
- `SHA256SUMS.txt` — Checksum manifest
- `LICENSE` & `NOTICE` — Apache-2.0 license and upstream attribution

---

## Training Summary

- **Base Model**: `Qwen/Qwen3.5-9B` (`unsloth/Qwen3.5-9B`)
- **Method**: Pure `bf16` LoRA (`load_in_4bit=false`), `r=32`, `alpha=64`, `assistant_only_loss=true`
- **Context / Schedule**: `max_seq_length=8192`, 3.0 epochs, `lr=1e-4`, final training loss `0.5799` on NVIDIA A100-SXM4-40GB
- **Dataset**: 439 privacy-audited multi-turn tool-calling trajectories + 24 held-out evaluation cases (0-PII / 0-secrets verified)

---

## Limitations

Tedcub-9B is optimized as a focused local operator for Tedcub, SOP.md, and AgentLimb workflows—not as a replacement for frontier-scale models on large multi-repo coding or deep mathematical reasoning. Always keep human review in place for irreversible actions.

---

## License

Licensed under **Apache-2.0** by **Hooosberg**, derived from [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) by the Qwen Team.
