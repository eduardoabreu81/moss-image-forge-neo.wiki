# Smaller Text Encoders

*Experimental.* MOSS-Image reads its prompts with **Qwen3.5 9B**, a 10 GB text encoder. With an adapter by [bakapotatolord](https://github.com/bakapotatolord/moss-image-smaller-encoder), a smaller Qwen3.5 can take its place: the smaller model reads the prompt, and the adapter turns what it reads into what MOSS-Image expects from the 9B. The checkpoint, the VAE, the prompt and the LoRAs stay the same.

## What you need

- The extension at version **0.1.10** or later
- **[MOSS-Image] Backend** set to **Extension** (the default) under **Settings → Stable Diffusion → MOSS-Image**. Forge's built-in MOSS-Image takes only the 9B
- One text encoder and **the adapter made for its size**, both in `models/text_encoder`:

| Size | Text encoder | Adapter |
| :--- | :--- | :--- |
| **4B** - recommended | [Qwen3.5-4B_int8_convrot](https://huggingface.co/beycanai/Qwen-LM/blob/main/Qwen3.5-4B_int8_convrot.safetensors) (4.8 GB) | [moss_qwen35_4b_to_9b_1600_train](https://github.com/bakapotatolord/moss-image-smaller-encoder/releases/download/adapter-1600-train/moss_qwen35_4b_to_9b_1600_train.safetensors) (21 MB) |
| **2B** | [qwen3.5_2b_bf16](https://huggingface.co/Comfy-Org/Qwen3.5/blob/main/text_encoders/qwen3.5_2b_bf16.safetensors) (4.5 GB) | [moss_qwen35_2b_to_9b_1600_train](https://github.com/bakapotatolord/moss-image-smaller-encoder/releases/download/adapter-1600-train/moss_qwen35_2b_to_9b_1600_train.safetensors) (17 MB) |
| **0.8B** - the smallest | [qwen3.5_0.8b_int8_convrot](https://huggingface.co/PotatoForge/qwen3.5-0.8b-int8-convrot/blob/main/qwen3.5_0.8b_int8_convrot.safetensors) (1.2 GB) | [moss_qwen35_08b_to_9b_1600_train](https://github.com/bakapotatolord/moss-image-smaller-encoder/releases/download/adapter-1600-train/moss_qwen35_08b_to_9b_1600_train.safetensors) (8 MB) |
| 9B, for comparison | [qwen3.5_9b_int8_convrot](https://huggingface.co/Comfy-Org/MOSS-Image) (9.7 GB) | none |

Other Qwen3.5 files of the same size work too, INT8 or BF16: we tested the 4B with another INT8 ConvRot build of the same model. Pick **Qwen3.5**, not Qwen3-VL - they are different models.

## How to use it

1. Put the text encoder and its adapter in `models/text_encoder` and restart Forge Neo, so both show up in the list
2. Under **VAE / Text Encoder**, select the smaller text encoder, its adapter and `flux2-vae` - in place of the 9B
3. Generate as usual

If something does not match, the generation stops before anything loads and says which file to select:

- a smaller text encoder without its adapter
- an adapter made for another size
- an adapter next to the 9B, which needs none

## How close it is

We used the same four prompts with each encoder, on an RTX 2070 (8 GB): the SFT INT8 checkpoint with the [8-step LoRA](https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd) at strength 1, Euler, MOSS schedule, 8 steps, CFG 1, 832x1216, seed `2026120201`, empty negative prompt. The 9B is the `qwen3.5_9b_w4a8_gptq` file.

- **The 4B stays closest to the 9B**, as its author found too (0.91 cosine similarity to the 9B's features, against 0.89 for the 2B and 0.86 for the 0.8B)
- **Simple scenes** come out well with all three
- **Text** suffers first: in the poster only the 9B spelled the title right
- **Prompts with several people** drift more as the size goes down
- **Time**: about the same with each size, 37-40 seconds per picture (the image model takes most of it). The gain is the smaller download and the memory the text encoder takes, not speed
- **VRAM peak**: the same with each size, about 5.7 GiB

### Portrait

```text
A woman reading a paperback beside a cafe window in warm afternoon light.
```

| 9B (original) | 4B + adapter | 2B + adapter | 0.8B + adapter |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/cafe-9b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/cafe-4b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/cafe-2b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/cafe-08b.jpg" width="200"> |

All four keep the woman, the book, the window and the light; the smaller encoders change her clothes and pose more freely.

### Glassblower

```text
An elderly glassblower shaping a glowing glass nautilus shell in a brick workshop, with cool window light and a warm furnace.
```

| 9B (original) | 4B + adapter | 2B + adapter | 0.8B + adapter |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/glass-9b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/glass-4b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/glass-2b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/glass-08b.jpg" width="200"> |

The 9B and the 4B are almost the same picture. The 2B makes the shell blue, and the 0.8B makes it large and holds it in his hands.

### Poster with text

```text
A vintage travel poster of a red funicular climbing a green mountain, bold title text "MONTE VERDE" at the top and "1923" at the bottom, flat screen-print colors.
```

| 9B (original) | 4B + adapter | 2B + adapter | 0.8B + adapter |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/poster-9b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/poster-4b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/poster-2b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/poster-08b.jpg" width="200"> |

Only the 9B spells the title right. The 4B writes "MONTE STWE VERDE", the 2B "MONTE VERERDE", and the 0.8B adds a block of made-up words. "1923" is right in all four.

### Several people

```text
Three friends at a night market: a tall man in a yellow raincoat holding a paper lantern, a short woman with a blue umbrella eating noodles, and a child on his shoulders pointing at a red neon sign.
```

| 9B (original) | 4B + adapter | 2B + adapter | 0.8B + adapter |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/crowd-9b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/crowd-4b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/crowd-2b.jpg" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/moss-image-forge-neo/media/smaller-encoders/crowd-08b.jpg" width="200"> |

Every encoder gets the raincoat, the lantern, the umbrella and the noodles. The child goes on different shoulders: a third man's in the background with the 9B, the man in the raincoat's with the 4B and the 2B (as the prompt says), and the woman's with the 0.8B. The smaller encoders also draw the short woman as a young girl.

## Credits

- **[bakapotatolord](https://github.com/bakapotatolord/moss-image-smaller-encoder)** - the adapters and the method, inspired by [ComfyUI-ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj) by nicolab28
- **[Qwen](https://huggingface.co/Qwen)** - Qwen3.5
- The INT8 files by beycanai, Comfy-Org and PotatoForge
