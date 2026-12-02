# Capacity plan

One page. Given users, token lengths and a latency target, produce a GPU count and a monthly cost, and name the riskiest assumption.

## Formulas

```
GPUs needed = (peak concurrent users / concurrency per GPU) x 1.3 headroom, rounded up to a whole parallelism group

Cost per million tokens = GPU cost per hour / (tokens per second at the target x 3,600 / 1,000,000)
```

Take the maximum concurrency per GPU at your chosen latency target from the stage 2 benchmark.

## Inputs

| Input | Value | Where it comes from |
| --- | --- | --- |
| Peak concurrent users | | |
| Prompt length (tokens) | | |
| Output length (tokens) | | |
| Latency target (for example time to first token under N seconds) | | |
| Concurrency per GPU at that target | | stage 2 results |
| Tokens per second per GPU at that target | | stage 2 results |
| Parallelism group size (GPUs per replica) | | |
| GPU cost per hour | | `BUDGET.md` |

## Scenarios

| Scenario | Peak users | Concurrency per GPU | GPUs needed | Monthly cost | Cost per million tokens |
| --- | --- | --- | --- | --- | --- |
| Baseline | | | | | |
| Traffic doubles | | | | | |
| Prompts double in length | | | | | |
| Latency target tightens | | | | | |

## Riskiest assumption

## What I would measure next to check it
