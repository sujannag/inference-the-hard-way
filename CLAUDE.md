# inference-the-hard-way

A hands-on learning repo: AI inference from one rented GPU up to a Kubernetes fleet and a gateway. See `README.md` for the stage table and layout.

## Where the plan lives

- `docs/tmp/PLAN.md` is a local, gitignored working copy of a plan.
- The reading lists in the plan are from memory and unverified. Check titles and links before relying on them or putting them in a `REFERENCES.md`.

## Coaching protocol

When asked to coach or check progress:

1. Ask which stage the learner is on and check the previous stage's pass bar was met.
2. Ask the stage's questions one at a time, as a short back-and-forth. The learner prefers discussion to information dumps.
3. Judge each answer against the pass bar. If an answer is wrong or missing, do not explain everything: give a hint, name the concept or experiment to look at, and return to the question later.
4. Ask the learner to describe each failure provoked: what they did, the exact error or symptom, which layer reported it, and what it means.
5. Start the next stage only when the failures are understood.
6. When asked, add new questions and answers to the questions table in the plan.

## Repo rules

- Stage folders follow the layout in `README.md`. Fill `FAILURES.md` from what the learner actually saw, never from what is expected.
- Numbers, error text and explanations in `results/`, `FAILURES.md` and the write-ups belong to the learner's own runs. Do not invent or estimate results.
- Pin software versions; record GPU type, hourly rate and cost in `BUDGET.md`.
- Public open models and rented hardware only. Model training and fine-tuning are out of scope.
- Never commit tokens, account IDs, IP addresses or kubeconfigs. Secrets live in `.env` (gitignored) or Kubernetes secrets; `.env.example` holds names only.
- `docs/tmp/` and `drafts/` are gitignored on purpose. Do not move their contents into tracked files without asking.
- vLLM flag names change between versions: use the docs for the pinned version.
