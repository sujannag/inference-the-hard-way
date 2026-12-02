# Stage 2: benchmarking (weeks 3 to 4)

Layers 4 (serving engine) and 7 (observability, benchmarking and cost).

**Question this stage answers:** how many users can the stage 1 GPU really serve before latency stops being acceptable?

## Setup

Same GPU and same model as stage 1. Start with vLLM's built-in benchmarking tool, sending traffic at rising concurrency, for example 1, 4, 16 and 64 users, and record time to first token, inter-token latency and total throughput at each level. Other load-testing tools, such as GuideLLM, come later, once the basics are solid.

### Hardware and pinned versions

| Item | Value |
| --- | --- |
| GPU type and count | |
| Provider and instance type | |
| $ per hour | |
| NVIDIA driver and CUDA | |
| vLLM version (image tag) | |
| Model and revision (16-bit and 4-bit) | |
| Benchmark tool and version | |
| SGLang version | |
| Prometheus and Grafana (or Perses) versions | |
| GPU hours and cost for this stage | see [BUDGET.md](../BUDGET.md) |

## Steps

1. Benchmark the 16-bit and the 4-bit deployment at rising concurrency. Record time to first token, inter-token latency and throughput at each level.
2. Find the saturation point (the knee) and chart latency against concurrency.
3. Stand up a live dashboard from the vLLM metrics endpoint and export it to [dashboards/](dashboards/).
4. Test engine features one at a time against the fixed benchmark. Flag names change between versions; use the docs for the pinned version.
5. Run SGLang on the same model and benchmark. Write the one-page comparison to `results/engine-comparison.md`.
6. Provoke each failure in [FAILURES.md](FAILURES.md).

Scripts and exact commands go in [scripts/](scripts/). Raw numbers, charts and screenshots go in [results/](results/).

## Results

### Latency and throughput against concurrency

| Format | Concurrency | Time to first token | Inter-token latency | Total throughput (tokens/s) |
| --- | --- | --- | --- | --- |
| 16-bit | 1 | | | |
| 16-bit | 4 | | | |
| 16-bit | 16 | | | |
| 16-bit | 64 | | | |
| 4-bit | 1 | | | |
| 4-bit | 4 | | | |
| 4-bit | 16 | | | |
| 4-bit | 64 | | | |

**Capacity in one sentence** (for example: the GPU handles N users before time to first token passes a chosen limit):

### Engine features, one at a time

| Feature | What changed | Time to first token | Inter-token latency | Throughput | A workload where it does not help |
| --- | --- | --- | --- | --- | --- |
| Continuous batching (one running request versus default) | | | | | |
| Prefix caching (on versus off, long shared system prompt) | | | | | |
| Chunked prefill (off versus on, mixed long and short prompts) | | | | | |
| Speculative decoding (off versus on; draft model or n-gram) | | | | | |

### vLLM versus SGLang

| | vLLM | SGLang |
| --- | --- | --- |
| Throughput | | |
| Latency | | |
| Memory use | | |
| Prefix caching design | | |

Two real differences, each with a workload where it would win, backed by the numbers above:

TensorRT-LLM: read about it and decide later whether it deserves hands-on time.

## Outcome to show

- [ ] A chart or table of time to first token, inter-token latency and throughput against concurrency, for 16-bit and 4-bit
- [ ] A live dashboard of the same
- [ ] Capacity stated in one sentence

## Pass bar

- [ ] Found and explained the knee, and hit the wall of a single GPU, so a bigger model or more traffic has nowhere to go
- [ ] For each engine feature: what it changes, which metric moves, and a workload where it does not help
- [ ] Two real differences between engines and a workload where each would win, backed by my own numbers
- [ ] Every failure in [FAILURES.md](FAILURES.md) triggered and explained in my own words

## Key takeaway

_In my own words (throughput and latency pull against each other, and a deployment's capacity is the concurrency at which latency stops being acceptable):_

## What this stage could not solve

A bigger model or more traffic has nowhere to go on a single GPU. Stage 3 splits a model across GPUs.

## Publish

- [ ] GitHub folder complete: this README, scripts, results, dashboards, FAILURES.md, REFERENCES.md
- [ ] Substack article drafted
- [ ] LinkedIn post drafted, under 250 words
- [ ] No tokens, account IDs or IP addresses anywhere in this folder
