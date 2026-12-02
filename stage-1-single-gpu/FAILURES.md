# Stage 1: failures

Provoke each failure on purpose, then fill in what you actually saw. The stage is done only when every failure is explained in your own words. Redact tokens, account IDs and IP addresses from pasted output.

Fields: **what I did**, the **exact error or symptom** (pasted verbatim), the **layer that reported it** (1 hardware, 2 cluster, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway, 7 observability), **what it means** in my own words, and the **fix**.

## F1. A model too big for the GPU

- [ ] Provoked and explained
- **To provoke:** A model too big for the GPU, such as a 32-billion model at 16-bit on 24 GB.
- **Expect:** A CUDA out-of-memory error at load. Note who reports it and when.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F2. Weights fit but no room for cache

- [ ] Provoked and explained
- **To provoke:** Weights that fit but leave no room for cache, by setting the maximum context length very high.
- **Expect:** A vLLM message that the context needs more cache than is available.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F3. Memory utilisation too high, or another process holding GPU memory

- [ ] Provoked and explained
- **To provoke:** Memory utilisation set too high, or another process already holding GPU memory.
- **Expect:** A startup crash.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F4. Many long requests at once

- [ ] Provoked and explained
- **To provoke:** Many long requests at once.
- **Expect:** Requests queue up and get preempted. This is the cue for stage 2.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F5. A 4-bit model on tricky prompts

- [ ] Provoked and explained
- **To provoke:** A 4-bit model on tricky prompts.
- **Expect:** Note where its answers get worse than 16-bit.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**
