---
title: 'A Survey of MSA Methods (1): Multi-View Learning'
date: 2025-03-03 21:43:06
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Multi-View
description: 'This chapter introduces four classic MSA papers that build on multi-view methods~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.'
alias: 2025/03/03/调研MSA中的方法（一）：多视图/index.html
---

This chapter introduces four classic MSA papers that build on multi-view methods~ A preview of the series, which has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.

<!-- more -->

#### 1. Multi-view

##### (1) FACTORIZED CONTRASTIVE LEARNING: Going Beyond Multi-view Redundancy (NeurIPS 2023)

**Tags:** contrastive learning, emphasis on unique information

**Problem addressed:** Multi-view learning rests on the basic assumption of "multi-view redundancy": the information shared between modalities is exactly what is relevant to the task. This overlooks the case where the non-redundant, unique information of each view may also matter.

**Main work:**

![image-20241012150724734](/images/image-20241012150724734.png)

![image-20241012150707918](/images/image-20241012150707918.png)

Data augmentation:

![image-20241012150748519](/images/image-20241012150748519.png)

**What could be improved:** ① Better upper and lower bounds on MI could be used to optimise the objective; see the literature for options.

② The current data augmentation requires choosing augmentations by hand so that they roughly satisfy **Definition 4**. Alternatives: (a) **automatically generated augmentation**: extend the **InfoMin** approach so that it generates augmentation strategies automatically and satisfies Definition 4 better. In other words, the algorithm decides which augmentations are most effective and no manual selection is needed. (b) Make use of future multimodal generative models.

③ One could measure whether shared or unique information matters more for the task, and then give the terms of the objective different weights.

**Tasks:** healthcare, MSA, sarcasm

**Datasets:** MIMIC, MOSEI, MOSI, UR-FUNNY

**Results:**

**Code:** [https://github.com/pliang279/FactorCL](https://github.com/pliang279/FactorCL)

##### (2) Gács-Körner Common Information Variational Autoencoder (NeurIPS 2023)

**Tags:** emphasis on common information

**Problem addressed:** Suppose two variables X and Y are built from (A, B, C) such that $X = f(A, C)$ and $Y = g(B, C)$, and C encodes all of, and only, the mutual information $I(X; Y)$ between X and Y. There has been no way to recover this "greatest common factor" C from high-dimensional data.

**Main work:** GK-VAE

![image-20241012151353797](/images/image-20241012151353797.png)

**What could be improved:**

**Task:** image classification

**Datasets:** 3dshapes, dsprites

![image-20241012151540576](/images/image-20241012151540576.png)

**Results:**

**Code:** [https://github.com/mjkleinman/common-vae](https://github.com/mjkleinman/common-vae)

##### (3) MISA: Modality-Invariant and -Specific Representations for Multimodal Sentiment Analysis (ACM MM 2020)

**Tags:** emphasis on both common and unique information

**Problem addressed:** distributional modality gaps caused by heterogeneity

**Main work:** The paper focuses on how to learn modality representations effectively. The core idea is to map each modality into two different subspaces (factorized representations). The first subspace learns what the modalities have in common (commonalities / common information) to reduce the gap between them. The second subspace learns the private, modality-specific information of each modality.

![image-20241012151825928](/images/image-20241012151825928.png)

Four losses are used to learn the modality representations; similarity is computed with an inner product:

![image-20241012152356165](/images/image-20240511225739028.png)

Looking at the framework figure, each loss plays its own role:

- Similarity Loss ($\mathcal{L}_{sim}$): minimising the similarity loss reduces the difference between the shared representations of the modalities, which helps align common cross-modal features.
- Difference Loss ($\mathcal{L}_{diff}$): a soft orthogonality constraint makes sure that the modality-invariant and modality-specific representations capture different aspects of the input. An orthogonality constraint between the modality-specific vectors is added as well.
- Reconstruction Loss ($\mathcal{L}_{recon}$): a reconstruction loss makes sure the latent features capture the details of their own modality and do not collapse into trivial representations.
- Task Loss ($\mathcal{L}_{task}$): measures how accurate the model's predictions are during training, using standard cross-entropy for classification and mean squared error for regression.

**What could be improved:** The common and unique information is not quantified.

**Tasks:** MSA, sarcasm

**Datasets:** MOSI, MOSEI, FUNNY

**Results:** fairly ordinary

![image-20241012152356165](/images/image-20241012152356165.png)

![image-20241012152405408](/images/image-20241012152405408.png)

**Code:** [https://github.com/declare-lab/MISA](https://github.com/declare-lab/MISA)

##### (4) Multi-View Interactive Representations for Multimodal Sentiment Analysis (IEEE Transactions on Consumer Electronics 2024)

**Tags:** self-supervised label generation

**Problem addressed:** Existing MSA methods fall short in capturing multi-view sentiment cues under different interaction states, which limits how expressive the multimodal representation can be. The paper proposes a new framework (MVIR) that improves sentiment analysis by learning shared and private sentiment information under several interaction states.

**Main work:** **The MVIR framework**: a new multimodal sentiment analysis framework that uses multi-task learning to capture multi-view interactive representations under different interaction states.

**The DVAWF algorithm**: a dual-view attention (multi-head graph attention network plus multi-head self-attention) weighted fusion mechanism that promotes cross-modal interaction and strengthens feature fusion.

**The SSLGM module**: a self-supervised label generation module that produces pseudo-labels for the different interaction states, further improving the model's sentiment representations.

**What could be improved:**

**Task:** MSA

**Datasets:** MOSI, MOSEI, SIMS

**Results:** average

![image-20241012163328960](/images/image-20241012163328960.png)

**Code:** none
