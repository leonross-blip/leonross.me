---
title: "LocoGen: a second knob for where to push, not just how hard"
date: 2026-11-26
type: paper
status: reading
summary: Guidance methods for DNA design all turn one dial, which is why they reward-hack. Splitting evaluation into three axes exposes the cheating.
link: https://arxiv.org/abs/2610.41736
tags: [sequence-design, generative-models, benchmarking]
---

> **Reading in progress.** Through the introduction, the two modules and the diagnostic section; the robustness and ablation results are still open.

Designing a 200-base-pair enhancer that drives a target expression level is posed as property-conditioned generation: a diffusion model proposes DNA, an activity predictor steers it. The field scores the result on one number, predicted activity. The claim here is that a single reward hides reward hacking — a model can raise the score by distorting motif structure rather than by making a better enhancer.

The real contribution, as I read it, is an evaluation decomposition rather than a model. Split the score into property, novelty and plausibility, and a region appears where all three hold at once and no existing method lands. Then the method follows from the diagnosis: regulatory grammar is spatially non-uniform, so off-distribution pressure should act on the permissive background and leave the motif positions alone.

## The question I'd put to the authors

The held-out activity oracle is still a learned predictor trained on the same data as the guidance model. If the two share blind spots, a sequence could satisfy all three axes and still fail in a cell. How much of the three-axis framework is there to catch hacks the *oracle* cannot see — and does plausibility carry that weight precisely because it is the only axis not computed by a neural network?

The shape of the idea transfers beyond DNA. A mask that protects what the model relies on and opens up the rest is the same question as deciding which dimension of an experiment it is safe to spend budget on.
