---
title: "The cell sorter is already an allocation policy"
date: 2026-11-10
type: paper
status: read
summary: Sorting cells on a cheap phenotype before sequencing buys 20-fold coverage of the perturbations you care about. It is also a hard-coded allocation rule that nobody has tried to learn.
link: https://doi.org/10.64898/2026.08.17.745330
tags: [perturbation, single-cell, experimental-design]
---

Perturb-seq knocks out a different gene in each cell of a pooled population and then sequences the RNA of every cell, so each perturbation comes back with a full expression profile rather than a single number. Run at genome scale it spreads its cells evenly over about 20,000 genes, when in any one biological question only a handful of knockouts move the phenotype you care about. Regev's group at Genentech sort first: take the bottom and top 5% of cells by surface MHC-I, and sequence only those. Perturbations that move the marker pile up in the sorted bins and come back in tens to hundreds of cells, where an even spread would give about four.

## The arithmetic is stronger than their pitch

They lead with "20-fold greater coverage". Their own numbers say more than that. 277,152 single-guide cells over 59,545 guides is about 4.7 cells per guide, roughly 7 per gene per gate, against a modelling threshold of 18. Uniform sampling would not have cleared the bar for *anything*.

What makes the sort work as an allocation rule is that the cheap measurement is applied to every cell. Exhaustive and cheap feeding selective and expensive. If the cheap measurement were not exhaustive, the allocation problem would just move up a level.

## Two things I'd push back on

**"Screens are too expensive" is a contestable pitch.** Replogle ran genome-wide Perturb-seq in K562 with 2.5 million cells in 2022. Scarcity is only irreducible where the cells themselves are limited — iPSC-derived, primary, in vivo — or the readout is expensive per unit, or the space is combinatorial, or each round takes weeks whatever the budget. That last one is the only thing money cannot buy away, which is why the honest motivation for this kind of work is scarcity rather than cost.

**The survivorship problem is worse than missing data.** Their modules include ribosome and proteasome genes. Those cells are present *because the edit failed to work properly*. So the measured effect for an essential gene is a diluted version of the real one, diluted by an unknown and gene-specific amount. If a surrogate model is trained on data censored at the top end, its view of the effect-size distribution is wrong precisely in the tail — which is the region an acquisition function cares about. It would systematically under-predict the biggest hits.

They also criticise manual literature review for familiarity bias, then hand interpretation to a system that is by construction literature-grounded. The sharper statement is that the screen itself is genuinely unbiased, because anything that moves the marker gets in however obscure it is, and the bias only re-enters at the final step where the modules are read against the existing literature. How much that costs you depends on the model and on what it can reach.

## The thing worth carrying

A percentile gate is a real-time allocation policy that is fixed and unlearned: a hard-coded "bottom 5%, top 5%" rule on one cheap feature, set before the experiment and never updated. Modern sorters read several channels at once. Would a learned, multi-dimensional gate keep more regulatory signal per cell spent? That is testable on existing data — take a dataset with both the cheap signal and the full profile, and compare what each rule would have kept.

One more, from the opposite direction. 190 of the 221 perturbations they modelled were never significant in the bulk screen. A hit-seeking acquisition function discards exactly those, yet correlated moderate effects are what pin down which genes share a pathway. Cheap measurements may be enough for hits; structure may need depth. That is an argument for spending fidelity on what you are trying to learn, not just on where the signal is.
