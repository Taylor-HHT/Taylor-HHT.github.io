---
title: 'A Survey of MSA Methods (3): Meta-Learning'
date: 2025-03-03 21:58:00
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Meta-Learning
description: 'This chapter introduces three classic MSA papers that build on meta-learning~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.'
alias: 2025/03/03/调研MSA中的方法（三）：元学习/index.html
---

This chapter introduces three classic MSA papers that build on meta-learning~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.

<!-- more -->

#### 3. Meta-learning

##### (1) Meta-Learn Unimodal Signals with Weak Supervision for Multimodal Sentiment Analysis (arXiv 2024)

**Tags:** meta-learning, unimodal label learning, contrastive learning

**Problem addressed:** The noisy label problem: if unimodal representations are trained with multimodal labels, unimodal learning suffers.

**Main work:** The first to introduce meta-learning into MSA for learning accurate unimodal labels.

The main idea is to learn unimodal labels through weak supervision in order to improve multimodal sentiment analysis. The proposed framework is Meta Uni-label Generation (MUG). It has three main stages: **building the unimodal networks, pre-training the multimodal framework, and applying the meta-learning strategy**.

① Pre-training: a Contrastive-based Projection Module (CPM) is designed to narrow the gap between unimodal and multimodal representations. Concretely, the multimodal representation is projected into the unimodal embedding space, and the projected multimodal embedding is used to train the unimodal predictor. Contrastive learning raises the mutual information between unimodal and multimodal representations and reduces the distribution gap between them. The pre-training stage looks like this:

![image-20241011211004154](/images/image-20241011211004154.png)

![image-20241011211253416](/images/image-20241011211253416.png)

② The meta-learning process of the Meta Uni-label Correction Network (MUCN), which includes a unimodal denoising task and a multimodal denoising task.

- In the meta-training stage (unimodal denoising task), MUCN is trained to denoise manually corrupted multimodal labels and recover the original ones. Gaussian noise keeps MUCN from learning an identity mapping and gives the model the ability to learn optimal unimodal labels.
- In the meta-testing stage (multimodal denoising task), clean multimodal labels and representations guide the learning of MUCN. Its effectiveness is judged by whether it can recover the clean multimodal labels.
- A bi-level optimisation strategy improves the training of MUCN: if the parameters MUCN learned on the unimodal denoising task also do well on the multimodal denoising task, they are kept for the update; if they do not, the loss of the multimodal denoising task is added to the parameter update.
- The difference between the two tasks. In essence both try to recover the noised multimodal label $y$:
  - Unimodal denoising: the input is $x_m$ and the true multimodal label $y$ with Gaussian noise added; the output should be as close as possible to the true label $y$.
  - Multimodal denoising: the input is $x_m'$, obtained by projecting the unified multimodal representation $x$, and the unimodal predicted label $\hat{y}_m'$ with Gaussian noise added (this uses the Projection Layer and the Unimodal Predictor from the pre-training stage); the output should again be as close as possible to the true label $y$.

![image-20241011211441814](/images/image-20241011211441814.png)

③ Multi-task training: the unimodal and multimodal learning tasks are trained jointly to extract more discriminative unimodal features. The unimodal tasks are trained with the corrected unimodal labels generated in the meta-learning stage; the multimodal task is guided by the multimodal labels.

④ Summary: in this way, MUG makes the most of the available multimodal information and extracts more discriminative and expressive unimodal features, which improves multimodal sentiment analysis.

**What could be improved:**

**Task:** MSA

**Datasets:** CMU-MOSI, CMU-MOSEI, SIMS (a Chinese dataset)

**Results:**

![image-20240930112043696](/images/image-20240930112043696-1728651971309.png)

**Code:** none

##### (2) Learning to Learn Better Unimodal Representations via Adaptive Multimodal Meta-Learning (TAC 2023)

**Tags:** meta-learning

**Problem addressed:** Earlier multimodal fusion only obtains sub-optimal unimodal representations; the paper also narrows the distribution gap between modalities.

**Main work:**

![image-20241012102129511](/images/image-20241012102129511.png)

**① Distribution Transformation Layer (DTL):** reduces the gap between the feature distributions of the modalities and so helps multimodal fusion. The distribution of each unimodal representation is first transformed into a Gaussian, and the transformed distributions are then matched across modalities. The transformation uses the reparameterisation trick to avoid randomness in the gradient computation:

![image-20241012101742141](/images/image-20241012101742141.png)

A KL-divergence loss narrows the gap:

![image-20241012101809280](/images/image-20241012101809280.png)

**② Adaptive Multimodal Meta-Learning:**

a. Meta-training stage ("Inner-Update Stage"): each modality is given its own meta-learning optimiser, so that the best unimodal representation is obtained for each modality and then used for multimodal fusion. Unlike the meta-learning papers I read before, which learn weights, what is learned here is the learning rate, which controls the direction and speed of the update (in the end it still comes down to how the loss is set up and to the training procedure and stages):

![image-20241012101926713](/images/image-20241012101926713.png)

The parameters of the unimodal representation networks are updated twice, in the inner-update and the outer-update stages.

b. Meta-testing stage ("Outer-Update Stage"):

![image-20241012102020083](/images/image-20241012102020083.png)

Meta-learning here means that information from the multimodal task guides the update of the unimodal networks. In conventional meta-learning, the meta-training and meta-testing stages use different data under the same setting. In this paper the data is the same and the setting differs. The goal is to adapt the unimodal learners optimised on the meta-training (unimodal) task to the meta-testing (multimodal) task, and the two tasks have different objectives.

**What could be improved:**

**Task:** MSA

**Datasets:** CMU-MOSEI and CMU-MOSI

**Results:** not high

![image-20241012102625880](/images/image-20241012102625880.png)

**Code:** none

##### (3) Crossmodal Translation based Meta Weight Adaption for Robust Image-Text Sentiment Analysis (ACM MM 2021)

**Tags:** translation network, meta-learning

**Problem addressed:** the importance of modality-specific information; missing modalities

**Main work:**

① Cross-modal translation network: it converts information between the image and text modalities. For example, the translation network turns the information of the image modality into a text-modality representation. Its goal is to capture the sentiment information shared between modalities, so that when one modality is missing, the translated representation from the other modality can stand in for the missing data.

![image-20241012103210831](/images/image-20241012103210831.png)

Some samples of the original dataset are manually annotated with unimodal labels and denoted $D_{meta}$; the rest of the dataset is $D_{train}$.

② Ordinary optimisation, the pseudo-updating of the backbone network $\theta$: at step $\tau$, using $D_{train}$, the backbone network $\Phi_b(\cdot;\theta^{(\tau)})$ is computed in a forward pass first. Its input and output are:

![image-20241012103541059](/images/image-20241012103541059.png)

The unimodal weight generation (UWG) network is computed as well. It outputs the unimodal weights of each sample:

![image-20241012103600142](/images/image-20241012103600142.png)

The training objective $L_1$ of this stage is:

![image-20241012103620308](/images/image-20241012103620308.png)

In this loss, the first part $L_c$ is a cross-entropy. The second part, the Σ term, is the weight multiplied by a cross-entropy term. The first cross-entropy compares the true label $y$ with the model's predicted label $\hat{y}$, whereas this term compares the true label $y$ with the unimodal label $\hat{y}_u$. In other words, the unimodal labels are pushed towards the overall label: a unified multimodal label supervises the unimodal sentiment networks. The problem is that this perturbs the independent unimodal information. The last term $L_r$ is the loss of the cross-modal translation network.

$L_1$ is used to update the old network parameters $\theta^{(\tau)}$ and obtain the new ones $\hat{\theta}^{(\tau)}$:

![image-20241012103641734](/images/image-20241012103641734.png)

The overall flow is:

![image-20241012103712230](/images/image-20241012103712230.png)

The forward pass involves the backbone and the UWG network, and the backward update acts on the backbone.

③ Meta-learning guidance, refining the unimodal weight generation network $\omega$: the main goal of this stage is to guide the update of the UWG network. Because the first stage supervises the unimodal sentiment networks with a unified multimodal label **(bad)**, meta-learning guidance is brought in here, using the manually annotated unimodal-label dataset $D_{meta}$.

The training objective is: ![image-20241012103803300](/images/image-20241012103803300.png)

The second Σ term here uses the true unimodal label $y_u$ (annotated by hand) and the predicted label $\hat{y}_u$ **(good)**. In addition, compared with the first-stage update, this loss has no $L_r$ from the translation network.

Parameter update of the UWG network: ![image-20241012103910297](/images/image-20241012103910297.png)

![image-20241012103936424](/images/image-20241012103936424.png)

The forward pass involves the backbone, and the backward update acts on the UWG network.

④ Updating the backbone $\theta$ with the unimodal weights given by the updated UWG network. The training objective of this stage is:

![image-20241012104013814](/images/image-20241012104013814.png)

Compared with the second stage, the Σ term now carries the weights updated in the second stage. The computation is the same as the first-stage objective, except that this stage has been through the guidance of the hand-annotated unimodal labels in the second stage, so $\hat{y}_u$ is somewhat more accurate.

Parameter update of the backbone: ![image-20241012104028870](/images/image-20241012104028870.png)

![image-20241012104059546](/images/image-20241012104059546.png)

The forward pass involves the backbone and the UWG network, and the backward update acts on the backbone.

**What could be improved:** ① The dataset could be extended from two modalities (image and text) to three (video). The model needs labels for each single modality; in extended datasets the unimodal labels could be generated automatically, which would widen the range of applications. ② The paper handles missing modalities with cross-modal translation. I have read in passing that adversarial learning is also used for missing modalities; compared with translation, it focuses on generating more realistic completed representations. Concretely, a generator produces the missing modality and a discriminator judges whether the generated modality is real, and the adversarial game improves the quality of the completion. The model can then generate data to fill in the missing modality and improve its performance. A concrete model family is the generative adversarial network (GAN). ③ The role of meta-learning in this paper is somewhat like the multi-task learning I saw earlier being used to assist multimodal sentiment analysis: both borrow outside information (another task, or information from other samples) to help the main task. Comparing the two, multi-task learning mostly learns useful information shared across tasks (so the tasks have to be related), whereas the meta-learning strategy proposed here tends to capture information unique to each modality; meta-learning is also lighter, needs fewer samples, and adapts quickly to new tasks. I will look further into combining adversarial learning with meta-learning to make the model more robust.

**Task:** image-text sentiment analysis

**Datasets:** MVSA-Single and MVSA-Multiple, TumEmo

**Results:**

![image-20241012104300919](/images/image-20241012104300919.png)

![image-20241012104308536](/images/image-20241012104308536.png)

**Code:** [https://github.com/thuiar/CTMWA](https://github.com/thuiar/CTMWA)
