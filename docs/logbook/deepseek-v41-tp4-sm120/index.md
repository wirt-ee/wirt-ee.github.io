---
date: 2026-12-15
tags: [ai, vllm, deepseek, gpu, sm120, benchmark]
description: "DeepSeek-V4.1-Flash on 4x RTX PRO 6000 Blackwell (SM120), tensor-parallel 4 over PCIe: six startup walls — the missing FlashInfer SM120 sparse-MLA kernels, three datacenter-Blackwell-only indexer flags, a TP2 OOM, a failed autotune, and zero KV blocks — each with the log line that proved it, plus a latency bench through the LiteLLM proxy."
---

# DeepSeek-V4.1-Flash on 4× RTX PRO 6000, TP=4: six SM120 startup walls

One on-prem node, one model: `DeepSeek-V4.1-Flash`, 552B backbone plus 196B Engram
(8B active per prompt token, 16B per decode token), 1M context, 475.25 GiB on disk,
served by vLLM 0.35.0 behind the LiteLLM proxy.

The point of the entry: this model's vLLM recipe is written for datacenter Blackwell
(B200 / GB300). On RTX PRO 6000 — compute capability 12.0, SM120 — six things break in
sequence, and **five of the six are the same mistake**: taking a flag from the recipe's
"Blackwell" section, which the recipe scopes to sm_10x.

## Hardware and deployment, as logged

- 4× `RTX PRO 6000 Blackwell`, **95.03 GiB** usable per GPU, `world_size=4`,
  tensor-parallel 4, 2 NUMA nodes (`Auto-detected NUMA nodes for GPUs: [0, 0, 1, 1]`).
- Compute capability 12.0: `SymmMemCommunicator: Device capability 12.0 not supported`
  on every worker; `Custom allreduce is disabled because it's not supported on more than
  two PCIe-only GPUs`; `FlashInfer All Reduce is disabled because it is not supported
  for world_size=4`. Every TP all-reduce runs on PYNCCL over PCIe.
- vLLM **0.35.0**, Python 3.12, `flashinfer-python==0.7.6.post1` plus
  `flashinfer-cubin==0.7.6.post1` and `flashinfer-jit-cache==0.7.6.post1+cu130`.
- Checkpoint `/models/DeepSeek-V4.1-Flash` (the 0909 launch repo), `Resolved
  architecture: DeepseekV41ForCausalLM`, `Checkpoint size: 475.25 GiB`.
- KV cache dtype `fp8` resolves to `fp8_ds_mla` (`Using DeepSeek's fp8_ds_mla KV cache
  format`); speculative decoding `dspark`, 5 tokens (next_n = 6).
- Engram tables offloaded: `Engram table offloaded to pinned host memory: 96000564 rows
  x 256, 23.60 GiB per rank`, twice per rank (two tables).

## The six walls, in the order they appeared

| # | Log line that proved it | Cause | Fix |
|---|---|---|---|
| 1 | `FLASHINFER_MLA_SPARSE_DSV4 on SM120 requires a FlashInfer DSV4 sparse MLA decode specialization for (num_q_heads=32, top_k=128). Install a FlashInfer build containing flashinfer-ai/flashinfer#4380` | `FlashInfer kernels are disabled: flashinfer-cubin is not installed and nvcc ... or ninja ... is missing` — no precompiled kernels | `vllm download-kernels` |
| 2 | `ValueError: indexer_kv_dtype='mxfp4' requires Blackwell datacenter GPUs (sm_10x, e.g. B200/GB200); sm_120 (consumer Blackwell) and earlier architectures are not supported` | recipe's `indexer_kv_dtype: mxfp4` is sm_10x-only (`dsa_indexer_uses_fp4`, `indexer.py:104`) | `indexer_kv_dtype: fp8` |
| 3 | `ValueError: SparseMQAIndexer requires an SM100-class GPU and DeepGEMM >= 2.8` | `indexer_sparse_logits: true` picks `SparseMQAIndexer` (`attention.py:1555`) | `indexer_sparse_logits: false` → `SparseAttnIndexer` |
| 4 | `torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 2.11 GiB. GPU 0 has a total capacity of 95.03 GiB of which 1.09 GiB is free` | TP2: weights+non-torch are 85.03 GiB per rank, a 95 GiB card cannot hold two ranks of this checkpoint, even with Engram offloaded | `--tensor-parallel-size 4` |
| 5 | 24+ minutes of `[Autotuner]: Skipped 6 unsupported tactic(s) for mxfp8_gemm`, never finishing | `enable_flashinfer_autotune=True` by default | `--no-enable-flashinfer-autotune` |
| 6 | `ValueError: No available memory for the cache blocks ... 0 KV cache blocks (0.0 GiB) fit within the requested 95.03 GiB` | `max_num_seqs 128` + `max_num_batched_tokens 8192` leave 0.87 GiB free after warmup, no room for KV | `--max-num-seqs 32 --max-num-batched-tokens 2048` |

Wall 4 detail: `Model loading took 81.83 GiB memory` per rank at TP4, and the TP2 attempt
died in `mxfp4.py:654 create_weights` — while *creating* the expert weights, before
loading. Not fragmentation: the OOM message showed `27.02 MiB is reserved by PyTorch but
unallocated`, so `expandable_segments` would not have helped.

Wall 6 detail, from `gpu_worker.py:1237` and `extensible_kv_cache.py:710`:

    Free memory on device (93.96/95.03 GiB) on startup.
    Actual usage is 85.03 GiB for consumed memory (weights + non-torch),
    4.33 GiB for peak activation, and 4.92 GiB for CUDAGraph memory.
    Memory after warmup: 3.29 GiB free ... 0 KV cache blocks (0.0 GiB) fit

That is 85.03 + 4.33 + 4.92 = 94.28 GiB of 95.03 — the model fits, the headroom does not.
The engine's own advice in the error is the fix: *decrease `max_model_len` or
`max_num_seqs`, or CUDA graphs take less with fewer or smaller capture sizes.* Halving
`max_num_seqs` and cutting `max_num_batched_tokens` freed ≈6 GiB.

## The stable unit

    vllm serve /models/DeepSeek-V4.1-Flash \
      --served-model-name deepseek-v4.1-flash \
      --tokenizer-mode deepseek_v41 \
      --tensor-parallel-size 4 \
      --attention-config '{"backend":"FLASHINFER_MLA_SPARSE_DSV41","indexer_kv_dtype":"fp8","indexer_sparse_logits":false}' \
      --kv-cache-dtype fp8 \
      --max-num-seqs 32 --max-num-batched-tokens 2048 \
      --no-enable-flashinfer-autotune \
      --engram-config '{"cpu_offload":true}' \
      --speculative-config '{"method":"dspark","num_speculative_tokens":5}' \
      --reasoning-parser deepseek_v41 --tool-call-parser deepseek_v41 --enable-auto-tool-choice \
      --mm-encoder-tp-mode data \
      --api-key ${VLLM_API_KEY} --host 0.0.0.0 --port 8001

`--tokenizer-mode deepseek_v41` is not optional: this checkpoint ships no chat template
that vLLM will use, and the flag supplies the prompt encoding.

## Memory budget at steady state (per rank, of 95.03 GiB)

| | |
|---|---|
| weights + non-torch | 85.03 GiB |
| peak activation | 0.87 GiB |
| free after warmup | 6.35 GiB |
| KV cache | 4.27 GiB, 39,170 blocks |
| Engram (host, pinned) | 2 × 23.60 GiB |

Boot to ready: 12:57:49 → 12:59:47 = **1m58s**. JIT kernel warmup 0.95 s, CUDA graph
capture 19 s (41 s at `max_num_seqs 128`).

## Measured

From the engine journal (`log_stats.rs`, 10 s windows, single-user traffic):

- peak generation throughput **163.8 tok/s** (one request, 32.8% KV used);
- peak prefill **81,313 tok/s** on one long prompt;
- `SpecDecoding metrics: Mean acceptance length` 1.45–4.50 over 48 windows, median 2.57;
  per-position acceptance commonly `0.625, 0.375, 0.000, 0.000, 0.000` — draft positions
  3–5 are mostly dead;
- prefix cache hit rate 100% on the busy windows, 0 preemptions, 0 JIT compiles during
  serving.

Latency through the LiteLLM proxy, same prompt, `temperature=0`, `max_tokens=160`, 17
requests per host group:

| target | typical wall | outliers |
|---|---|---|
| this node, TP4 | 0.49–0.54 s (183–202 tok/s) | none in 17 |
| the four older hosts | 0.42–0.54 s | 5 of 17 took 3.54–9.71 s |

## What the numbers say

- The node is tight but sound: 85.03 GiB of weights on a 95.03 GiB card leaves ≈10 GiB
  for activation, graphs and KV combined. Every memory tuning decision here is about that
  10 GiB, not about the KV pool.
- `max_num_seqs` is the lever with the widest reach — it sets the CUDA graph capture size
  (512 → 384 → smaller), which was the 4.92 GiB item.
- Spec decoding is set to 5 tokens but the median acceptance is 2.57. Dropping to 3
  removes the dead draft positions and also silences vLLM's own warning
  (`max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings`).
- 40 of the model's linear projections (`layers.[0-39].attn.wo_a`) run
  `EmulationMxfp8LinearKernel`, i.e. BF16 dequant, not a real MXFP8 GEMM. That is the
  largest known throughput liability on SM120 and is unaddressed.
- TP4 all-reduce is PYNCCL over PCIe on every layer; `SYMM_MEM` and `FLASHINFER_PCIE_IPC`
  are in vLLM's candidate list and unused.

## Reproduce / check

- The proving lines, in order: `flashinfer-ai/flashinfer#4380` →
  `indexer_kv_dtype='mxfp4' requires Blackwell datacenter GPUs` →
  `SparseMQAIndexer requires an SM100-class GPU` → `torch.OutOfMemoryError` →
  `Skipping FlashInfer autotune because it is disabled` →
  `Memory after warmup: ... KV cache blocks`.
- Health: `grep 'log_stats.rs:322'` for throughput and KV usage,
  `grep 'log_stats.rs:353'` for acceptance length,
  `grep 'OpenAI server is ready'` for readiness.
- LiteLLM trap that cost an hour: a second `model_list:` key in the same YAML file is
  silently discarded (last key wins), so a model entry in the first block never loads and
  every request 400s with `Invalid model name passed in model=...`. The startup line
  `LiteLLM: Proxy initialized with Config, Set models:` lists what is actually loaded —
  count the entries against the file.

## Open items

1. `num_speculative_tokens` 5 → 3 (median acceptance 2.57).
2. Try `--linear-backend b12x` / `flashinfer_b12x` to get `wo_a` off the emulation kernel.
3. Try `VLLM_ALLREDUCE_USE_FLASHINFER_PCIE_IPC=1` for the TP4 all-reduce.
4. `systemctl enable vllm` — the unit was left `disabled` after the debugging session.
5. One of the four older hosts is slow (5/17 runs at 3.5–9.7 s);
   LiteLLM exposes no deployment-id header through nginx, so it has to be found from the
   proxy log.

---

*Numbers are from one node, one model, journal live requests on 2026-12-15.
Your mileage will vary.*

