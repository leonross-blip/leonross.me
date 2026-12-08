---
title: "BioDiscoveryAgent: prior knowledge beats a cold-started model"
date: 2026-10-19
type: paper
status: reading
summary: An LLM picks the next batch of genes with no surrogate and no acquisition function, and beats Bayesian optimisation by 21%. The interesting result is buried in a figure about when that advantage runs out.
link: https://arxiv.org/abs/2405.17631
tags: [perturbation, active-learning, llm-agents]
---

> **Reading in progress.** Through the method and results; still to write up the comparison against hit-seeking acquisition rules on the one screen the two papers share.

The usual way to choose which genes to knock out next is to train a small model on the results so far and let a scoring rule rank what is left. This paper does away with the model entirely. An LLM is given the experimental set-up as text, asked for a batch of genes, shown the results, and asked again, for five rounds of 128 genes. It finds 21% more hits than the best of those scoring rules, and 46% more when only hard, non-essential genes are counted.

The gene *name* is the whole representation. No covariates, no features, no embeddings; everything else is what the model already knows about that name. That is the sharpest contrast with the baselines, whose network sees each gene as a feature vector and knows nothing about what it is.

## The results worth separating out

**The tools barely matter, and that inverts the obvious reading.** The headline number is the no-tools configuration. For the strongest model, literature search and pathway lookup made no significant difference and sometimes hurt. Tools help the small cheap models — which tells you the value is the prior knowledge in the weights, and the wrapper only matters when the model is weak.

**One screen in the six is unpublished.** The worry here isn't overfitting, it's memorisation: a model may have read the published screens' hit lists in pre-training and "predict" them by recall. The unpublished screen can't be in either the weights or the literature tool, and it is where the agent's lead is largest. That is the strongest evidence in the paper.

**Their own Fig. 3 is the most interesting thing in it.** Over 30 rounds, prompt-only wins early and observations-only overtakes it later. Prior knowledge gets you off the cold start; data takes over once there is any. That is an argument for a hybrid — LLM proposes the first round or a shortlist, a calibrated surrogate ranks after — and nobody appears to have run it.

**Keep the scale in view.** After 640 genes the best configuration has found 9.5% of the true hits, against 3.7% for random. "21% more" is relative to the best baseline, about 17 extra hits per dataset. Also worth noting that their scripted "human" baseline — going down known pathways — did about as well as random.
