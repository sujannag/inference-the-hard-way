# Stage 2: failures

Provoke each failure on purpose, then fill in what you actually saw. The stage is done only when every failure is explained in your own words. Redact tokens, account IDs and IP addresses from pasted output.

Fields: **what I did**, the **exact error or symptom** (pasted verbatim), the **layer that reported it** (1 hardware, 2 cluster, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway, 7 observability), **what it means** in my own words, and the **fix**.

## F1. Concurrency raised until requests fail

- [ ] Provoked and explained
- **To provoke:** Raise concurrency until requests time out or fail.
- **Expect:** Note which limit was hit first.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F2. Long prompts at moderate concurrency

- [ ] Provoked and explained
- **To provoke:** Send long prompts at moderate concurrency.
- **Expect:** Time to first token jumps because of prefill and cache pressure.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F3. KV cache at 100%

- [ ] Provoked and explained
- **To provoke:** Let the KV cache reach 100%.
- **Expect:** Requests wait and get preempted on the dashboard.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F4. Identical short prompts versus realistic mixed lengths

- [ ] Provoked and explained
- **To provoke:** Benchmark with identical short prompts, then with realistic mixed lengths.
- **Expect:** Prefix caching makes the first result look too good.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F5. The benchmarking client as the bottleneck

- [ ] Provoked and explained
- **To provoke:** Check whether the benchmarking client itself is the bottleneck, through its CPU or network use.
- **Expect:** Client-side saturation that distorts the server's numbers.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**
