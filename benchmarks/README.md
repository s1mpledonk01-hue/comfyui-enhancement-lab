# GPU benchmarking

The goal is to make ComfyUI enhancement results comparable, not to produce synthetic rankings.

For each run, record:

- Workflow name and exact revision
- ComfyUI version and custom-node versions
- GPU model, VRAM, cloud provider (if any), and driver/runtime
- Model and precision/quantization
- Input size, output size, number of frames, seed, steps, and other settings
- Cold start versus warm run, measured execution time, and peak VRAM where available
- Whether the run completed and what quality issues were observed

Use [benchmark-template.csv](benchmark-template.csv) to capture structured records.

**No benchmark results have been published yet.**
