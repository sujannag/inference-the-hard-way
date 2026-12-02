# inference-the-hard-way

Learning AI inference from the bare minimum to running it at scale: one rented GPU, one vLLM instance, then benchmarks, parallelism, a Kubernetes fleet and a gateway. Each stage is hands-on, ends with failures provoked on purpose, and is published as a GitHub folder, a Substack article and a LinkedIn post.

The target is an AI Inference Engineer role at a company that serves its own models at scale, for example a DeepSeek-style deployment. Model training and fine-tuning are out of scope.

## The stages

The stages chain through their failures: each one exists to answer what the previous one could not.

| Stage | Weeks | Folder | Layers | Question it answers |
| --- | --- | --- | --- | --- |
| Day 0 | before 1 | [day-0-setup](day-0-setup/) | | Can I start the container, cache the weights and stop the pod cleanly? |
| 1 | 1 to 2 | [stage-1-single-gpu](stage-1-single-gpu/) | 3, 4 | How is one GPU's memory shared between weights and KV cache, and what does each optimisation trade? |
| 2 | 3 to 4 | [stage-2-benchmarking](stage-2-benchmarking/) | 4, 7 | How many users can that GPU really serve before latency breaks? |
| 3 | 5 to 6 | [stage-3-parallelism](stage-3-parallelism/) | 1, 4, 5 | What does splitting a model across GPUs buy, and what does it cost in communication? |
| 4 | 7 to 8 | [stage-4-distributed-serving](stage-4-distributed-serving/) | 1, 2, 5, 7 | What happens when one node is not enough: clusters, routing, scheduling, reliability? |
| 5 | 9 to 10 | [stage-5-gateway-and-hosted](stage-5-gateway-and-hosted/) | 6 | How do model servers become a product, and when does a hosted model beat self-hosting? |
| Rehearsal | throughout | [interview-rehearsal](interview-rehearsal/) | all | Can I walk the whole stack, hardware to monitoring, and say where the bottleneck sits? |

The seven layers: 1 hardware and interconnects, 2 cluster and orchestration, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway and API, 7 observability, benchmarking and cost.

## Rules for every stage

- Public open models and your own rented hardware only.
- Pin software versions.
- Record the GPU type and cost.
- Publish only once the stage's failures are explained in your own words.
- No tokens, account IDs or IP addresses in this repository. Secrets go in `.env` (gitignored) or Kubernetes secrets.

## Layout

```
day-0-setup/               accounts, access, basic skills
stage-N-*/                 one folder per stage
  README.md                goal, versions, steps, results, takeaway
  scripts/                 exact commands, configs, benchmark scripts
  results/                 raw numbers, charts, screenshots, GPU hours and cost
  FAILURES.md              each failure: what I did, exact error, layer, meaning, fix
  REFERENCES.md            official docs, papers and book chapters
interview-rehearsal/       walkthrough, scenarios, rehearsal log
LAB_LOG.md                 dated log of every session
BUDGET.md                  planned versus actual GPU hours and cost
docs/                      project docs; docs/tmp is local-only and gitignored
drafts/                    article drafts until published (gitignored)
```

## Working a stage

1. Check the previous stage's pass bar and its failures are done.
2. Run the lab; log each session in `LAB_LOG.md` and each rental in `BUDGET.md`.
3. Provoke every failure in the stage's `FAILURES.md` and fill in the exact error, the layer that reported it, and what it means.
4. Tick the pass bar in the stage README.
