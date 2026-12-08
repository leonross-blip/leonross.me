---
title: "SP-FM: make the starting point depend on the perturbation"
date: 2026-11-12
type: paper
status: reading
summary: Generative models for perturbation response fail on conditions they have never seen. This one argues the problem is architectural — every condition starts its journey from the same place.
link: https://arxiv.org/abs/2601.11827
tags: [perturbation, single-cell, generative-models]
---

> **Reading in progress.** Through the method and the experiments; the generalisation analysis and the imaging results are still open.

Flow matching trains a model to carry one distribution onto another along a learned path, and for perturbation response that means starting from random noise and ending at the population of cells a given perturbation produces. The diagnosis here is that these models always start from the same fixed noise, so every condition is learned as a separate journey from the same starting point and nothing is shared between similar perturbations. The fix is to predict the starting distribution from the condition too, as a mixture whose modes depend on the perturbation descriptor. Similar perturbations then start close together, and an unseen one can be reached by a short correction from where its neighbours began.

## What I want to know before I'd use it

**There is no floor and no ceiling on the metrics.** The reported gains are small relative to their own error bars, and without a positive control — half the real cells scored against the other half — there is no way to tell whether a gain is meaningful at all. That is the standard the calibrated-metrics work sets, and this paper doesn't meet it yet.

**It reports no per-prediction uncertainty.** If you wanted this as the predictor inside an experiment-selection loop, that is the missing piece: a policy choosing the next batch needs to know where the model is unsure, and it isn't obvious how you'd get that out of this architecture short of ensembling.

**The imaging and expression models are separate.** Two models on two datasets, with nothing linking the cheap readout to the expensive one. That link is the gap I keep arriving at from different directions.
