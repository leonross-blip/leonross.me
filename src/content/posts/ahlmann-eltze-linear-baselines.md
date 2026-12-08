---
title: "Deep perturbation models still lose to linear baselines"
date: 2026-10-06
type: paper
status: read
summary: Five single-cell foundation models and two purpose-built deep models fail to beat "predict the average" on held-out perturbations. The lever turns out to be the data, not the architecture.
link: https://doi.org/10.1038/s41592-025-02772-6
tags: [perturbation, single-cell, foundation-models]
---

Ahlmann-Eltze, Huber and Anders (EMBL Heidelberg) set seven models against two deliberately stupid baselines, on the two tasks that matter if you want a model to help you choose experiments: predict the effect of perturbing a gene nobody has perturbed before, and predict a pair of perturbations from the two singles.

The baselines are "predict the average of the training perturbations" and "add the two single effects together". The latter has zero parameters. Neither was beaten. Five single-cell foundation models pre-trained on tens of millions of cells, plus GEARS and CPA, both built for this exact task, all came in at or behind them.

## What actually produced the result

The one thing that did work is worth sitting with. Their own linear model gives every gene a short vector and every perturbation a short vector, then fits one small matrix by least squares. Plugging in perturbation vectors taken from *the same screen run in a different cell line* made it the best model in the paper.

So the unseen genes had a description from somewhere, and the baselines had none. That is a real result, but it is also a slightly unfair fight — the seven deep models were never handed the second screen, so we do not know whether they would have caught up given it.

## Where I think the paper is strongest, and where it overreaches

The authors' explanation is that pre-training is observational and interventional prediction is a different thing. Watching which genes co-vary in unperturbed cells does not tell you which gene drives which, because of confounding. That is sound in principle, and the cross-cell-line result supports it, but the paper cannot separate "the signal isn't in the data" from "the models can't extract it". In Fig 2C, gene embeddings from scGPT and scFoundation did modestly beat the mean inside the linear model — a simple read-out pulled out signal the full models missed. Partly data, partly extraction, and the paper doesn't settle the split.

The part I'd defend hardest is the methodological one. Earlier papers in this area compared against baselines that were quietly weak: scGPT's own linear baseline effectively reverted to predicting no change, and CPA was never tested on unseen genes at all. The ordering collapsed once everything faced "add the two effects". Pick the baseline a sceptic would pick, before you train anything.

## What I'd do next

The obvious follow-up is to reproduce their linear model on one Replogle split, then swap the gene embeddings for ESM-2, scGPT and Achilles features and ablate. Two weeks, and a real result either way.

The question underneath it, which this paper opens rather than answers, is how good a surrogate model actually has to be before an active-learning loop pays for itself. Active-learning work suggests "not very, if you keep updating it". This paper suggests "don't expect a pre-trained model to give you a head start". The gap between those two positions is a project.
