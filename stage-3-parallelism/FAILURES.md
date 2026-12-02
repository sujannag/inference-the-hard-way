# Stage 3: failures

Provoke each failure on purpose, then fill in what you actually saw. The stage is done only when every failure is explained in your own words. Redact tokens, account IDs and IP addresses from pasted output.

Fields: **what I did**, the **exact error or symptom** (pasted verbatim), the **layer that reported it** (1 hardware, 2 cluster, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway, 7 observability), **what it means** in my own words, and the **fix**.

## F1. Tensor parallel size that does not divide the attention heads

- [ ] Provoked and explained
- **To provoke:** A tensor parallel size that does not divide the model's attention heads.
- **Expect:** A startup error naming the head count.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F2. More GPUs requested than the pod has

- [ ] Provoked and explained
- **To provoke:** Ask for more GPUs than the pod has.
- **Expect:** An error from vLLM or its distributed runtime.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F3. 70-billion model at 16-bit on two 80 GB GPUs

- [ ] Provoked and explained
- **To provoke:** A 70-billion model at 16-bit on two 80 GB GPUs.
- **Expect:** The weights fit but almost no cache is left, so concurrency collapses.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F4. GPU-to-GPU communication problems in a container

- [ ] Provoked and explained
- **To provoke:** GPU-to-GPU communication problems in a container, such as too little shared memory. Also check the link topology with nvidia-smi.
- **Expect:** NCCL errors.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F5. Tensor parallelism on a small model that fits on one GPU

- [ ] Provoked and explained
- **To provoke:** Tensor parallelism on a small model that fits on one GPU.
- **Expect:** Throughput does not double.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**
