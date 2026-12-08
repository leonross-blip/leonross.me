---
title: "GeneDisco, and the sentence everything else is built on"
date: 2026-10-19
type: paper
status: read
summary: The benchmark that turned "which experiment next" into a machine-learning problem. Its most useful output is a trade-off it names in the last paragraph and does not resolve.
link: https://arxiv.org/abs/2110.11875
tags: [perturbation, active-learning, benchmarking]
---

Strip the notation and GeneDisco is a regression plus a shopping rule. The regression maps a gene's feature vector to how much knocking it out changes a readout, trained on the genes tested so far. The shopping rule picks which untested genes to test next. Repeat. Every symbol in the paper is a name for one piece of that loop.

The contribution is not a method. It is four real CRISPR screens where every answer is already known, replayed as if unknown, with nine existing acquisition rules wired into one codebase so they can be compared honestly without a lab.

## What it gets right

Framing the problem as *batch* active learning rather than reinforcement learning is correct and worth being precise about: testing a gene doesn't change the other genes, so you are buying information, not changing the world. Active learning is not a new kind of learning — it is supervised learning plus a strategy for spending a limited label budget.

The honest comparison is also right. They test off-the-shelf rules not designed for this task, so anything claiming to be purpose-built has something to beat.

## What it leaves on the table

Three things, and they are the reason this paper is interesting rather than finished.

**The objective is model accuracy, not hits.** They say in one sentence that "maximising the number of discovered targets" might also make sense, then never use it. That single sentence is what later hit-seeking work is built on. The two goals genuinely conflict: exploration rules build a better model and find fewer hits, and the paper's own last paragraph says managing that trade-off "may warrant research".

**Context is assumed away.** The covariate slot for cell type or donor is empty in every experiment, because each screen is one cell system. So the model only ever knows "this gene, in this system", and cannot transfer. For the diseases I care about that is fatal rather than inconvenient — HLA-B\*27:09 differs from B\*27:05 by one amino acid and loses the ankylosing spondylitis association, and a knockout-level, context-free framework cannot represent that distinction at all.

**Each screen is collapsed to one number per gene.** Schmidt has two readouts and two donors; those become separate benchmark configurations rather than being modelled jointly. Within a screen there are several guides per gene plus replicates, so each label has a spread that says how much to trust it, and the spread is discarded — while the limitations section admits label noise matters.

## Where it leaves me

The surrogate here is a one-hidden-layer MLP with early stopping, deliberately small because the paper compares picking rules and not models. That is the same shape as the first network I built from scratch, which makes the natural next step clear: reproduce one baseline on one screen with their open code, then ask whether swapping the gene descriptor matters more than swapping the acquisition rule. The paper itself says the ranking of rules is not stable across descriptors, and never says which descriptor is best.
