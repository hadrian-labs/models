<p align="center">
  <a href="https://hadrianlabs.ai"><img src="assets/hadrian-labs-banner-slim.png" alt="Hadrian Labs" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/hadrian-labs"><b>Hadrian Labs</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/hadrian-labs/aether"><b>Aether engine</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/hadrian-labs/evals"><b>Evals</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/HadrianLabs"><b>Hugging Face</b></a>
</p>

# Our models

**All our models, sorted by the hardware you have.** We ran the tests below ourselves. Each model's card gives the details, the settings and the limits.

## For RTX 50-series cards

These files run in [Aether](https://github.com/hadrian-labs/aether), our engine for RTX 50-series and RTX PRO Blackwell cards.

| Model | Size | You need | What we measured |
| :--- | ---: | :--- | :--- |
| [**DeepSeek V4.1 Flash**](https://huggingface.co/HadrianLabs/DeepSeek-V4.1-Flash-1214-Aether)<br>Text and pictures | 199.4&nbsp;GB | One 16 GB card, 64 GB of memory with about 45 GB free, and a fast SSD | 91.3% of 1,979 questions right. About 20 tokens a second on one RTX 5060 Ti 16&nbsp;GB. |
| [**NemoChonk Nano 95B**](https://huggingface.co/HadrianLabs/NemoChonk-Nano-95B-A7B-Aether)<br>Text and pictures | 47.1&nbsp;GB | One 16 GB card and about 44 GB of free memory, or 47 GB with pictures | 89.5% of 1,979 questions right, the same number as Mistral's original. 132 tokens a second on one RTX 5060 Ti 16&nbsp;GB. |
| [**Qwen4 35B, Single-GPU**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether)<br>Text and pictures | 29.4&nbsp;GB | One 16 GB card and 32 GB of memory | 85.7% of 862 questions right. 136 to 224 tokens a second on one RTX 5060 Ti 16&nbsp;GB. |
| [**Qwen4 35B, 4-bit**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Aether)<br>Text and pictures | 35.2&nbsp;GB | One 32 GB card or two 16 GB cards, and 32 GB of memory. Also runs on one 16 GB card, with part of it in system memory | 85.7% of the same 862 questions right, and closer to the original word by word. 102 to 212 tokens a second on two RTX 5060 Ti 16&nbsp;GB. |
| [**Muse Glimmer 1.5 30B**](https://huggingface.co/HadrianLabs/Muse-Glimmer-1.5-30B-Aether)<br>Text, and pictures with the larger file | 15.9 or 17.6&nbsp;GB | One 16 GB card | 88.2% of 2,683 questions right; the 8-bit version got 88.6%. 63 to 171 tokens a second on one RTX 5060 Ti 16&nbsp;GB. |
| [**Inkling 2 Mini**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether)<br>Text and pictures | 16.2 or 17.7&nbsp;GB | One 16 GB card for the smaller file, 24 GB for the larger | HumanEval (coding): 94.5% for the smaller file, 95.1% for the larger. 104 to 142 tokens a second on one RTX 5060 Ti 16&nbsp;GB. |

## For any other card, a Mac or a processor

These GGUF files are for llama.cpp and apps built on it, such as Ollama and LM Studio. Use a recent version: older ones may not know these models. We tested the files on RTX 5060 Ti 16 GB cards only.

| Model | Size | What we measured |
| :--- | ---: | :--- |
| [**Muse Glimmer 1.5 30B**](https://huggingface.co/HadrianLabs/Muse-Glimmer-1.5-30B-Hadrian-GGUF)<br>Text, and pictures with an extra 2.1&nbsp;GB file | 11.8 or 13.5&nbsp;GB | 88.2% and 88.5% of 2,683 questions right; the 8-bit version got 88.6%. |
| [**Inkling 2 Mini**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Compact-GGUF)<br>Text | 13.7&nbsp;GB | Found one record among thousands in all 40 tests, and got 55 of 60 coding problems right. |
| [**Qwen4 35B**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF)<br>Text | 32.1&nbsp;GB | 85.3% of 862 questions right. 99 to 118 tokens a second on one RTX 5060 Ti 16&nbsp;GB. Needs about 32&nbsp;GB of system memory. |

The 862 questions cover science, coding and maths, with thinking off. The 2,683 also cover general knowledge, following instructions and using tools, with low thinking; the 1,979 for NemoChonk and DeepSeek are the same without coding. Scores from different sets cannot be compared with each other.

## Download

For RTX 50-series cards, the easiest way is [Aether](https://github.com/hadrian-labs/aether) `v1.2.1` or later: type `aether start`, and it downloads the model you choose and starts it.

To download a file yourself:

The `hf` command comes from `pip install huggingface_hub`. You can also download from the **Files** tab on each model's page.

```bash
# RTX 50-series, in Aether
hf download HadrianLabs/DeepSeek-V4.1-Flash-1214-Aether DeepSeek-V4.1-Flash-1214.aether --local-dir .
hf download HadrianLabs/NemoChonk-Nano-95B-A7B-Aether NemoChonk-Nano-95B-A7B.aether --local-dir .
hf download HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether Qwen4-35B-A3B-Single-GPU.aether --local-dir .
hf download HadrianLabs/Qwen4-35B-A3B-Aether Qwen4-35B-A3B.aether --local-dir .
hf download HadrianLabs/Muse-Glimmer-1.5-30B-Aether Muse-Glimmer-1.5-30B.aether --local-dir .
hf download HadrianLabs/Muse-Glimmer-1.5-30B-Aether Muse-Glimmer-1.5-30B-Vision.aether --local-dir .
hf download HadrianLabs/Inkling-2-Mini-Hadrian-Aether Hadrian-Inkling-2-Mini-Compact.aether --local-dir .
hf download HadrianLabs/Inkling-2-Mini-Hadrian-Aether Hadrian-Inkling-2-Mini-NVFP4.aether --local-dir .

# Everything else, as GGUF
hf download HadrianLabs/Muse-Glimmer-1.5-30B-Hadrian-GGUF Hadrian-Muse-Glimmer-1.5-30B-Compact-IQ3_S.gguf --local-dir .
hf download HadrianLabs/Muse-Glimmer-1.5-30B-Hadrian-GGUF Hadrian-Muse-Glimmer-1.5-30B-IQ4_XS.gguf --local-dir .
hf download HadrianLabs/Muse-Glimmer-1.5-30B-Hadrian-GGUF mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf --local-dir .
hf download HadrianLabs/Inkling-2-Mini-Hadrian-Compact-GGUF Hadrian-Inkling-2-Mini-Compact-IQ3_M.gguf --local-dir .
hf download HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF Hadrian-Qwen4-35B-A3B-Compact-IQ4_XS.gguf --local-dir .
```

Each model keeps the licence of the model it was made from; see its card.
