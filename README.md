<p align="center">
  <img src="assets/hadrian-labs-banner.png" alt="Hadrian Labs" width="100%">
</p>

# Hadrian Labs: Published Models

We are [Hadrian Labs](https://github.com/hadrian-labs), an independent AI lab in New Zealand. This repository is the central catalog for our public quantized model releases on [Hugging Face](https://huggingface.co/HadrianLabs) — covering both our **Blackwell-native (`.aether`)** packs for [Hadrian Aether](https://github.com/hadrian-labs/aether) and our **universal (`.gguf`)** builds for `llama.cpp`, Ollama, and LM Studio.

Every release ships with reproducible benchmark ledgers run via [`hadrian-labs/evals`](https://github.com/hadrian-labs/evals) (`temperature=0`, `seed=42`, exact 95% Wilson CIs, and paired McNemar significance tests), SHA-256 verification hashes, and tuned launch commands red-tested on consumer hardware.

---

## Model Catalog

| Model Release | Format & Precision | Size | Best Hardware | Headline Verified Results |
| :--- | :--- | ---: | :--- | :--- |
| [**Qwen4-35B-A3B-Hadrian-Single-GPU**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Single-GPU-Aether) *(New)* | `.aether` (`STQ-PAIR1 v8` Trellis, `3.102 bpw`) | **`26.56 GiB`** (`11.78 GiB` exp.) | **1× 16 GB Blackwell** *(RTX 5060 Ti / 5070 Ti / 5080)* | **`100%` VRAM (`0.0 GiB` spill)**, `--spec 12`, `187–291 tok/s` (`434` HumanEval), **`83.4%` strict IFEval** & **`83.1%` MMLU-Pro** (`thinking=on`), **`45/45` NIAH to `134K`**, beats/ties 4-bit V2 on 7/8 `thinking=off` suites |
| [**Qwen4-35B-A3B-Hadrian-Blackwell-V2**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Blackwell-V2-Aether) | `.aether` (`H-NVFP4 + MXFP8`, `~4.2 bpw`) | `31.97 GiB` (`17.93 GiB` exp.) | **1× 32 GB (`RTX 5090`) or 2× 16 GB Peer** | **`84.20%` MATH-500** (`+3.00 pp` vs. NVFP4, `p=0.040`), `0.0429` OOD KLD (`-6.9%`), `45/45` NIAH to `134K`, `85.98%` HumanEval+, `92.5%` JSON/Tools, `8,190 tok/s` cold prefill |
| [**Inkling-2-Mini-Hadrian (Aether)**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether) | `.aether` (`NVFP4` & `Compact` cuts) | `16.47 GiB` / `15.04 GiB` | **1× 16 GB–24 GB Blackwell** | **`95.12%` HumanEval** (`0.01194` KLD) on `NVFP4`; **`94.51%` HumanEval** (`100%` VRAM on 16 GB) on `Compact`; vision projector + `dflash2` drafter included |
| [**Qwen4-35B-A3B-Hadrian-Compact-IQ4**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF) | `.gguf` (`IQ4_XS` / `IQ4_NL`) | `29.91 GiB` | **Any GPU / Apple Silicon / CPU** (`llama.cpp`, Ollama, LM Studio) | **`69.70%` GPQA**, `91.46%` HumanEval, `80.80%` MATH-500, `7.5149` WikiText-2 PPL, full 20B Engram table and `1M` context intact |

---

## Which Release Should I Pick?

- **Single 16 GB Blackwell GPU (RTX 5060 Ti / 5070 Ti / 5080):** Start with [**`Qwen4-35B-A3B-Hadrian-Single-GPU`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Single-GPU-Aether) for zero expert spill (`0.0 GiB` RAM spill), zero-doorbell CUDA graphs, `--spec 12`, and `134K`-verified context on one card — or [**`Inkling-2-Mini-Hadrian` (`Compact`)**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether) if you want vision support and ultra-fast coding in `15.04 GiB`.
- **Single 32 GB Blackwell GPU (RTX 5090) or Dual 16 GB Peer:** Pick [**`Qwen4-35B-A3B-Hadrian-Blackwell-V2`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Blackwell-V2-Aether) for full 4-bit precision, the lowest BF16 KL divergence (`0.0429` OOD), and top MATH-500 / CJK fidelity.
- **RTX 40-series or older, AMD, Apple Silicon, Ollama, or LM Studio:** Pick [**`Qwen4-35B-A3B-Hadrian-Compact-IQ4`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF) (universal `.gguf`).

---

## Quick Download

All `.aether` packs run directly on stock [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether) (`v1.0.0+`, CUDA 13.0+, `sm_120` / `sm_121`):

```bash
# Qwen4-35B-A3B Single-GPU (26.56 GiB, 100% VRAM on 1x 16 GB Blackwell)
hf download HadrianLabs/Qwen4-35B-A3B-Hadrian-Single-GPU-Aether \
  Hadrian-Qwen4-35B-A3B-Single-GPU.aether --local-dir .

# Qwen4-35B-A3B Blackwell-V2 (31.97 GiB, 1x 32 GB or 2x 16 GB Peer)
hf download HadrianLabs/Qwen4-35B-A3B-Hadrian-Blackwell-V2-Aether \
  Hadrian-Qwen4-35B-A3B-Blackwell-V2.aether --local-dir .

# Inkling-2-Mini Aether (NVFP4 16.47 GiB / Compact 15.04 GiB)
hf download HadrianLabs/Inkling-2-Mini-Hadrian-Aether --local-dir .

# Qwen4-35B-A3B Compact-IQ4 Universal GGUF (29.91 GiB, llama.cpp / Ollama / LM Studio)
hf download HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF \
  Hadrian-Qwen4-35B-A3B-Compact-IQ4.gguf --local-dir .
```

See each model's Hugging Face card for full benchmark ledgers (`eval_results.json`), Signed Reliability Cards (`RELIABILITY-CARD.md`), SHA-256 checksums, and red-tested launch commands.

---

## Related Repositories

- [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether) — Open-source Blackwell-native (`sm_120` / `sm_121`) MoE inference engine.
- [**`hadrian-labs/evals`**](https://github.com/hadrian-labs/evals) — Engine-agnostic OpenAI-compatible evaluation and speed harness (`v2.1`).
- [**Hugging Face — HadrianLabs**](https://huggingface.co/HadrianLabs) — Full public model weights and release artifacts.
