# Stage 4: distributed serving (weeks 7 to 8)

Layers 1 (hardware), 2 (cluster and orchestration) and 5 (distributed serving), with observability from layer 7.

**Question this stage answers:** what happens when one node is not enough: how do clusters, routing, multi-node scheduling and reliability work, and what do they cost?

## Setup

Two or more GPU nodes with Kubernetes. This stage is fully hands-on: the GPU operator, DCGM exporter, multi-node scheduling and networking are all in scope. If setting up nodes eats too much time, use a managed Kubernetes service with a GPU node pool instead of building the nodes yourself.

### Hardware and pinned versions

| Item | Value |
| --- | --- |
| GPU type and count per node | |
| Number of GPU nodes | |
| Kubernetes distribution and version (k3s or managed) | |
| Provider and instance type | |
| $ per hour (whole cluster) | |
| NVIDIA driver, container toolkit, GPU operator versions | |
| vLLM version (image tag) | |
| kube-prometheus-stack, DCGM exporter versions | |
| LeaderWorkerSet, KEDA, Kueue or Volcano versions | |
| llm-d or Dynamo version | |
| GPU hours and cost for this stage | see [BUDGET.md](../BUDGET.md) |

## The build order

Build one rung at a time, and move up only after that rung's failure has been provoked and explained. Manifests go in [k8s/](k8s/), commands in [scripts/](scripts/).

- [ ] **1. One GPU VM with single-node Kubernetes.** k3s, for example, with the NVIDIA driver, container toolkit and GPU operator. Run vLLM as a Deployment that requests one GPU. Failure: remove the device plugin or request more GPUs than exist, and read why the pod stays Pending.
- [ ] **2. Monitoring.** Add kube-prometheus-stack, the vLLM metrics and the DCGM exporter. Build one dashboard in Grafana or Perses showing time to first token, queue depth, cache use and GPU utilisation side by side.
- [ ] **3. Routing.** Run two replicas behind a Service, then compare round-robin with cache-aware routing (llm-d, or the Kubernetes Gateway API inference extension) on repeated long prompts.
- [ ] **4. Autoscaling.** Autoscale on a vLLM signal such as the number of waiting requests, using KEDA or an HPA with custom metrics. Compare it with CPU-based scaling and watch it do nothing or flap.
- [ ] **5. Multi-node.** Two GPU nodes, LeaderWorkerSet, and parallelism across nodes. Kill one pod and watch the whole group fail. Optionally add Kueue or Volcano for gang scheduling. Rerun the nccl-tests benchmark across nodes and compare with the in-node numbers from stage 3.
- [ ] **6. Disaggregated prefill and decode.** Try it with llm-d or NVIDIA Dynamo, and compare with aggregated serving on a long-prompt workload.

Pass bar for the ladder: I can draw the finished cluster, say which dashboard metric exposes the failure at each rung, and explain why the rung above exists.

## Capacity planning

Fill in [capacity-plan.md](capacity-plan.md) from the stage 2 numbers.

## Reliability

- [ ] Startup, readiness and liveness probes (model loading takes minutes, so use a startup probe)
- [ ] A pre-stop delay so in-flight streams finish
- [ ] A rolling update that takes down at most one replica at a time
- [ ] Weights on a persistent volume or in a pre-pulled image
- [ ] Cold-start time measured before and after

| | Before | After |
| --- | --- | --- |
| Cold-start time (new replica to first successful request) | | |

## Results

| Comparison | Setup A | Setup B | Time to first token A | Time to first token B | Notes |
| --- | --- | --- | --- | --- | --- |
| Routing, repeated long prompts | round-robin | cache-aware | | | |
| Autoscaling signal | CPU | waiting requests | | | |
| Tensor parallelism, all-reduce bandwidth | in node | across nodes | | | |
| Serving mode, long-prompt workload | aggregated | disaggregated prefill and decode | | | |

## Outcome to show

- [ ] A Kubernetes cluster with GPU nodes, the NVIDIA GPU operator and the DCGM exporter
- [ ] Several vLLM replicas behind a router, autoscaling on a sensible signal
- [ ] A multi-node model and disaggregated prefill and decode explained, and ideally tried

## Pass bar

- [ ] The ladder pass bar above
- [ ] Capacity planning: given users, token lengths and a target, a GPU count and a monthly cost on one page, with the riskiest assumption named
- [ ] Reliability: roll out a new model version during a load test with no failed requests, and quote the cold-start numbers
- [ ] Every failure in [FAILURES.md](FAILURES.md) explained in terms of the layer it came from

## Key takeaway

_In my own words (prefill and decode have different bottlenecks, so separating them and routing requests to where their cached context already lives makes a fleet more efficient):_

## What this stage could not solve

A working fleet still needs authentication, limits and a single front door. Stage 5 adds the gateway.

## Publish

- [ ] GitHub folder complete: this README, scripts, k8s manifests, results, capacity-plan.md, FAILURES.md, REFERENCES.md
- [ ] Substack article drafted
- [ ] LinkedIn post drafted, under 250 words
- [ ] No tokens, account IDs, IP addresses or kubeconfigs anywhere in this folder
