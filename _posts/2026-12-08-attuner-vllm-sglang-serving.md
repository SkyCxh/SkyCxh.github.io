---
layout: post
title: "Bringing ATTUNER to Stock vLLM and SGLang: Recomputation-Free KV Reuse in Practice"
date: 2026-12-08 17:00:00 +0800
description: "Systems lessons, Triton kernel optimizations, full 6-dataset dual-engine benchmarks, and future directions for recomputation-free Position-Independent KV Caching."
tags: [kv-cache, llm-serving, vllm, sglang, triton, agents]
categories: [systems, research]
related_posts: false
---

<style>
  .blog-lang-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    padding: 10px 14px;
    margin: 0 0 24px;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    border-radius: 10px;
    background: var(--global-card-bg-color, #f8fafc);
    font-size: 0.9rem;
  }
  .blog-lang-links {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    font-size: 0.85rem;
  }
  .blog-lang-toggle {
    display: inline-flex;
    padding: 3px;
    border-radius: 999px;
    border: 1px solid var(--global-divider-color, #cbd5e1);
    background: var(--global-bg-color, #ffffff);
  }
  .blog-lang-btn {
    border: 0;
    border-radius: 999px;
    padding: 4px 14px;
    font-size: 0.85rem;
    font-weight: 600;
    cursor: pointer;
    background: transparent;
    color: var(--global-text-color-light, #64748b);
    transition: background 0.15s ease, color 0.15s ease;
  }
  .blog-lang-btn[aria-pressed="true"] {
    background: #176fa3;
    color: #ffffff;
  }
  .blog-callout {
    padding: 16px 20px;
    margin: 20px 0 26px;
    border-left: 4px solid #176fa3;
    border-radius: 0 8px 8px 0;
    background: var(--global-card-bg-color, #f8fafc);
  }
  .blog-callout-warn {
    border-left-color: #d97706;
  }
  .blog-figure {
    margin: 26px 0;
    text-align: center;
  }
  .blog-figure img {
    width: 100%;
    height: auto;
    border-radius: 10px;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    background: #ffffff;
  }
  .blog-figure figcaption {
    margin-top: 10px;
    font-size: 0.86rem;
    line-height: 1.55;
    color: var(--global-text-color-light, #64748b);
    text-align: left;
  }
  .blog-table-wrap {
    overflow-x: auto;
    margin: 18px 0 24px;
  }
  .blog-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9rem;
  }
  .blog-table th,
  .blog-table td {
    padding: 9px 12px;
    border-bottom: 1px solid var(--global-divider-color, #e2e8f0);
    white-space: nowrap;
  }
  .blog-table th {
    font-weight: 600;
    text-align: left;
    background: var(--global-card-bg-color, #f8fafc);
  }
  .blog-table .num {
    text-align: right;
    font-variant-numeric: tabular-nums;
  }
  .blog-table .win {
    color: #0f766e;
    font-weight: 700;
  }
  html[data-theme="dark"] .blog-table .win {
    color: #5eead4;
  }
  .blog-refs {
    padding-left: 20px;
    font-size: 0.88rem;
    line-height: 1.65;
  }
  .blog-refs li {
    margin-bottom: 8px;
  }
  .blog-cite-box {
    margin: 28px 0 12px;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    border-radius: 10px;
    overflow: hidden;
    background: var(--global-card-bg-color, #f8fafc);
  }
  .blog-cite-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 8px 14px;
    border-bottom: 1px solid var(--global-divider-color, #e2e8f0);
    font-size: 0.85rem;
    font-weight: 600;
  }
  .blog-cite-btn {
    border: 1px solid var(--global-divider-color, #cbd5e1);
    border-radius: 6px;
    padding: 3px 10px;
    font-size: 0.8rem;
    font-weight: 600;
    cursor: pointer;
    background: var(--global-bg-color, #ffffff);
    color: var(--global-text-color, #1e293b);
  }
  .blog-cite-box pre {
    margin: 0;
    padding: 14px 16px;
    overflow-x: auto;
    font-size: 0.82rem;
    line-height: 1.6;
    background: transparent;
    border: 0;
  }
</style>

<div class="blog-lang-bar" role="region" aria-label="Language switcher and links">
  <div class="blog-lang-links">
    <a href="https://arxiv.org/abs/2609.36722" target="_blank" rel="noopener noreferrer">Paper · arXiv:2609.36722</a>
    <span>·</span>
    <a href="https://github.com/EIT-NLP/Agentic-Context-KV-Reuse" target="_blank" rel="noopener noreferrer">Code · GitHub</a>
    <span>·</span>
    <a href="https://skycxh.github.io/attuner-project-page/" target="_blank" rel="noopener noreferrer">Project Page</a>
    <span>·</span>
    <a href="https://github.com/EIT-NLP/Agentic-Context-KV-Reuse/blob/main/docs/SERVING.md" target="_blank" rel="noopener noreferrer">Serving Guide</a>
  </div>
  <div class="blog-lang-toggle" role="group" aria-label="Article language">
    <button type="button" class="blog-lang-btn" data-set-lang="en" aria-pressed="true">English</button>
    <button type="button" class="blog-lang-btn" data-set-lang="zh" aria-pressed="false">简体中文</button>
  </div>
</div>

<!-- ======================================================================= -->
<!-- ENGLISH VERSION (PRIMARY)                                               -->
<!-- ======================================================================= -->
<div class="lang-pane" data-lang="en" markdown="1">

<div class="blog-callout" markdown="1">
<strong>TL;DR.</strong> We integrated <strong>ATTUNER</strong> <a href="#ref-1">[1]</a>—recomputation-free Position-Independent KV Caching—directly into stock <strong>vLLM 0.34</strong> <a href="#ref-2">[2]</a> and stock <strong>SGLang 1.0</strong> <a href="#ref-3">[3]</a> using a single shared <code>ArtifactKVStore</code>. On <code>Qwen3-4B</code>, single-request 8K TTFT speeds up by <strong>9.47× on vLLM</strong> and <strong>9.49× on SGLang</strong>—reaching <strong>29.01×</strong> on warm L1 RadixCache hits—with zero decode overhead, while 6-dataset macro accuracy across 5,914 examples agrees between engines within <strong>0.02%</strong>. Yet our first continuous-batching run delivered a brutal surprise: <strong>vLLM PIC was slower than Full Attention on all 6 datasets</strong>, collapsing to <code>0.18×</code> on MuSiQue. Fixing three systems bottlenecks—a <strong>single-kernel fused Triton KV scatter</strong>, <strong>half-RAM token-first pinned DMA</strong>, and <strong>L1 GPU prefix + L2 PIC synergy</strong>—flipped the scoreboard to <strong>net speedups on all 6 datasets across both engines</strong>, delivering <strong>1.67× on vLLM</strong> and <strong>1.68× on SGLang</strong> overall on L4 and up to <strong>2.39×</strong> on BigCodeBench.
</div>

## 1. Why PIC Needs Both 0%-Recompute Quality and a Production Data Plane

Modern LLM agents rarely send static prompts. Across retrieval-augmented generation, multi-skill coding agents like BigCodeBench, and long-term memory systems, every request dynamically assembles reusable context artifacts—documents, tool specifications, skills, or memory snippets—in changing combinations and orders.

Conventional prefix caching, including vLLM Automatic Prefix Caching <a href="#ref-2">[2]</a> and SGLang RadixAttention <a href="#ref-3">[3]</a>, only reuses a **strictly identical leading prefix**. Reorder two documents or prepend a new task instruction, and the entire GPU prefix cache misses.

**Position-Independent Caching (PIC)** removes this constraint by pre-computing each artifact's KV cache independently from local position `0` and assembling arbitrary subsets online. At the cluster control plane, recent systems work such as **Nebula** <a href="#ref-8">[8]</a> elevates PIC to a first-class citizen alongside prefix caching through optimistic accounting, ghost-hit PC/PIC capacity partitioning, and unified prefill-time routing.

Yet on the **single-node serving data plane** and the **model quality layer**, running PIC inside production vLLM or SGLang still hits two stubborn walls:

1. **Quality degradation vs. online recomputation.** Naive PIC severs cross-artifact causal attention, causing steep accuracy drops on multi-hop QA like MuSiQue, multi-skill math like CHAMP, and code synthesis like BigCodeBench. Inference-time repair methods such as **CacheBlend** <a href="#ref-4">[4]</a> and **EPIC** <a href="#ref-5">[5]</a> recover quality by recomputing 10%–20% of cached tokens online, while cache-side methods like **APE** <a href="#ref-6">[6]</a> and **KVLink** <a href="#ref-7">[7]</a> alter attention or rewrite cached representations. **ATTUNER** <a href="#ref-1">[1]</a> takes a cleaner route: it trains a lightweight query-projection LoRA <a href="#ref-11">[11]</a> on `q_proj` with `rank=8, alpha=16` while keeping offline artifact KV **100% frozen from the unmodified base model**. Because offline caches never change and require **0% recomputation**, the exact same KV store serves both **Merged HF weights** with zero decode overhead and **Single-Engine Dynamic PEFT LoRA**.
2. **Research TTFT ≠ continuous-batching throughput.** A `9.5×` single-request TTFT speedup in an isolated script does not guarantee end-to-end throughput gains under continuous batching inside vLLM or SGLang. As we learned the hard way, host memory layout, pinned-slice contiguity, and Python kernel-launch overhead can silently erase every millisecond saved from skipping prefill.

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/architecture-stack.svg" alt="Three-layer PIC serving stack across cluster control plane, stock vLLM and SGLang single-node data plane, and ATTUNER model layer" data-zoomable />
  <figcaption><strong>Figure 1. Three-layer separation of concerns.</strong> Our single-node dual-engine data plane, <code>attuner.serving</code>, and the 0%-recompute ATTUNER model layer <a href="#ref-1">[1]</a> sit beneath—and compose orthogonally with—cluster-level PIC schedulers such as Nebula <a href="#ref-8">[8]</a> and tiered KV stores such as LMCache <a href="#ref-9">[9]</a>. Offline base-model KV in <code>ArtifactKVStore</code> is 100% interchangeable between stock vLLM and stock SGLang.</figcaption>
</figure>

## 2. Integrating Into Stock vLLM and SGLang Without Maintaining Engine Forks

Because ATTUNER modifies only `q_proj` online and leaves attention kernels, RoPE, and offline KV caches untouched, we can run directly on **stock vLLM and stock SGLang** without maintaining custom engine forks—inheriting official FlashInfer, PagedAttention, RadixAttention, and CUDA Graph optimizations for free.

- **Stock vLLM >= 0.34** exposes an official `KVConnectorBase_V1` plugin lifecycle—`get_num_new_matched_tokens`, `update_state_after_alloc`, `build_connector_meta`, and `start_load_kv`—which our `AttunerPICConnector` implements directly.
- **Stock SGLang >= 1.0** constructs `UnifiedRadixCache` inside `kv_cache_builder.build_kv_cache`, which we attach via a lightweight `sitecustomize.py` runtime hook in `AttunerPICRadixCache`.

Bringing SGLang 1.0 from a toy mock to real GQA on `Qwen3-4B`, which uses 32 query heads and 8 KV heads, exposed two undocumented runtime gotchas:

1. **Q-only LoRA triggers `KeyError: v_proj.lora_A.weight` in SGLang 1.0.** Stock `LoRAAdapter.normalize_qkv_proj` assumes that whenever `q_proj` is targeted, `v_proj` must also exist and uses `zeros_like(weights[v_name])` when `k_proj` is absent. Because ATTUNER adapts *only* `q_proj`, stock SGLang crashes on load. Our hook reads `self.base_hf_config` and synthesizes an exact GQA-ratio zero `v_proj` via `kv_dim = q_out * num_kv_heads // num_q_heads`, so a single exported PEFT directory runs identically across HuggingFace, vLLM, and SGLang.
2. **`UnifiedRadixCache` uses `__slots__` and frees overlapping slots internally.** SGLang 1.0's `UnifiedRadixCache` blocks dynamic `__class__` reassignment and already frees overlapping prefix slots inside `tree_core._apply_cache_actions` during `insert()`. We store per-instance state in a `weakref.finalize`-cleaned registry and guard manual `free()` calls with `hasattr(cache, "tree_core")` to avoid double-free `StateCheckError` failures.

## 3. The Plot Twist: 9.5× Faster at 8K Single-Request, Yet 0.18× on Continuous Batching

On single-request long-context scaling with `Qwen3-4B` Merged on NVIDIA L4 24GB, warm-L2 pinned RAM looked textbook right out of the gate:

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/l4-8k-scaling.svg" alt="Single-request TTFT scaling from 512 to 8192 tokens on NVIDIA L4 24GB" data-zoomable />
  <figcaption><strong>Figure 2. Single-request TTFT scaling on NVIDIA L4 24GB for <code>Qwen3-4B</code> Merged with 24 online query tokens.</strong> Full prefill grows super-linearly to <code>1674.4 ms</code> on vLLM and <code>1631.1 ms</code> on SGLang at 8K, whereas PIC + ATTUNER Warm-L2 stays at <code>176.8 ms</code> — <strong>9.47×</strong> — and <code>171.9 ms</code> — <strong>9.49×</strong>, saving ~1.50 s per request with zero decode TPOT overhead at <code>37.6–38.0 ms/tok</code>. SGLang Warm-L1 GPU RadixCache hits drop further to <strong>56.2 ms</strong>, a <strong>29.01×</strong> speedup.</figcaption>
</figure>

Then we ran the **full 6-dataset official benchmark suite—5,914 examples—under continuous batching (`bs=0`)** on NVIDIA A100-40GB. The outcome was a wake-up call:

- **Quality was rock-solid.** Across all 5,914 examples, vLLM and SGLang macro averages differed by just **0.02%**—`64.23%` vs. `64.21%`—with BigCodeBench matching to the exact task at `274/667` or `41.08%` on both engines, and MuSiQue recovering **+9.1 to +9.8 F1** over naive PIC.
- **Throughput was badly inverted on vLLM.** While SGLang already beat Full on 5 of 6 datasets, including `2.15×` on BigCodeBench, **vLLM PIC was slower than Full Attention on all 6 datasets**. BigCodeBench regressed to `350.0 s` vs. `326.7 s` for Full—just `0.93×`—and MuSiQue collapsed to `437.8 s` vs. `77.1 s`, an astonishing **`0.18×`** regression! Even SGLang slowed down on MuSiQue at `181.1 s` vs. `82.8 s`.

### Root-Cause Autopsy: Three Hidden Systems Bottlenecks

Profiling exposed three compounding bottlenecks that single-request microbenchmarks completely masked:

1. **Bottleneck #1 — Python 36-Layer Scatter Launch Storm.** Our prototype copied each span into GPU blocks with a Python `for layer_idx in range(36)` loop: 36 indexed writes per span on vLLM and 72 `index_copy_` calls on SGLang. At 8K single-request, ~2 ms of Python dispatch disappears next to 1.6 s of prefill. On MuSiQue—2,417 short multi-document prompts totaling ~7,250 spans—that loop fired **260,000 to 520,000 tiny GPU kernels** directly on the critical worker thread.
2. **Bottleneck #2 — 2× Host RAM Waste + The Non-Contiguous Pinned-Slice Trap.** Keeping both raw `[L, 2, T, H_kv, D]` and packed `[L, T, H_kv, 2*D]` copies doubled host memory usage, pushing MuSiQue shards past the 32 GB RAM budget and causing constant disk `torch.load` and `pin_memory()` thrashing. Even subtler: **slicing a layer-first `[L, T, H_kv, 2*D]` pinned tensor along the token axis (`dim=1`) creates a non-contiguous view.** When PyTorch runs `.to("cuda", non_blocking=True)` on a non-contiguous pinned CPU tensor, it silently allocates a brand-new **unpinned** `.contiguous()` CPU buffer and falls back to **synchronous pageable H2D transfer**.
3. **Bottleneck #3 — Disabled vLLM L1 Prefix Caching.** SGLang's `UnifiedRadixCache` naturally served repeated skill and system prefixes from L1 GPU memory at 0 ms H2D cost, whereas our initial vLLM runner set `enable_prefix_caching=False`, forcing every request back through L2 PCIe DMA.

## 4. Three Systems Fixes & Step-by-Step A100 Ablation

We addressed each bottleneck with a focused, verifiable systems change:

### Fix 1: Single-Kernel Fused Triton KV Scatter
In `triton_kv_kernels.py` <a href="#ref-10">[10]</a>, `VLLMScatterPlan` for vLLM's 4D `b_h_n_2d` blocks and `SGLangScatterPlan` for SGLang's split `k_buffer / v_buffer` cache per-layer GPU base pointers once and launch **one fused Triton kernel** with `grid=(T, L)` across all 36 layers and 8 KV heads. Every length is verified **100% bitwise identical** via `torch.equal` against the PyTorch reference, backed by per-layer pointer/stride/dtype validation and automatic PyTorch fallback.

### Fix 2: Half-RAM Token-First Pinned DMA & GPU-Side Slicing
In `kv_store.py`, `pack_mode="packed"` drops the redundant raw copy—cutting host RAM by **50%**—and transposes pinned CPU tensors to **token-first `[T, L, H_kv, 2*D]`**. With tokens on the outermost axis, *any* `[lo:hi]` slice from L1 prefix skipping or block alignment stays **100% contiguous and pinned**, preserving true async PCIe DMA. On SGLang's split `[L, 2, T, H_kv, D]` layout, we actually caught the non-contiguous pinned-slice regression live—BigCodeBench slowed from `140.2 s` to `187.2 s` when slicing mid-span on CPU. Transferring the contiguous pinned span to GPU and taking a **zero-copy GPU slice** `gpu_full[:, :, local_lo:local_hi]` preserved full DMA bandwidth while strictly protecting shared `[0, start_token)` prefix slots.

### Fix 3: L1 GPU Prefix Cache + L2 PIC Synergy
In `AttunerPICConnector`, we enabled `enable_prefix_caching=True`, tracked `start_token = num_computed_tokens`, skipped `[0, start_token)` during L2 scatter, and batched multi-request block-index construction into a single GPU tensor per forward step.

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/triton-and-ablation.svg" alt="Panel A: A100 Triton scatter microbenchmark across 512 to 8192 tokens; Panel B: BigCodeBench step-by-step wall-time ablation" data-zoomable />
  <figcaption><strong>Figure 3. Microbenchmark and ablation on NVIDIA A100-SXM4-40GB.</strong> <em>Left:</em> Fused Triton scatter cuts kernel latency by <strong>5.15×–3.35×</strong> on vLLM and <strong>7.73×–2.05×</strong> on SGLang, reaching <strong>~1.29 TB/s HBM2</strong> at 8K with 100% bitwise parity. <em>Right:</em> On full BigCodeBench with 667 tasks, Triton + Half-RAM Token-First alone flips vLLM PIC from <code>350.0 s</code> to <code>260.7 s</code>—already <strong>1.25× faster than Full</strong> even with L1 off—and adding L1 prefix synergy reaches <strong>160.5 s</strong>, or <strong>2.04× vs. Full</strong> and <strong>2.18× vs. old PIC</strong>. On RAM-resident MuSiQue Shard 0 with 805 tasks, vLLM drops to <strong>13.81 s</strong>, roughly <code>10.6×</code> faster than our old shard average.</figcaption>
</figure>

## 5. Final Full-Suite Scoreboard Across All 6 Official Datasets

Re-running all 6 official datasets—5,914 examples under `bs=0` continuous batching, 100% RAM-resident—on the same NVIDIA L4 24GB GPU turned a lopsided prototype into **consistent end-to-end throughput wins on all 6 datasets across both engines**:

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/l4-6dataset-throughput.svg" alt="Full 6-dataset continuous-batching E2E throughput speedup on NVIDIA L4 24GB showing 12 out of 12 wins across vLLM and SGLang" data-zoomable />
  <figcaption><strong>Figure 4. Full 6-dataset continuous-batching E2E throughput on NVIDIA L4 24GB across 5,914 examples.</strong> Both engines beat Full Attention on all 6 datasets, achieving <strong>1.67×</strong> total speedup on vLLM—from <code>5952.5 s</code> down to <code>3570.8 s</code>—and <strong>1.68×</strong> on SGLang—from <code>6328.1 s</code> down to <code>3770.9 s</code>. Even on TheoremQA and MedCalc-Bench, where PIC+ATTUNER generates 8%–12% more decode tokens than Full, net wall time still improves across both engines.</figcaption>
</figure>

### Why Eliminating Prefill Yields Up to 2.39× End-to-End Speedup

A natural question arises here: *if PIC only speeds up prefill, why does total end-to-end runtime drop by 1.67× to 2.39×?* At batch size 1, decode is memory-bandwidth bound and often dominates 85%–90% of request latency, diluting prefill savings. Under **continuous batching**, however, the physics flip:

1. **Batching compresses decode by an order of magnitude, but cannot compress prefill FLOPs.** Reading model weights once from HBM can simultaneously advance 32–64 decoding sequences, multiplying decode throughput. Prefill, by contrast, is compute-bound—every prompt token requires full matrix multiplication regardless of batch size. On BigCodeBench, the 667 tasks total **3.35 million prompt tokens** against just **0.17 million output tokens**, a 20:1 ratio. Under continuous batching on L4, prefill grows from a ~10% single-request footnote into **55%–60% of total wall time**. Caching 96.9% of those prompt tokens—3.24 million tokens—cuts total runtime in half, even though `vLLM PIC+ATTUNER` actually emits 5.3% *more* output tokens than Full.
2. **Shared L1 KV blocks enlarge concurrent decode batches and stop prefill stalls.** When concurrent requests share a skill prefix, L1 GPU prefix caching lets them reference the same physical KV blocks, freeing VRAM for larger decode batches while eliminating long chunked-prefill interruptions. Figure 3 isolates both pieces on A100 BigCodeBench: removing prefill FLOPs alone with L1 off delivers **1.25×**, and adding L1 block sharing lifts total speedup to **2.04×**.
3. **Output length shifts are secondary—not the driver.** Slightly shorter answers help modestly on MuSiQue and CHAMP by ~13%, while MedCalc-Bench and TheoremQA generate **10%–12.5% more decode tokens** than Full and still finish **1.25×–1.49× faster** overall.

### Official Cross-Engine Quality Parity on A100-40GB

<div class="blog-table-wrap">
<table class="blog-table">
  <thead>
    <tr>
      <th>Dataset (n)</th>
      <th>Metric</th>
      <th class="num">Full · vLLM / SGLang</th>
      <th class="num">Naive PIC · 0% recomp.</th>
      <th class="num">PIC + ATTUNER · vLLM / SGLang</th>
      <th class="num">Gain vs. PIC</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>MuSiQue</strong> (2,417)</td><td>F1</td><td class="num">61.4 / 61.0</td><td class="num">49.3 / 48.7</td><td class="num"><strong>58.4 / 58.5</strong> · 47.0 EM</td><td class="num win">+9.1 / +9.8</td></tr>
    <tr><td><strong>BigCodeBench</strong> (667)</td><td>pass@1</td><td class="num">44.23 / 44.53</td><td class="num">39.28 / 39.43</td><td class="num"><strong>41.08 / 41.08</strong> · 274/667</td><td class="num win">+1.80 / +1.65</td></tr>
    <tr><td><strong>CHAMP</strong> (223)</td><td>Acc</td><td class="num">69.51 / 65.92</td><td class="num">62.33 / 62.33</td><td class="num"><strong>67.26 / 66.82</strong></td><td class="num win">+4.93 / +4.48</td></tr>
    <tr><td><strong>MedCalc-Bench</strong> (1,100)</td><td>Acc</td><td class="num">58.36 / 59.09</td><td class="num">69.27 / 68.45</td><td class="num"><strong>66.18 / 66.82</strong></td><td class="num">+7.7–7.8 vs. Full</td></tr>
    <tr><td><strong>LogicBench</strong> (760)</td><td>Acc</td><td class="num">86.05 / 84.87</td><td class="num">86.32 / 85.26</td><td class="num"><strong>85.26 / 85.13</strong></td><td class="num">matches Full</td></tr>
    <tr><td><strong>TheoremQA</strong> (747)</td><td>Acc</td><td class="num">71.35 / 70.95</td><td class="num">69.48 / 67.47</td><td class="num"><strong>67.20 / 66.93</strong></td><td class="num">-2.28 / -0.54</td></tr>
    <tr><td><strong>6-Dataset Macro Avg</strong></td><td><strong>Avg</strong></td><td class="num"><strong>65.15 / 64.39</strong></td><td class="num"><strong>62.66 / 61.94</strong></td><td class="num"><strong>64.23 / 64.21</strong></td><td class="num win">0.02% engine diff</td></tr>
  </tbody>
</table>
</div>

<div class="blog-callout blog-callout-warn" markdown="1">
<strong>Benchmark Scope &amp; Practical Tradeoffs.</strong> First, in Figure 4, <code>Full</code> disables L1 prefix caching to match the paper's full-recompute baseline, while <code>PIC+ATTUNER</code> enables L1+L2 synergy; Figure 3 isolates the pure L2 PIC gain of <code>1.25×</code> with L1 off from the <code>2.04×</code> L1+L2 total. Second, to inject a single contiguous prefix into stock engines without multi-turn scheduler splits, short inter-artifact separator tokens—typically 1–4 tokens on multi-artifact prompts—are cached independently, and vLLM aligns injection to <code>block_size=16</code>, recomputing at most 15 tail tokens while SGLang with <code>page_size=1</code> has zero tail. Finally, for Single-Engine Dynamic PEFT LoRA on L4, SGLang's SGMV kernel adds only <code>+0.4 ms/tok</code>—reaching <code>2.06×</code> on 8K E2E-32, within 1.1% of Merged—whereas vLLM's un-tuned default Punica config adds <code>+2.5 ms/tok</code>, making SGLang especially strong when one engine must both populate cold base caches and serve online LoRA queries.
</div>

## 6. Key Engineering Insights & Future Outlook

### Design Tradeoff: Frozen Base KV + Online Query LoRA vs. Unified-Weight On-Policy PIC

In our serving stack, offline artifact KV is produced strictly by the **unmodified base model**, while online suffix prefill and decode run with the **ATTUNER `q_proj` LoRA**—either merged into the weights for zero decode overhead or attached dynamically as PEFT LoRA. A natural architectural question follows: *would it be cleaner to use one unified LoRA-adapted model to both write artifact KV and serve online decoding, in an on-policy fashion?*

The two designs optimize for different kinds of elegance:

- **Where unified-weight on-policy PIC shines—operational simplicity and online self-population.** Using a single checkpoint everywhere eliminates the split between base and merged weights, removes dual cache namespaces, and makes cache-miss population seamless: whenever an online worker sees an uncached document, it can write the newly computed KV straight back into the shared pool without delegating to a separate base-weight Cold-P pool.
- **Where frozen base KV + online query adaptation wins—KV asset decoupling and zero-reindex upgrades.** In enterprise serving, shared knowledge banks can hold tens of terabytes of cached KV in Mooncake or LMCache. Keeping artifact KV in **native base-model format** means one shared KV bank can serve standard Full or prefix-caching requests alongside multiple domain-specific ATTUNER adapters, and upgrading an adapter from v1 to v2 requires **zero re-indexing** of stored caches.
- **What our controlled probes actually found.** We initially assumed reusing a `basekv`-trained ATTUNER checkpoint to write offline artifact KV without retraining would degrade accuracy via cascaded layer-to-layer K/V drift. Probing our `L16–33` checkpoint on MuSiQue-100 and BigCodeBench-50 revealed a pleasant surprise: because layers `0–16` remain bit-identical to the base model and upper-layer drift stays tightly bounded—Key cosine similarity remains `0.995–0.999` across 49.7K BigCodeBench tokens—**self-written KV actually achieves slightly lower KL against Full than frozen base KV on both datasets** (`0.1628` vs. `0.1653` on MuSiQue; `0.1002` vs. `0.1014` on BigCodeBench), while running ordinary non-PIC Full attention on the merged weights shows **zero degradation** (`62.9` vs. `63.0` F1 on MuSiQue; `48%` vs. `46%` on BigCodeBench). Furthermore, in a controlled from-scratch ablation comparing `basekv`, stop-grad on-policy, and end-to-end differentiable artifact KV on `L16–33 q_proj`, all three converged to nearly identical KL and task scores, whereas backpropagating through artifacts cost **+56% peak VRAM** (`18.77 GB` vs. `12.04 GB`) and **+36% training time**.

Follow-up scaling confirmed this boundary clearly. Expanding `L16–33` to `q_proj+k_proj+v_proj` while keeping offline artifact KV strictly frozen on `mixed12k` added virtually zero training VRAM—`30.92 GB` vs. `30.91 GB`—and lifted the 6-dataset vLLM macro average by **+0.98 points** from `64.23%` to **`65.21%`**, slightly edging past Full Attention at `65.15%` with zero regressions across all 6 datasets, while zero-retrain self-written KV on full MuSiQue and BigCodeBench still matched or beat `q_proj` at `58.40` F1 and `41.53%` pass@1. Pushing further to full-depth `L0–35` end-to-end KV rewriting lowered validation KL more sharply, yet expanded offline Value drift to `22.4%` and turned cached KV into a private checkpoint-bound format. Practically, within the lightweight adaptation regime, **offline frozen-base training and on-policy self-KV perform nearly identically**—confirming that the primary PIC bottleneck lies in online reading rather than offline cache encoding, and making frozen-base training with optional online self-population the clean Pareto sweet spot.

### Lessons Learned & Directions Ahead

Stepping back from both the model-adaptation study <a href="#ref-1">[1]</a> and this serving sprint, four lessons and next steps stand out:

1. **Single-request TTFT hides continuous-batching bottlenecks.** Had we stopped after the `9.5×` 8K TTFT plot, we would never have caught that 36-layer Python scatter loops and 2× RAM duplication turned vLLM into a `0.18×` regression on short multi-document queries. End-to-end continuous-batching benchmarks across diverse prompt and output lengths are non-negotiable.
2. **Memory layout is a first-order PCIe DMA primitive.** Never slice a pinned CPU tensor along a non-leading axis before async H2D transfer. Moving from `[L, T, H_kv, 2*D]` to token-first `[T, L, H_kv, 2*D]` cut host RAM in half and eliminated silent synchronous pageable copies in one stroke.
3. **Working with stock engines sharpens connector contracts.** Staying on stock vLLM V1 and SGLang 1.0 made cross-engine parity (`0.02%`) and KV store sharing effortless, while surfacing subtle production edge cases—chunked-prefill save completion, preemption block-table resets, eviction re-matching, and GQA Q-only LoRA normalization—that every serious KV connector must handle cleanly.
4. **Four promising directions ahead:**
   - **Reshaping Prefill-Decode Disaggregation into a 3-Tier Stack:** Modern disaggregated serving systems like **DistServe** <a href="#ref-12">[12]</a> and **Mooncake** <a href="#ref-13">[13]</a> split clusters into dedicated Prefill and Decode pools so heavy prefill does not stall decode. In agent and RAG workloads with 10:1 to 20:1 prompt-to-output ratios, however, the online Prefill pool still consumes most of the cluster's compute whenever document combinations change. Combining P/D disaggregation with **0%-recompute ATTUNER** unlocks a cleaner **3-tier architecture**: an asynchronous *Cold-P pool* running unmodified base weights builds immutable content-addressed KV blobs once into a *Shared KV Fabric* such as Mooncake or LMCache <a href="#ref-9">[9]</a>, while a *Hot-D pool* running Merged ATTUNER lets cache-hit requests **bypass the online Prefill pool entirely**—fetching base KV over RDMA or NIXL into our same Triton scatter kernel, running only 20–100 query tokens, and entering decode with zero interference. Unlike 10%–20% recompute methods whose online repair either disrupts D-node decode latency or forces an extra P-node hop, ATTUNER's frozen-KV, online-Q-only design maps natively onto heterogeneous P/D weight decoupling and can shrink the P:D GPU ratio dramatically.
   - **Composing Single-Node Execution with Cluster PIC Schedulers:** Pairing `attuner.serving` and our Triton data plane with cluster-level PIC controllers like Nebula <a href="#ref-8">[8]</a> to jointly optimize cache-aware routing, PC/PIC capacity partitioning, and 0%-recompute execution.
   - **Tensor-Parallel `TP > 1` & Quantized Artifact KV Reuse:** Extending `ArtifactKVStore` and our Triton scatter kernels to shard KV heads cleanly across TP ranks, and quantizing stored artifact KV to `FP8` or `INT4` to cut host RAM and PCIe/RDMA transfer time by another 2×–4×—where query-side ATTUNER adaptation can naturally absorb quantization drift without recomputing cached KV.
   - **Multi-Tenant Agent Skill & Memory Libraries:** As agent platforms accumulate thousands of reusable skills and long-term memories, pairing frozen base-model KV banks with lightweight shared or domain-specific query adapters enables near-instant context composition across tenants.

## References

<ol class="blog-refs">
  <li id="ref-1"><strong>ATTUNER:</strong> X. Chen, J. Dong, C. Ke, C. T. Leong, H. Sun, K. Chen, S. An, R. Qiao, X. Sun, W. Li, and X. Shen. <em>ATTUNER: Recomputation-Free Agentic Context KV Reuse</em>. <a href="https://arxiv.org/abs/2609.36722" target="_blank" rel="noopener noreferrer">arXiv:2609.36722</a>, 2026.</li>
  <li id="ref-2"><strong>vLLM / PagedAttention:</strong> W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang, and I. Stoica. <em>Efficient Memory Management for Large Language Model Serving with PagedAttention</em>. SOSP 2023, <a href="https://arxiv.org/abs/2309.06180" target="_blank" rel="noopener noreferrer">arXiv:2309.06180</a>.</li>
  <li id="ref-3"><strong>SGLang / RadixAttention:</strong> L. Zheng, L. Yin, Z. Xie, C. Sun, J. Huang, C. H. Yu, S. Cao, C. Kozyrakis, I. Stoica, J. E. Gonzalez, C. Barrett, and Y. Sheng. <em>SGLang: Efficient Execution of Structured Language Model Programs</em>. NeurIPS 2024, <a href="https://arxiv.org/abs/2312.07104" target="_blank" rel="noopener noreferrer">arXiv:2312.07104</a>.</li>
  <li id="ref-4"><strong>CacheBlend:</strong> J. Yao, H. Li, Y. Liu, S. Ray, Y. Cheng, Q. Zhang, K. Du, S. Lu, and J. Jiang. <em>CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion</em>. EuroSys 2025, <a href="https://arxiv.org/abs/2405.16444" target="_blank" rel="noopener noreferrer">arXiv:2405.16444</a>.</li>
  <li id="ref-5"><strong>EPIC:</strong> J. Hu, W. Huang, H. Wang, W. Wang, T. Hu, Q. Zhang, H. Feng, X. Chen, Y. Shan, and T. Xie. <em>EPIC: Efficient Position-Independent Context Caching for Serving Large Language Models</em>. ICML 2025, <a href="https://arxiv.org/abs/2410.15332" target="_blank" rel="noopener noreferrer">arXiv:2410.15332</a>.</li>
  <li id="ref-6"><strong>APE:</strong> X. Yang, T. Chen, and B. Chen. <em>APE: Faster and Longer Context-Augmented Generation via Adaptive Parallel Encoding</em>. ICLR 2025, <a href="https://arxiv.org/abs/2502.05431" target="_blank" rel="noopener noreferrer">arXiv:2502.05431</a>.</li>
  <li id="ref-7"><strong>KVLink:</strong> J. Yang, B. Li, X. Chen, et al. <em>KVLink: Accelerating Large Language Models via Efficient KV Cache Reuse</em>. NeurIPS 2025, <a href="https://arxiv.org/abs/2502.16002" target="_blank" rel="noopener noreferrer">arXiv:2502.16002</a>.</li>
  <li id="ref-8"><strong>Nebula:</strong> <em>Nebula: Enabling Position-Independent Caching as a First-Class Citizen in Distributed LLM Serving</em>. <a href="https://arxiv.org/abs/2611.09474" target="_blank" rel="noopener noreferrer">arXiv:2611.09474</a>, 2026.</li>
  <li id="ref-9"><strong>LMCache:</strong> Y. Cheng, J. Yao, K. Du, et al. <em>LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference</em>. <a href="https://github.com/LMCache/LMCache" target="_blank" rel="noopener noreferrer">github.com/LMCache/LMCache</a>, 2024–2025.</li>
  <li id="ref-10"><strong>Triton:</strong> P. Tillet, H. T. Kung, and D. Cox. <em>Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations</em>. MAPL 2019.</li>
  <li id="ref-11"><strong>LoRA:</strong> E. J. Hu, Y. Shen, P. Wallis, Z. Allen-Zhu, Y. Li, S. Wang, L. Wang, and W. Chen. <em>LoRA: Low-Rank Adaptation of Large Language Models</em>. ICLR 2022, <a href="https://arxiv.org/abs/2106.09685" target="_blank" rel="noopener noreferrer">arXiv:2106.09685</a>.</li>
  <li id="ref-12"><strong>DistServe:</strong> Y. Zhong, S. Liu, J. Chen, J. Hu, Y. Zhu, X. Liu, X. Jin, and H. Zhang. <em>DistServe: Disaggregating Prefill and Decoding for Goodput-Optimized Large Language Model Serving</em>. OSDI 2024, <a href="https://arxiv.org/abs/2401.09670" target="_blank" rel="noopener noreferrer">arXiv:2401.09670</a>.</li>
  <li id="ref-13"><strong>Mooncake:</strong> R. Qin, Z. Li, W. He, M. Zhang, Y. Wu, W. Zheng, and X. Xu. <em>Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving</em>. FAST 2025, <a href="https://arxiv.org/abs/2407.00079" target="_blank" rel="noopener noreferrer">arXiv:2407.00079</a>.</li>
</ol>

</div>

<!-- ======================================================================= -->
<!-- SIMPLIFIED CHINESE VERSION (OPTIONAL TOGGLE)                            -->
<!-- ======================================================================= -->
<div class="lang-pane" data-lang="zh" hidden markdown="1">

<div class="blog-callout" markdown="1">
<strong>核心摘要：</strong>我们将零重算的位置无关 KV 复用方案 <strong>ATTUNER</strong> <a href="#ref-zh-1">[1]</a> 直接接入官方原版 <strong>vLLM 0.34</strong> <a href="#ref-zh-2">[2]</a> 与 <strong>SGLang 1.0</strong> <a href="#ref-zh-3">[3]</a>，双引擎共享同一套引擎无关的 <code>ArtifactKVStore</code>。在 <code>Qwen3-4B</code> 上，单请求 8K TTFT 在 vLLM 上提速 <strong>9.47×</strong>，在 SGLang 上提速 <strong>9.49×</strong>、热 L1 命中更达 <strong>29.01×</strong>，且解码零额外开销；6 个官方论文测试集共 5,914 条样本的双引擎宏平均精度仅差 <strong>0.02%</strong>。但真正拉到高并发连续批处理时，首版原型却出现惊人反转：<strong>vLLM PIC 在全部 6 个数据集上都慢于 Full Attention</strong>，MuSiQue 甚至跌至 <code>0.18×</code>。解决三大系统瓶颈——<strong>单核融合 Triton KV Scatter</strong>、<strong>半内存 Token-First 锁页 DMA</strong> 与 <strong>L1 GPU 前缀缓存 + L2 PIC 协同</strong>——后，双引擎在同卡全量 6 集上实现 <strong>6 个数据集 × 双引擎全面反超</strong>，L4 总耗时分别加速 <strong>1.67×</strong> 与 <strong>1.68×</strong>，BigCodeBench 最高达 <strong>2.39×</strong>。
</div>

## 一、为什么 PIC 需要同时补齐“0% 重算精度层”与“单机生产执行面”？

在 RAG、多技能代码生成（如 BigCodeBench）与长期记忆对话中，每次请求的 Prompt 往往由若干可复用的上下文片段——文档、工具说明、技能或记忆——按动态组合与顺序拼装而成。传统前缀缓存，如 vLLM Automatic Prefix Caching <a href="#ref-zh-2">[2]</a> 与 SGLang RadixAttention <a href="#ref-zh-3">[3]</a>，严格要求**连续相同的前缀**；只要文档顺序互换，或前方插入新的系统指令，前缀缓存就会全线失效。

**位置无关缓存（PIC）** 允许每段上下文从局部位置 `0` 离线预计算一次 KV 缓存，在线按需任意拼接复用。近期分布式系统工作如 **Nebula** <a href="#ref-zh-8">[8]</a> 已在集群控制面将 PIC 提升为与前缀缓存并列的一等公民，通过乐观记账、Ghost-Hit 容量配比与统一 prefill 耗时模型解决多机路由。

但在**单节点生产引擎执行面**与**模型质量层**，把 PIC 真正推进线上 vLLM 或 SGLang 仍有两座硬骨头要翻：

1. **质量退化与在线重算的矛盾。** 裸 PIC 切断了跨段因果注意力，在多跳推理 MuSiQue、复杂数学 CHAMP 与代码生成 BigCodeBench 上显著掉点。推理期修补方案如 **CacheBlend** <a href="#ref-zh-4">[4]</a> 与 **EPIC** <a href="#ref-zh-5">[5]</a> 需在线重算 10%–20% 的 token；缓存侧方案如 **APE** <a href="#ref-zh-6">[6]</a> 与 **KVLink** <a href="#ref-zh-7">[7]</a> 则会改动注意力或重写缓存表征。**ATTUNER** <a href="#ref-zh-1">[1]</a> 仅对在线查询投影 `q_proj` 训练轻量的 LoRA <a href="#ref-zh-11">[11]</a>，配置为 `rank=8, alpha=16`，而离线 Artifact KV **100% 保持原底座模型冻结**。正因离线缓存不变且 **0% 重算**，同一份 KV 库既能服务零解码开销的 **Merged HF 合并权重**，也能服务 **单引擎动态 PEFT LoRA**。
2. **单请求 TTFT 快不等于高并发端到端吞吐快。** 研究脚本里的 `9.5×` 单请求 TTFT 加速并不会自动转化为 vLLM 或 SGLang 连续批处理下的全量提速——主机内存布局、锁页张量连续性与 Python 核启动风暴，完全可能把省下来的 prefill 时间全部吃掉。

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/architecture-stack.svg" alt="三层架构：集群控制面、原版单节点双引擎数据面与 0% 重算模型层" data-zoomable />
  <figcaption><strong>图 1. 三层解耦架构。</strong>我们的单节点双引擎数据面 <code>attuner.serving</code> 与 0% 重算模型层 ATTUNER <a href="#ref-zh-1">[1]</a> 位于底层，可与多机集群 PIC 调度控制面如 Nebula <a href="#ref-zh-8">[8]</a> 及分层 KV 存储如 LMCache <a href="#ref-zh-9">[9]</a> 正交叠加；<code>ArtifactKVStore</code> 中的底座 KV 在原版 vLLM 与原版 SGLang 之间 100% 无损互通。</figcaption>
</figure>

## 二、直接对接原版 vLLM 与 SGLang：无需维护魔改分支

由于 ATTUNER 在线只改 `q_proj`，不碰 Attention 算子、RoPE 或离线 KV，我们可以直接跑在**官方原版 vLLM 与 SGLang** 之上，无需维护魔改引擎分支，完整保留官方的 FlashInfer、PagedAttention、RadixAttention 与 CUDA Graphs。

- **原版 vLLM >= 0.34** 提供了官方插件接口 `KVConnectorBase_V1`，包含 `get_num_new_matched_tokens`、`update_state_after_alloc`、`build_connector_meta` 与 `start_load_kv` 四个阶段，我们的 `AttunerPICConnector` 直接实现该契约。
- **原版 SGLang >= 1.0** 在 `kv_cache_builder.build_kv_cache` 中构建 `UnifiedRadixCache`，我们通过轻量的 `sitecustomize.py` 运行时 Hook 挂载 `AttunerPICRadixCache`。

在将 SGLang 1.0 真正跑通 GQA 模型 `Qwen3-4B`——32 个 Q 头配 8 个 KV 头——时，我们遇到了两个文档里没写、但一跑必炸的底层细节：

1. **Q-only LoRA 触发 SGLang 1.0 `KeyError: v_proj.lora_A.weight`。** 官方 `LoRAAdapter.normalize_qkv_proj` 假设只要存在 `q_proj` 就必然存在 `v_proj`，并在缺 `k_proj` 时用 `zeros_like(weights[v_name])` 补零；而 ATTUNER 只训练 `q_proj`。我们的 Hook 读取 `self.base_hf_config` 并按精确 GQA 比例 `kv_dim = q_out * num_kv_heads // num_q_heads` 合成零 `v_proj`，让同一份导出的 PEFT 目录在 HF、vLLM、SGLang 三端直接通用。
2. **`UnifiedRadixCache` 使用 `__slots__` 且内部自动释放重叠槽位。** SGLang 1.0 的 `UnifiedRadixCache` 不允许动态修改 `__class__`，且 `insert()` 内部已由 `tree_core._apply_cache_actions` 释放与已有前缀重叠的槽位。我们改用 `weakref.finalize` 自动清理的实例状态表，并通过 `hasattr(cache, "tree_core")` 防止重复 `free()` 触发 `StateCheckError`。

## 三、反转现场：8K 单请求快了 9.5×，为何高并发全量批处理最初反而慢到 0.18×？

在 NVIDIA L4 24GB 上测试 `Qwen3-4B` Merged 的单请求长上下文扩展时，热 L2 锁页 RAM 的曲线非常漂亮：

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/l4-8k-scaling.svg" alt="NVIDIA L4 24GB 上 512 到 8192 token 单请求 TTFT 扩展曲线" data-zoomable />
  <figcaption><strong>图 2. NVIDIA L4 24GB 上的单请求 TTFT 扩展曲线，模型为 <code>Qwen3-4B</code> Merged，在线问题 24 token。</strong>8K 长度下，Full 预填充在 vLLM 上涨至 <code>1674.4 ms</code>、在 SGLang 上涨至 <code>1631.1 ms</code>，而 PIC + ATTUNER 热 L2 仅需 <code>176.8 ms</code>（<strong>9.47×</strong>）与 <code>171.9 ms</code>（<strong>9.49×</strong>），单请求净省约 1.50 秒且解码 TPOT 保持 <code>37.6–38.0 ms/tok</code> 零额外开销；SGLang 热 L1 GPU 命中更低至 <strong>56.2 ms</strong>，提速 <strong>29.01×</strong>。</figcaption>
</figure>

**然而，当我们把全部 6 个官方论文测试集——共 5,914 条样本——放上 NVIDIA A100-40GB 跑连续批处理 `bs=0` 时，出现了极富启发性的反差：**

- **质量完全达标。** 双引擎 5,914 条宏平均仅差 **0.02%**，分别为 vLLM `64.23%` 与 SGLang `64.21%`；BigCodeBench 两端精确一致，均为 `274/667` 即 `41.08%`；MuSiQue 相比裸 PIC 恢复 **+9.1 至 +9.8 F1**。
- **吞吐却在 vLLM 上严重倒挂。** SGLang 在 5 个数据集上已快于 Full，其中 BigCodeBench 达 `2.15×`，但 **vLLM PIC 在全部 6 个数据集上都慢于 Full**——BigCodeBench 落到 `350.0 s` 对比 Full 的 `326.7 s`，仅 `0.93×`；MuSiQue 更是暴跌至 `437.8 s` 对比 `77.1 s`，只剩 **`0.18×`**。SGLang 在 MuSiQue 上同样慢于 Full，为 `181.1 s` 对比 `82.8 s`。

### 深度剖析出的三大系统级真凶

1. **真凶 #1 — Python 36 层循环 `scatter` 的核启动风暴。** 旧版对每段 span 在 Python 里 `for layer_idx in range(36)` 逐层散射写入，vLLM 每段 36 次、SGLang 更是 72 次 `index_copy_`。在 8K 单请求里 2 ms Python 调度微不足道，但在 MuSiQue 共 2,417 条短多文档请求、约 7,250 个 span 的高并发批处理里，累计触发了 **26 万至 52 万次**细碎同步显存写核，直接堵死 worker 线程。
2. **真凶 #2 — 2× 主机内存冗余与非连续锁页切片陷阱。** 同时缓存 raw `[L, 2, T, H_kv, D]` 与 packed `[L, T, H_kv, 2*D]` 两份拷贝使主机内存翻倍，MuSiQue 分片迅速撞上 32 GB 上限，触发反复磁盘 `torch.load` 与 `pin_memory()` 抖动。更隐蔽的是：**对层优先 `[L, T, H_kv, 2*D]` 锁页张量沿 token 维 `dim=1` 切片会立刻破坏连续性。** PyTorch 对非连续锁页 CPU 张量调用 `.to("cuda", non_blocking=True)` 时，会悄悄在 CPU 新分配一份**非锁页** `.contiguous()` 拷贝，退化为**同步可分页 H2D 传输**。
3. **真凶 #3 — vLLM 侧关闭了 L1 GPU 前缀缓存。** SGLang 靠 `UnifiedRadixCache` 吃到了高频共享前缀的 0 ms 零拷贝命中，而旧版 vLLM 传了 `enable_prefix_caching=False`，每条请求都硬走一遍 L2 PCIe DMA。

## 四、三刀系统级优化与 A100 逐项消融

### 第一刀：单核融合 Triton KV Scatter
在 `triton_kv_kernels.py` <a href="#ref-zh-10">[10]</a> 中，`VLLMScatterPlan` 适配 vLLM 4D `b_h_n_2d` 布局，`SGLangScatterPlan` 适配 SGLang 分离 `k_buffer / v_buffer`，二者均将各层显存基址表常驻 GPU，以 `grid=(T, L)` 在**单个 Triton 内核**内完成全部 36 层 × 8 KV Heads 的散射写入。所有长度均与 PyTorch 参考实现通过 `torch.equal` 做到 **100% 逐比特一致**，并内置全层指针、stride 与 dtype 校验及无 Triton 自动回退。

### 第二刀：半内存 Token-First 锁页 DMA 与 GPU 侧零拷贝切片
在 `kv_store.py` 中，`pack_mode="packed"` 丢弃冗余 raw 拷贝，**立省 50% 主机内存**，并将锁页布局重排为 **Token-First `[T, L, H_kv, 2*D]`**。因为 token 在最外维，任意 `[lo:hi]` 切片无论来自 L1 前缀跳过还是块对齐截断，均 **100% 保持连续且锁页**，彻底消除隐式 CPU 拷贝。在 SGLang 的分离 `[L, 2, T, H_kv, D]` 布局上，我们曾实测抓到 CPU 侧跨 span 切片导致 BigCodeBench 从 `140.2 s` 退化到 `187.2 s`；改为先整块连续 pinned DMA 到 GPU、再在 **GPU 侧零拷贝切片** `gpu_full[:, :, local_lo:local_hi]` 后散射，既保住了满速异步 DMA，又严格保护共享的 `[0, start_token)` 前缀槽位。

### 第三刀：vLLM L1 GPU 前缀缓存 + L2 PIC 协同
在 `AttunerPICConnector` 中默认开启 `enable_prefix_caching=True`，按 `start_token = num_computed_tokens` 跳过已命中的 L1 前缀块，并在 `start_load_kv` 中将同批次多请求的块索引合并为单次 GPU 索引构建。

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/triton-and-ablation.svg" alt="左图：A100 Triton Scatter 微基准；右图：BigCodeBench 逐项消融耗时瀑布图" data-zoomable />
  <figcaption><strong>图 3. NVIDIA A100-SXM4-40GB 微基准与逐项消融。</strong><em>左图：</em>融合 Triton Scatter 将散射耗时降低 <strong>5.15×–3.35×</strong>（vLLM）与 <strong>7.73×–2.05×</strong>（SGLang），8K 下实测带宽达 <strong>~1.29 TB/s HBM2</strong> 且逐比特一致。<em>右图：</em>在 667 条完整 BigCodeBench 上，仅开 Triton 与半内存 Token-First（关闭 L1）就把 vLLM PIC 从 <code>350.0 s</code> 拉回 <code>260.7 s</code>，已反超 Full <strong>1.25×</strong>；再叠加 L1 前缀协同降至 <strong>160.5 s</strong>，反超 Full <strong>2.04×</strong>、较旧版提速 <strong>2.18×</strong>。全内存驻留的 MuSiQue Shard 0 共 805 条降至 <strong>13.81 s</strong>，较旧版均片快约 <code>10.6×</code>。</figcaption>
</figure>

## 五、全量 6 个官方测试集最终成绩单

在同一张 NVIDIA L4 24GB 上重跑全部 6 个官方测试集——共 5,914 条样本，`bs=0` 连续批处理，100% 驻留主机内存——双引擎从最初的倒挂彻底逆转为 **6 个数据集在 vLLM 与 SGLang 上全面正提速**：

<figure class="blog-figure">
  <img src="/assets/img/blog/attuner-serving/l4-6dataset-throughput.svg" alt="NVIDIA L4 24GB 上 6 数据集连续批处理端到端吞吐加速比，双引擎全面胜出" data-zoomable />
  <figcaption><strong>图 4. NVIDIA L4 24GB 全量 6 数据集连续批处理端到端吞吐加速，共 5,914 条样本。</strong>双引擎在全部 6 个数据集上均快于 Full Attention，总耗时 vLLM 从 <code>5952.5 s</code> 降至 <code>3570.8 s</code>，加速 <strong>1.67×</strong>；SGLang 从 <code>6328.1 s</code> 降至 <code>3770.9 s</code>，加速 <strong>1.68×</strong>。即便在 TheoremQA 与 MedCalc-Bench 上 PIC+ATTUNER 多生成了 8%–12% 的解码 token，依然实现净端到端提速。</figcaption>
</figure>

### 为什么只加速 Prefill 的 PIC，能在端到端吞吐上带来最高 2.39× 加速？

很多读者会有一个很自然的疑问：*PIC 只加速 TTFT，为什么端到端总耗时还能降 1.67× 到 2.39×？* 在单请求 `bs=1` 下，Decode 受限于显存带宽，常常占掉 85%–90% 的总时间，Prefill 加速确实会被稀释；但进入**高并发连续批处理**后，物理格局彻底反转：

1. **批处理能把 Decode 压扁十几倍，却压不扁 Prefill 的刚性算力。** Decode 阶段把 32–64 条请求拼成一个 batch，读一遍模型权重就能同时吐出几十个 token，单位 token 耗时骤降；而 Prefill 是计算密集型，每个 prompt token 都要老实做完完整矩阵乘。以 BigCodeBench 为例，667 条样本总计 **335 万个 prompt token**，而输出仅 **17 万个 token**，比例高达 20:1。高并发下，Prefill 从单请求时的 ~10% 小头反客为主，占到总耗时的 **55%–60%**；缓存 96.9% 的 prompt token 后，即便 `vLLM PIC+ATTUNER` 多生成了 5.3% 的输出，总耗时依然直接腰斩。
2. **L1 共享 KV 块放大并发 Decode 批次，并消除 Prefill 抢占抖动。** 并发请求共享同一份 skill 前缀时，L1 GPU 前缀缓存让它们物理复用同一批显存块，显存里能同时塞进更大的 Decode batch，且不再被长 Chunked Prefill 反复打断。图 3 在 A100 BigCodeBench 上已清晰拆出两部分收益：关 L1 纯砍 Prefill 算力达 **1.25×**，叠加 L1 共享块后升至 **2.04×**。
3. **输出长度差异只是次要因素。** MuSiQue 与 CHAMP 上略短的输出顺带贡献了约 13% 的时间缩减，而 MedCalc-Bench 与 TheoremQA 上 PIC+ATTUNER 明明**多吐了 10%–12.5% 的 token**，依然净提速 **1.25×–1.49×**。

### 双引擎跨全量官方质量精度对齐（NVIDIA A100-40GB）

<div class="blog-table-wrap">
<table class="blog-table">
  <thead>
    <tr>
      <th>数据集 (n)</th>
      <th>指标</th>
      <th class="num">Full · vLLM / SGLang</th>
      <th class="num">裸 PIC · 0% 重算</th>
      <th class="num">PIC + ATTUNER · vLLM / SGLang</th>
      <th class="num">相对裸 PIC 增益</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>MuSiQue</strong> (2,417)</td><td>F1</td><td class="num">61.4 / 61.0</td><td class="num">49.3 / 48.7</td><td class="num"><strong>58.4 / 58.5</strong> · 47.0 EM</td><td class="num win">+9.1 / +9.8</td></tr>
    <tr><td><strong>BigCodeBench</strong> (667)</td><td>pass@1</td><td class="num">44.23 / 44.53</td><td class="num">39.28 / 39.43</td><td class="num"><strong>41.08 / 41.08</strong> · 274/667</td><td class="num win">+1.80 / +1.65</td></tr>
    <tr><td><strong>CHAMP</strong> (223)</td><td>Acc</td><td class="num">69.51 / 65.92</td><td class="num">62.33 / 62.33</td><td class="num"><strong>67.26 / 66.82</strong></td><td class="num win">+4.93 / +4.48</td></tr>
    <tr><td><strong>MedCalc-Bench</strong> (1,100)</td><td>Acc</td><td class="num">58.36 / 59.09</td><td class="num">69.27 / 68.45</td><td class="num"><strong>66.18 / 66.82</strong></td><td class="num">超 Full +7.7–7.8</td></tr>
    <tr><td><strong>LogicBench</strong> (760)</td><td>Acc</td><td class="num">86.05 / 84.87</td><td class="num">86.32 / 85.26</td><td class="num"><strong>85.26 / 85.13</strong></td><td class="num">与 Full 持平</td></tr>
    <tr><td><strong>TheoremQA</strong> (747)</td><td>Acc</td><td class="num">71.35 / 70.95</td><td class="num">69.48 / 67.47</td><td class="num"><strong>67.20 / 66.93</strong></td><td class="num">-2.28 / -0.54</td></tr>
    <tr><td><strong>6 集宏平均</strong></td><td><strong>Avg</strong></td><td class="num"><strong>65.15 / 64.39</strong></td><td class="num"><strong>62.66 / 61.94</strong></td><td class="num"><strong>64.23 / 64.21</strong></td><td class="num win">跨引擎差 0.02%</td></tr>
  </tbody>
</table>
</div>

<div class="blog-callout blog-callout-warn" markdown="1">
<strong>评测口径与工程边界说明：</strong>第一，图 4 中的 <code>Full</code> 关闭了 L1 前缀缓存以对齐论文完整重算基线，而 <code>PIC+ATTUNER</code> 开启了 L1+L2 协同；图 3 已将关 L1 时的纯 L2 收益 <code>1.25×</code> 与 L1+L2 总收益 <code>2.04×</code> 清晰拆开。第二，为了在不拆分多轮调度的前提下向原版引擎注入单段连续前缀，多文档间的极短分隔符——通常仅 1–4 token——采用独立缓存，且 vLLM 按 <code>block_size=16</code> 对齐、尾部最多重算 15 token，而 SGLang 在 <code>page_size=1</code> 下无尾部重算。第三，在 L4 单引擎动态 PEFT LoRA 场景下，SGLang SGMV 核仅增加 <code>+0.4 ms/tok</code>，8K E2E-32 达 <code>2.06×</code>、距 Merged 仅差 1.1%；而 vLLM 默认未调优 Punica 核增加 <code>+2.5 ms/tok</code>，因此单引擎兼顾冷建库与在线 LoRA 服务时 SGLang 尤为亮眼。
</div>

## 六、工程洞察与未来展望

### 架构权衡：底座冻结建库 + 在线改 Q，还是全链路统一权重？

在我们的部署链路中，所有可复用的离线 Artifact KV 均由**未加 LoRA 的原版底座模型**预计算，而在线拼装后的问题后缀与解码输出则由带 **ATTUNER `q_proj` LoRA** 的模型完成——线上既可合并权重以做到零解码开销，也可动态挂载 PEFT LoRA。这里自然会引出一个架构问题：*如果建库和推理全链路都直接用同一个带 LoRA 的模型来算，类似 on-policy 的统一权重设计，会不会更优雅？*

两种设计其实代表了不同维度上的取舍：

- **统一权重（类 on-policy）胜在工程极简与在线自举。** 全链路只维护一份权重，彻底消除底座与合并权重的异构区分及双命名空间；更重要的是在线遇到未缓存的新文档时，推理节点算完就能直接写回共享池，无需再交给独立的底座权重冷建库节点。
- **底座冻结建库 + 在线改 Q 胜在 KV 资产解耦与零重刷升级。** 在真实生产环境中，共享知识库沉淀在 Mooncake 或 LMCache 里的离线 KV 往往高达数十 TB。保持 Artifact KV 为**底座原生标准格式**，意味着同一份缓存池可以同时服务常规 Full 或前缀缓存请求、以及多个不同领域的 ATTUNER 适配器；即便将 ATTUNER 从 v1 重训升级到 v2，底层海量 KV 也**一比特都无需重算**。
- **可控实测给出的意外答案。** 我们最初直觉认为，拿基于底座 KV 训好的 ATTUNER 直接写离线缓存会因层间级联漂移而明显掉点。但我们在 MuSiQue-100 与 BigCodeBench-50 上实测生产版 `L16–33` 权重后发现了相反的现象：由于前 16 层与底座逐比特一致，且高层偏移高度受控——BigCodeBench 49.7K token 上 Key 余弦相似度仍保持 `0.995–0.999`——**零重训单权重自写自读在双数据集上的 Teacher-Forced KL 反而略低于底座建库**（MuSiQue `0.1628` 对比 `0.1653`，BigCodeBench `0.1002` 对比 `0.1014`），且直接拿合并权重跑常规非 PIC Full 注意力**零退化**（MuSiQue `62.9` 对比 `63.0`，BigCodeBench `48%` 对比 `46%`）。进一步的从零可控消融也表明，在 `L16–33 q_proj` 设定下，底座冻结、stop-grad on-policy 与梯度穿文档三种训练最终收敛到几乎一致的 KL 与任务分数，但梯度穿文档会带来 **+56% 峰值显存**（`18.77 GB` 对比 `12.04 GB`）和 **+36% 训练耗时**。

进一步的全量实验也印证了这一边界：保持离线 Artifact KV 底座冻结不变，仅将 `L16–33` 在线适配扩展为 `q_proj+k_proj+v_proj` 并在全量 `mixed12k` 上同配置训练，峰值显存几乎零增加——`30.92 GB` 对比 `30.91 GB`——即将 6 集官方 vLLM 宏平均再推高 **+0.98 个点**，从 `64.23%` 升至 **`65.21%`**、零退化小幅反超 Full Attention 的 `65.15%`，且全量 MuSiQue 与 BigCodeBench 上的零重训自写 KV 仍持平或优于原版 `q_proj`。若继续放开全 36 层 `L0–35` 端到端重写 KV，虽然验证 KL 下探更深，但离线 Value 偏移拉大至 `22.4%`，缓存随之变为绑定版本的私有格式。归根结底，在轻量适配区间内，**离线底座冻结训读与 on-policy 自写自读效果基本持平**——这印证了 PIC 的核心瓶颈在“在线读”而非“离线写”，也让“底座冻结训练 + 兼容存量底座池 + 按需原地自回填”成为最干净的帕累托甜点。

### 核心体会与后续方向

回顾从算法论文 <a href="#ref-zh-1">[1]</a> 到双引擎生产级落地的完整闭环，有四点最核心的体会与后续方向：

1. **单请求 TTFT 容易掩盖高并发系统瓶颈。** 如果停留在 8K 单请求 `9.5×` 的漂亮曲线，我们根本不会发现 36 层 Python 循环和 2× 内存冗余在短多文档高并发下会把 vLLM 拖垮到 `0.18×`。覆盖多种 Prompt 与输出长度分布的连续批处理全量压测不可或缺。
2. **张量内存布局是 PCIe 异步 DMA 的一等公民。** 永远不要在异步 H2D 之前沿非最外维切片锁页 CPU 张量。将 `[L, T, H_kv, 2*D]` 转为 Token-First `[T, L, H_kv, 2*D]`，一次性同时解决了内存翻倍与隐式同步拷贝两个难题。
3. **贴合原版引擎开发会倒逼出更扎实的连接器契约。** 坚持不魔改引擎源码让我们轻松拿到 `0.02%` 的跨引擎精度一致与 KV 互通，也暴露了分块 prefill 保存完成判定、抢占换块重置、驱逐重试重匹配、GQA Q-only LoRA 归一化等生产级连接器必须严守的边界。
4. **未来四个值得深挖的方向：**
   - **与 P/D 分离联动，演进为“冷建库–共享 KV 池–热解码”三层解耦架构**：现代 P/D 分离系统如 **DistServe** <a href="#ref-zh-12">[12]</a> 与 **Mooncake** <a href="#ref-zh-13">[13]</a> 将集群拆成独立的 Prefill 与 Decode 池以消除相互干扰，但在输入输出比 10:1–20:1 的智能体与 RAG 场景中，一旦文档组合变化，在线 P 池仍消耗掉绝大部分算力。将 P/D 分离与 **0% 重算的 ATTUNER** 结合，可自然演进为更高效的三层架构：异步 *Cold-P 池* 运行原版底座权重，只算一次新知识块并写入 *共享不可变 KV 池* 如 Mooncake 或 LMCache <a href="#ref-zh-9">[9]</a>；在线 *Hot-D 池* 运行 Merged ATTUNER，热请求直接**绕过在线 P 节点**，经 RDMA / NIXL 拉取底座 KV 并通过同一套 Triton Scatter 写入显存，顺手算完 20–100 个问题 token 即进入 Decode。相比需在线重算 10%–20% token 的方法——放 D 节点会打断 Decode 延迟、放 P 节点又多一跳调度——ATTUNER 的“底座冻结 + 在线改 Q”天然契合异构 P/D 权重解耦，有望把集群 P : D 算力比大幅压缩。
   - **单机执行面与分布式集群 PIC 调度面打通**：将 `attuner.serving` 与 Triton 执行面接入集群级 PIC 控制器如 Nebula <a href="#ref-zh-8">[8]</a>，协同优化多机缓存感知路由、PC/PIC 容量配比与 0% 重算执行。
   - **张量并行 `TP > 1` 与量化离线 KV 复用**：将 `ArtifactKVStore` 与 Triton Scatter 扩展至按 KV Head 切分的 TP 分片，并将离线 KV 量化到 `FP8` 或 `INT4` 以再压缩 2×–4× 主机内存与 PCIe/RDMA 传输耗时——而 ATTUNER 本质是在学在线查询如何读取冻结缓存，天然适合用查询侧适配同步吸收 KV 量化误差。
   - **多租户大规模智能体技能与记忆库**：当 Agent 平台沉淀成千上万条共享技能与长期记忆时，底座冻结的公共 KV 银行叠加轻量的共享或分领域查询适配器，有望实现跨租户的毫秒级上下文拼装。

## 参考文献

<ol class="blog-refs">
  <li id="ref-zh-1"><strong>ATTUNER：</strong>X. Chen, J. Dong, C. Ke, C. T. Leong, H. Sun, K. Chen, S. An, R. Qiao, X. Sun, W. Li, and X. Shen. <em>ATTUNER: Recomputation-Free Agentic Context KV Reuse</em>. <a href="https://arxiv.org/abs/2609.36722" target="_blank" rel="noopener noreferrer">arXiv:2609.36722</a>, 2026.</li>
  <li id="ref-zh-2"><strong>vLLM / PagedAttention：</strong>W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang, and I. Stoica. <em>Efficient Memory Management for Large Language Model Serving with PagedAttention</em>. SOSP 2023, <a href="https://arxiv.org/abs/2309.06180" target="_blank" rel="noopener noreferrer">arXiv:2309.06180</a>.</li>
  <li id="ref-zh-3"><strong>SGLang / RadixAttention：</strong>L. Zheng, L. Yin, Z. Xie, C. Sun, J. Huang, C. H. Yu, S. Cao, C. Kozyrakis, I. Stoica, J. E. Gonzalez, C. Barrett, and Y. Sheng. <em>SGLang: Efficient Execution of Structured Language Model Programs</em>. NeurIPS 2024, <a href="https://arxiv.org/abs/2312.07104" target="_blank" rel="noopener noreferrer">arXiv:2312.07104</a>.</li>
  <li id="ref-zh-4"><strong>CacheBlend：</strong>J. Yao, H. Li, Y. Liu, S. Ray, Y. Cheng, Q. Zhang, K. Du, S. Lu, and J. Jiang. <em>CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion</em>. EuroSys 2025, <a href="https://arxiv.org/abs/2405.16444" target="_blank" rel="noopener noreferrer">arXiv:2405.16444</a>.</li>
  <li id="ref-zh-5"><strong>EPIC：</strong>J. Hu, W. Huang, H. Wang, W. Wang, T. Hu, Q. Zhang, H. Feng, X. Chen, Y. Shan, and T. Xie. <em>EPIC: Efficient Position-Independent Context Caching for Serving Large Language Models</em>. ICML 2025, <a href="https://arxiv.org/abs/2410.15332" target="_blank" rel="noopener noreferrer">arXiv:2410.15332</a>.</li>
  <li id="ref-zh-6"><strong>APE：</strong>X. Yang, T. Chen, and B. Chen. <em>APE: Faster and Longer Context-Augmented Generation via Adaptive Parallel Encoding</em>. ICLR 2025, <a href="https://arxiv.org/abs/2502.05431" target="_blank" rel="noopener noreferrer">arXiv:2502.05431</a>.</li>
  <li id="ref-zh-7"><strong>KVLink：</strong>J. Yang, B. Li, X. Chen, et al. <em>KVLink: Accelerating Large Language Models via Efficient KV Cache Reuse</em>. NeurIPS 2025, <a href="https://arxiv.org/abs/2502.16002" target="_blank" rel="noopener noreferrer">arXiv:2502.16002</a>.</li>
  <li id="ref-zh-8"><strong>Nebula：</strong><em>Nebula: Enabling Position-Independent Caching as a First-Class Citizen in Distributed LLM Serving</em>. <a href="https://arxiv.org/abs/2611.09474" target="_blank" rel="noopener noreferrer">arXiv:2611.09474</a>, 2026.</li>
  <li id="ref-zh-9"><strong>LMCache：</strong>Y. Cheng, J. Yao, K. Du, et al. <em>LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference</em>. <a href="https://github.com/LMCache/LMCache" target="_blank" rel="noopener noreferrer">github.com/LMCache/LMCache</a>, 2024–2025.</li>
  <li id="ref-zh-10"><strong>Triton：</strong>P. Tillet, H. T. Kung, and D. Cox. <em>Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations</em>. MAPL 2019.</li>
  <li id="ref-zh-11"><strong>LoRA：</strong>E. J. Hu, Y. Shen, P. Wallis, Z. Allen-Zhu, Y. Li, S. Wang, L. Wang, and W. Chen. <em>LoRA: Low-Rank Adaptation of Large Language Models</em>. ICLR 2022, <a href="https://arxiv.org/abs/2106.09685" target="_blank" rel="noopener noreferrer">arXiv:2106.09685</a>.</li>
  <li id="ref-zh-12"><strong>DistServe：</strong>Y. Zhong, S. Liu, J. Chen, J. Hu, Y. Zhu, X. Liu, X. Jin, and H. Zhang. <em>DistServe: Disaggregating Prefill and Decoding for Goodput-Optimized Large Language Model Serving</em>. OSDI 2024, <a href="https://arxiv.org/abs/2401.09670" target="_blank" rel="noopener noreferrer">arXiv:2401.09670</a>.</li>
  <li id="ref-zh-13"><strong>Mooncake：</strong>R. Qin, Z. Li, W. He, M. Zhang, Y. Wu, W. Zheng, and X. Xu. <em>Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving</em>. FAST 2025, <a href="https://arxiv.org/abs/2407.00079" target="_blank" rel="noopener noreferrer">arXiv:2407.00079</a>.</li>
</ol>

</div>

<div class="blog-cite-box" id="citation">
  <div class="blog-cite-bar">
    <span>Citation · Blog Post (BibTeX)</span>
    <button type="button" class="blog-cite-btn" data-copy-target="blog-post-bibtex">Copy BibTeX</button>
  </div>
  <pre id="blog-post-bibtex">@misc{chen2026attunerservingblog,
  title        = {Bringing ATTUNER to Stock vLLM and SGLang: Recomputation-Free KV Reuse in Practice},
  author       = {Xinghao Chen},
  year         = {2026},
  month        = {December},
  howpublished = {\url{https://skycxh.github.io/blog/2026/attuner-vllm-sglang-serving/}}
}</pre>
</div>

<div class="blog-cite-box">
  <div class="blog-cite-bar">
    <span>Citation · ATTUNER Paper (BibTeX)</span>
    <button type="button" class="blog-cite-btn" data-copy-target="paper-bibtex">Copy BibTeX</button>
  </div>
  <pre id="paper-bibtex">@misc{chen2026attunerrecomputationfreekvcache,
  title         = {ATTUNER: Recomputation-Free Agentic Context KV Reuse},
  author        = {Xinghao Chen and Junnan Dong and Cai Ke and Chak Tou Leong and Haocheng Sun and Keyu Chen and Siyu An and Ruizhi Qiao and Xing Sun and Wenjie Li and Xiaoyu Shen},
  year          = {2026},
  eprint        = {2609.36722},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2609.36722}
}</pre>
</div>

<script>
  (function () {
    const panes = [...document.querySelectorAll(".lang-pane")];
    const buttons = [...document.querySelectorAll(".blog-lang-btn")];
    const storageKey = "attuner-serving-blog-lang";

    function setLang(lang, persist) {
      const target = lang === "zh" ? "zh" : "en";
      panes.forEach((p) => {
        p.hidden = p.getAttribute("data-lang") !== target;
      });
      buttons.forEach((b) => {
        b.setAttribute("aria-pressed", String(b.getAttribute("data-set-lang") === target));
      });
      if (persist) {
        try {
          localStorage.setItem(storageKey, target);
        } catch (e) {}
        const url = new URL(window.location.href);
        if (target === "zh") url.searchParams.set("lang", "zh");
        else url.searchParams.delete("lang");
        window.history.replaceState({}, "", url.toString());
      }
    }

    buttons.forEach((btn) => {
      btn.addEventListener("click", () => setLang(btn.getAttribute("data-set-lang"), true));
    });

    const params = new URLSearchParams(window.location.search);
    const initial = params.get("lang") || (function () {
      try {
        return localStorage.getItem(storageKey);
      } catch (e) {
        return null;
      }
    })() || "en";
    setLang(initial, false);

    document.querySelectorAll("[data-copy-target]").forEach((copyBtn) => {
      const targetEl = document.getElementById(copyBtn.getAttribute("data-copy-target"));
      if (!targetEl) return;
      copyBtn.addEventListener("click", async () => {
        try {
          await navigator.clipboard.writeText(targetEl.textContent);
          copyBtn.textContent = "Copied ✓";
          setTimeout(() => { copyBtn.textContent = "Copy BibTeX"; }, 2000);
        } catch (e) {
          const r = document.createRange();
          r.selectNodeContents(targetEl);
          const s = window.getSelection();
          s.removeAllRanges();
          s.addRange(r);
          copyBtn.textContent = "Selected";
        }
      });
    });
  })();
</script>
