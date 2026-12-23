# jwto

Testing local AI agents and open-source models on a 16GB GPU. Real runs, real numbers, no hype.

## What I work on

- Local LLM and vision-model deployment on consumer GPUs (RTX 5060 Ti 16GB)
- Computer-use agents and streaming harnesses
- Open-source model evaluation: speed, VRAM, failure modes
- Agent skills and tooling

## Projects

- [llama-receipt](https://github.com/Jwto826/llama-receipt) — turn `llama-bench` output into a checkable benchmark receipt: model SHA-256, GGUF facts, build, GPU/driver, flags, context depth, spread — and check whether two runs are comparable. Zero-dependency Python CLI.

## Technical Reports

- [StreamOperator_v6 — technical report](https://github.com/Jwto826/Jwto826.github.io/blob/main/streamoperator-v6/REPORT.md) — QLoRA SFT → step-level DPO → GGUF on `inclusionAI/UI-Venus-2-9B` for a streaming Windows desktop agent: Part A 25/40 (62.5%), Part B end-to-end 7/11 (63.6%), the zero-initialized `lora_B` adapter bug that made the first SFT run a no-op, and the M1_DST failure analysis.

## Elsewhere

- X: [@jwtofxg1](https://x.com/jwtofxg1) — test results and teardown notes
