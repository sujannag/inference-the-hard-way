# Stage 5: failures

Provoke each failure on purpose, then fill in what you actually saw. The stage is done only when every failure is explained in your own words. Redact tokens, account IDs and IP addresses from pasted output.

Fields: **what I did**, the **exact error or symptom** (pasted verbatim), the **layer that reported it** (1 hardware, 2 cluster, 3 model optimisation, 4 serving engine, 5 distributed serving, 6 gateway, 7 observability), **what it means** in my own words, and the **fix**.

## F1. Backend down with no fallback

- [ ] Provoked and explained
- **To provoke:** Take the backend down with no fallback and see what users get, then add the fallback and test the failover.
- **Expect:** Users get an error without the fallback; traffic moves to the other model with it.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F2. Hosted provider rate limit

- [ ] Provoked and explained
- **To provoke:** Hit the hosted provider's rate limit.
- **Expect:** 429 errors. Then handle them with backoff, queueing or fallback.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F3. Proxy timeout cutting a streamed answer

- [ ] Provoked and explained
- **To provoke:** Let a proxy timeout cut a long streamed answer short.
- **Expect:** A truncated stream.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F4. One user or team hogging capacity

- [ ] Provoked and explained
- **To provoke:** Let one user or team hog capacity, then add per-key token limits.
- **Expect:** Other users starve until per-key limits are in place.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F5. Client disconnects mid-stream

- [ ] Provoked and explained
- **To provoke:** Disconnect a client mid-stream while the backend keeps generating.
- **Expect:** Check that cancellation reaches the GPU.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**

## F6. Request longer than the model's maximum context

- [ ] Provoked and explained
- **To provoke:** Send a request longer than the model's maximum context.
- **Expect:** Make sure it fails with a clear error.
- **What I did:**
- **Exact error or symptom:**

  ```text
  ```

- **Layer that reported it:**
- **What it means:**
- **Fix:**
