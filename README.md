# ComfyUI Enhancement Lab

**Free ComfyUI workflows for photo and video generation, with setup notes you can actually follow.**

I'm Danil. I build ComfyUI graphs for different jobs, from generating an image and keeping a character consistent across shots to preparing LoRA datasets, restoring photos, and experimenting with video. I share my own workflow JSONs for free when they're ready to release. I also publish LoRAs from time to time, with the base model, trigger words, and example settings where available.

[Start with the workflow guide](docs/workflows/ai-syndicate-dataset-creator-v3-analysis.md) · [Watch for releases](https://github.com/s1mpledonk01-hue/comfyui-enhancement-lab/subscription) · [Follow me on GitHub](https://github.com/s1mpledonk01-hue)

## Photo to 4K Fidelity

Upscale an existing photo to a **4096 px long edge** with the original framing. [Download the ComfyUI workflow](https://raw.githubusercontent.com/s1mpledonk01-hue/comfyui-enhancement-lab/main/workflows/photo/4k-fidelity/Photo-to-4K-Fidelity.json) · [See the demo and setup](workflows/photo/4k-fidelity/README.md)

![Same crop at the same display size: input, Lanczos, and blended RealESRGAN](workflows/photo/4k-fidelity/demo/comparison.jpg)

## Find a workflow by task

| Task | Where to start | Status |
| --- | --- | --- |
| Character consistency and LoRA dataset prep | [FLUX.2 Klein 9B dataset workflow breakdown](docs/workflows/ai-syndicate-dataset-creator-v3-analysis.md) | Analysis available |
| Photo upscaling | [Photo to 4K Fidelity](workflows/photo/4k-fidelity/) | JSON and demo available |
| Video generation and enhancement | [Video workflows](workflows/video/) | Release area |
| LoRAs and example settings | [GitHub Releases](https://github.com/s1mpledonk01-hue/comfyui-enhancement-lab/releases) | Follow for new releases |
| GPU, VRAM, speed, and settings | [Benchmark protocol and template](benchmarks/) | Templates available |

The dataset walkthrough and Photo to 4K Fidelity workflow are available now. Further workflow JSONs, LoRA weights, and measured benchmarks will appear as they're ready to publish.

## What comes with a workflow

- **Importable JSON.** Open the graph in ComfyUI and see how its nodes connect.
- **Setup details.** Required models, custom nodes, and settings so you can reproduce the run.
- **Hardware notes.** GPU, VRAM, resolution, and runtime when measured, with separate notes for local and cloud runs.
- **Examples.** Prompts, seeds, and output comparisons where the assets can be shared.

[See the workflow record template](docs/WORKFLOW_TEMPLATE.md)

## Runpod · Invite a friend and get $5 in credits

Runpod support gave me a one-time **$5 test credit** to try my ComfyUI workflow on their cloud GPUs.

**New to Runpod? [Sign up using my Runpod invite](https://runpod.io?ref=xekirryl).** Eligible new users can earn referral GPU credits after spending their first $10. Runpod sets the reward amount and eligibility. I may earn credits from qualifying referrals. [See Runpod's referral terms](https://www.runpod.io/referral-and-affiliate-program).

## Want a workflow for your setup?

[Open an issue](https://github.com/s1mpledonk01-hue/comfyui-enhancement-lab/issues/new) with the result you're after, your GPU and VRAM, and the models you want to use. Requests help me decide what to build and test next.

**Star the repo** to save it. **Watch → Custom → Releases** to get notified when new workflow JSONs or LoRAs drop.

### Need one-on-one help?

If a ComfyUI workflow has you stuck, I offer one-on-one help for a modest fee. I can walk you through setup, fix missing model or node errors, or help adapt the graph to your GPU. The fee depends on what you need, and we'll agree on it before I start.

[Request paid help](https://github.com/s1mpledonk01-hue/comfyui-enhancement-lab/issues/new?title=Paid%20workflow%20help) with a short description of what you're trying to run and where you're stuck.

## Credits and license

The [dataset workflow analysis](docs/workflows/ai-syndicate-dataset-creator-v3-analysis.md) credits ICEKIUB for the source workflow. The analysis is public. The supplied JSON and its derivatives are withheld pending permission to redistribute.

Repository-authored docs and templates use the [MIT License](LICENSE). Third-party workflows, models, nodes, and assets retain their own terms. See [Contributing](CONTRIBUTING.md) for submissions and [the benchmark guide](benchmarks/README.md) for how tests are recorded.
