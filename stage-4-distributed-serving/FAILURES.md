# Stage 4: failures

Provoke each failure on purpose, then fill in what you actually saw. The stage is done only when every failure is explained in your own words. Redact tokens, account IDs and IP addresses from pasted output.

Fields: **what I did**, the **exact error or symptom** (pasted verbatim), the **layer that reported it** (1 hardware, 2 cluster, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway, 7 observability), **what it means** in my own words, and the **fix**.

## F1. Pod stuck in Pending

- [ ] Provoked and explained
- **To provoke:** Remove the device plugin, or request more GPUs than the cluster has free.
- **Expect:** A pod stuck in Pending because the cluster has no free GPUs or the device plugin is missing.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F2. Multi-node model with only some pods scheduled

- [ ] Provoked and explained
- **To provoke:** A multi-node model where only some of its pods get scheduled.
- **Expect:** GPUs sit idle and the model never starts, which shows why gang scheduling exists.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F3. Cold start

- [ ] Provoked and explained
- **To provoke:** Scale up a new replica under load.
- **Expect:** A new replica takes minutes to download and load weights, so requests fail while the fleet scales up.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F4. Round-robin versus cache-aware routing

- [ ] Provoked and explained
- **To provoke:** Compare round-robin routing with cache-aware routing on repeated long prompts.
- **Expect:** A difference in time to first token.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F5. A node failing mid-request

- [ ] Provoked and explained
- **To provoke:** Fail a node (or kill a pod) mid-request.
- **Expect:** In-flight requests are lost, and one failed pod takes down a whole multi-node group.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F6. Autoscaling on CPU or another poor signal

- [ ] Provoked and explained
- **To provoke:** Autoscale on CPU or another poor signal.
- **Expect:** It does nothing or flaps.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F7. Tensor parallelism across nodes on a slow network

- [ ] Provoked and explained
- **To provoke:** Run tensor parallelism across nodes on a slow network.
- **Expect:** Throughput collapses, which is why fast networks like InfiniBand and other kinds of parallelism matter.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**
