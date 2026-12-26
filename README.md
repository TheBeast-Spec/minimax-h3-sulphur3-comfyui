# MiniMax H3 Sulphur3: AI Films on a 16 GB Card (ComfyUI)

Make realistic AI films in ComfyUI on a 16 GB graphics card, then extend them shot by shot into one long film. Drafts take 8 steps.

This is my [RefPacks + OBVPM timeline workflow](https://github.com/TheBeast-Spec/minimax-h3-refpacks-obvpm-comfyui) set up for the [Sulphur3 merge](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion), a 12.6 GB version of MiniMax H3 with the speed-up and the realism LoRA already baked in.

Video walkthrough: [Noncoder on YouTube](https://www.youtube.com/@noncoderr).

## Download

[MiniMax_H3_Sulphur3_Timeline.json](workflows/MiniMax_H3_Sulphur3_Timeline.json): open it, click **Download raw file**, then drag it onto the ComfyUI canvas.

## Quick start

1. Install the [dependencies](#dependencies) and the [models](#models), then restart ComfyUI.
2. **Make at least one RefPack first** (group **0**, below). The workflow can't run until a pack exists.
3. Press **R** to refresh, pick a pack in **Pack 1** (group **1**), write a prompt in group **2**, and press **Run**. Slots 2 to 8 are off until you [turn them on](#1--characters-pick-your-refpacks).
4. Review the clip in the timeline (group **3**). Keep it with **Add to timeline**, then click the clip's pin and choose **Extend new** for the next scene. If you don't like it, dismiss it and run again.
5. Click **Full** to join the clips. When the film is done, upscale it (group **5**).

## Settings from the video

| Setting | Value |
|---|---|
| Model | `Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_pruned_w4a8_mixed.safetensors` |
| Steps | **8** |
| Sampler / scheduler | `euler` / `simple` |
| Sigma shift (video / audio) | 12 / 3 |
| Turbo LoRA | off (already in the model) |
| Realism LoRA | off (already in the model, at 1.5) |
| Combat LoRA | off (the boxing match was made without it) |
| Size | 0.6 megapixels, 16:9 |
| Length | 15 seconds (the file starts at 10; change it on the timeline) |

Each 15-second draft took about 7 to 8 minutes on my RTX 5070 Ti (16 GB).

**Keep it at 8 steps.** The model is built for 8, and 20 steps is the wrong setting for it. The settings are saved in **H3 Generation Engine Settings · Sulphur3 · 8 steps** (group **4**). Picking another preset there replaces them, so use the table above to set them back.

## 0 · New character: make a RefPack

1. Load two photos of the same subject: one full body and one close-up. The same image shape works best.
2. Type a **Character name**.
3. Turn **Save new characters** on.
4. Click the **Save character** node, then press ▶ in the bar above it to run just that part.
5. Turn **Save new characters** off again.

Packs save to `models/refpacks/`. A name that already exists isn't overwritten.

**Voice pack:** add a clean clip of one speaker (no music, 10–30 s), type a **Voice name**, and run **Save voice** the same way. A voice pack gives H3 the sound of a voice.

## 1 · Characters: pick your RefPacks

There are 8 slots. Slot 1 is on. Slots 2 to 8 start bypassed (purple). To use one:

1. Select its **Pack** and **Role** nodes together and press **Ctrl+B**.
2. Pick a pack and set its **role**.

Don't leave a slot switched on with no pack picked, because ComfyUI won't make the video. Once a slot has a pack, you can use its **enabled** toggle to turn it on and off.

| Role | Use it for |
|---|---|
| `character` | a person or creature |
| `item` | a prop, vehicle or object |
| `outfit` | clothing |
| `location` | a place you want to look the same every time |
| `audio` | a voice pack, so that character speaks in it |
| `motion` | a video reference |
| `reference` | general pictures you describe yourself in the prompt as `<Picture 1>`, `<Picture 2>` and so on (what I used in the video) |

Each role is numbered in slot order: the first enabled character is `<Character 1>`, the next is `<Character 2>`, the first location is `<Location 1>`, and so on. After a run, the **Picture map** shows every tag and the pack behind it. Turn off the slots a scene doesn't need.

If ComfyUI marks **Voice clip**, **Photo 1** or **Photo 2** in group **0** red when you press **Run**, ignore it. Those are only needed for saving a new character or voice, and the video still generates.

## 2 · Prompt & Seed

Write the scene and refer to your packs by their tags. ChatGPT or Claude can write the prompt for you. Set the shape of the video (16:9 or 9:16), the megapixels and the project folder here too. Your clips save in that folder.

Set the seed to **increment** to get a new take on every run.

### What fixed my boxing match

Take 1 was slow, the punches missed and the fighters started outside the ring. This is what changed by take 3:

- **Say where everyone is in the first frame.** "Inside the ring, face to face, in the middle of the canvas."
- **Split the clip into short, timed shots.** My last take had ten shots in 15 seconds.
- **Keep the fighters facing each other.** Ask for a side view or a view over one fighter's shoulder.
- **Cut on the hit, and say what the body does.** Name the jaw or the ribs, then the head turning and the feet stumbling.
- **Describe a fall in order.** The arms go limp first, then the knees, then the hips, then the head and shoulders.

| Bad | Better |
|---|---|
| "They box and he knocks him out." | "[Shot 4] Cut on the hit to a view over `<Character 2>`'s shoulder. His right hook lands on `<Character 1>`'s jaw. His head whips to the left and he stumbles back on crossing feet." |

Expect a few runs. The first take is rarely the one you keep.

## Combat LoRA (optional)

It's in the **H3 Content LoRAs** node and it's off. I haven't tested it with this model. If your fights look weak after you fix the prompt, flip its switch and compare the same seed with it on and off. Its strength is set to `0.7`.

The regular Realism LoRA is inside **H3 Model Optimization** and ships bypassed. Leave it off, because realism is already in this model.

## 5 · Upscale the finished film

Select any clip in the timeline and click **Upscale**. It upscales every clip and joins them into one film. Set the final size in **H3 Upscale Options** (`upscale_to_megapixels`, default 2). On 16 GB, about 2–3 megapixels is safe.

The upscale uses the regular MiniMax H3 model with its own preset (`vanilla 10 steps refine`), so you need that model file too.

## Optional: dialogue lock

The **Dialogue · ElevenLabs audio lock** group ships bypassed. To use it, load a WAV in it, then select the group and press **Ctrl+B**. The steps are in my [Realism + Dialogue repo](https://github.com/TheBeast-Spec/minimax-h3-realism-dialogue-comfyui).

## Dependencies

Install through ComfyUI Manager unless a link says otherwise. These are the versions I have installed:

- ComfyUI **0.49.3** (MiniMax H3 support and nested subgraphs)
- [H3 Song Lock](https://github.com/TheBeast-Spec/minimax-h3-song-lock-comfyui): `git clone` it into `custom_nodes` (the dialogue lock)
- [ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) **1.2.0** and [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks) **1.1.2**
- [comfyui-obvpm](https://github.com/chanon/comfyui-obvpm) **0.2.17**
- [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline) **0.1.4**
- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) **1.5.0**
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) **1.2.3** (optional `larryvrh` preset)
- [ComfyUI-Spectrum-MiniMax-H3](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) **0.2.28** (optional speed-up, off by default)
- [Comfyui_Minimax_h3_latent_Upscaler](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler)

The optional packs still need to be installed so the whole graph opens.

## Models

| Purpose | File | Folder in `models/` |
|---|---|---|
| **Sulphur3 merge** (12.6 GB) | [`Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_pruned_w4a8_mixed.safetensors`](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/blob/main/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_pruned_w4a8_mixed.safetensors) | `diffusion_models` |
| Upscale model (21 GB) | [`minimax_h3_ref2va_pruned_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/diffusion_models) | `diffusion_models` |
| Text/vision encoder (15.7 GB) | [`qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/text_encoders) | `text_encoders` |
| Video VAE (5.2 GB) | [`minimax_h3_video_vae_fp16.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) | `vae` |
| Audio VAE (0.6 GB) | [`minimax_h3_audio_vae_fp32.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) | `vae` |
| Live preview | [`taeh3.safetensors`](https://github.com/madebyollin/taehv/blob/main/safetensors/taeh3.safetensors) | `vae_approx` |
| Latent upscaler | `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors` | see its [node pack](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler) |
| Combat LoRA (optional) | [`H3_COMBAT_V3.safetensors`](https://huggingface.co/JOKER141/MiniMax-H3-Combat-Base-V2) | `loras` |

The Sulphur3 page has several versions. Get the one ending in `pruned_w4a8_mixed`: it's the one from the video. If a loader shows a file in red, select your copy of it.

**Content:** Sulphur3 is an uncensored merge. Describe clothing clearly in your prompt if you want a clean result. Use adult characters you made up, or people who agreed to it.

## Privacy and testing

Prompts, file names, pack selections, audio, project folders, timeline state and previews were removed from the JSON, and model paths were cut to plain file names. No images, RefPacks, voices, videos or model weights are included. The cleaned graph was compared node for node with the original. It opens on ComfyUI 0.49.3 with the packs above with no missing nodes, and its inputs were checked against ComfyUI's rules with one, two and three packs. It has not been run as a fresh generation after cleaning.

## Credits

- Sulphur3 merge: [OliviaRossi](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion), built from [Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3), [10Eros-Max](https://huggingface.co/TenStrip/10Eros-Max) and [Singularity V2](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity).
- Combat LoRA: [JOKER141](https://huggingface.co/JOKER141/MiniMax-H3-Combat-Base-V2). Realism LoRA: [fal](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA).
- RefPacks: [B Explains Everything](https://github.com/BExplains) ([ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks), [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks), MIT).
- Original OBVPM timeline: ChanonDevs ([OBVPM 007 video](https://youtu.be/k5GF5cu72ps), [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline)).
- Models: [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3).

## License

The workflow is an adaptation of the OBVPM timeline and is distributed under GPL-3.0, the upstream license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [licenses/OBVPM-GPL-3.0.txt](licenses/OBVPM-GPL-3.0.txt). This repository contains a workflow file only: no custom-node code or model weights. Those keep their own licenses. The Sulphur3 merge is under the [MiniMax H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), which has its own terms for commercial use.
