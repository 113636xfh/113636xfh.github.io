---
title: "[Project Notes] Heterogeneous Multi-Agent Pursuit–Evasion: Rules First, Residual RL Second, an Auction in Between"
date: 2026-12-03
categories:
  - Technical Summary
tags:
  - multi-agent-systems
  - pursuit-evasion
  - reinforcement-learning
  - task-assignment
  - potential-fields
toc: true
toc_sticky: true
header:
  teaser: "My master's thesis system: two pursuer types, a probabilistic search field, a residual policy that only corrects a rule-based baseline, and a Bertsekas auction deciding who does what."
---

This was the system behind my master's thesis: a simulation of **heterogeneous cooperative pursuit–evasion**. Two types of pursuers have to find, watch and catch evaders in a bounded field full of obstacles.

The implementation has three layers:

1. rule-based path planning for **search** and **monitoring**;
2. a **residual** reinforcement-learning policy that only corrects a rule-based pursuit controller;
3. a **Bertsekas auction** that assigns pursuers to tasks and re-assigns them while the episode runs.

The code is not public yet, so this post describes the mechanism and shows what the runs look like.

## The scenario

A $[0,800]^2$ field, one rectangular and one circular obstacle, three pursuers and two evaders, differential-drive kinematics controlled in $(v, \omega)$ — so agents cannot strafe, and "turn to face the gap" costs time. Each agent sees a fixed 14-dimensional local observation: relative distances and bearings to the other agents, its own speed state, and the nearest obstacle information. Each episode runs up to 1000 steps; success means every evader is inside a capture radius long enough to count as caught.

Two pursuer archetypes matter:

- **D-type** — higher attack speed, better at closing distance and holding a capture;
- **M-type** — higher cruising speed, better at sweeping area and taking flanking positions.

Nothing in the code labels an agent "D" or "M" at the task level. The roles only exist as physical parameters, and the assignment layer has to discover the division of labour from them.

![Search phase: the posterior probability field resolving as pursuers sweep](/images/pe-01-search.gif)

*Early phase of a run. The grid is the posterior probability that an evader is in that cell — red high, blue low. Unsearched area stays red; as pursuers sweep it, probability mass collapses into the remaining white/blue pockets.*

## Search and monitoring stay rule-based

Search is treated as an **information-gathering** problem rather than a control problem. The field maintains a posterior $P(g)$ over a $100 \times 100$ grid; a cell's contribution to a pursuer's search value is its probability mass discounted by how long that pursuer would need to reach it:

$$V_i^{sea} = \alpha_s \sum_g \frac{P_{t+1}(g)\,\Delta S}{\left(\|x_g - p_i\| / \bar v_i\right)^2 + \varepsilon_\tau}$$

Speed $\bar v_i$ appears in the denominator, so a fast agent automatically prefers far, high-mass regions and a slow one prefers nearby ones. No role tag, no hand-written heuristic per type.

Once an evader has been detected, switching to **search** is wasteful and switching to **capture** is premature: the target slips away the moment the pursuer stops at the edge. Monitoring is therefore its own task — hold an annular patrol band around the last known position, close enough to keep observing, far enough not to scare the target into a flight that costs more than the information gains.

![Eight frames of one run](/images/pe-03-frames.png)

*A run from the main experiment, sampled at steps 0–700. The field shrinks (search), then the picture empties and the action moves to one corner (monitoring and capture). Dashed lines mark current task assignments.*

## Pursuit: a rule baseline, and a residual that only corrects it

For the pursuit task itself I did not ask a policy to fly the agent. A rule-based controller provides the action, built from a **predictive encirclement** guidance force:

$$\mathbf{F}_i^{guide} = w_r\,\hat{\mathbf{e}}_{ie} + w_v\,\hat{\mathbf{v}}_e$$

where $\hat{\mathbf{e}}_{ie}$ is the line-of-sight unit vector toward the target and $\hat{\mathbf{v}}_e$ is the target's velocity direction. The second term makes it interception rather than pursuit: aim where the evader is going, not where it is. Adding obstruction, boundary and teammate-separation repulsions gives the base force $\mathbf{F}_i^{base}$.

Reinforcement learning enters as a residual on top of that baseline:

$$\mathbf{u}_i = \Pi_{\mathcal{U}}\Big(\mathbf{u}_i^{base} + \eta \cdot \mathrm{clip}(\Delta\mathbf{u}_i,\ \pm c_k)\Big),\qquad \Delta\mathbf{u}_i \sim \pi_\theta(\cdot \mid \mathbf{o}_i)$$

Three deliberate constraints:

- a **fixed fusion gain** $\eta$, so the learned term can never outvote the rules;
- a **clip bound $c_k$ annealed from small to large**, which keeps the policy near the baseline while the value estimates are still garbage and releases capacity later;
- a **projection $\Pi_{\mathcal{U}}$ onto the feasible set** (speed, turn rate, safety margin), so an out-of-distribution residual cannot produce an infeasible command.

With training done (IPPO, agents trained independently on a shared network), the measured effect was a drop in mean completion steps from **829 to 639** against the pure rule baseline — about 23%, obtained without ever removing the rules.

![Capture phase](/images/pe-02-capture.gif)

*Late phase of a run, cropped to the active corner. The magenta agent is the evader; the red boxes are the capture markers. The evader is not scripted-random: it runs a three-stage policy — free manoeuvre while no pursuer is within detection range, position-flee once one is, and directional breakout along the widest angular gap in the encirclement once two or more pursuers are warning-range close.*

## Who does what: a Bertsekas auction

Task assignment is an assignment problem; instead of solving it with a centralised Hungarian step every few ticks, each pursuer participates in a **Bertsekas-style auction** with a net-value

$$q_{ij} = u_{ij} - p_j$$

where $u_{ij}$ is the value for pursuer $i$ of task $j$ and $p_j$ is that task's current price. Bidding raises the price of contested tasks by the gap between a bidder's best and second-best option plus $\epsilon$, and empty tasks are re-opened for later rounds, which is what makes many-to-one assignment possible (two pursuers capturing the same evader, one monitoring).

The heterogeneous value functions are where the role structure lives. Capture value scales with the agent's attack speed $\eta_i^{atk}$; monitoring value scales with **its reciprocal**; search value scales with $\bar v_i$ inside the time-discount term:

$$V_{ij}^{cap} \propto \frac{\bar v_i}{v_j^{atk}}\cdot\frac{\eta_i^{atk}}{d_{ij}+\varepsilon_d}, \qquad V_{ij}^{mon} \propto \frac{\bar v_i}{v_j^{atk}}\cdot\frac{1}{(d_{ij}+\varepsilon_d)\,\eta_i^{atk}}$$

So D-types win capture bidding and M-types win monitoring bidding, purely from physics. Re-assignment is triggered by a fixed period, by events (a target appearing/disappearing, an agent being disabled) and by an improvement test with a switching cost and a stability margin — without the margin the auction oscillates and agents spend the episode changing their minds.

![Task switching timeline](/images/pe-04-timeline.png)

*Assignment history for one run: all three pursuers search, then hold monitoring, then capture, with two brief re-assignments later when the picture changes.*

## What held up, what did not

Across the batch of runs: **capture rate 97.0%**, mean completion 652 steps (std 190), and **zero** obstacle collisions or boundary violations — that last one is entirely the projection $\Pi_{\mathcal{U}}$ and the repulsion terms, not the learned part.

Configuration comparisons were more informative than the headline number. With two D-types and one M-type, a clean division of labour emerged on its own. Replacing the M-type with a third D-type left the team mobile enough to chase but too slow to search: the belief field stayed red far longer. The opposite composition (two M, one D) produced a lot of energetic, useless manoeuvring and weaker capture. The auction did not create that division of labour; it exposed a difference that the kinematics already contained.

What I would not defend:

- Everything is simulation, and the evaders are scripted, so "capture rate" measures the pursuer stack against a fixed adversary model, not against an adaptive one.
- The posterior field is a shaped heuristic density, not a filter with a claimed optimality.
- The residual policy's benefit (23%) is measured in one simulator I designed; the transferable claim is the *pattern* — rules carry safety and feasibility, learning carries the small optimisation on top — not the number.

All numbers in this post come from my own experiments on this simulator.
