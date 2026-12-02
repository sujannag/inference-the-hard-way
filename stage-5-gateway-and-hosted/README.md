# Stage 5: gateway and hosted models (weeks 9 to 10)

Layer 6 (gateway and API).

**Question this stage answers:** how do raw model servers become a product, and when does a hosted model beat self-hosting?

## Setup

A gateway such as LiteLLM in front of both the self-hosted model from stage 4 and a hosted model such as Claude. Token-based rate limiting, streaming and fallbacks between models. Most work here is API usage; the stage 4 cluster is only needed for short runs.

### Hardware, services and pinned versions

| Item | Value |
| --- | --- |
| Gateway and version (for example LiteLLM) | |
| Self-hosted backend (stage 4 cluster, model, vLLM version) | |
| Hosted providers and models tried | |
| Regions used for hosted models | |
| $ per hour for the cluster while running | |
| API spend for this stage | |
| GPU hours and cost for this stage | see [BUDGET.md](../BUDGET.md) |

Keys and tokens live in `.env` (gitignored) and Kubernetes secrets, never in this folder. Gateway configs in [config/](config/) use environment variable references only.

## Steps

1. Put the gateway in front of the self-hosted model and a hosted model. Confirm streaming works end to end.
2. Add token-based rate limits and fallbacks between models.
3. Send the same prompt set to Claude through the Anthropic API and through a cloud provider such as AWS Bedrock (or the Azure or Google equivalent). Record time to first token, throughput and the rate-limit errors hit under load. Handle them with backoff and fallback.
4. Try prompt caching and a batch API where the provider offers them. Note the change in cost and latency.
5. Read each provider's pages on quotas, regional capacity and provisioned throughput versus pay as you go.
6. Build the cost table below against the cost per million tokens from [stage 4](../stage-4-distributed-serving/capacity-plan.md).
7. Security and multi-tenancy: one virtual key per team with a token budget and rate limit; network policies so only the gateway reaches the model servers; prompt logging off or redacted by default.
8. Provoke each failure in [FAILURES.md](FAILURES.md).

Scripts go in [scripts/](scripts/), configs in [config/](config/), raw numbers and charts in [results/](results/).

## Results

### Hosted versus self-hosted

| Option | Time to first token | Throughput | Rate-limit errors under load | Cost per million tokens | Notes |
| --- | --- | --- | --- | --- | --- |
| Self-hosted (stage 4) | | | | | |
| Claude via Anthropic API | | | | | |
| Claude via cloud provider | | | | | |
| With prompt caching | | | | | |
| With batch API | | | | | |

### When each wins, from my own numbers

| Hosted wins when | Self-hosting wins when |
| --- | --- |
| (spiky or low volume, frontier quality) | (steady high volume, data control, custom models) |
| | |

### Security walk-through

| Check | Result |
| --- | --- |
| A key cannot reach another team's models | |
| Only the gateway can reach the model servers | |
| Prompt logging off or redacted by default | |
| Secrets in Kubernetes secrets, none in the repository | |

**Leaked-key scenario and its blast radius:**

## Outcome to show

- [ ] A gateway in front of both the self-hosted model and a hosted model
- [ ] Token-based rate limits, streaming and fallback working
- [ ] A rough cost per million tokens for self-hosting versus the hosted API

## Pass bar

- [ ] Say when hosted wins and when self-hosting wins, using my own numbers
- [ ] Walk through a leaked-key scenario and its blast radius, and show the public repository holds no tokens, account IDs or IP addresses
- [ ] Every failure in [FAILURES.md](FAILURES.md) explained, and I can say when I would use the hosted model and when the self-hosted one

## Key takeaway

_In my own words (a gateway turns raw model servers into a product, handling auth, token-based limits, streaming and fallbacks, whether the model behind it is self-hosted or an API such as Claude):_

## What this stage could not solve

Stages 1 to 5 now cover the stack from hardware to gateway. What remains is explaining it end to end under pressure: see [interview-rehearsal](../interview-rehearsal/).

## Publish

- [ ] GitHub folder complete: this README, scripts, config, results, FAILURES.md, REFERENCES.md
- [ ] Substack article drafted
- [ ] LinkedIn post drafted, under 250 words
- [ ] No tokens, account IDs or IP addresses anywhere in this folder
