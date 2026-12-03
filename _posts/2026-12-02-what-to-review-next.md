---
title: "[Technical Summary] What to Review Next: A Year of Vocabulary Recommendation"
date: 2026-12-02
header:
  teaser: "From a hand-tuned forgetting curve to a simulated cohort of virtual students and an end-to-end RL recommender — including the ablation that told me to throw my own features away."
categories:
  - Technical Summary
tags:
  - recommendation-systems
  - reinforcement-learning
  - gaussian-processes
  - kalman-filter
  - applied-ml
---

A listening-and-dictation app has to answer one question every session: **of everything I could practise right now, what should this person practise?** A year and four rewrites later, the interesting part isn't the final formula — it's the sequence of things that turned out to be wrong.

The question decomposes into two problems that people usually conflate:

1. **State estimation** — how well is this word actually known, right now, and how sure am I?
2. **Decision** — given those estimates over thousands of words, which handful to serve next.

Nearly every mistake I made came from treating them as one problem.

## Stage 1: a forgetting curve, hand-tuned

The obvious starting point is Ebbinghaus: memory decays exponentially. A slightly less obvious version, which is what I wrote first, keeps the exponential form but makes the **decay rate a function of current mastery** rather than a global constant. Two functions of proficiency $x\in[0,1]$ do the work — a decay rate $\lambda(x)$ and an initial retention $R_0(x)$:

$$\lambda(x)=\frac{k_1}{\exp(k_2 x)}-k_4,\qquad k_4=\frac{k_1}{\exp(k_2)}$$

$$R_0(x)=1-\exp(k_3 x),\qquad k_3<0$$

$$R(t,x)=\exp\!\big(-\lambda(x)\,t\big)\cdot R_0(x),\qquad t_{1/2}=\frac{\ln 2}{\lambda(x)}$$

The normalisation $k_4$ is what makes the boundary behave: at $x=1$ the decay rate is pinned to zero, so a fully mastered word stops forgetting. Separating $R_0$ from the time term is the other deliberate choice — it distinguishes *failing to retrieve right now* from *losing the trace over time*, which a single exponential cannot.

![Retention curves and the half-life ladder](/images/vocabrec-01-curve.png)

The calibration target was behavioural rather than statistical: half-lives should span hours at low proficiency, days in the middle, months to years at the top — which is roughly what the memory literature reports. The constants in the figures are illustrative and the deployed calibration is not published; what matters is the shape, and with these values the ladder already spans more than four orders of magnitude. That spread *is* the payload: it is the only reason "review now" can mean anything different for two different words.

What the model lacks is any measurement in it. Every constant was chosen by looking at half-life tables until the numbers felt right. Worse, its state is a single scalar per word, so it cannot tell "this word is stubbornly hard" from "I've been asleep for three weeks and everything decayed at once". Those two situations want different recommendations, and a per-word scalar cannot see the difference.

## Stage 2: turn it into an estimation problem

The fix that mattered was widening the state from one number to two: per-word proficiency, plus a **drift term shared by the whole vocabulary** — a mean-reverting "learning momentum" that absorbs the session-wide trend. Proficiency updates then stop being hand-written rules and become a Bayesian filter: predict with the shared drift, update with what the learner actually did, and keep an uncertainty alongside the estimate. With a nonlinear observation — retention from the curve above — that is an extended Kalman filter.

Two things came out of it that I hadn't expected to need. **Uncertainty becomes a first-class output**, so "review this" and "this is genuinely solid" are different statements rather than two numbers that look alike. And **the model now yields a rate of forgetting per word**, not just a level, which turns "review things I'm bad at" into "review things about to be lost".

The filter itself was the easy part. What quietly determines whether any of it means something is the **observation model**: converting raw interaction — replays, spelling attempts, whether the answer was peeked at, whether the part of speech was right — into a continuous success signal. That's psychometrics by way of a penalty ladder, and every constant in it is another hand-tuned dial.

And then there is the part the animation below makes obvious. Treat the observation $R(t,x)$ as a measurement of $x$ and ask how much a new observation can actually tell us, i.e. how large $\partial R/\partial x$ is:

$$\frac{\partial R}{\partial x}=-t\,\lambda'(x)\,R_0(x)+\exp\!\big(-\lambda(x)t\big)R_0'(x)$$

Both terms carry a factor that vanishes as $x\to 1$: $\lambda'(x)\propto e^{-k_2x}$ and $R_0'(x)\propto e^{k_3x}$. **At the top of the scale the observation is flat in the state.** The Kalman gain collapses exactly where the system most needs to distinguish "genuinely mastered" from "overestimated", and the band where the derivative is appreciable moves with elapsed time, so a single fixed linearisation is wrong everywhere except by accident.

![The resolvable band drifts with elapsed time](/images/vocabrec-02-band.gif)

That is why the filter never performed as well as the model suggested it should. It wasn't a tuning failure: a saturating, boundary-degenerate observation is a poor fit for local linearisation, and the number of coupled hand-set constants — decay shape, drift and its reversion rate, penalty factors, observation variances — had grown past the point where changing one of them could be reasoned about. The pipeline was complicated in a way that produced no understanding.

## Stage 3: the ranking formula was never the hard part

The decision layer is a weighted sum of a few bounded sub-scores: current mastery, how fast the word is decaying, and word frequency (why spend repetitions on a word nobody uses?). Sigmoid normalisation keeps each term in $[0,1]$ and lets a term's steepness express how urgently that dimension should dominate. Parameter values are deliberately omitted here.

Then came the humbling part: the scoring formula moved the needle far less than the **constraints around it**.

- **Cooldown** — a recently served word is out of the pool no matter how urgent it is. Without it, a greedy urgency score feeds you the same seven words forever.
- **Oversample, then filter** — request several times the needed candidates, then apply cooldown, word-form filters and sentence-level checks; different practice modes need different multipliers because they discard different fractions downstream.
- **Recency truncation** — only sentences from the recent past count as material, because a sentence bank accumulated over months stops matching the learner's current level.

Monotony, not mis-ranking, is the failure mode of an everyday-use recommender. The least glamorous code did the most work.

To check what the ranking actually buys, I simulated the budget problem directly: 60 words following the same functional form as above (a gentler scale so that a 50-day horizon is interesting), ten review slots a day, and a word that falls far enough is treated as *lost* — it has to be relearned, not revived. Averaged over eight seeds:

| allocation rule | mean share of the vocabulary retained |
|---|---|
| naive urgency — always the lowest-retention word | 32% |
| fixed rotation, ignoring decay rates entirely | 40% |
| random slots | 51% |
| **lowest-retention word inside the revival band** | **66%** |

![How a fixed review budget is spent decides what survives](/images/vocabrec-03-schedule.gif)

The uncomfortable row is the first one: **naive urgency is worse than picking words at random.** Spending the budget on whatever has decayed most means spending it on sunk costs — words already past the point where one review revives them — while the words still inside the salvageable range quietly rot. What the deployed system actually does is gate the candidates by a window first and rank inside it, and this simulation says the *window* is doing the work, not the urgency weighting. Same budget, same decay law, and the retention outcome differs by more than a factor of two purely in how slots are allocated.

## Stage 4: cold start, and picking the wrong modality

Newly imported words have no history, so a filter has nothing to condition on and hands back a default. To give unseen words a sensible prior, I put a Gaussian process over a **vector representation of each word**, so an unseen word inherits proficiency from its neighbours — a Nyström approximation to keep it small, and a GP rather than a point model because with a few thousand points I wanted an interval.

Here is the honest lab report of that phase: 4,632 labelled words from one user, only 1,196 of them reviewed three or more times.

**Diagnose before you model.** Before training anything, check whether the representation carries the target at all. The strongest single dimension correlated with proficiency at 0.19; distance-weighted 10-nearest-neighbour prediction scored 0.205 MAE against a 0.205 mean-prediction baseline. Translation: **no gain from the raw representation.** Anything a model achieved would have to come from a learned transformation, and the ceiling would be low.

**Deep kernel learning beat the baseline, then lost its reason to exist.** Wiring a small residual encoder in front of the GP, end-to-end, moved MAE from 0.26 to **0.201** (about 23%). Then two things happened.

First, my evaluation was lying to me — twice. Anchor points were drawn from the full dataset, so at evaluation time the GP was often interpolating a word from *itself*, self-similarity of exactly 1: the reported 0.056 was a leak, the honest number was 0.274. Later I found a second bug: the DKL runs and the baselines were not even evaluated on the same subset of words, which had made the encoder look 19% worse than the baseline when it was in fact tying with it. **I spent more time on the harness than on the model, and every harness fix changed a conclusion.**

Second, once the inputs were fixed, the encoder's remaining advantage evaporated (0.157 vs 0.159 — inside noise), so it never shipped. A complicated model has to pay for its own deployment; a tie is a loss.

Two negative results worth keeping. A low-rank, LoRA-flavoured bottleneck behaved the opposite way it should (rank 128 → 0.207, rank 32 → 0.222), because LoRA *adapts pretrained weights*, whereas I was training a compressor from scratch: with nothing pretrained, a narrow path is just a bottleneck. And normalising a high-dimensional encoder output before an RBF kernel was actively harmful — after per-dimension standardisation, mean squared distance grows into the hundreds and the kernel collapses to zero. The encoder's own layernorms had already set the scale; adding normalisation on top was double-normalisation.

**Then I threw the features away.** Everything above used *acoustic* embeddings, speech encoder states of each word's audio. Eventually I asked the question I had been dodging: proficiency is mostly a property of **the word** — how rare it is, how hard it is — not of how it happens to sound. Checking that took an afternoon and was devastating. Dictionary difficulty ratings correlate monotonically with measured proficiency, 0.36 at the hardest rating and 0.76 at the easiest, and that *single scalar* correlated better (0.24) than the best of 512 acoustic dimensions (0.19). The ablation, same GP, same leak-free evaluation:

![Changing what goes in beat changing the model](/images/vocabrec-06-ablation.png)

Audio added nothing on top of that. Switching production from acoustic to **semantic embedding plus difficulty scalars** took the deployed estimate from 0.26 to about 0.155 — a bigger gain than every architecture experiment combined, achieved by changing *what goes in*.

The last number is the sobering one: the labels carry their own noise, per-word measurement error ≈ 0.16, so the achievable floor is near 0.16. Every variant, large or small, landed in 0.19–0.22. And the uncomfortable conclusion about the embedding prior itself: **difficulty scalars alone scored 0.159 against 0.155 for semantic-plus-scalars.** The elegant part — transferring proficiency between words through a vector space — bought roughly nothing. The information was sitting in a dictionary column the whole time.

## Stage 5: build students that can be wrong in ways we haven't seen

Every improvement above was measured on one user's 4,632 words, and the noise floor said the data, not the model, was the limit. So the question became: how do you get data for a decision that only becomes visible over weeks, without waiting years for real users to make mistakes?

The answer we settled on is a **virtual student system**: a cohort of simulated learners that the recommender trains and competes against.

![The virtual student system](/images/vocabrec-04-student.png)

A student is not a noise seed, it is a **blueprint**: seven categorical slots — vocabulary-size prior, memory core, confusion handling, context dependence, fossilisation, attention and rhythm, response style — plus a handful of continuous parameters. That grid is 8,640 structural combinations before any parameter jitter, and each student carries a structural code so results stay traceable. The cohort is deliberately split: about 70% sampled to look like plausible real learners, 20% uniform over the grid, 10% adversarial extremes, with 500 students for training and 200 held out on disjoint combination codes so a policy cannot memorise configurations.

Internally a student is seven composable mechanisms along one signal bus, each chosen to make a *specific* recommender mistake expensive:

- a **memory core** — Bjork-style storage versus retrieval strength with power-law forgetting, ACT-R multi-trace activation over the full exposure history, a four-stage discrete machine, or a hybrid. This is what decides that a review earned at $R\approx0.2$ is worth far more than a review earned at $R\approx0.95$, which is the mechanism that punishes a recommender for farming easy words to inflate its own score.
- a **confusion graph**, where phonetic and semantic neighbours interfere while *both* are half-learned: teach `adopt` and `adapt` in one round and accuracy on both degrades. The same graph transfers positively along word families, which is a legitimate cold-start lever.
- **sentence context**, so that the same word at the same latent strength scores 85% in a short familiar sentence with one blank and 20% in a long one with four — and, in reverse, a word "answered" only because context gave it away produces a perfect score with no real encoding gain. This is the mechanism that forces a recommender to decide *how many* blanks a sentence can carry, not just which words.
- **fossilised blind spots**: 2–8% of words stay wrong until explicitly corrected several times, including high-frequency ones with perfectly familiar neighbours — which exists specifically to violate the smoothness assumption my Gaussian process was built on.
- **attention, fatigue and patience**: a warm-up, a peak, then accumulating slips, and a patience budget that, once spent, ends the session and wastes the day. A recommender that pushes a wall of hard blanks doesn't get a lower score, it gets *no further data*.
- a **dual channel** response policy with independent acoustic and spelling strength, and a choice: type, record, skip as easy, or look it up. The overconfident skipper is in there on purpose — it injects high scores with high variance, which is exactly the sample that breaks a naive proficiency update.

One more contract matters: the student keeps its latent state and emits only **behaviour** — correct or not, retries, replays, skips, response time. The recommender never sees the truth it is being graded against, which is the only reason the evaluation means anything.

## Stage 6: what if the recommender is just a policy?

With a simulator that could produce 30-day histories in seconds, the state-estimation scaffolding stopped being a necessity. The obvious next question was the one this whole post has been circling: if the difficulty was *deciding what to serve*, why was so much machinery devoted to estimating a latent number first?

So the last stage throws the hand-modelled state away.

![The zero-EKF hierarchical policy](/images/vocabrec-05-policy.png)

Two encoders read raw interaction history: one compresses a single sentence of interaction, the second is a causal transformer over the session, producing $H_t$. Three levels are trained **as one policy**: a high level turns $H_t$ into a strategy latent plus a critic (and an auxiliary head that guesses the student's blueprint, as supervision only — it is a few percent of the reward and must never drive the policy); a mid level uses that latent to generate retrieval queries over the sentence bank's text and audio vectors and commits to **one sentence**; a low level, having seen that sentence in full, decides **which words to blank**. Sentence choice and blank mask are one joint action with one joint log-probability, optimised with PPO on simulated 30-day trajectories whose blueprints are resampled every episode.

This is the part where the honest accounting matters most, because most runs failed. One run reached a validation multiplier of 3.95× — above random at 3.39×, and **well below the hand-written heuristic's 5.90×**. Another collapsed outright: returns went negative around epoch 60 because the importance ratio was being computed past the horizon where it is still valid, so gradient updates were meaningless and the policy drifted into randomness. A third had a strong first epoch and then exploration drift dragged the multiplier to 0.41.

What finally worked was not a cleverer objective but **distilling the heuristic into the policy as a soft target** for the sentence picker, alongside critic calibration and a warm-up curriculum before the joint phase. Held-out 30-day benchmark, 32 simulated students, disjoint combination codes:

| policy | mastered-word growth over 30 days | sessions | early quits |
|---|---|---|---|
| random | 3.10× | 47.8 | 3.81 |
| hand-written ZPD heuristic | 5.59× | 91.9 | 0.59 |
| **trained joint policy (zero-EKF)** | **5.98×** | 87.0 | **0.28** |

Two caveats that belong in the same sentence as that table. The margin over the hand-written heuristic is **7%, not the 93% over random** that makes the number look impressive — the heuristic is genuinely strong, and the policy's clearest advantage is behavioural: it produced nearly the same amount of study while quitting the simulator less than half as often, i.e. it learned pacing. And the checkpoint is the best of several evaluated runs, which is exactly the kind of selection that flatters a result.

The auxiliary head sat at 37% accuracy over seven slots: the policy can predict *roughly* which kind of student it is facing, and that was never the point.

## What I would keep, and what is still open

Keep: the two-state filter and its shared drift term; the behavioural observation design; the candidate window and hard diversity constraints — which turned out to matter more than the ranking they gate; the leak-free evaluation harness, which earned its keep twice; and above all the simulated cohort, which is now the most useful thing in the project — it is the only part that makes a 30-day decision measurable in an afternoon.

Open: real users. Everything in the last table is simulator-side, and a policy trained on a simulator that I designed is a policy graded on my own theory of what learners do. Beyond that — the multi-user cold start that a population prior could fix, cross-modal coupling between pronunciation and listening, and whether the auxiliary student-profiling head is worth its cost at all.

Five things I would tell my earlier self:

1. **Diagnose the representation before training anything.** A kNN baseline told me in five minutes what a week of training would not.
2. **Build the leak-free evaluation before the model.** Two of my "results" were bugs, both in the harness.
3. **Choose features by what the target depends on, not by what you can already extract.** I had 512 acoustic dimensions and needed a dictionary difficulty rating.
4. **Find the noise floor**, so you know when to stop tuning architectures.
5. **Give the baseline everything it needs before declaring the learned policy a win.** Mine beat my policy for most of a year.

*Numbers are my own measurements on a single-user dataset and on a simulator I designed; treat them as a design log, not a benchmark. Formulas are shown where they carry the idea, but the deployed parameter calibration and scoring weights are deliberately omitted.*
