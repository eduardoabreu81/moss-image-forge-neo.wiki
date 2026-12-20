# Changelog

See also the [releases](https://github.com/eduardoabreu81/moss-image-forge-neo/releases).

## v0.4.2 - Clear Message for the Wrong VAE

- **The wrong VAE is named** - a VAE that is not the FLUX.2 autoencoder (FLUX.1's `ae`, or a Qwen-Image / Wan one such as Anima's) no longer stops the generation with `KeyError: 'decoder.conv_in.weight'`: MOSS-Image now says the selected VAE is another one and asks for `flux2-vae.safetensors` under **VAE / Text Encoder**

## v0.4.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.4.0 - Runs On reForge

- **Works on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), which runs MOSS-Image itself, the extension adds what reForge lacks: the **MOSS** schedule type (upstream's exact grid, which the 4-step LoRA was trained on), layout prompts kept whole with sd-dynamic-prompts and with `#` colors, and [LoRAs per box](https://github.com/eduardoabreu81/moss-image-forge-neo#-loras-per-box), with their settings under **Settings → MOSS-Image**
- **A layout's `#` colors survive a LoRA tag in the prompt** - with a `<lora:...>` on a line of its own, a layout with palette colors reached the model cut at the first `#`; it now reaches it whole, on Forge Neo too
- A `#` comment still runs to the end of its line: put LoRA tags before the layout or on a line of their own
- Forge Neo works as before (same pictures, pixel for pixel, in our checks)

## v0.3.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones
- **Forge's own Moss-Image preset** - the new Forge Neo has a **Moss-Image** preset of its own (Heun, Linear Quadratic, 30 steps, CFG 5), which the extension leaves as it is: to start from upstream's values (Euler, MOSS, 50 steps, CFG 3), set them on it in Forge's **Preset Editor** or save them there as a new preset. On an older Forge Neo the **moss** preset works as before
- **Turbo 8 steps suggestion for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Turbo 8 steps** profile is suggested for the 8-step LoRA: Euler, MOSS, 8 steps, CFG 1 and `<lora:moss_8step:1>`

## v0.2.0 - Smaller Text Encoders, Anime to Real, and a Fix for the Reference Size

- **Smaller text encoders (experimental)** - a Qwen3.5 **4B**, **2B** or **0.8B** with its adapter by [bakapotatolord](https://github.com/bakapotatolord/moss-image-smaller-encoder) can take the place of the 9B text encoder: a text encoder of 1 to 5 GB instead of 10 GB, and less memory to hold it ([how to use it](https://github.com/eduardoabreu81/moss-image-forge-neo#-smaller-text-encoders))
- **Anime pictures turned into photos** - the [CROWN Anime2Real](https://huggingface.co/S3ckn11g0r/CROWN-MOSS-Image-Edit-Anime2Real-1to1) editing LoRA works with **[MOSS-Image] Enable Reference**, in 8 steps with the 8-step LoRA ([how to use it](https://github.com/eduardoabreu81/moss-image-forge-neo#-anime-to-real))
- **A new Reference Maximum Side Length applies right away** - changing it used to keep the picture of the last edit at its old size until the prompt changed
- **Works with torch.compile** - a picture with text no longer stops with a shape error when the model is compiled ([#7](https://github.com/eduardoabreu81/moss-image-forge-neo/pull/7), thanks to zeydsama)

## v0.1.9 - Hex Colors Kept in Layouts

- **A layout's hex colors (`#D23A2F`) are no longer cut as prompt comments** - Forge Neo's prompt comments (on by default) and sd-dynamic-prompts read `#` as the start of a comment and dropped the rest of the line, so a palette broke the layout; the extension now hands the model the layout as you wrote it, and says so in the console
- Only a prompt that holds a layout is touched, and only when the cut was nothing but comments; any other prompt keeps Forge's own handling
- The same fix as [Ming-Image for Forge Neo](https://github.com/eduardoabreu81/ming-image-forge-neo), where it was checked on the GPU (identical pictures with sd-dynamic-prompts on and off); here it is covered by the unit tests

## v0.1.8 - LoRAs Kept in Their Boxes

- **A LoRA tagged inside a box of a layout acts only there** - a hips slider on one woman and an age slider on the other, and each one changes only hers; a LoRA in the scene caption or after the layout still acts on the whole picture ([details](https://github.com/eduardoabreu81/moss-image-forge-neo#-loras-per-box))
- Styles too: an anime LoRA in one box and a realism LoRA in another, side by side in one picture
- Works with this extension's backend and with Forge Neo's built-in MOSS-Image, also with sd-dynamic-prompts on
- [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.4.0 or newer puts a LoRA in a box with its **+ LoRA** button

## v0.1.7 - INT4 Setting Moves to Its Own Extension

- **The INT4 setting now lives in [INT4 W4A8 for Forge Neo](https://github.com/eduardoabreu81/forge-neo-int4-w4a8)** - the same cleaner picture from the small INT4 checkpoints, now for every model with INT4 ConvRot files (Krea 2 included), not only MOSS-Image. Install it to keep the INT4 improvement ([details](https://github.com/eduardoabreu81/moss-image-forge-neo#-int4-checkpoints))

## v0.1.6 - Layouts with LoRA Trigger Words

- **Layouts with a LoRA's trigger word after them** - with sd-dynamic-prompts on, a layout followed by a word such as a LoRA's trigger (`... "bbox_format":"yxyx" venusbody`), or by the commas a removed `<lora:...>` tag leaves, reached the model with its `{ }` still missing; the layout is now put back together and the words come right after it

## v0.1.5 - Cleaner INT4 Checkpoints

- **INT4 checkpoints look better** - the small community INT4 files now run with more precision by default, from the same file and in the same memory; a setting brings back the old way ([details](https://github.com/eduardoabreu81/moss-image-forge-neo#-int4-checkpoints))

## v0.1.4 - Image Editing and Backend Choice

- **Edit pictures with an instruction** - the [MOSS Image Edit](https://huggingface.co/chinoll/Moss-Image-Edit) LoRA by chinoll works in img2img: give the picture, say what to change, and the rest stays ([how to use it](https://github.com/eduardoabreu81/moss-image-forge-neo#%EF%B8%8F-image-editing)) ([#5](https://github.com/eduardoabreu81/moss-image-forge-neo/issues/5))
- **Extension or Forge built-in** - on Forge Neo 2.31 and newer, **Settings → Stable Diffusion → MOSS-Image → [MOSS-Image] Backend** picks who runs MOSS-Image checkpoints: the extension, or Forge Neo's own support. The change applies at the next generation, with no restart

## v0.1.3 - Forge Neo 2.31 and Faster Generation

- **Works with Forge Neo 2.31** - Forge Neo now has MOSS-Image support of its own, and loading a checkpoint failed with `unexpected keyword argument 'freq_dim'` ([#4](https://github.com/eduardoabreu81/moss-image-forge-neo/issues/4)). With the extension enabled, MOSS-Image checkpoints run on the extension; disable it to use Forge Neo's built-in support
- **About 2× faster** with comfy-kitchen - fused norm, RoPE and activation kernels by [RichyRich515](https://github.com/RichyRich515) ([#3](https://github.com/eduardoabreu81/moss-image-forge-neo/pull/3)): 16.7 s → 8.0 s per 1024×1024 picture on an RTX 4090

## v0.1.2 - Layouts with Dynamic Prompts

- **Layouts work with sd-dynamic-prompts installed** - it takes the `{ }` out of a JSON layout before the model reads it; MOSS-Image now puts them back, so the picture is the same as without it
- **Draw your layouts** - [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.2.0 writes them for you: draw a box per thing or text, and the layout lands in the prompt

## v0.1.1 - Works Alongside Other Extensions

- **Plays well with other extensions** - the Forge check no longer disables MOSS-Image when another extension, such as FLUX 3, loads first and hooks the loader ([#1](https://github.com/eduardoabreu81/moss-image-forge-neo/issues/1))
- **8-step LoRA** - lodestones' LoRA works with the SFT model, pictures in 8 steps instead of 50 ([how to use it](https://github.com/eduardoabreu81/moss-image-forge-neo#-8-step-lora))

## v0.1.0 - First Release

- **MOSS-Image in Forge Neo** - OpenMOSS's SFT and Base models, with their Qwen3.5 9B text encoder
- **Image-to-image** and **layouts by boxes** - put things where you want them with a JSON layout in the prompt
- **MOSS** schedule, and a **moss** UI preset with upstream's settings on a Forge Neo without a MOSS-Image preset of its own
- **Upstream's guidance** - the negative pass skips block 22, as the official pipeline does, with a setting to change it
