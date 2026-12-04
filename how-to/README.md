# How to build MxLLM

**Goal:** adapt Qwen4 to Mendix development with one shared model for Maia, MxCLI/MDL, and Studio Pro MCP. Keep training and deployment decisions separate. This is a plan, not a report of a completed run.

## Dataset is the long-lived asset

Keep the canonical dataset independent of the model, training library and export format. Qwen4 is the first target; Unsloth is the first candidate trainer. Neither defines the dataset schema. Generate trainer-specific examples from the same reviewed source records, rather than storing one trainer's prompts or chat template as the only copy. Keep shared Mendix reasoning and acceptance criteria separate from the Maia, MxCLI and MCP traces. Reserve task families for evaluation before creating variants or exporting examples.

**First proposed example: Parking bay.** In a synthetic fleet app, add an optional parking-bay text field to the existing vehicle record. A fleet manager can edit it in the existing form and see it on the vehicle detail page. Verify it is absent initially, a sample value survives a restart, it can be cleared, and existing permissions and other vehicle records are unchanged. Capture one canonical task with separate evidence for each tool path. This is a proposed example, not a completed run or a published training record.

## 1. Prepare examples

Keep reviewed Markdown sources in [dataset](../dataset/). Record version, source, permission, and what each example demonstrates. Turn approved examples into structured training records rather than feeding the raw Markdown folder directly into fine-tuning. Use a common task ID, starting model state, expected change and acceptance test. Store the tool-specific representation separately: Maia conversation and resulting model change; MDL scripts and validation; or MCP tool calls and responses. Record human interventions explicitly. Split by task family or project before training so variants of the same task cannot leak into evaluation.

## 2. Establish the base and test an adapter

- Pin the exact [Qwen4-35B-A3B checkpoint](https://huggingface.co/Qwen/Qwen4-35B-A3B), tokenizer, chat template and software versions. Run the untouched model against held-out Mendix cases first.
- Evaluate Unsloth for a small supervised pilot. **LoRA** learns a small adapter while freezing the base weights. **QLoRA** trains such an adapter while loading the frozen base in low precision, but requires support for this exact architecture and backend. Do not assume that running a 4-bit model proves 4-bit training support.
- Unsloth publishes a [Qwen4 guide](https://unsloth.ai/docs/models/qwen4) and [beta release notes](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) for local inference and GGUF LoRA. Test the exact adapter target, backend and maximum context with a few supervised steps. Record actual VRAM, host RAM and disk use. The 3B active figure is not the memory footprint of this 35B mixture-of-experts model. If the chosen training path does not fit on a 24 GB card, keep Qwen4 as the target and use a supported environment with more memory. Do not book compute before measuring the pilot requirements.

## 3. Shrink the deployment artifact

Quantization reduces weight precision rather than the number of parameters. Compare the stock model, the adapted model and the quantized adapted model on the same held-out cases. Check model-change correctness, tool calls, MDL execution and runtime outcomes, not just text accuracy. Use the best artifact that fits the memory and speed budget; record context length, peak memory and latency. If lower precision breaks tool calling or app changes, keep the higher-precision artifact. Pruning and distillation are separate later experiments.

No scripts are installed, no source documents are republished, and no training is started by following this plan alone.
