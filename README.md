<p align="center">
  <img src="assets/hadrian-labs-banner.png" alt="Hadrian Labs" width="100%">
</p>

# Hadrian Labs: Published Models

We are [Hadrian Labs](https://github.com/hadrian-labs), an independent AI lab in New Zealand. This repository is the central catalog for our public quantized model releases on [Hugging Face](https://huggingface.co/HadrianLabs), covering both our **Blackwell-native (`.aether`)** packs for [Hadrian Aether](https://github.com/hadrian-labs/aether) and our **universal (`.gguf`)** builds for `llama.cpp`, Ollama, and LM Studio.

Every release ships with reproducible benchmark ledgers run via [`hadrian-labs/evals`](https://github.com/hadrian-labs/evals) (`temperature=0`, `seed=42`, exact 95% Wilson CIs, and paired McNemar significance tests), SHA-256 verification hashes, and tuned launch commands verified on consumer hardware.

---

## Model Catalog

| Model Release | Format & Precision | Size | Best Hardware | Headline Verified Results |
| :--- | :--- | ---: | :--- | :--- |
| [**Qwen4-35B-A3B-Single-GPU-Aether**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether) *(New)* | `.aether` (`STQ-PAIR1 v8` Trellis, `3.102 bpw`) | **`27.38 GiB`** (`11.78 GiB` exp.) | **1x 16 GB Blackwell** *(RTX 5060 Ti / 5070 Ti / 5080)* | **`100%` VRAM (`0.0 GiB` spill)**, embedded BF16 vision (`--vision dynamic`), `--spec 12`, `187-291 tok/s` (`434` HumanEval), **`83.4%` strict IFEval** & **`83.1%` MMLU-Pro** (`thinking=on`), **`45/45` NIAH to `134K`** |
| [**Qwen4-35B-A3B-Aether**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Aether) | `.aether` (Mixed `NVFP4 + MXFP8`, `~4.2 bpw`) | `32.81 GiB` (`17.93 GiB` exp.) | **1x 32 GB (`RTX 5090`) or 2x 16 GB Peer** | **`84.20%` MATH-500** (`+3.00 pp` vs. NVFP4, `p=0.040`), `0.0429` OOD KLD (`-6.9%`), embedded BF16 vision (`--vision dynamic`), `45/45` NIAH to `134K`, `85.98%` HumanEval+, `92.5%` JSON/Tools, `8,190 tok/s` cold prefill |
| [**Inkling-2-Mini-Hadrian-Aether**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether) | `.aether` (`NVFP4` & `Compact` cuts) | `16.47 GiB` / `15.04 GiB` | **1x 16 GB-24 GB Blackwell** | **`95.12%` HumanEval** (`0.01194` KLD) on `NVFP4`; **`94.51%` HumanEval** (`100%` VRAM on 16 GB) on `Compact`; vision projector + `dflash2` drafter included |
| [**Qwen4-35B-A3B-Hadrian-Compact-IQ4**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF) | `.gguf` (`IQ4_XS` / `IQ4_NL`) | `29.91 GiB` | **Any GPU / Apple Silicon / CPU** (`llama.cpp`, Ollama, LM Studio) | **`69.70%` GPQA**, `91.46%` HumanEval, `80.80%` MATH-500, `7.5149` WikiText-2 PPL, full 20B Engram table and `1M` context intact |

---

## Which Release Should I Pick?

- **Single 16 GB Blackwell GPU (RTX 5060 Ti / 5070 Ti / 5080):** Start with [**`Qwen4-35B-A3B-Single-GPU-Aether`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether) for zero expert spill (`0.0 GiB` RAM spill), embedded BF16 vision (`--vision dynamic`), zero-doorbell CUDA graphs, `--spec 12`, and `134K`-verified context on one card, or [**`Inkling-2-Mini-Hadrian-Aether` (`Compact`)**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether) for a lighter `15.04 GiB` multimodal coding pack.
- **Single 32 GB Blackwell GPU (RTX 5090) or Dual 16 GB Peer:** Pick [**`Qwen4-35B-A3B-Aether`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Aether) for full 4-bit precision, the lowest BF16 KL divergence (`0.0429` OOD), and top MATH-500 / multilingual fidelity.
- **RTX 40-series or older, AMD, Apple Silicon, Ollama, or LM Studio:** Pick [**`Qwen4-35B-A3B-Hadrian-Compact-IQ4`**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF) (universal `.gguf`).

---

## Quick Download

All `.aether` packs run directly on stock [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether) (`v1.0.2+` recommended for the Web Console Model Library and prebuilt CUDA 13.3 releases; `sm_120` / `sm_121`):

```bash
# Qwen4-35B-A3B Single-GPU (27.38 GiB, 100% VRAM on 1x 16 GB Blackwell + BF16 vision)
hf download HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether \
  Qwen4-35B-A3B-Single-GPU.aether --local-dir .

# Qwen4-35B-A3B Full 4-Bit (32.81 GiB, 1x 32 GB or 2x 16 GB Peer + BF16 vision)
hf download HadrianLabs/Qwen4-35B-A3B-Aether \
  Qwen4-35B-A3B.aether --local-dir .

# Inkling-2-Mini Aether (pick one: Compact 15.04 GiB for 16 GB, or NVFP4 16.47 GiB for 24 GB+)
hf download HadrianLabs/Inkling-2-Mini-Hadrian-Aether \
  Hadrian-Inkling-2-Mini-Compact.aether --local-dir .
# hf download HadrianLabs/Inkling-2-Mini-Hadrian-Aether \
#   Hadrian-Inkling-2-Mini-NVFP4.aether --local-dir .

# Qwen4-35B-A3B Compact-IQ4 Universal GGUF (29.91 GiB, llama.cpp / Ollama / LM Studio)
hf download HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF \
  Hadrian-Qwen4-35B-A3B-Compact-IQ4_XS.gguf --local-dir .
```

See each model's Hugging Face card for full benchmark ledgers (`eval_results.json`), Reliability Cards (where included), SHA-256 checksums, and verified launch commands.

---

## Related Repositories

- [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether): Open-source Blackwell-native (`sm_120` / `sm_121`) MoE inference engine.
- [**`hadrian-labs/evals`**](https://github.com/hadrian-labs/evals): Engine-agnostic OpenAI-compatible evaluation and speed harness (`v2.1`).
- [**Hugging Face - HadrianLabs**](https://huggingface.co/HadrianLabs): Full public model weights and release artifacts.
