---
title: 'A Survey of MSA Methods (5): Information Bottleneck'
date: 2026-12-27 10:00:00
updated: 2026-12-27 10:00:00
categories: Papers
tags:
  - MSA
  - Information Bottleneck
description: 'Picking the series back up: five papers built around the information bottleneck, from the variational IB to bottleneck-style fusion for multimodal sentiment analysis.'
---

Picking the series back up~ This chapter covers five papers built around the information bottleneck (IB): the classic variational IB, a bottleneck from the video world that shaped later fusion models, and three papers that bring the idea into multimodal sentiment analysis.

<!-- more -->

#### 5. Information bottleneck

A one-line reminder of the idea. Given an input $X$ and a label $Y$, IB looks for a representation $Z$ that keeps what is useful for the task and throws away the rest:

$$
\max_{Z}\; I(Z;Y)-\beta\, I(Z;X)
$$

The first term asks $Z$ to be sufficient for the label, the second asks it to be minimal, and $\beta$ trades the two off. For multimodal data this is attractive because every modality carries noise and the modalities repeat each other a lot.

##### (1) Deep Variational Information Bottleneck (ICLR 2017)

**Tags:** variational bound, the starting point

**Problem addressed:** The IB objective is written in terms of mutual information, which cannot be computed directly for deep networks.

**Main work:** The paper derives a variational bound of the IB objective. The encoder outputs a Gaussian distribution instead of a point, a sample is drawn with the reparameterisation trick, and the loss becomes a cross-entropy term plus $\beta$ times a KL term to a prior. This makes IB trainable with ordinary SGD. The paper also shows that models trained this way generalise better and are more robust to adversarial attacks.

**Task:** image classification

##### (2) Attention Bottlenecks for Multimodal Fusion (NeurIPS 2021)

**Tags:** transformer, fusion bottleneck

**Problem addressed:** Most multimodal models still fuse late. Letting every token of one modality attend to every token of the other is expensive, and nothing forces the model to be selective about what crosses modalities.

**Main work:** The Multimodal Bottleneck Transformer (MBT). Inside a layer, information between modalities has to pass through a small number of bottleneck latent units. Each modality therefore has to condense what is relevant and share only what is necessary. Fusion is also restricted to the later layers. The result is better fusion at a lower computational cost.

Note that this is an architectural bottleneck, not an information-theoretic one: there is no mutual information term in the loss. But it turned out to be a very reusable design, and (4) below is directly inspired by it.

**Task:** audio-visual classification

**Datasets:** AudioSet, Epic-Kitchens, VGGSound

##### (3) Multimodal Information Bottleneck: Learning Minimal Sufficient Unimodal and Multimodal Representations (IEEE Transactions on Multimedia 2023)

**Tags:** IB, minimal sufficient representation

**Problem addressed:** The fused multimodal embedding can be redundant, discriminative unimodal information can be ignored during fusion, and the unimodal representations themselves contain noise that hurts the learning of cross-modal dynamics.

**Main work:** The multimodal information bottleneck (MIB) inherits the general IB: it maximises the mutual information between the representation and the target while constraining the mutual information between the representation and the input. Three variants are developed, early-fusion MIB, late-fusion MIB and complete MIB, which place the information constraint at different points of the pipeline (on the unimodal representations, on the fused one, or both).

**Tasks:** MSA and multimodal emotion recognition

**Code:** [https://github.com/TmacMai/Multimodal-Information-Bottleneck](https://github.com/TmacMai/Multimodal-Information-Bottleneck)

##### (4) Denoising Bottleneck with Mutual Information Maximization for Video Multimodal Fusion (ACL 2023)

**Tags:** bottleneck fusion, mutual information maximisation

**Problem addressed:** Videos are long, and the visual and audio streams are full of redundancy and noise. Earlier denoising methods suppress this at the risk of losing critical information.

**Main work:** The denoising bottleneck fusion (DBF) model has two parts that keep each other in check. A bottleneck with a restrained receptive field, in the spirit of MBT, filters out noise and redundancy. A mutual information maximisation module then pushes the fusion result to stay informative about each unimodal input, by telling matched pairs apart from negative samples, so that the bottleneck does not filter out the key information.

**Tasks:** MSA and multimodal summarisation

##### (5) Robust Multimodal Sentiment Analysis via Double Information Bottleneck (Information Fusion 2026)

**Tags:** IB, Rényi's entropy, attention bottleneck fusion (this one is my own paper 😊)

**Problem addressed:** Two things at once. Noisy unimodal data is not learned well enough, which corrupts the cross-modal interactions built on top of it. And fusion tends to discard discriminative unimodal information while keeping redundant multimodal information.

**Main work:** DIB puts a bottleneck at both places. First, each modality goes through an IB implemented with the low-rank Rényi's entropy functional, which compresses task-irrelevant noise and keeps the discriminative part. Compared with the usual Shannon-entropy formulation, it is more robust to different noise sources and stays tractable for high-dimensional data. Second, the modalities are fused through an attention bottleneck, which gives a compact multimodal representation that still captures how the modalities complement each other.

**Task:** MSA

**Code:** [https://github.com/Taylor-HHT/DIB](https://github.com/Taylor-HHT/DIB)

### Takeaways

1.  "Bottleneck" means two different things in these papers. In (1) and (3) it is a mutual information term in the loss. In (2) and (4) it is a narrow place in the architecture that information is forced through. They are complementary, and (5) uses one of each.
2.  Where the bottleneck sits matters: on each modality before fusion (denoise first), on the fused representation (remove redundancy), or both.
3.  The hard part is always estimating mutual information. The papers above use a variational bound, a contrastive estimate, or a matrix-based Rényi's entropy, and the choice decides how stable training is and how well the method scales.
