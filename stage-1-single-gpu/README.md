# Stage 1: single GPU (weeks 1 to 2)

Layers 3 (model optimisation) and 4 (serving engine).

**Question this stage answers:** how is one GPU's memory shared between model weights and the KV cache, and what does each optimisation trade between memory, speed and quality?

## Setup

One rented server with a single 24 GB GPU, running an 8-billion-parameter open model such as Qwen 2.5 7B or Llama 3.1 8B in vLLM. At 16-bit the weights take about 16 GB, which leaves little room for the KV cache; that squeeze is the lesson. Then run a 4-bit version of the same model and compare memory, speed and quality. Start with Qwen 2.5 7B (no licence gate); add Llama 3.1 8B after accepting its licence on Hugging Face.

### Hardware and pinned versions

| Item | Value |
| --- | --- |
| GPU type and count | |
| Provider and instance type | |
| $ per hour | |
| NVIDIA driver and CUDA | |
| vLLM version (image tag) | |
| Model and revision (16-bit) | |
| Model and revision (4-bit, and format: AWQ, GPTQ, FP8, INT4) | |
| lm-evaluation-harness version | |
| GPU hours and cost for this stage | see [BUDGET.md](../BUDGET.md) |

## Steps

1. Start the vLLM container with the model cache volume mounted (see [day-0-setup](../day-0-setup/)). Record weight memory and the KV cache size from the startup logs.
2. Send one request. Measure single-request tokens per second, look up the card's memory bandwidth, and compare with the ceiling (bandwidth divided by weight size).
3. Send 8 concurrent requests. Note total throughput versus per-request speed.
4. Serve the 4-bit model. Compare memory, speed and answer quality.
5. Run lm-evaluation-harness on both models with the same small task set (for example GSM8K and a slice of MMLU). Record the score difference and the sample count.
6. Fill in the KV cache table below from each model's `config.json`.
7. Read the vLLM scheduler code. Notes go in `results/`.
8. Provoke each failure in [FAILURES.md](FAILURES.md).

Scripts and exact commands go in [scripts/](scripts/). Raw numbers, charts and screenshots go in [results/](results/).

## Results

### Memory and speed

| Model | Format | Weights (GB) | KV cache available (GB) | Single-request tokens/s | 8-request total tokens/s |
| --- | --- | --- | --- | --- | --- |
| | 16-bit | | | | |
| | 4-bit | | | | |

### Decode ceiling

Each generated token reads all the weights once, so tokens per second per request is at most memory bandwidth divided by weight size.

| Format | GPU memory bandwidth (GB/s) | Weights (GB) | Ceiling (tokens/s) | Measured (tokens/s) | Why the gap |
| --- | --- | --- | --- | --- | --- |
| 16-bit | | | | | |
| 4-bit | | | | | |

### Quality

| Task | Samples | 16-bit score | 4-bit score | Difference |
| --- | --- | --- | --- | --- |
| | | | | |

### KV cache per token by architecture

Bytes per token = 2 x layers x KV heads x head dimension x bytes per value, from `config.json`.

| Model | Layers | KV heads | Head dimension | Bytes per value | Bytes per token | Study plan expects |
| --- | --- | --- | --- | --- | --- | --- |
| Llama 3.1 8B | | | | | | 128 KB |
| Llama 2 7B (no grouped-query attention) | | | | | | about 512 KB |
| DeepSeek-V3 (compressed latent instead) | | | | | | roughly 70 KB; check against its config |

## Outcome to show

- [ ] A running vLLM endpoint serving the 8B model at 16-bit and then at 4-bit
- [ ] A small comparison of memory used, speed and answer quality
- [ ] On paper: weight memory and KV cache per token worked out without help

## Pass bar

- [ ] Explain without notes why prefill saturates compute and decode saturates bandwidth, and predict the decode ceiling for any GPU and model size
- [ ] State the quality cost of 4-bit as a number and say how many samples it rests on
- [ ] Compute the per-token cache for any model from its config, and explain why grouped-query and latent attention exist
- [ ] Every failure in [FAILURES.md](FAILURES.md) triggered and explained in my own words

## Key takeaway

_In my own words (one GPU's memory is shared between the weights and the KV cache, and every optimisation trades memory, speed and quality against each other):_

## What this stage could not solve

Many long requests at once queue up and get preempted, and I cannot yet say how many users this GPU can really handle. Stage 2 measures it.

## Publish

- [ ] GitHub folder complete: this README, scripts, results, FAILURES.md, REFERENCES.md
- [ ] Substack article drafted
- [ ] LinkedIn post drafted, under 250 words
- [ ] No tokens, account IDs or IP addresses anywhere in this folder
