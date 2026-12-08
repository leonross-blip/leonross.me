---
title: "Many Needles in a Haystack: ranking by probability of clearing the bar"
date: 2026-11-13
type: paper
status: reading
summary: An acquisition rule that asks which gene is most likely to clear a threshold, rather than which has the biggest expected effect. Reading in progress — notes so far are on calibration and what "hit" means.
link: https://arxiv.org/abs/2605.10196
tags: [perturbation, active-learning, experimental-design]
---

> **Reading in progress.** I have been through the method and the results; the batch-protocol section and the recall-versus-calibration figure are still open.

Most acquisition rules ask the wrong question for a screen. Uncertainty sampling asks what the model is least sure about, which spends experiments on possibly boring genes. Expected improvement and UCB ask what has the biggest expected effect, which chases big swingers. Probability-of-Hit asks what is most likely to clear the bar at all — 90% sure of a 6 beats 50% sure of a 30 when the threshold is 5. That matches what a screen actually wants, which is a long hit list, cheaply.

The genuinely new piece is the objective rather than the machinery. The loop is standard active learning and the surrogate is unchanged; what is imported is a decision-theory idea, threshold exceedance instead of a global optimum, because the biological goal is many targets and the optimisation goal is one best point.

## Where my notes have gone so far

**Calibration is a sharper constraint here than for other rules.** The uncertainty is never measured, it is inferred from how far a gene sits from tested genes in embedding space plus an assumed smoothness. If the embedding doesn't capture what makes two genes behave alike, the similarity structure is wrong and every uncertainty estimate built on it is wrong too. And unlike UCB, this rule has no knob to turn when you distrust it — it reads the tail of a Gaussian, the part of any distribution with the least evidence behind it.

There is a defence worth knowing: scaling every uncertainty by the same factor leaves the ranking unchanged, so uniform overconfidence is harmless. What breaks it is non-uniform miscalibration, which is exactly what a misspecified kernel produces.

**"Hit" means three nested things and the paper only claims the first.** A measurement clearing a number set in advance; a real effect in the dish; a drug target. The results are retrospective, run on fully measured screens with the answers hidden, so the claim is "for the same spend you find more things that clear the threshold", not "you find drugs".

**The benchmark setting is not the setting the method is for.** The evidence comes from screens that were already run genome-wide, with the budget constraint simulated by hiding answers. The method matters where the full screen genuinely cannot be run — scarce primary cells, combinations, context explosion. That gap is my main question for the authors.
