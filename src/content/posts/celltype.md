---
title: "CellType"
date: 2026-11-19
type: company
status: tracking
summary: Cells as sentences, so a language model can be trained on expression profiles directly. The purest venture form of the virtual-cell thesis. Tracking.
tags: [ai-drug-discovery, techbio, single-cell]
---

> **Tracking.** A profile from public sources and one read of their technical posts, not yet a worked view.

The technical core is representing a cell's expression profile as an ordered sentence of genes, so that a language model can be trained on it directly rather than building a bespoke single-cell architecture. That lets them inherit the whole LLM scaling stack. The commercial claim is virtual perturbation screening — test in silico before the wet lab.

It is the most interesting *methodological* bet I have seen in this cohort, because it says single-cell biology is a sequence-modelling problem and borrows the stack wholesale. It also sits directly on the data supply chain I already track.

**The two questions.** Does the sentence tokenisation actually beat purpose-built architectures at scale, or is it a convenience that plateaus? And virtual-cell models are only as good as their perturbation data — where does theirs come from, and is it a moat or a rented input? There is also the maximalist-versus-tools-first tension: "agentic drug company" implies owning a pipeline, while the disclosed traction is pharma services.
