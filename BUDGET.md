# Budget

Fill in the actual columns as you go. Set a spend alert on every account, shut pods down after each session, and use interruptible instances where a failure costs nothing. The planned hours are rough planning guesses, not measured figures.

| Stage | Hardware | Planned GPU hours (rough guess) | Actual GPU hours | Cost |
| --- | --- | --- | --- | --- |
| Stage 1 | One 24 GB GPU | 20 to 30 | | |
| Stage 2 | One 24 GB GPU | 20 to 30 | | |
| Stage 3 | Two to four GPUs | 15 to 25 | | |
| Stage 4 | Two or more GPU nodes with Kubernetes | 30 to 50 | | |
| Stage 5 | Mostly API usage, plus the stage 4 cluster for short runs | 5 to 10 | | |
| **Total** | | **90 to 145** | | |

## Session ledger

One row per rental, so each stage's actuals can be summed. Record the GPU type and the hourly rate; publishing requires both.

| Date | Stage | GPU type and count | Provider | $ per hour | Hours | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Spend alerts

- [ ] Hugging Face: no spend, token only
- [ ] RunPod: spend limit set
- [ ] Cloud account (AWS or Azure): billing alert set
- [ ] Anthropic API (stage 5): usage limit set
