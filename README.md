# ComfyUI Enhancement Lab

**Free ComfyUI workflows, practical setup guides, and reproducible GPU tests.**

An independent project developing and documenting workflows for character creation, LoRA dataset preparation, photo restoration, image enhancement, and video processing. The aim is to make each published workflow easier to understand, run, and adapt, with clear dependencies and examples.

**Current stage:** documentation and workflow analysis. No runnable workflow JSON, generated examples, or GPU benchmark results are published in this repository yet. The first tested releases are the next milestone.

## Start here

| I want to… | Read this |
| --- | --- |
| Understand the character dataset pipeline | [FLUX.2 character dataset workflow analysis](docs/workflows/ai-syndicate-dataset-creator-v3-analysis.md) |
| See the proposed Lium collaboration | [GPU-credit pilot proposal](docs/LIUM_PILOT.md) |
| Document a workflow for publication | [Workflow record template](docs/WORKFLOW_TEMPLATE.md) |
| Record a GPU test | [Benchmark protocol](benchmarks/README.md) and [CSV template](benchmarks/benchmark-template.csv) |
| Contribute or report a problem | [Contribution guide](CONTRIBUTING.md) or [open an issue](https://github.com/s1mpledonk01-hue/comfyui-enhancement-lab/issues/new) |

## Available material

### Character dataset workflow analysis — FLUX.2 Klein 9B

A technical walkthrough of a supplied reference-image workflow: body reference generation, controlled character angles, variation prompts, model selectors, custom nodes, and limitations for LoRA dataset preparation.

**Status: analyzed, not executed.** This is a setup and analysis document, not a downloadable workflow release. It includes source credit to ICEKIUB. The supplied workflow JSON and its derivative are withheld from public distribution pending confirmation of redistribution rights.

[Read the analysis →](docs/workflows/ai-syndicate-dataset-creator-v3-analysis.md)

### Workflow and benchmark templates

Templates for recording dependencies, settings, GPU/VRAM, execution time, failures, and output quality. These define the evidence expected for future tested releases.

[Workflow template →](docs/WORKFLOW_TEMPLATE.md) · [Benchmark protocol →](benchmarks/README.md)

## What a tested release will include

- A downloadable ComfyUI JSON with clear groups and notes, where redistribution is permitted.
- Model sources, required custom nodes, and recorded versions.
- A short setup guide and documented inputs, prompts, seeds, and settings.
- Example outputs and comparisons using images that may be published.
- The GPU, VRAM, provider, measured runtime, and known limitations.
- A clear account of what worked, what failed, and what remains untested.

Character dataset workflows prepare images for a separate training process; a workflow release will state explicitly whether it includes captioning or LoRA training.

## Verification

| Status | Meaning |
| --- | --- |
| **Analyzed / Unverified** | Inspected or documented; no reproducible successful run is published. |
| **In testing** | Execution is being evaluated; results and limitations are incomplete. |
| **Verified** | A successful run is documented with dependencies, settings, hardware, and output evidence. |

A structural JSON check alone does not establish runtime compatibility or image quality. Verification applies to the recorded configuration, not every GPU or software version.

## Lium and GPU collaboration

The project is seeking a small allocation of GPU credits to prepare an initial set of **2–3 tested workflows**, with setup instructions for Lium, example outputs, and reproducible run records. The proposed scope can be agreed before testing begins.

The intended benefit is practical: a reader can discover a workflow here, understand its requirements, and follow a documented path to running it on rented hardware.

[Read the pilot scope, deliverables, and reporting plan →](docs/LIUM_PILOT.md)

**Current relationship:** Lium is a prospective infrastructure provider. No sponsorship, supplied credits, completed Lium tests, or formal partnership is claimed.

### Optional referral link

[Explore Lium using the maintainer's referral link](https://lium.io/register?ref=LIUM-R51NBGWL)

**Referral disclosure:** the maintainer may receive benefits from eligible referrals. Using this link is optional. If GPU credits are provided for a future test, that support will be disclosed in the relevant guide and run record.

## Repository map

| Path | Contents |
| --- | --- |
| [docs/workflows/](docs/workflows/) | Workflow analyses and setup notes |
| [docs/WORKFLOW_TEMPLATE.md](docs/WORKFLOW_TEMPLATE.md) | Reproducibility record for future releases |
| [docs/LIUM_PILOT.md](docs/LIUM_PILOT.md) | Proposed GPU collaboration pilot |
| [workflows/photo/](workflows/photo/) | Photo workflow area; no JSON releases yet |
| [workflows/video/](workflows/video/) | Video workflow area; no JSON releases yet |
| [benchmarks/](benchmarks/) | Measurement protocol and recording template; no results yet |

## Next milestones

- [ ] Select original or appropriately licensed workflows for the first pilot.
- [ ] Run short compatibility tests before full dataset generation or longer jobs.
- [ ] Publish the first verified workflow with example outputs and a run record.
- [ ] Complete the proposed 2–3-workflow pilot and report the actual results.
- [ ] Expand into photo restoration and video enhancement with documented comparisons.

## Contributing and licensing

Contributions are welcome: workflows, troubleshooting notes, and reproducible measurements. Follow [CONTRIBUTING.md](CONTRIBUTING.md); keep original source credits and document redistribution permission.

Repository-authored documentation and templates are available under the [MIT License](LICENSE). Third-party workflows, models, custom nodes, and assets retain their own terms. This repository's license does not grant rights to third-party material.
