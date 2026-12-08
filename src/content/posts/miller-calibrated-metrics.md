---
title: "The models weren't broken, the ruler was"
date: 2026-10-19
type: paper
status: read
summary: Perturbation benchmarks had a negative control and no positive control. Add one, and the metrics everyone uses turn out to be unable to tell signal from no-signal.
link: https://doi.org/10.1038/s41587-026-03307-w
tags: [perturbation, single-cell, benchmarking]
---

A perturbation model takes an instruction like "knock down gene X in these cells" and predicts the whole expression profile that would result, meaning roughly two thousand numbers, one per gene. Benchmarks score that prediction against the real measured profile. In a wet lab you would not trust an assay that cannot tell a positive control from a negative one, and Miller and colleagues at Shift Bioscience point out that these benchmarks have been doing exactly that for years.

The negative control was always there, under a different name. The mean baseline — predict the average perturbed profile, the same vector whatever gene you knocked down — provably contains no perturbation-specific information. It is the floor. What was missing was a ceiling: how well could *anyone* do on this data, given its noise?

## Building a ceiling

Their positive control is almost embarrassingly simple. Take all the cells that got perturbation X, split them at random in half, and use the average of half A as the "prediction" for half B. Same biology, independent noise. No prediction can honestly beat that, because every prediction is scored against half B and inherits the same noise.

Then the fun part. On Replogle's K562 data, where a typical perturbation moves about three genes out of two thousand, that positive control *loses to the mean baseline on MSE* for about 95% of perturbations. It holds the real signal and still loses. That isn't an argument about signal dilution, it's a demonstration of it: squared error over two thousand genes is dominated by the nineteen hundred that didn't move, where "predict no change" is nearly perfect.

The fix is to blend the two gene by gene, weighted by the probability that the gene is differentially expressed at all. Perturbed genes take the duplicate's value, unchanged genes take the mean baseline's. That blend is the ceiling the rest of the paper uses.

With a floor and a ceiling in place you can finally score the metric itself, by asking what fraction of the gap between knowing nothing and knowing everything that metric actually uses. On most of their datasets the two measures everyone reports, mean squared error and the correlation with the change from control, use almost none of it, which means a model's score on them carries very little information about whether it learned anything.

## What it changes about Ahlmann-Eltze

His numbers stand. His conclusion doesn't. Read him as "on these metrics, nothing beats the mean", not "the models learned nothing". Under calibrated metrics, even the older models mostly clear the uninformative baselines.

## Two cautions I'd keep

Better than an *uninformative* baseline is a much lower bar than good. The paper never says how far the models sit below the ceiling it just built, and the additive baseline is still close to unbeatable on combination data. "Hope" is the right word; "the models work" overshoots.

And Miller and Mejia are at Shift Bioscience, which builds perturbation models. The argument stands on its own and every dataset is public, so anyone can re-run it — but read it with the scepticism you'd give a broker note on its own stock.

## What I took from it for my own work

Every result I report now carries one effect-weighted or rank metric beside the standard one, and a positive control built from the data's own replicate noise. A result should be stated as a fraction of what was achievable, not as a bare number.
