# 👋 Hi, I'm Viacheslav Kolupaev

Software Architect. I measure and model LLM inference: what it really costs to serve a model, where that cost comes from, and which levers move it.

I came to this from networks and data centers (CCNP/CCDP; designed and delivered a 50-rack, 200 kW facility). So when a serving system is slow or expensive, I check the queue, the scheduler and the placement before assuming it's the model.

### Latest measurement

**Fixing the engine, not the GPU, cut LLM cost 2.8x.** Qwen3-8B on one A100 at batch 1: HF transformers (eager) takes 31.2 ms per token, vLLM 11.2 ms, i.e. $9.66 vs $3.47 per 1M tokens at $1.114/h. The GPU sits idle 49% of every step while the CPU launches ~2,100 small kernels, so a faster card would not help; CUDA Graphs and kernel fusion would (calculated). I pre-registered six predictions before renting the GPU; four held.

→ [Notes: the engine, not the GPU (prefill vs decode)](https://github.com/vkolupaev/gpu-infra-lab/blob/main/experiments/2026-11-24-prefill-decode.md) · Also: [a load-test trap that makes median TTFT look 4x worse](https://github.com/vkolupaev/gpu-infra-lab/blob/main/experiments/2026-11-24-waves-rr05.md) · Earlier: [docs PR to vLLM #63802](https://github.com/vllm-project/vllm/pull/63802)

### Focus

- **Inference serving:** vLLM, batching, KV cache, prefix-aware routing
- **Inference economics:** cost per 1M tokens, utilization, whole GPU vs MIG slice
- **GPU orchestration:** Kubernetes, MIG, multi-tenancy, topology-aware scheduling
- **Multi-GPU and fabric:** NCCL, InfiniBand / RoCE

Repos are working notebooks: method, raw numbers, and what didn't work.

🔗 [Site](https://vkolupaev.com) · [LinkedIn](https://www.linkedin.com/in/vkolupaev/)
