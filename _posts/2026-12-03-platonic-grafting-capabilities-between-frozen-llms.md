---
title: "Can We Plug Capabilities Between Frozen LLMs? Grafting Hearing onto Text Models"
date: 2026-12-03
categories:
  - Technical Summary
tags:
  - platonic-representation
  - multimodal-audio
  - model-stitching
  - stiefel-manifold
  - qwen
toc: true
toc_sticky: true
header:
  teaser: "Can we surgically transplant a live modality from one frozen network into an incompatible frozen LLM brain with one orthogonal/Stiefel matrix and 0% text forgetting?"
---

> **TL;DR**: Instead of retraining monolithic models from scratch for every new skill, can we **surgically transplant a capability from one network into another with minimal training**—like composing modular organs? Using **multimodal audio** as our test case, we graft `1/6`–`1/3` of an audio Attention model (`Qwen2.5-Omni-3B`) onto completely frozen, audio-blind Gated DeltaNet text LLMs (`Qwen3.5-2B` and `Qwen3.8-27B`) using **one orthogonal/Stiefel matrix** ($y = s(x-\mu_x)Q+\mu_y$) and **`1,179` training examples**. With **zero host weight updates** and **0% text forgetting**, the grafted models **outperform the full 36-layer `Omni-3B` donor** on zero-overlap audio reasoning—reaching **`65.2%`** (`339/520` unseen `MMAU`) at `2B` and **`70.3%`** (`137/195` unseen `MMAU` CORE, **`+10.3%`** over `Omni-3B`) at `27B`, while beating `Omni-3B` on 47-task `MMSU` (`60.1%` vs `59.6%`) using just `7` donor layers. The **boundary of the recipe is host architecture**: on a frozen sparse-MoE host (`Qwen4-35B-A3B`, `512` experts, four-stream hyper-connections) the same graft lands `6.5` points lower, depth stops being an effective variable, and what recovers the gap is writing into **four** boundaries at once (`46.3%` vs `44.5%` overall).

- **Code Repository**: [`github.com/113636xfh/platonic-grafting`](https://github.com/113636xfh/platonic-grafting)
- **Pretrained Bridge Weights**: [`Release v0.1.0 (Qwen3.5-2B & Qwen3.8-27B)`](https://github.com/113636xfh/platonic-grafting/releases/tag/v0.1.0) · [`Release v0.2.0 (Qwen4-35B-A3B sparse-MoE grafts)`](https://github.com/113636xfh/platonic-grafting/releases/tag/v0.2.0)

---

## Why Modular Grafting?

Adding vision or audio to an LLM usually means brute-force co-training over millions of paired tokens. Yet the **Platonic Representation Hypothesis** (Huh et al., 2024), **Plato's Key** (Hazy Research, 2026), and Jackie (`@latakian_`, Dec 2026)—who showed gradient-free L5 audio injection works and proposed that networks share a mid-layer **universal bus** inside the model—suggest independently trained models already converge toward shared intermediate geometry up to a rotation, scale, and shift.

> **Can we transplant a working capability between two completely frozen models that share no weights, no tokenizer, and no architecture—turning LLMs into plug-and-play modules?**

We stress-tested this on **auditory understanding**:

- **Donor ("Ear")**: `Qwen2.5-Omni-3B` (36L Self-Attention, $d=2048$, vocab `151,936`).
- **Frozen Hosts ("Brain")**: `Qwen3.5-2B` (24L, $d=2048$) & `Qwen3.8-27B` (64L, $d=5120$) — hybrid **Gated DeltaNet + Full Attention**, vocab `248,320`, **zero audio training**.
- **Strict Rule**: **Host weights and embedding tables stay 100% frozen.**

---

## 1. Core Design: Split-Stream Surgical Grafting

![Architecture Overview — Modular Split-Stream Grafting](/images/platonic-00-overview.gif)

*Overview: One orthogonal/Stiefel seam bridges incompatible Attention and Gated DeltaNet architectures (`2048 → 5120`) in parallel without modifying either backbone.*

To graft an "ear" without corrupting the host text brain, we decouple the prompt into **Split-Stream parallel lanes** ($\text{Audio}[:k] \to \text{Bridge} \parallel \text{Text}[:m] \to \text{Host}[m:]$):

- **Audio lane (Donor)**: *Only* audio frames enter the donor's early layers (`O06..O12`, `1/6`–`1/3`), pass through **one trainable orthogonal/Stiefel bridge** ($y = s(x-\mu_x)Q+\mu_y$, $Q^\top Q = I$), and splice into causal RoPE positions at host layer $m$.
- **Text lane (Native Host)**: All text tokens (system prompt, `pos=0`, `<think>\n\n</think>\n\n`, generated tokens) run natively through the host's own early layers—guaranteeing **0% text forgetting**.
- **Causal ordering (`Audio → Question`)**: Once fine-tuned on just `1,179` examples, placing audio first (`Order A`) beats text-first (`Order B`) across depths (`1/3`: `57.8%` vs `42.2%`; `1/6`: `62.2%` vs `55.6%`) because every question and option token attends back to the audio across all posterior host layers.

---

## 2. Prototyping on `Qwen3.5-2B`

We first built and stress-tested Split-Stream grafting between **`Qwen2.5-Omni-3B` (`2048-D`)** and frozen **`Qwen3.5-2B` (`24L, 2048-D`)**, where every design choice came from solving a specific failure mode.

### 2.1 Skip Layer 0 — The Inter-Module Bus Lives in Middle Layers
A linear map fitted on `128,883` L0 vocab anchors works on text (`45.3%` top-1, `98.2%` top-10) but collapses on frozen `AuT` frames, which sit **`85°–88°` off** the text embedding subspace (`cos = 0.114`). With a **pure-text map and zero audio SFT** (`O12→Q08`, `cos = 0.807`, `100%` text swap), raw L0 inputs (**Path A**) hallucinate completely, whereas `Omni` L12 hidden states (**Path B**) make blind `Q3.5-2B` immediately leak spoken words (*"You must sleep."*, *"可以"*).

![Figure 1 — L0 Lexical Lookup vs. Mid-Layer Conceptual Bus](/images/platonic-01-l0-vs-bus.gif)

### 2.2 Keep the Seam Isometric — Orthogonal Beats Unconstrained Ridge
Unconstrained Ridge ($\kappa = 30,520$) rewrites **`410.12%`** of its weights during light SFT ($\kappa \to 82,075$, `cos = 0.316`), caps single-stream accuracy at **`41.2%`**, and explodes upon inversion (`<0.4%`). Locking $Q^\top Q = I$ ($\kappa \equiv 1$) beats Ridge on Eval CE, restores reverse transfer (`33.4%`), and keeps SFT to a **`~6°` rotation** (`21.12%` drift, `64.4%` vs `41.2%`).

![Figure 2 — Ridge Ill-Conditioned Explosion vs. Platonic Similarity](/images/platonic-02-ridge-vs-orth.gif)

### 2.3 Respect Attention Sinks & Token Boundaries (`11 × 11` Scan)
Sweeping `11 × 11 × 2` (`242`) zero-SFT grafts showed non-equal depths outperform (`O18→Q08`: `52%` vs `38%` at `O12→Q08`), and reverse late-layer swaps (`Q22→O33`) fix **`83%` (`5/6`)** of `Omni`'s reasoning errors. It also revealed why naive single-stream zero-SFT collapsed: `Omni` builds a **`4,241`** activation sink at `pos=0` (vs **`10.8–23.3`** in DeltaNet—preserving native `pos=0` doubles reverse Acc `23.8% → 48.9%`), and `Q3.5`'s `<think>` tags fracture into 3 tokens in `Omni`. Split-Stream avoids both cleanly.

![Figure 3 — 11x11 Phase Transition Heatmap & Position-0 Sink Spike](/images/platonic-03-heatmap-sink.gif)

### 2.4 Token-Conditional Rotation Probe
One secondary question we probed on `Qwen3.5-2B` (`57,791` pure-text tokens) is whether the orthogonal seam varies token by token. It does **not** precess steadily with token position $t$ (a constant step $Q_0\exp(tA)$ collapses to **`0.062°/tok`**). Instead, distinct token/modality regimes sit rotated **`25°–54°`** apart (`zh` vs `punct`: **`53.9°`**). On `2B 1/6 (O06→Q04)`, adding a lightweight rank-64 Lie-algebra gate $Q(x_t)$ learns **`53.13°/step`** in 1 epoch—lifting static `2B 1/6` from `62.2%` to **`64.4%`** on `ev45` (`520`-unseen `MMAU`: `62.9% → 65.2%`, `MMSU`: `48.5% → 51.3%`)—before ~100k extra gating weights begin overfitting by epoch 2 on `1,179` examples. We have since extended `TokenDynRot` to `Qwen3.8-27B` at the `1/6` and `1/3` boundaries (same `1,179` examples, same `631`-item CORE suite); those rows are reported in Section 3 and change how we read the seam, not whether it works.

---

## 3. Scaling Up to `Qwen3.8-27B`: Swapping in a Bigger Brain (`2048-D → 5120-D`)

With the `2B` rules established, we tested true modular scaling: keeping the exact same `2048-D` `Omni` ear and swapping `Q3.5-2B` for frozen **`Qwen3.8-27B`** (`64L, 5120-D, 4-bit NF4`) via a rectangular Stiefel bridge $Q \in V_{2048}(\mathbb{R}^{5120})$ (`10.5M` params, 1 epoch / `~32–39 min` on 1× L4 GPU).

Results on our **strictly zero-overlap `631`-item CORE benchmark** (`195` unseen `MMAU` + `188` 47-task `MMSU` + `200` `VoiceBench OBQA` + `30` `ASR` + `18` `Emotion`):

| Model (Frozen Host + Donor Slice) | `Overall` (`631`) | `MMAU` (`195` Unseen) | `MMSU` (`188`, 47 Tasks) | Spoken `OBQA` (`200`) | `ASR` (`30`) | `Emotion` (`18`) |
|---|---|---|---|---|---|---|
| Blind `2B` / `27B` (No Audio) | `0.0%` | `0.0%` | `0.0%` / `0.5%` | `0.0%` | `0.0%` | `0.0%` |
| **Native `Qwen2.5-Omni-3B`** (Full 36L Donor) | `61.5%` | `60.0%` *(520-full: `63.8%`)* | `59.6%` | **`62.5%`** | **`86.7%`** | `44.4%` |
| **Grafted `2B` `1/6` (`6` Donor L, `DynRot`)** | `46.7%` | `57.9%` *(520-full: **`65.2%`**)* | `51.6%` *(470: `51.3%`)* | `25.0%` | `76.7%` | `66.7%` |
| **Grafted `27B` `1/6` (`6` Donor L, `TokenDynRot`)** | `52.8%` | `62.6%` | `59.0%` *(Reason `65.2%`)* | `31.0%` | `80.0%` | `77.8%` |
| **Grafted `27B` `1/5` (`7` Donor L, Stiefel)** | `51.0%` | `63.6%` | **`60.1%`** *(Reason `71.7%`)* | `24.0%` | `70.0%` | **`88.9%`** |
| **Grafted `27B` `1/5` (`7` Donor L, `TokenDynRot`)** | `47.9%` | `60.0%` *(Music `63.1%`)* | `45.7%` | `32.0%` | `66.7%` | `83.3%` |
| **Grafted `27B` `1/4` (`9` Donor L, Stiefel)** | `53.4%` | `61.5%` | `51.6%` | `39.5%` | `83.3%` | **`88.9%`** |
| **Grafted `27B` `1/3` (`12` Donor L, Stiefel)** | **`58.0%`** | **`70.3%`** *(`70.8 / 69.2 / 70.8`)* | `58.5%` *(Percep **`53.1%`**)* | **`41.0%`** | `80.0%` | `72.2%` |
| **Grafted `27B` `1/3` (`12` Donor L, `TokenDynRot`)** | `53.1%` | `69.2%` *(`63.1 / 69.2 / 75.4`)* | `47.3%` | `36.5%` | `76.7%` | `83.3%` |

`Overall` is total correct over all `631` items of the suite.

- **`27B 1/3` beats the monolithic donor by `+10.3%`**: Leaving `43` `5120-D` layers on `27B` (`O12→Q21`), 1-epoch Stiefel grafting hits **`70.3%`** on unseen `MMAU` (`+10.3%` vs native `Omni-3B`, `+13.9%` vs `2B 1/3`), winning Music (`70.8%` vs `49.2%`), Sound (`69.2%` vs `66.2%`), and Speech (`70.8%` vs `64.6%`).
- **Only `7` donor layers beat `Omni-3B` on `MMSU` & `Emotion`**: `27B 1/5` reaches **`60.1%`** across 47 acoustic tasks (vs `59.6%`), while `1/4–1/5` doubles `Emotion` (`88.9%` vs `44.4%`) and `1/4–1/3` boosts spoken `OBQA` (`41.0%` vs `25%` on `2B`).
- **Only a `~22%` geometric nudge**: Across `1/6`–`1/3`, SFT rotates the pure-text Stiefel skeleton by just `21.9%–22.3%` (`cos = 0.976–0.977`).
- **A token-dynamic seam buys acoustic granularity and pays in structured reasoning.** At `1/3`, replacing the single static Stiefel matrix with the rank-64 `TokenDynRot` gate is a wash on the aggregate (`69.2%` vs `70.3%` `MMAU`) but not on the internals: `Music` rises to **`75.4%`** (static: `70.8%`) and `Emotion` to **`83.3%`** (static: `72.2%`), while `Sound` falls to `63.1%` (static: `69.2%`) and `MMSU` falls to `47.3%` (static: `58.5%`). The gate redistributes what the seam preserves rather than lifting everything.
- **The dynamic gate only pays for itself at the widest boundary.** At `1/5` it *loses* on both headline numbers (`60.0%` vs `63.6%` `MMAU`; `45.7%` vs `60.1%` `MMSU`), matching the `2B` observation that ~100k extra gate parameters start overfitting `1,179` examples. Across our three measured depths the dynamic variant is worth it only at `1/3`, and only if acoustic-attribute detail is what you care about.
- **Dynamic gating is what makes a narrow boundary usable.** `27B 1/6 (TokenDynRot)` reaches `62.6%` `MMAU` / `59.0%` `MMSU` with only **`6` donor layers**—matching or beating the static `9`-layer `1/4` row (`61.5%` / `51.6%`) with three fewer transplanted layers, and holding the best `MMSU` of any `≤1/6` graft in the series.

![Figure 5 — Scaling from 2B to Qwen3.8-27B Stiefel Lift](/images/platonic-05-scaling-27b.gif)

### 3.1 A Sparse MoE Host: `Qwen4-35B-A3B`, Hyper-Connections, and Four Seams

Every host so far is a dense residual stack: one hidden vector per token travelling down one residual stream. **`Qwen4-35B-A3B`** (`35B` total, `512` experts, `~3B` active per token) drops both assumptions. It routes each token through a small subset of experts, and it does not carry a single residual stream at all: its decoder layers maintain a **four-stream bundle** (`8192`-D wide) with content-dependent read gates, write gates and a learned stream mixture, alongside PLE n-gram recall tables and QSA sparse attention. We keep the donor side identical — same `2048-D` `Omni` ear, same `1,179` examples, same Procrustes initialisation — and graft into the bundle: the bridge reads the host's bundle at the boundary and writes back into the audio rows. The host is completely frozen, loaded in NF4, with its `38 GiB` PLE table served from NVMe through an mmap'd on-disk table instead of RAM.

**All `Qwen4` bridges in this section are static.** The dynamic-gate variant was deliberately dropped for this host, so these rows are *not* a controlled gate comparison against the `27B` rows above.

| Graft into `Qwen4-35B-A3B` | `Overall` (`631`) | `MMAU` (`195`) | `MMSU` (`188`) | Spoken `OBQA` (`200`) | `ASR` (`30`) | `Emotion` (`18`) |
|---|---|---|---|---|---|---|
| `O09→Q10` (Stiefel, `9` Donor L, `1/4`) | `44.5%` *(`281/631`)* | `50.3%` | `50.5%` | `27.0%` | `73.3%` | `66.7%` |
| `O12→Q13` (Stiefel, `12` Donor L, `1/3`) | `43.3%` *(`273/631`)* | `51.3%` | `49.5%` | `24.0%` | `66.7%` | `66.7%` |
| **Four-boundary ladder (`Q6/Q8/Q10/Q13`)** | **`46.3%`** *(`292/631`)* | **`56.9%`** | `51.1%` | `26.5%` | `66.7%` | `66.7%` |

- **Depth stops being an effective variable.** `1/4` and `1/3` single bridges differ by `1.2` points on `631` items — inside the `~2`-point standard error of one run. The monotone "deeper boundary is better" pattern that held on both dense hosts does not repeat here.
- **Multiplying seams, not deepening them, is what works on this host.** Writing the donor into four hyper-connection boundaries in one pass — with one learned scalar per boundary, initialised at `0.5` and ending at `0.506 / 0.511 / 0.517` — is worth `+1.8` overall and **`+6.6 MMAU`** over the best single boundary, and the gain lands where the single boundaries were weakest (`MMAU Speech` `41.5% → 55.4%`) rather than spreading evenly. The mixture barely moves from uniform, so the benefit comes from having four injection points, not from an asymmetric weighting of them.
- **The seam starts weaker on this host.** The Procrustes fits against the bundle reach held-out cosine `0.76–0.81` (`R² = 0.26–0.32`) at an injection scale of `~0.10` — a meaningful part of the deficit is present before any training, which is also where we would look first.
- **The remaining gap is real but not yet attributed.** `46.3%` against `52.8–53.1%` on the dense `27B` leaves `6.5` points open, with two variables still confounded: static versus dynamic gate, and NF4 host precision. The mechanism we would test next is the interaction between an off-manifold injected feature and *discrete* expert routing — a graft that lands slightly off the host's routing manifold may simply be handed to the wrong experts.
- **Numerical hygiene mattered more here than anywhere else in the series.** Generation batches must be left-padded (right-padded batches resumed short answers from a pad token and silently produced empty predictions, which cost us a discarded run), and every reported number is re-checked for cached/uncached and batched/single-decode equality before scoring.

---

## Conclusion & Future Outlook: Toward Modular Neural Composition

Returning to our starting testbed—can we surgically transplant hearing from one frozen network into another without touching the host's weights?—our experiments give a clear **yes**. By aligning middle layers rather than `L0` tokens, separating text and audio through `Split-Stream`, and constraining the seam to an orthogonal/Stiefel rotation (`10.5M` params, `1,179` training samples), a completely frozen `Qwen3.8-27B` Gated DeltaNet brain acquires auditory reasoning that **surpasses its full `36L` `Omni-3B` donor** (`70.3%` vs `60.0%` zero-overlap `MMAU`; `60.1%` vs `59.6%` `MMSU`; `88.9%` vs `44.4%` `Emotion`) with **0% forgetting**. Even across incompatible Attention and Gated DeltaNet architectures, the underlying world model does not need to be relearned—only connected to the donor's intermediate semantic bus.

One boundary condition is now explicit: **the margin is host-architecture-dependent**. On a sparse MoE host with hyper-connections, the same recipe lands `6.5` points below the dense `27B`, depth is no longer a lever, and the lever that does work is the *number of boundaries* written into (`46.3%` with four seams versus `44.5%` with the best one). Modular composition looks real; how much of a host's own structure it has to respect is still an open question.

Can we truly compose deep networks like **plug-and-play functional organs** in general? Because this study only stress-tested a **single capability (audio perception & reasoning)**, we treat this as a **promising hypothesis rather than a settled law**. Yet the ease with which one Stiefel matrix bridged `2048-D → 5120-D` suggests a compelling possibility for future architectures: instead of continually retraining massive monolithic models on trillions of mixed tokens for every new skill, we may be able to **train compact, specialized "organ" networks independently** (for hearing, vision, coding, scientific tools, or domain expertise) and **surgically graft them onto completely frozen generalist brains** on demand—separating slow foundation-model scaling from fast, zero-forgetting skill composition.

---

## References
- Huh et al. (2024). *The Platonic Representation Hypothesis*. ICML 2024 (`arXiv:2405.07987`).
- Park et al. (2024). *The Linear Representation Hypothesis and the Geometry of Large Language Models*. ICML 2024 (`arXiv:2311.03658`).
- Cheng, Liu, Yau, & Ré (2026). *Plato's Key*. Stanford Hazy Research Blog.
- Jackie (`@latakian_`) (Dec 1, 2026). *"Models can learn new modalities without training. No gradients required."* [`x.com/latakian_/status/2127635696760271007`](https://x.com/latakian_/status/2127635696760271007)
- Divergent Labs (2026). *Plato's Imprint*. (`divergentlabs.xyz/blog/platos-imprint`)
- Gröger, Wen, & Brbić (2026). *Revisiting the Platonic Representation Hypothesis: An Aristotelian View*. ICML 2026 (`arXiv:2602.14486`).
- Balestriero & LeCun (2026). *Proving and Improving the Platonic Representation Hypothesis with JEPAs*. (`arXiv:2610.39302`)
