# Workflow attribution

`workflows/MiniMax_H3_Sulphur3_Timeline.json` is an adapted workflow based on ChanonDevs' MiniMax H3 OBVPM timeline:

- Original project: https://github.com/chanon/comfyui-obvpm-timeline
- Supporting OBVPM nodes: https://github.com/chanon/comfyui-obvpm
- Original creator's OBVPM 007 tutorial: https://youtu.be/k5GF5cu72ps
- Upstream license: GNU General Public License, version 3, reproduced in [licenses/OBVPM-GPL-3.0.txt](licenses/OBVPM-GPL-3.0.txt).

Noncoder adaptation, 2026-12-26: built on the Singularity V3 edition (https://github.com/TheBeast-Spec/minimax-h3-singularity-v3-comfyui). Sets the generation engine to the Sulphur3 merge at 8 steps, and ships the Combat LoRA off and the Realism LoRA and the dialogue group bypassed. The dialogue group uses the H3 Song Lock node (https://github.com/TheBeast-Spec/minimax-h3-song-lock-comfyui, GPL-3.0). Private prompts, clips, audio, paths, pack selections and preview/session state removed; generic starting settings; portable model file names; subgraph identifiers replaced consistently. The adapted workflow is distributed under GPL-3.0, and its editable JSON is included in full.

RefPack nodes are provided by B Explains Everything's [ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) and [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks) (MIT). The Sulphur3 merge is OliviaRossi's (https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion, MiniMax H3 Community License), the Combat LoRA is JOKER141's (https://huggingface.co/JOKER141/MiniMax-H3-Combat-Base-V2) and the Realism People LoRA is fal's (https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA). None of them are included. No custom-node code or model weights are bundled here. Other custom-node packages and model files keep their own licenses.
