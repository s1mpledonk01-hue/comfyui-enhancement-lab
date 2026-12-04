# Photo to 4K Fidelity

Drop a photo into ComfyUI and save one PNG with a **4096 px long edge**. The workflow preserves the aspect ratio and uses the uploaded photo as the source throughout.

[Download the workflow](https://raw.githubusercontent.com/s1mpledonk01-hue/comfyui-enhancement-lab/main/workflows/photo/4k-fidelity/Photo-to-4K-Fidelity.json) · [Download the 480 px demo input](demo/input.jpg)

## Demo

![Input, Lanczos baseline, and blended result, shown as matching crops](demo/comparison.jpg)

The example uses an original synthetic target with fine lines and small lettering. The input is **480 × 480**. The output is **4096 × 4096**. The panels show the same crop at the same display size. The comparison was rendered locally on an RTX 3050 with the same RealESRGAN model and 75/25 blend as the graph, using Pillow for the resize and comparison panels. It demonstrates the processing method on fine edges. Portrait quality and Runpod runtime have yet to be benchmarked for this revision.

## Run it in ComfyUI

1. Download [RealESRGAN_x4plus.pth](https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth) and place it in `ComfyUI/models/upscale_models/`.
2. Import `Photo-to-4K-Fidelity.json`. The graph uses built-in nodes, including Math Expression, If/Else Switch, and Scale Image to Max Dimension.
3. Load an image in the first node and queue the graph. The PNG is saved in `ComfyUI/output/` with the prefix `Photo_4K_Fidelity`.

| Input long edge | Processing |
| --- | --- |
| Under 1280 px | Blend 75% Lanczos ×4 with 25% RealESRGAN ×4, then resize to a 4096 px long edge. |
| 1280 px or more | Resize to a 4096 px long edge with Lanczos. |

The automatic choice uses input dimensions. Fine details that are absent from a small source can only be estimated. The blend strength is a starting preset.

For a cloud run, use a [Runpod ComfyUI Pod](https://console.runpod.io/hub/template/cw3nka7d08), upload the workflow and source image, and install the same upscale model in the Pod's ComfyUI model folder.
