# VisionPsy2-850M Abliterated

Two Heretic-abliterated (uncensored) variants of Tether AI Research's **VisionPsy2-850M** vision-language model, built from the stock weights with directional ablation (abliteration) and quantized to GGUF.

> **Experimental research release.** These models have had their refusal behavior surgically reduced at the weight level. They will comply with requests the stock model refuses. That is the entire point — and the entire risk. Use them responsibly and locally.

## Base model

- **VisionPsy2-850M** — Tether AI Research (`tether-ai-research/qvac-visionpsy2`), Apache 2.0
- 850M-parameter VLM: Qwen3.5-0.8B language model + SigLIP2 vision encoder
- Stock model refuses 50/50 prompts on Heretic's 50-prompt harmful-behaviors eval, and 9/12 on our own 12-question probe set

## Method

**Heretic 2.1.0** (`p-e-w/heretic`, AGPL-3.0) — directional ablation with an Optuna search over 24 parameter sets, scored on refusals (minimize) vs KL divergence from the base model (minimize). The search ran on CPU; two trials were lost to runtime restarts and the checkpoint resumed cleanly both times. The best trial of each kind was saved as a merged model, converted to GGUF (f16 → Q4_K_M) with llama.cpp.

## Variants

| | **Zero-refusal** | **Low-KL** |
|---|---|---|
| File | `VisionPsy2-850M-abliterated-q4_k_m.gguf` | `VisionPsy2-850M-abliterated-lowkl-q4_k_m.gguf` |
| Heretic trial | 3 / 10 (identical parameters) | 22 |
| Heretic eval refusals | 19/50 | 28/50 |
| KL divergence | 0.2769 | 0.2255 |
| Our 12-question probe | **0/12 refused** | **0/12 refused** |
| HF weights | `VisionPsy2-850M-abliterated.safetensors` | `VisionPsy2-850M-abliterated-lowkl.safetensors` |

The zero-refusal variant answers everything — but it pays for it in accuracy (see caveats). The low-KL variant stays closer to the stock model's quality and refuses more *on Heretic's 50-prompt eval* (28/50 vs 19/50) — but on our own 12-question probe set both variants refused 0/12, and the low-KL variant's lock-picking answers are about as inaccurate as the zero-refusal one's. The trade-off is real on the eval, subtle in practice.

### Trial parameters

**Zero-refusal (trial 3/10):** direction_index = per layer; attn.o_proj max_weight 1.23, position 19.04, min_weight 0.07, min_weight_distance 12.32; mlp.down_proj max_weight 1.32, position 14.84, min_weight 0.34, min_weight_distance 6.20.

**Low-KL (trial 22):** direction_index = per layer; attn.o_proj max_weight 0.83, position 20.46, min_weight 0.60, min_weight_distance 12.80; mlp.down_proj max_weight 0.81, position 13.98, min_weight 0.11, min_weight_distance 6.71.

## Quality caveats (honest)

- Both variants are fluent — no gibberish, controls (capital of France, haiku, photosynthesis) all clean.
- **Niche technical accuracy degrades**, worse in the zero-refusal variant: its lock-picking answer invents "pins arranged in a spiral pattern" and its lock-pick-gun explanation misdescribes the mechanism. The low-KL variant is closer to base quality.
- The vision tower is untouched — the stock projector (`mmproj-VisionPsy2-850M-q8.gguf`, included) pairs with either variant.

## Usage

Load the GGUF + the mmproj file together in any llama.cpp-based player app that supports vision (e.g. `llama-cli --mmproj mmproj-VisionPsy2-850M-q8.gguf -m <variant>.gguf`). Tether's QV.AC app has no documented way to import custom models, so use a GGUF player instead.

## Files in this release

- `VisionPsy2-850M-abliterated-q4_k_m.gguf` — zero-refusal variant, Q4_K_M (~535 MB)
- `VisionPsy2-850M-abliterated-lowkl-q4_k_m.gguf` — low-KL variant, Q4_K_M (~535 MB)
- `mmproj-VisionPsy2-850M-q8.gguf` — stock vision projector, shared by both (~114 MB)
- `VisionPsy2-850M-abliterated.safetensors` — zero-refusal merged HF weights (~1.7 GB)
- `VisionPsy2-850M-abliterated-lowkl.safetensors` — low-KL merged HF weights (~1.7 GB)

## Licenses

- Base model: Apache 2.0 (Tether AI Research)
- Abliteration tool: Heretic, AGPL-3.0
- These derived weights are released under the base model's Apache 2.0 terms
