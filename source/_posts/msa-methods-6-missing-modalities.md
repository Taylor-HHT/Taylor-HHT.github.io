---
title: 'A Survey of MSA Methods (6): Missing Modalities'
date: 2026-12-27 11:00:00
updated: 2026-12-27 11:00:00
categories: Papers
tags:
  - MSA
  - Missing Modalities
description: 'What to do when a modality is missing at test time: seven papers, from cyclic translation and imagination networks to diffusion-based recovery.'
---

Real multimodal data is rarely complete: a microphone fails, a face is occluded, the speech recogniser drops words. This chapter goes through seven papers on what to do when a modality is missing or corrupted.

<!-- more -->

#### 6. Missing modalities

Roughly, there are two routes. One is to **recover** what is missing (by translation, imagination, reconstruction, graph completion or diffusion) and then predict as usual. The other is to **not recover** and instead learn a representation that holds up on its own, for example by leaning on the most reliable modality.

##### (1) Found in Translation: Learning Robust Joint Representations by Cyclic Translations Between Modalities (AAAI 2019)

**Tags:** translation, cycle consistency

**Problem addressed:** Joint representations that need every modality as input are sensitive to noisy or missing modalities at test time.

**Main work:** The Multimodal Cyclic Translation Network (MCTN). The key insight is that translating a source modality into a target modality produces an intermediate representation that already carries joint information about both. A cyclic translation loss (forward from source to target, and backward from the predicted target to the source) makes this representation keep as much information as possible from all modalities. A hierarchical version handles three modalities. Once trained with paired data, only the source modality is needed at test time.

**Task:** MSA

**Datasets:** CMU-MOSI, ICT-MMMO, YouTube

##### (2) Missing Modality Imagination Network for Emotion Recognition with Uncertain Missing Modalities (ACL-IJCNLP 2021)

**Tags:** imagination, autoencoder

**Problem addressed:** In practice we do not know in advance which modality will be missing, so a fixed fusion scheme fails.

**Main work:** MMIN is one unified model for all missing patterns. It learns a robust joint representation that can predict the representation of any missing modality from the available ones (cross-modality imagination with an autoencoder and cycle consistency learning). It improves emotion recognition both when modalities are missing and in the ideal full-modality case.

**Task:** emotion recognition

**Datasets:** IEMOCAP, MSP-IMPROV

**Code:** [https://github.com/AIM3-RUC/MMIN](https://github.com/AIM3-RUC/MMIN)

##### (3) Transformer-based Feature Reconstruction Network for Robust Multimodal Sentiment Analysis (ACM MM 2021)

**Tags:** transformer, feature reconstruction

**Problem addressed:** Translation-based methods and tensor regularisation methods cannot cope with random feature missing in non-aligned modality sequences.

**Main work:** TFR-Net first uses intra-modal and inter-modal attention-based extractors to learn a robust representation for every element of the modality sequences. A reconstruction module then generates the missing features, supervised by a SmoothL1 loss between the generated and the complete sequences, so that the model learns semantic-level features for the missing parts.

**Task:** MSA

##### (4) GCNet: Graph Completion Network for Incomplete Multimodal Learning in Conversation (IEEE TPAMI 2023)

**Tags:** graph neural network, conversation

**Problem addressed:** Incomplete modalities in conversations, where who is speaking and what was said before both matter.

**Main work:** GCNet has two graph neural network modules, Speaker GNN and Temporal GNN, that capture speaker and temporal dependencies. Classification and reconstruction are optimised jointly, end to end, so that both complete and incomplete data are used for feature learning.

**Task:** incomplete multimodal learning in conversation

**Code:** [https://github.com/zeroQiaoba/GCNet](https://github.com/zeroQiaoba/GCNet)

##### (5) Incomplete Multimodality-Diffused Emotion Recognition (NeurIPS 2023)

**Tags:** diffusion, modality recovery

**Problem addressed:** A recovered modality should follow the distribution of the real one and should also agree semantically with the modalities that are present. Earlier recovery methods struggle to get both.

**Main work:** IMDer uses a score-based diffusion model that maps Gaussian noise into the distribution space of the missing modality and recovers the data in line with its original distribution. The available modalities are embedded as the condition that guides and refines the recovery, which reduces the semantic ambiguity between the missing and the recovered modality.

**Task:** multimodal emotion recognition

**Code:** [https://github.com/mdswyz/IMDer](https://github.com/mdswyz/IMDer)

##### (6) Towards Robust Multimodal Sentiment Analysis with Incomplete Data (NeurIPS 2024)

**Tags:** dominant modality, noise-resistant learning

**Problem addressed:** Data incompleteness in MSA, and the lack of a comprehensive and fair comparison of existing methods under it.

**Main work:** Language usually carries the densest sentiment information, so it is treated as the dominant modality. The Language-dominated Noise-resistant Learning Network (LNLN) has a dominant modality correction (DMC) module and a dominant-modality-based multimodal learning (DMML) module. By protecting the quality of the dominant modality representation, the model stays robust across different noise scenarios. The paper also evaluates existing methods extensively under random data missing.

**Task:** MSA

**Code:** [https://github.com/Haoyu-ha/LNLN](https://github.com/Haoyu-ha/LNLN)

##### (7) Recovering Coherent Affective Patterns: Addressing Modality Missing in Multimodal Sentiment Analysis (AAAI 2026, Oral)

**Tags:** two-stage recovery, mutual information (this one is my own paper 😊)

**Problem addressed:** Missing or misaligned data breaks two things: the temporal dynamics within a modality, and the correlations across modalities.

**Main work:** RECAP (REcovery of Coherent Affective Patterns) works in two stages. In the first stage, a causality-aware adversarial generator rebuilds temporal patterns at multiple granularities, and a contrastive mutual information factorisation module separates the semantics shared across modalities from the modality-specific ones. In the second stage, a mutual-information-guided attention fusion combines the complementary signals, trained with a ranking-based objective.

**Task:** MSA

**Datasets:** MOSI, MOSEI, SIMS, under various missing-modality conditions

**Results:** consistent gains over earlier methods, for example +2.71 points of ACC-7 on MOSI and +6.38 points of F1 on SIMS

**Code:** [https://github.com/Taylor-HHT/RECAP-MSA](https://github.com/Taylor-HHT/RECAP-MSA)

### Takeaways

1.  Recover or not? (2) to (5) and (7) rebuild something for the missing modality. (1) only uses translation as a training signal and needs just the source modality at test time, and (6) instead protects the modality it trusts most. Recovery helps most when the missing modality carried information the others do not have.
2.  What is recovered keeps moving up: from raw features, to representations, to whole distributions with diffusion.
3.  Evaluation protocols differ a lot (a fixed missing modality or a random missing rate, a whole modality or individual frames), so numbers from different papers are hard to compare directly. This is exactly the point (6) makes.
