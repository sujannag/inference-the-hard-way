# Stage 3: parallelism (weeks 5 to 6)

Layers 4 (serving engine) and 5 (distributed serving), with an interconnect check that touches layer 1 (hardware).

**Question this stage answers:** what does splitting a model across GPUs buy, and what does it cost in communication?

## Setup

A pod with two to four GPUs. Study tensor, pipeline, expert and data parallelism, and the DeepSeek mixture-of-experts design. Run a model across two or more GPUs, and run a small open mixture-of-experts model against a dense one.

### Hardware and pinned versions

| Item | Value |
| --- | --- |
| GPU type and count | |
| Interconnect (NVLink or PCIe, from the topology output) | |
| Provider and instance type | |
| $ per hour | |
| NVIDIA driver and CUDA | |
| NCCL version | |
| vLLM version (image tag) | |
| nccl-tests version | |
| Models and revisions | |
| GPU hours and cost for this stage | see [BUDGET.md](../BUDGET.md) |

## Steps

1. Run the same model with tensor parallelism across two to four GPUs. Compare with one GPU and with two separate copies.
2. Run a model too large for one GPU across several.
3. Work out by hand whether a model fits and how many GPUs it needs, then check it.
4. Check vLLM's supported-models list for the pinned version. Run OLMoE-1B-7B (about 7 billion parameters in total, about 1 billion active per token) on one GPU and compare it with a dense 7B to 8B model.
5. Run DeepSeek-V2-Lite (about 16 billion in total, about 2.4 billion active, with the same family of latent attention as DeepSeek-V3) across two GPUs. Try expert parallelism only if the pinned version supports it.
6. Run NVIDIA's nccl-tests all-reduce benchmark between the GPUs in the pod. Note the link type from the nvidia-smi topology output and compare with the benchmark at different message sizes.
7. Provoke each failure in [FAILURES.md](FAILURES.md).

Scripts and exact commands go in [scripts/](scripts/). Raw numbers, charts and screenshots go in [results/](results/).

## Results

### One GPU, tensor parallel, and two copies

| Setup | GPUs | Time to first token | Inter-token latency | Total throughput (tokens/s) |
| --- | --- | --- | --- | --- |
| One GPU | 1 | | | |
| Tensor parallel | 2 | | | |
| Tensor parallel | 4 | | | |
| Two separate copies | 2 | | | |

### Dense versus mixture of experts

| Model | Total parameters | Active per token | Memory used (GB) | Tokens/s | Notes on expert placement |
| --- | --- | --- | --- | --- | --- |
| Dense 7B to 8B | | | | | |
| OLMoE-1B-7B | about 7B | about 1B | | | |
| DeepSeek-V2-Lite (two GPUs) | about 16B | about 2.4B | | | |

### Interconnect

| Link type (from topology output) | Message size | All-reduce bandwidth |
| --- | --- | --- |
| | | |

What the measured bandwidth implies for crossing nodes:

### Does the model fit?

| Model | Parameters (B) | Bytes per parameter | Weights (GB) | GPU memory (GB) | GPUs needed | Room left for KV cache |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

**Open question:** with 80 GB GPUs, what is the minimum number needed to serve a 70-billion-parameter model at 16-bit, and why would you really want more than that?

My answer:

## Outcome to show

- [ ] The same model across two to four GPUs with tensor parallelism, compared with one GPU and with two separate copies
- [ ] A model too large for one GPU running across several
- [ ] Whether a model fits, and how many GPUs it needs, worked out by hand

## Pass bar

- [ ] Explain why a mixture-of-experts model needs memory for every expert but computes with only a few
- [ ] Explain how DeepSeek's design, with many experts, few active per token and a shrunken cache, changes memory and communication needs compared with a dense 70-billion model
- [ ] Say why tensor parallelism needs the fastest link, and what the measured bandwidth implies for crossing nodes
- [ ] Every failure in [FAILURES.md](FAILURES.md) triggered and explained in my own words

## Key takeaway

_In my own words (splitting a model costs communication, so each kind of parallelism is a bet on which link is fastest: tensor inside a node, pipeline across nodes, expert for mixture-of-experts models):_

## What this stage could not solve

One node is the next wall: a model like DeepSeek, or traffic beyond one node, needs several machines. Stage 4 adds clusters and routing.

## Publish

- [ ] GitHub folder complete: this README, scripts, results, FAILURES.md, REFERENCES.md
- [ ] Substack article drafted
- [ ] LinkedIn post drafted, under 250 words
- [ ] No tokens, account IDs or IP addresses anywhere in this folder
