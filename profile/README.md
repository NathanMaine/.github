<div align="center">

# Nathan Maine

### I run enterprise AI programs. And I build the systems myself.

**Senior Technical Program Manager | AI Platform and Infrastructure | Enterprise Delivery**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nathanmaine)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/Nathan-Maine)
[![NVIDIA Inception](https://img.shields.io/badge/NVIDIA_Inception-76B900?style=flat&logo=nvidia&logoColor=white)](#)
[![Email](https://img.shields.io/badge/Email-nmaine%40gmail.com-red?style=flat&logo=gmail&logoColor=white)](mailto:nmaine@gmail.com)

**$20M+ program portfolio** · **700,000-user identity platform** · **89M records unified into 45.9M profiles** · **13 fine-tuned LLMs** · **code merged into NVIDIA garak** · **three LLMs documented on one DGX Spark**

</div>

> *"Mid-competition, a participant named Nathan Maine built a 30-second GPU benchmark script for Runpod pods and shared it with other competitors. Nobody asked him to. That kind of tooling gets built when the infrastructure is part of your workflow, not just a resource you're renting."*
>
> — **RunPod**, [*OpenAI Parameter Golf: what 1,100 researchers built in six weeks*](https://www.runpod.io/blog/openai-parameter-golf-runpod-challenge)

---

## The Combination

Most program managers manage. Most builders build. The rare thing is one person who has done both at scale, because that person can translate between the boardroom and the terminal without losing anything in either direction.

| I deliver programs | I build systems | I prove it |
|---|---|---|
| $20M+ concurrent multi-cloud portfolio, one of two program leaders across eight workstreams | 13 fine-tuned LLMs across 8 architectures (7B-72B), served fully air-gapped | Adversarial prompts merged into [NVIDIA garak](https://github.com/NVIDIA/garak/pull/1660), shipped in v0.15.0 |
| 700,000-user Okta identity program, Day 1 merger cutover 100% on time, zero unplanned outages | Three LLMs served on one DGX Spark, from an 80B sparse MoE at ~70 tok/s to a vision model at 262K context | CUDA fix merged into an 854-star llama.cpp fork ([TurboQuant #84](https://github.com/TheTom/llama-cpp-turboquant/pull/84)) |
| 89M records across 28 source systems resolved into 45.9M unified profiles at 95.48% match | Policy-as-code LLM gateway with tamper-evident audit trails, 658 tests | Named in RunPod's blog for tooling nobody asked me to build |
| Two 5/5 executive CSAT scores from Fortune 500 clients | Evaluation harness that produced a documented negative result, and shipped it anyway | Benchmarks published to r/LocalLLaMA, Hacker News, and NVIDIA forums |

**Every claim on this page links to something you can check.** The ones that don't fit in a link, ask me about.

---

# Flagship Work

## 1 · Serving LLMs on One DGX Spark

**A complete, reproducible recipe for serving Qwen3-Coder-Next (80B total / 3B active sparse MoE) as an OpenAI-compatible API on a single DGX Spark, with working tool-calling and real multi-user concurrency.**

The decisive details were scattered across NVIDIA forum threads, GitHub issues in three repos, model cards, and a community Docker project: which checkpoint actually performs (a native int4 AutoRound quant, not a GGUF), the one environment variable the int4 kernels need, why driver 590+ matters (CUDA graphs on GB10: 2.8x single-stream speed), and the Secure Boot DKMS trap that hangs installs. This repo puts the working configuration, the reasoning behind every setting, and an honest account of every dead end in one place.

| What you get | Number | What it means |
|---|---|---|
| Solo user | ~70 tok/s | The number that matters if it's just you |
| Each of 16 concurrent users | ~22 tok/s | What a person actually experiences under full load |
| Whole-box aggregate | ~350 tok/s | A capacity measure, not a speed; the repo explains why |

Confirmed by vLLM's server-side accounting, not client timers. 131K context. The repo documents which claims from its own first draft were wrong and got fixed before publishing.

**Update (Aug 2026):** the same box now also serves **Qwen3.6-35B-A3B (NVFP4) at 102.3 tok/s single-stream** — the fastest generation measured on this hardware, and this time under a real harness: llama-benchy, n=3, std 6.5, at a 30,000-token prompt, raw JSON committed to the repo. A different model measured a different way than the ~70 figure above, so treat it as a second data point rather than a head-to-head. The same update documents the finding that mattered more than the speed: `--gpu-memory-utilization` does not bound vLLM's allocation on GB10 unified memory — `--kv-cache-memory` is the flag that binds, and the repo includes the crash that taught us.

**Update (Aug 16, 2026):** the box now runs **Qwen3.8-27B-NVFP4** as its primary model — 262K native context, vision, and tool-calling, on Unsloth's NVFP4 quantization with MTP speculative decoding, served through [MiaAI-Lab's scripts](https://github.com/MiaAI-Lab/Qwen3.8-27B-DGX-Spark-RTX-6000). Three models are now documented in one repo, which is what made the useful result visible: **decode speed on GB10 tracks active parameters per token, not total parameters and not quantization.** The two 3B-active MoE checkpoints run 4-6x faster than this 27B, which has no expert routing, and a different vendor's 27B AWQ build lands in the same class on the same hardware. No serve flag moves it. If you are picking a model for this box, pick on active parameters first.

That section also corrects a number I had already published. I first measured this model at 16.0 tok/s using llama-benchy's `--exact-tg`, which forces output length via `ignore_eos` — it pushes generation past the natural stopping point and appears to depress speculative-decoding acceptance, understating real use by about 45%. The honest figures are 23.3 tok/s at normal context and 17.4 tok/s at a 30,000-token prompt, and all three measurement shapes are published with raw output, including the wrong one, marked do-not-quote. Upstream's own defaults are corrected too: 0.84 utilization with a YaRN-extended 1M window reserved roughly 80 GB of KV cache for a workload measuring 1-4% occupancy and livelocked the machine.

[![GitHub](https://img.shields.io/badge/GitHub-NVIDIA--DGX--Spark--with--vLLM-76B900?style=for-the-badge&logo=github)](https://github.com/NathanMaine/NVIDIA-DGX-Spark-with-vLLM)

## 2 · Qwen 3.8 on a MacBook, Offline, All Day

[![Qwen 3.8 running offline on a MacBook](https://raw.githubusercontent.com/NathanMaine/qwen-mlx-offline/main/assets/hero.jpg)](https://github.com/NathanMaine/qwen-mlx-offline)

**The same 27B model that runs on the DGX Spark above, running on a laptop instead. 47.5 tokens/second, no internet, no API key, no per-token bill.**

Three things had to be true, and each one is a trap that costs you half your speed with no error message. Qwen3.8 ships a Multi-Token Prediction head that roughly doubles decode, and the MLX conversion **strips it** — it lives separately as a 240 MB adapter that almost nobody mentions. The obvious server cannot use it: `mlx_lm.server` has a `--draft-model` flag that looks correct and silently cannot drive an MTP drafter, so you need `mlx_vlm.server --draft-kind mtp`. And `mlx_lm.server` decodes greedily on a model whose own config asks for temperature 1.0, with no warning. Get all three right and you get 47.5 tok/s at 4-bit. Get them wrong and you get 15.5 and conclude local models are sluggish.

| What you get | Number | What it means |
|---|---|---|
| 4-bit, short context | **47.5 ± 4.8 tok/s** | 15.5 GB resident, the everyday build |
| 4-bit at 8K context | 35.1 ± 2.2 tok/s | The headline does not survive a filled context |
| 8-bit, short context | 30.2 ± 0.7 tok/s | 28.1 GB resident |
| MTP speculative decoding | 2.2-3.5x | Lossless: the 27B verifies every drafted token |

Measured with [llama-benchy](https://github.com/eugr/llama-benchy), n=3 per cell, mean ± stdev, on an M5 Max. The repo publishes the raw measurement record unedited, including the runs that came out badly.

Two things it refuses to hide. Decode loses 20-26% by 8K tokens and time-to-first-token climbs to ~15 s, so every number is quoted with its context depth. And GPU allocation ratchets upward without returning to baseline — 17 GB idle, 45 GB mid-generation, 105 GB after one long agent session on a model with 15.7 GB of weights — which keeps you in range of a known Apple GPU driver bug that panicked the machine three times in three days. The repo documents the mitigation stack that took it to zero panics in 8+ hours, and says plainly that eight hours is not proof of a fix.

Ships with `qwen-preflight` (catches Rosetta and an out-of-date macOS before you wait out a model load), `qwen-offline-check` (forces the HuggingFace libraries offline and runs a real generation, so the offline claim is tested rather than asserted), and pinned model revisions, because `mlx-community` re-quantizes in place and a repo id is not a version.

[![GitHub](https://img.shields.io/badge/GitHub-qwen--mlx--offline-000000?style=for-the-badge&logo=apple)](https://github.com/NathanMaine/qwen-mlx-offline)

## 3 · NeuralForge

[![NeuralForge](https://github.com/user-attachments/assets/68ead074-d399-4b18-9775-1c4d7ff41d29)](https://github.com/NathanMaine/neuralforge)

**GPU-native knowledge intelligence platform built on 6 NVIDIA technologies.** Your experts. Your GPU. Your data never leaves.

Ingest domain expertise at scale, build GPU-accelerated relationship graphs with RAPIDS cuGraph, and serve answers through any OpenAI-compatible tool. Built on NIM, TensorRT-LLM, Triton, NeMo Guardrails, cuGraph, and CUDA.

*Active development / reference architecture: built and tested (1,006 passing tests), not yet a turnkey end-to-end deploy. See the repo Status section.*

[![GitHub](https://img.shields.io/badge/GitHub-neuralforge-76B900?style=for-the-badge&logo=github)](https://github.com/NathanMaine/neuralforge)
[![Tests](https://img.shields.io/badge/Tests-1006_passing-brightgreen?style=for-the-badge)](https://github.com/NathanMaine/neuralforge)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](https://github.com/NathanMaine/neuralforge/blob/main/LICENSE)

## 4 · Work Brain Trust

<a href="https://github.com/NathanMaine/2nd-brain-for-work-enviroment">
  <img src="https://raw.githubusercontent.com/NathanMaine/.github/main/profile/2nd-brain-banner.jpeg" alt="Work Brain Trust: a pile of versioned documents sorted so the current one rises, older versions are stamped superseded, and the answer links to cited sources" width="100%">
</a>

**A knowledge sidecar for messy document folders. It answers with the list of source documents, knows which version of a document is current, and tells you when two documents disagree.**

A real work folder holds `Proposal_v1.10` next to `Proposal_v1.12`, a copy named final, and an archive folder nobody cleaned. Ask an ordinary retrieval system for the budget and it quotes whichever passage sits closest in embedding space, which is often the one that was replaced. Work Brain Trust reads the version numbers and the archive folders, puts current documents first, marks older ones `(superseded)`, and ends every answer with a `[Sources]` list of the actual files. When a document is added or changes, it is checked against the rest, and conflicting dates, owners, numbers or decisions are flagged.

| What you get | How | What it means |
|---|---|---|
| Source-cited answers | Every reply ends with the documents it drew from | You can open the file and check |
| Version awareness | `v1.10` vs `v1.12` and `archive` folders are told apart | Current documents come first, older figures are named as superseded |
| Conflict flags | A check runs when a document is added or changes | Disagreements surface before someone acts on them |
| Measured, not admired | Golden questions with known answers, scored against the running app | A change that breaks an answer shows up as a number |
| Any model server | OpenAI-compatible: your company gateway, vLLM, Ollama, LM Studio or llama.cpp | Run it on a server you host and no document text leaves your network |

Search is 70% vectors and 30% BM25, optionally reranked. It also answers on an OpenAI-compatible chat endpoint, so Open WebUI works against it, and exposes 23 MCP tools for Claude Code and other MCP clients. The knowledge folder is mounted read-only and the service binds to `127.0.0.1`.

Two things it does not hide. Indexing sends your document text to whichever AI service you configure, so the README says to confirm your organization allows that before you point it at work data. And version-sensitive answers can still go wrong on a small model, so the repo documents the limits and tells you to spot-check them. It is a personal project, not affiliated with or supported by any employer, and a derivative of NeuralForge above, reworked for document folders instead of expert corpora. Lint and the full test suite run on every push; the current results, and how many tests ran, are on the [CI page](https://github.com/NathanMaine/2nd-brain-for-work-enviroment/actions/workflows/ci.yml).

[![GitHub](https://img.shields.io/badge/GitHub-2nd--brain--for--work--enviroment-blue?style=for-the-badge&logo=github)](https://github.com/NathanMaine/2nd-brain-for-work-enviroment)
[![CI](https://img.shields.io/github/actions/workflow/status/NathanMaine/2nd-brain-for-work-enviroment/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/NathanMaine/2nd-brain-for-work-enviroment/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](https://github.com/NathanMaine/2nd-brain-for-work-enviroment/blob/main/LICENSE)

## 5 · CMMC Compliance AI

**13 fine-tuned LLMs across 8 architectures (7B-72B) for cybersecurity compliance: CMMC 2.0, NIST 800-171, HIPAA. Served fully air-gapped, because the organizations that need compliance AI most are the ones that cannot send data to a cloud API.**

Flagship: Gemma 4 31B (eval loss 0.4517). QLoRA/DoRA fine-tuning, GGUF export, Ollama deployment. Training data: [18,747 curated compliance examples](https://huggingface.co/datasets/Nathan-Maine/cmmc-training-data-2026-q2) across 11 regulatory frameworks, rebuilt from 67K raw examples with 73% noise removed.

[![GitHub](https://img.shields.io/badge/GitHub-cmmc--compliance--ai--model-blue?style=for-the-badge&logo=github)](https://github.com/NathanMaine/cmmc-compliance-ai-model)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Nathan--Maine-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/Nathan-Maine)

## 6 · Promptx

**Turns a vague request into an explicit work order, so local coding models execute instead of guessing.**

Born from a real failure: a local 80B model was asked to "build out the gtm adapters package." It wrote an `__init__.py` importing three sibling modules that did not exist, saw an ImportError naming `__init__.py`, and rewrote `__init__.py`. Ten times. The model was not broken; it was fixing the file the error named instead of creating the files that were missing. The lesson generalizes: **local models follow explicit instructions well and infer badly. Ambiguity is what makes them loop.**

So Promptx splits the job. A cheap, fast cloud model (~$0.10 per million tokens) converts intent into a precise, numbered spec with real file paths, because it reads your actual file tree instead of inventing plausible ones. Your local model, excellent at execution and weak at inference, runs the spec. Fraction of a cent per request. Zero dependencies: Python 3.9+ standard library only, on purpose. `--snap` records a baseline before the agent works; `--check` verifies what it actually did.

[![GitHub](https://img.shields.io/badge/GitHub-Promptx-blue?style=for-the-badge&logo=github)](https://github.com/NathanMaine/Promptx)

## 7 · Gauntletx

<a href="https://github.com/NathanMaine/gauntletx">
  <img src="https://raw.githubusercontent.com/NathanMaine/.github/main/profile/gauntletx-banner.jpeg" alt="Gauntletx: run the prompt until the weak parts fall off" width="100%">
</a>

**Gauntlet Loop prompt generator, local-first on DGX Spark vLLM: ten harness targets and live-verified prompt engineering.**

Most prompt work is one-shot: write a prompt, eyeball the output, ship it. The Gauntlet Loop replaces that with a cycle borrowed from delivery practice, diagnosis then architecture then verification, and runs it against ten harness targets so a prompt is measured rather than admired. It runs local-first on a DGX Spark serving vLLM, so iteration costs GPU time instead of API spend and nothing leaves the box. Method credit: Matt Shumer.

[![GitHub](https://img.shields.io/badge/GitHub-gauntletx-blue?style=for-the-badge&logo=github)](https://github.com/NathanMaine/gauntletx)

## 8 · Qwen Code 401 Field Guide

**Qwen Code's 401 "invalid access token or token expired" is almost always the wrong endpoint, not a dead key.**

The error text sends you to regenerate a key that was never the problem, so people burn hours rotating credentials that already worked. This guide names the actual failure: key type and endpoint have to match, and the error message does not tell you which pair you have. It carries a key taxonomy, an endpoint matrix, a diagnosis method that isolates the mismatch in a couple of minutes, a working config template, and a machine-audit script that checks your setup for you.

[![GitHub](https://img.shields.io/badge/GitHub-qwen--code--401--field--guide-blue?style=for-the-badge&logo=github)](https://github.com/NathanMaine/qwen-code-401-field-guide)

---

# Open Source: Merged and Credited

| Contribution | Status | Proof |
|---|---|---|
| Homoglyph obfuscation prompts, NVIDIA garak smuggling probe | **Merged, shipped in v0.15.0** | [PR #1660](https://github.com/NVIDIA/garak/pull/1660) |
| CUDA flash-attention dispatch fix, TurboQuant (854-star llama.cpp fork) | **Merged**, validated on RTX 4090 and DGX Spark GB10 | [PR #84](https://github.com/TheTom/llama-cpp-turboquant/pull/84) |
| PyTorch version verification, runpod/containers | Closed in favor of a hardened version; **maintainer preserved my commit with credit** | [PR #115](https://github.com/runpod/containers/pull/115), [issue #114](https://github.com/runpod/containers/issues/114) |
| Fabricated regulatory citation probe suite, NVIDIA garak | Under review | [PR #1658](https://github.com/NVIDIA/garak/pull/1658), [Discussion #1659](https://github.com/NVIDIA/garak/discussions/1659) |

## OpenAI Parameter Golf

*Competition work is under my dentity007 handle (which displays as Nathan Maine).*

Training the best language model in 16MB on 8xH100s. Implemented all 7 of OpenAI's explicitly requested research directions, with 8 complete training scripts (11,810 lines of novel research code) and 95+ GPU experiments across RTX 5090, H100, and H200 SXM pods. Novel techniques developed beyond the requests: Adaptive Density Training, Echo Training, Gradient Quilting.

**Companion dashboard:** [parameter-golf-experiment-lab](https://github.com/NathanMaine/parameter-golf-experiment-lab), a [live interactive visualization](https://nathanmaine.github.io/parameter-golf-experiment-lab/) of 793+ scored community submissions with TTT-legality filtering, my 95+ experiment log, technique matrix, and cost analysis.

<details open>
<summary><b>Full submission tables (record, neural track, and all 7 research architectures)</b></summary>

**Record Submissions (3-seed verified):**

| PR | Architecture | BPB |
|----|-------------|-----|
| [#968](https://github.com/openai/parameter-golf/pull/968) | Order-20 Dirichlet Posterior + Per-Order OBCL + Phrase Cache | **0.1154** |
| [#948](https://github.com/openai/parameter-golf/pull/948) | Two-Level Dirichlet Posterior + Phrase Cache | **0.1156** |
| [#1127](https://github.com/openai/parameter-golf/pull/1127) | 11L XSA-all + EMA + LoRA TTT + Partial RoPE + dim480 | **1.1311** |

**Neural Track (progressive improvement):**

| PR | Architecture | BPB | Seeds |
|----|-------------|-----|-------|
| [#406](https://github.com/openai/parameter-golf/pull/406) | 11L XSA4 + EMA + Self-Distillation TTT | 1.1287 | 3 |
| [#385](https://github.com/openai/parameter-golf/pull/385) | 11L Int6 QAT + SmearGate + SWA(0.4) + WD=0.04 | 1.1488 | 3 |
| [#273](https://github.com/openai/parameter-golf/pull/273) | 10L Int6 QAT + SmearGate + SWA | 1.1575 | 1 |

**Research Submissions (all 7 OpenAI-requested architectures):**

| PR | Architecture | BPB |
|----|-------------|-----|
| [#1192](https://github.com/openai/parameter-golf/pull/1192) | Fused Triton Megakernels (RMSNorm + LeakyReLU) | 1.356 |
| [#1191](https://github.com/openai/parameter-golf/pull/1191) | H-Net Dynamic Chunking (learned tokenization) | 1.359 |
| [#1193](https://github.com/openai/parameter-golf/pull/1193) | Universal Transformer + Adaptive Density | 1.439 |
| [#1195](https://github.com/openai/parameter-golf/pull/1195) | Learning Adapters on Random Linear Maps | 2.202 |
| [#1196](https://github.com/openai/parameter-golf/pull/1196) | LLM-JEPA (Joint Embedding Prediction) | 2.202 |
| [#1197](https://github.com/openai/parameter-golf/pull/1197) | Mamba-Inspired SSM Hybrid (3:1 SSM:Attention) | 3.317 |
| [#1194](https://github.com/openai/parameter-golf/pull/1194) | Text Diffusion (MDLM, masked discrete diffusion) | 3.380 |

**Infrastructure built:** 486K+ chunk expert knowledge base from 80+ AI/ML experts. Competitive intelligence pipeline analyzing 1,084 competitor PRs. Multi-pod experiment orchestration. Full Hessian GPTQ validation on Hopper (H200 SXM).

</details>

---

# The Catalog
**Expand Menus Below**

<details open>
<summary><b>AI/ML Infrastructure and Platform Engineering</b> — training pipelines, inference serving, benchmarks</summary>

| Project | What It Does | Stack |
| --- | --- | --- |
| [**gauntletx**](https://github.com/NathanMaine/gauntletx) | Gauntlet Loop prompt generator, local-first on DGX Spark vLLM. Ten harness targets and live-verified prompt engineering: diagnosis, architecture, and verification instead of one-shot prompting. Method by Matt Shumer | Python, vLLM, DGX Spark |
| [**2nd-brain-for-work-enviroment**](https://github.com/NathanMaine/2nd-brain-for-work-enviroment) | Work Brain Trust: a version-aware, source-cited knowledge sidecar for messy document folders. Answers come with the list of source documents, current versions are told from superseded ones, and conflicting documents are flagged. OpenAI-compatible endpoint plus an MCP server; runs on your company's AI gateway or your own vLLM, Ollama or llama.cpp server | Python, FastAPI, Qdrant |
| [**qwen-code-401-field-guide**](https://github.com/NathanMaine/qwen-code-401-field-guide) | Qwen Code's 401 "invalid access token or token expired" is usually the wrong endpoint, not a dead key. Key taxonomy, endpoint matrix, diagnosis method, working config template, and a machine-audit script | Qwen Code, OpenAI-compatible endpoints |
| [**NVIDIA-DGX-Spark-with-vLLM**](https://github.com/NathanMaine/NVIDIA-DGX-Spark-with-vLLM) | Two serving recipes for one Spark: an 80B sparse MoE at ~70 tok/s solo and ~22 tok/s across 16 concurrent, and Qwen3.6-35B-A3B NVFP4 at 102.3 tok/s single stream (llama-benchy, n=3). Raw benchmarks committed; documents the gpu-memory-utilization trap that crashes the box | vLLM, CUDA, aarch64 |
| [**qwen-mlx-offline**](https://github.com/NathanMaine/qwen-mlx-offline) | Qwen3.8-27B on Apple Silicon via MLX, fully offline: 47.5 tok/s at 4-bit with lossless MTP speculative decoding (2.2-3.5x). Documents the 240 MB drafter the MLX conversion strips, the server that silently cannot use it, and the GPU driver panic that comes with long runs | MLX, mlx-vlm, Apple Metal |
| [**cmmc-compliance-ai-model**](https://github.com/NathanMaine/cmmc-compliance-ai-model) | 13 fine-tuned LLMs across 8 architectures for regulated industries, air-gapped | PyTorch, Unsloth, Ollama |
| [**dgx-spark-kv-cache-benchmark**](https://huggingface.co/datasets/Nathan-Maine/dgx-spark-kv-cache-benchmark) | KV-cache quantization benchmarks on GB10 (q4/q8/f16 at long context). Published to r/LocalLLaMA, HN, NVIDIA Forums | llama.cpp, CUDA 13.0 |
| [**nv-ingest-document-pipeline**](https://github.com/NathanMaine/nv-ingest-document-pipeline) | GPU-accelerated PDF extraction to chat-format JSONL training data. 61 tests, 95% coverage, mypy strict | nv-ingest, Docker |
| [**runpod-gpu-benchmark**](https://github.com/NathanMaine/runpod-gpu-benchmark) | The 30-second GPU sanity check RunPod wrote about | Shell, CUDA |
| [**el-barto-serve**](https://github.com/NathanMaine/el-barto-serve) | OpenAI-compatible inference server, auto-patches Flash Attention for Blackwell | Python, PyTorch |
| [**memoriant-ops-bot**](https://github.com/NathanMaine/memoriant-ops-bot) | Multi-provider AI agent orchestration via Telegram/Matrix | Python, WebSocket |

</details>

<details open>
<summary><b>Agentic AI and Evaluation Systems</b> — evaluation, recovery, orchestration</summary>

| Project | What It Does | Link |
| --- | --- | --- |
| **Evaluation Sandbox** | Doer/Judge/Adversary/Observer holdout scenario evaluation | [Repo](https://github.com/NathanMaine/agentic-evaluation-sandbox) |
| **Blind Scenario Testing** | Black-box behavioral testing of live API systems, 151 tests | [Repo](https://github.com/NathanMaine/blind-scenario-testing) |
| **Promptx** | Vague request to explicit work order for local coding agents | [Repo](https://github.com/NathanMaine/Promptx) |
| **Self-Healing Workflows** | Retry logic, fallback chains, circuit breakers for agent tasks | [Repo](https://github.com/NathanMaine/self-healing-agentic-workflows) |
| **Temporal Executive Agent** | Dependency-ordered planning and execution with state tracking | [Repo](https://github.com/NathanMaine/temporal-executive-agent) |
| **MCP Data Agent** | MCP server exposing CRM/ticket/database tools to LLMs | [Repo](https://github.com/NathanMaine/mcp-conversational-data-agent) |
| **Fairness Governor** | Weighted round-robin allocation with skew-ratio detection | [Repo](https://github.com/NathanMaine/multi-agent-fairness-governor) |

Full suite: [agentic-ai-portfolio](https://github.com/NathanMaine/agentic-ai-portfolio)

</details>

<details open>
<summary><b>Compliance and Security Automation</b> — governance for regulated environments</summary>

| Project | What It Does | Link |
| --- | --- | --- |
| **garak Compliance Probes** | LLM vulnerability probes for NVIDIA garak (see Merged and Credited above) | [Repo](https://github.com/NathanMaine/garak-compliance-probes) |
| **Governed LLM Gateway** | Policy-as-code gateway: tamper-evident audit trails, rate limiting, cost telemetry. 658 tests across 27 files. Red-team measured against a frozen garak corpus: 7,725 held-out adversarial prompts, block rates published per probe family, 2% benign false-positive rate | [Repo](https://github.com/NathanMaine/governed-llm-gateway) |
| **Governed Voice Agent** | Policy-as-code governance, tamper-evident audit, and per-call cost attribution for LiveKit voice agents, with Doer/Judge governance evals | [Repo](https://github.com/NathanMaine/governed-voice-agent) |
| **Governance Graph Compiler** | Compiles policy Markdown into DAGs for deterministic audit evaluation | [Repo](https://github.com/NathanMaine/governance-graph-compiler) |
| **Patent Platform** | Full patent pipeline: search, analyze, draft, review, file. 706+ tests | [Repo](https://github.com/NathanMaine/memoriant-patent-platform) |

</details>

<details open>
<summary><b>Speech AI, Tutorials, and the Plugin Marketplace</b></summary>

**Speech:** [speech-systems](https://github.com/NathanMaine/speech-systems), the hub for a 6-version AI meeting copilot progression (Aurora Echo), a batch ASR pipeline (NVIDIA Parakeet on DGX Spark), and TTS orchestration.

**Tutorials, teaching ML by building from scratch:**

| Tutorial | What You Build | Link |
| --- | --- | --- |
| **smallest-ai-tutorial** | 4 neural networks from scratch in pure Python (MLP, LSTM, Transformer, BitNet). 273 tests | [Repo](https://github.com/NathanMaine/smallest-ai-tutorial) |
| **smallest-ai-built-from-the-ground-up** | Full project: all 4 architectures, C export for ESP32, ARM QEMU verification | [Repo](https://github.com/NathanMaine/smallest-ai-built-from-the-ground-up) |

**Claude Code Plugin Marketplace:** [14 published plugins](https://github.com/NathanMaine/memoriant-marketplace) for AI-powered development workflows: architecture review, load testing, documentation drift detection, governance compilation, test coverage analysis, eval sandboxes, and more.

</details>

---

# Enterprise Delivery Record

Ten years of technical program management. The systems above get built at night; these ship during the day.

| Domain | Proof Points |
| --- | --- |
| **Platform Scale** | $20M+ portfolios, 700K-user identity systems, multi-cloud (Sales/Service/Data Cloud) |
| **Cross-Team Execution** | Two 5/5 executive CSAT scores from Fortune 500 clients; SSO onboarding cut from 6 weeks to 2 (67%) |
| **Security and Identity** | ~200-application SSO program (Okta/SAML/OIDC) across federated business divisions |
| **Data Platforms** | 89M records across 28 source systems resolved into 45.9M unified profiles; match quality 87% to 95.48% |
| **Compliance** | SOC 2, PCI DSS, HIPAA, FERPA, and NIST 800-171 delivery across regulated engineering environments |
| **Regulated Environments** | Air-gapped AI deployment, CUI-handling systems, DFARS-adjacent compliance tooling |

## The Lab

- **NVIDIA DGX Spark** (GB10, 128GB unified memory) running daily: Qwen3-Coder-Next at ~70 tok/s solo via vLLM, Gemma 4 26B A4B at 43 tok/s
- **486K+ knowledge chunks** from 80+ AI/ML experts
- 10G backbone connecting DGX Spark, NAS (3.6TB models), and workstations
- For heavy training: 8xH100 SXM on RunPod, torchrun DDP, torch.compile, FA3

---

<div align="center">

**MIT Professional Education:** No Code AI and Machine Learning | **Salesforce:** five certifications plus Financial Services Cloud Accredited Professional | **Scrum:** CSM | **AI Security and Governance** (Securiti) | **NVIDIA Inception** Member

Currently: AI Solutions Advisor at Glocal Advantage.
If you are building something where enterprise delivery meets AI, my inbox is open.

📧 **nmaine@gmail.com** · [LinkedIn](https://www.linkedin.com/in/nathanmaine) · [HuggingFace](https://huggingface.co/Nathan-Maine)

</div>
