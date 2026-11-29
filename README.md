# ComfyUI Enhancement Lab

Open-source workspace for **reproducible ComfyUI workflows** focused on photo enhancement, image restoration, video enhancement, and GPU benchmarking.

> **Status: early-stage.** The repository currently contains documentation and testing templates. No workflows are claimed to be verified until reproducible tests and results are published.

## Goals

- Curate and test ComfyUI workflows for image upscaling, detail recovery, denoising, and artifact reduction.
- Explore video enhancement, frame consistency, and upscaling workflows.
- Record practical requirements: GPU model, VRAM, runtime, model versions, custom nodes, and settings.
- Publish repeatable setups and honest before/after comparisons when licensing and privacy allow.

## Repository structure

| Path | Purpose |
| --- | --- |
| `workflows/photo/` | Image enhancement and restoration workflows |
| `workflows/video/` | Video enhancement workflows |
| `benchmarks/` | GPU test records and comparison methodology |
| `docs/` | Setup guides, contribution guidelines, and testing standards |

## Workflow verification

A workflow is marked **Verified** only when it has been run successfully and its dependencies, parameters, hardware, and output have been documented. A workflow that has merely been collected or imported is **Unverified**.

See [workflow submission template](docs/WORKFLOW_TEMPLATE.md) and [benchmark protocol](benchmarks/README.md).

## GPU infrastructure and acknowledgements

We are exploring GPU cloud services, including [Lium](https://lium.io/), as potential infrastructure for running and benchmarking ComfyUI workflows. **This statement is not a claim that Lium has provided credits, sponsored the project, or already hosted tests.** If Lium is used, we will identify the actual GPU, configuration, and test conditions in the corresponding benchmark record.

## GPU cloud referral link

If you want to try GPU rentals on Lium, you can use the project maintainer's [Lium referral link](https://lium.io/register?ref=LIUM-R51NBGWL).

**Disclosure:** This is a referral link belonging to the project maintainer, who may receive referral benefits if you sign up or use the service. Using it is optional. Lium is not represented as a sponsor or partner of this project.

## Contributing

Contributions are welcome, including tested workflows, reproducibility notes, and benchmark data. Please respect upstream workflow, model, and dataset licenses; credit original creators; and avoid uploading private images, credentials, or copyrighted assets without permission.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Repository-authored documentation and templates are released under the MIT License. Third-party workflows, models, custom nodes, and assets retain their respective licenses and must be assessed individually.

## Roadmap

- [ ] Publish the first independently tested photo enhancement workflow
- [ ] Add reproducible before/after comparisons
- [ ] Benchmark at least two GPU configurations
- [ ] Publish a video enhancement workflow with frame-consistency notes
