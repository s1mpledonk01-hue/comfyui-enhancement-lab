# AI Syndicate Dataset Creator v3 — workflow analysis and setup notes

**Status:** Analyzed from supplied ComfyUI workflow JSON; **not executed or verified**.  
**Source/attribution:** The embedded note credits **ICEKIUB** and links to https://whop.com/icekiub/ (the note calls it “AIO Influencer Klein update - With base image generation - No mediapipe”).  
**License:** Not included in the supplied JSON. **The original workflow JSON is not redistributed here pending confirmation of permission/license.**

## Purpose

This is a **character/image dataset creation workflow**, not a generic photo/video upscaler. It uses an input reference image, text prompts and reference-latent conditioning to generate multiple character views, body images and variations. Additional sections offer optional upscale/detail passes. It can potentially assist with preparing a character LoRA dataset, but identity consistency and suitability for training have not been measured.

## What the file actually contains

- **62 nodes**, including 10 CLIPTextEncode, 7 VAEEncode, 5 ReferenceLatent, 4 EmptyLatentImage, 3 KSampler, 2 Efficient KSampler, 2 CR Prompt List, and image previews/savers.
- **Groups:** `Models`, `Angles`, `Body Gen`, `Zturbo Upscale angles`, `Variety`, `Group`, and `Zturbo upscale variety`.
- **Primary active model configuration:** `flux-2-klein-9b-fp8.safetensors` (UNETLoader), `qwen_3_8b_fp8mixed.safetensors` (CLIPLoader set to `flux2`), and `flux2-vae.safetensors` (VAELoader).
- **Optional/bypassed alternative:** `z-image-turbo-fp8-e4m3fn.safetensors`, `qwen_3_4b.safetensors` (CLIP type `lumina2`), and `ultrafluxVAEImproved_v10.safetensors`. The corresponding model loader nodes have `mode: 4` in the provided file.
- **Reference image:** a LoadImage node points to `Create_a_single_202603202244.png`; this image is **not bundled** in the JSON.
- **Active samplers:** 8-step Euler/beta CFG 1, plus a 6-step Euler/beta CFG 1 path. Two optional Efficient KSampler nodes have `mode: 4`.
- **Image resizing:** `ImageResizeKJv2` from KJNodes, configured with target dimensions 1024×1024 and `nearest-exact` / `resize` options. Its cached UI readout reports 764×1024; that readout is not a guarantee of actual runtime dimensions.
- **Comparison:** `ImageStitch` can place original and generated images side by side.
- **Prompt presets:** `CR Prompt List` nodes contain multiple angle/portrait and variation prompts.

## Required node packs to investigate

The JSON references:
- **ComfyUI core:** model/CLIP/VAE loaders, CLIPTextEncode, VAEEncode, VAEDecode, KSampler, ReferenceLatent, EmptyLatentImage, LoadImage, SaveImage, PreviewImage, GetImageSize, ImageStitch.
- **rgthree:** `Fast Groups Bypasser (rgthree)` — used to toggle groups.
- **KJNodes:** `ImageResizeKJv2`, `PathchSageAttentionKJ` (spelling as it appears in the JSON).
- **Comfyroll / CR nodes:** `CR Prompt List`.
- **Efficiency Nodes:** `KSampler (Efficient)` for optional stages.

Use ComfyUI Manager to identify missing custom nodes against your installed ComfyUI version. Some node metadata in exported workflows may be inconsistent; validate the actual installed node implementation rather than assuming every `aux_id` identifies the correct repository.

## How to prepare and run

1. **Import the original JSON locally** into ComfyUI. Do not treat it as executable Python; it is a ComfyUI graph.
2. Check missing-node warnings and install trusted compatible custom-node packages. Restart ComfyUI after installation.
3. Download the **matching FLUX.2 Klein 9B FP8 model, text encoder, and VAE** from sources whose licenses you have checked; put them in the appropriate ComfyUI model directories and select the correct filenames in the loaders.
4. Replace the missing `Create_a_single_202603202244.png` in **LoadImage** with your own reference image (use only images you have permission to use).
5. Inspect the **Models**, **Angles**, **Body Gen**, and **Variety** groups. Review the two `CR Prompt List` nodes; replace any example prompts with your own intended, age-appropriate character descriptions.
6. Confirm the desired active/bypassed groups using **Fast Groups Bypasser**. In the provided export, `mode: 4` indicates bypassed nodes; do not assume the optional Z-Turbo upscaling passes are active.
7. Start with **one small test**; monitor VRAM and inspect identity, hands, anatomy, backgrounds and unwanted drift. The provided 8-step/6-step CFG 1 sampler settings are starting points from the file, not independently validated recommendations.
8. Inspect output previews, saved images and the side-by-side stitch. Do not claim the workflow is verified until it completes successfully and outputs are assessed.
9. For a LoRA training dataset, **manually curate** outputs: remove duplicates, artifacts, inconsistent identities and problematic crops; document training permissions.

## Important limitations

- **Not a Qwen-Image-2.1 workflow.** The primary pipeline is FLUX.2 Klein 9B. A LoRA trained for Qwen-Image-2.1 is not automatically compatible with this model.
- **No LoRA loader appears in the supplied node list.** This file does not automatically apply your character LoRA; adding one would require a model-compatible LoRA and appropriate nodes.
- **No GPU benchmark or working output is provided.** Minimum VRAM, speed, fidelity and reliability are unknown until tested.
- **The embedded reference image is missing**, and the JSON alone does not include required model weights.
- **Original authorship and redistribution rights are unconfirmed.** Link to the author/source rather than publicly mirroring the workflow JSON until rights are clarified.
- **Not a video workflow.** The graph handles images; there are no video decode/encode nodes.

## Suggested verification record

When actually tested, add a completed [workflow record](../WORKFLOW_TEMPLATE.md) and GPU measurements to [benchmarks](../../benchmarks/README.md). Record model filenames, ComfyUI/custom-node versions, VRAM, runtime, input/output resolution, success/failure and example outputs (with permission).
