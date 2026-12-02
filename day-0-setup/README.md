# Day 0: setup (before stage 1)

**Goal:** start the vLLM container, mount a model cache volume so weights are not downloaded twice, and stop the pod cleanly.

## Accounts and access

- [ ] Hugging Face account with an access token. Put the token in `.env` (copy [.env.example](../.env.example)); never commit it.
- [ ] RunPod account with a spend limit.
- [ ] Cloud account (AWS or Azure) with a GPU quota request filed now. Approvals can take days.
- [ ] Spend alert on every account (tick them off in [BUDGET.md](../BUDGET.md)).
- [ ] Start with Qwen 2.5 7B, which has no licence gate. Add Llama 3.1 8B later, after accepting its licence on Hugging Face.

## Basic skills

- [ ] Docker: run, volumes, the GPU flag
- [ ] Python virtual environments

## Logs

- [ ] [LAB_LOG.md](../LAB_LOG.md) exists
- [ ] [BUDGET.md](../BUDGET.md) exists

Both must exist before the first rental.

## Read

- [ ] vLLM quickstart page
- [ ] vLLM Docker deployment page
- [ ] Hugging Face access token docs

Check titles and links before relying on them; the study plan's reading list was written from memory.

## Pass bar

- [ ] Start the vLLM container
- [ ] Mount a model cache volume, and confirm a second start does not download the weights again
- [ ] Stop the pod cleanly, and confirm it is no longer billing

## Habits for every session

- Shut pods down after each session.
- Use interruptible instances where a failure costs nothing.
- Log the session in [LAB_LOG.md](../LAB_LOG.md) and the rental in [BUDGET.md](../BUDGET.md).
