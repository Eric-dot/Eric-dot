## Hi, I'm Eric 👋

🎓 I earned my master's degree in Artificial Intelligence from the
[University of Southern California (USC)](https://www.usc.edu/).

I work on **AI infrastructure and high-performance LLM inference**,
with a focus on distributed systems, memory efficiency, and
hardware-aware optimization.

I'm an active contributor to [vLLM Ascend](https://github.com/vllm-project/vllm-ascend),
where I work on optimizing large-scale LLM serving on Ascend NPUs.

### 🔭 Areas of Interest

- **AI Infrastructure** — Scalable and efficient LLM serving
- **KV Cache Systems** — Mooncake, layerwise offloading and distributed caching
- **Distributed Inference** — Parallelism and prefill-decode disaggregation
- **Low-Precision Computing** — MXFP4/MXFP8 quantization and MoE optimization
- **ML Systems** — Hardware-software co-design and performance optimization

### 🚀 Open Source

My recent contributions to vLLM Ascend include Mooncake layerwise
KV cache support for DeepSeek and GLM models, distributed KV cache
pooling, and low-precision MoE execution.

In [Mooncake #6438](https://github.com/kvcache-ai/Mooncake/pull/6438), I fixed a race that could evict the last readable replica from a local SSD while a read lease was still active.

View my merged pull requests on [vLLM Ascend ↗](https://github.com/vllm-project/vllm-ascend/pulls?q=is%3Apr+author%3AEric-dot+is%3Amerged) and [Mooncake ↗](https://github.com/kvcache-ai/Mooncake/pulls?q=is%3Apr+author%3AEric-dot+is%3Amerged).

---

Always interested in making AI systems faster, more efficient, and more scalable.
