# Walkthrough: serving DeepSeek at scale

For each layer: one failure you have seen yourself, the metric that revealed it, and the fix. Fill the last three columns from your own `FAILURES.md` files, not from reading. Start at the layer where a symptom shows and work down.

| Layer | What to watch | Tools | One failure | Metric that reveals it | Fix |
| --- | --- | --- | --- | --- | --- |
| 1. Hardware and interconnects | GPU utilisation, memory used, power and temperature, tensor core activity, NVLink and network bandwidth, hardware errors | nvidia-smi, nvtop, DCGM exporter | | | |
| 2. Cluster and orchestration | GPUs requested versus allocated, pending pods, pod and node restarts, scheduling failures | Prometheus, kube-state-metrics, NVIDIA GPU operator | | | |
| 3. Model optimisation | Weight memory, KV cache size per token, output quality after quantisation | vLLM startup logs, lm-evaluation-harness | | | |
| 4. Serving engine | Running and waiting requests, KV cache usage, preemptions, batch size, tokens per second | vLLM metrics endpoint, Prometheus | | | |
| 5. Distributed serving | Cache hit rate, prefill and decode queue depth, KV transfer time, per-replica load, autoscaling signals | llm-d and Dynamo metrics, Prometheus | | | |
| 6. Gateway and API | Requests per second, error rate, tokens per user, rate-limit hits, fallback rate, end-to-end latency | LiteLLM, gateway logs, OpenTelemetry tracing | | | |
| 7. Observability, benchmarking and cost | Time to first token, inter-token latency, throughput, saturation point, cost per million tokens | vLLM benchmarking tool, GuideLLM, Grafana or Perses | | | |

For stages 1 to 3 on a rented pod, use nvidia-smi and the vLLM metrics endpoint. The DCGM exporter joins when the work moves to a Kubernetes cluster, where the GPU operator installs it on every GPU node.

## Notes for the spoken version

- Where DeepSeek's design changes the answer (many experts, few active per token, a shrunken cache):
- What I would change if the budget were cut in half:
