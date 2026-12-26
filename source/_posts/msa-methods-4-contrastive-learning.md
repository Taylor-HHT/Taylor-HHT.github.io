---
title: 'A Survey of MSA Methods (4): Contrastive Learning'
date: 2025-03-03 21:58:12
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Contrastive Learning
description: 'This chapter introduces two classic MSA papers that build on contrastive learning, and ends with a short summary of all four chapters~ The series: multi-view learning, adversarial learning, meta-learning and contrastive learning.'
alias: 2025/03/03/调研MSA中的方法（四）：对比学习/index.html
---

This chapter introduces two classic MSA papers that build on contrastive learning, and ends with a short summary of all four chapters~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.

<!-- more -->

#### 4. Contrastive learning

##### (1) ConFEDE: Contrastive Feature Decomposition for Multimodal Sentiment Analysis (ACL 2023)

**Tags:** feature decomposition, contrastive learning

**Problem addressed:** Both the unique (dissimilar) and the common (consistent) information matter for the overall sentiment, especially for the sarcasm task.

**Main work:** Each modality is decomposed into a similarity feature and a dissimilarity feature, and with the similarity feature of text as the anchor, contrastive relations are built among all the decomposed features.

![image-20240319221241287](/images/1ff561b2894ddb418ae717d2b428e1d9.png)

As the figure shows, the contribution of the paper is in the middle part. Different projectors decompose the initial features of each modality ($T$, $V$, $A$) into similarity features ($T_s, V_s, A_s$) and dissimilarity features ($T_d, V_d, A_d$). (Each projector consists of layer normalisation, a linear layer with Tanh activation, and a dropout layer.) Contrastive feature decomposition then keeps updating these six decomposed features, which are fused in the ConFEDE model and trained with a multi-task objective. The loss corresponds to the three tasks at the bottom of the figure:

$$
\mathcal{L}_{\text{all}}=\mathcal{L}_{\text{pred}}+\beta_{\text{uni}} \mathcal{L}_{\text{uni}}+\beta_{\text{cl}} \mathcal{L}_{\text{cl}}
$$

Here $\mathcal{L}_{\text{pred}}$ is the multimodal prediction loss, $\mathcal{L}_{\text{uni}}$ is the unimodal prediction loss, and $\mathcal{L}_{\text{cl}}$ is the contrastive loss.

① **Unimodal prediction loss:** the six decomposed features are each fed into a weight-sharing MLP classifier, giving six predictions. **The similarity features ($T_s, V_s, A_s$) are mapped by the MLP to predict the multimodal label, and the dissimilarity features ($T_d, V_d, A_d$) are mapped to predict the modality-specific labels.** When no modality-specific labels exist, as in MOSI and MOSEI, the dissimilarity features are also used to predict the multimodal label. The reason for this design: **the similarity features capture the consistent information shared across modalities through the overall multimodal label of the sample, while the dissimilarity features keep the modality-specific information represented by the unimodal labels.**

② **Contrastive loss:** everything is contrasted in one simple joint contrastive loss: similar samples against dissimilar samples (inter-sample), and similarity features against dissimilarity features of the same sample (intra-sample).

![image-20241011155522619](/images/image-20241011155522619.png)

Here $(a,p)$ and $(a,k)$ are pairs of decomposed feature vectors, with $(a, p) \in \mathcal{P}^{i}$ and $(a, k) \in \mathcal{P}^{i} \text{ or } \mathcal{N}^{i}$.

③ **Data sampling:** **similar samples of a given sample are retrieved according to multimodal features and multimodal labels, so that supervised contrastive learning can be done across samples.** For every sample pair $(i, j)$ in $D$, the cosine similarity score (inner product) is computed. Then a candidate set of similar / dissimilar samples is retrieved for each sample. For each sample $i$, the samples with the same multimodal label $y_m^i$ are sorted from high to low similarity as the candidate similar set $S_0^i$; the samples with other labels are sorted as the candidate dissimilar set $S_1^i$.

Two close samples with high cosine similarity are randomly chosen from $S_0^i$ to form inter-sample positive pairs with sample $i$, denoted $\text{Neighbor}^i$. Four different samples are randomly chosen from $S_1^i$ to form inter-sample negative pairs, denoted $\text{Outlier}^i$ (two of them with low cosine similarity, $\text{Outlier}^i_1$, and the other two with high cosine similarity, $\text{Outlier}^i_2$).

**Why choose them this way?** One would normally pick the samples in $\text{Neighbor}^i$ and $\text{Outlier}^i_1$ to form positive and negative pairs with sample $i$. But the samples in $\text{Outlier}^i_2$ have a different label from sample $i$ and yet similar semantics, so they are hard to tell apart from sample $i$. They are therefore added to $\text{Outlier}^i$ as well, and contrastive learning separates them from sample $i$.

④ **Building intra-sample positive / negative pairs:** the six decomposed features form the pairs within a sample. The text similarity feature $T_s^i$ is the anchor: the visual and acoustic similarity features $V_s^i$ and $A_s^i$ are pulled towards $T_s^i$, and the dissimilarity features of all modalities, $T_d^i$, $V_d^i$ and $A_d^i$, are pushed away from $T_s^i$.

![image-20241011161442040](/images/image-20241011161442040.png)

Note: $\text{Neighbor}^i$ and $\text{Outlier}^i$ are the similar and dissimilar samples of sample $i$; using $j \in \text{Neighbor}^i \cup \text{Outlier}^i$ widens the range of the contrast.

⑤ **Building inter-sample positive / negative pairs:** the pairs across samples are built from the $\text{Neighbor}^i$ and $\text{Outlier}^i$ returned by the data sampler.

![image-20241011162146497](/images/image-20241011162146497.png)

Note: only the similarity features are used for inter-sample pairs, because the similarity features of similar samples in the same class should be close, and those of samples from different classes should be far apart.

**What could be improved:** Without unimodal labels the model does not do well, because the unimodal prediction task is then supervised by multimodal labels, which acts as interference.

**Task:** MSA

**Datasets:** CMU-MOSI, CMU-MOSEI, CH-SIMS (with unimodal labels)

**Results:** not very high on MOSI and MOSEI, decent on SIMS

![image-20241011162737378](/images/image-20241011162737378.png)

**Code:** [https://github.com/XpastaX/ConFEDE](https://github.com/XpastaX/ConFEDE)

##### (2) Multi-level Contrastive Learning: Hierarchical Alleviation of Heterogeneity in Multimodal Sentiment Analysis (IEEE Transactions on Affective Computing 2024)

**Tags:** contrastive learning, multi-level fusion

**Problem addressed:** Existing methods rarely consider the **heterogeneity** of the features of different modalities, which affects the later fusion. Heterogeneity comes from the **different feature distributions and different representation spaces** of the modalities. For example, existing methods fuse with attention, but if heterogeneity is ignored, the mismatch between data distributions leads to an uneven allocation of attention weights. Heterogeneity also comes from different modality combinations, such as the information gap between bimodal and unimodal features. **Contrastive learning can address heterogeneity because it projects the data of different modalities into the same feature space.**

**Main work:** The paper targets the fact that heterogeneity appears at every stage of modality fusion: in the low-level features of the modalities (texture, pitch and other basic information) and in the high-level semantic features. So the model **applies contrastive learning at three stages** (progressive fusion, which is a fairly natural idea), and the fusion itself also happens in two steps. In the framework below, contrastive learning is used at the first, second and third levels.

![image-20240928165118509](/images/image-20240928165118509-1728702396078-1728702401197.png)

As the framework shows:

- First-level contrastive learning eases the heterogeneity between single modalities at the early stage of multimodal feature fusion.

![image-20241012113714745](/images/image-20241012113714745.png)

- Second-level contrastive learning eases the heterogeneity between unimodal and fused modalities.

![image-20241012113921820](/images/image-20241012113921820.png)

- At the third level, a tensor convolution fusion module extracts high-level semantic features from the fused modalities, and contrastive learning eases heterogeneity at this higher feature level.

![image-20241012114140724](/images/image-20241012114140724.png)

For the fusion process, the paper proposes **multi-layer convolution fusion (MCF)** to model continuous fusion; multi-level contrastive learning and MCF work together to produce the best fusion result. MCF is inspired by the **Tensor Fusion Network (TFN)**, which fuses the data of different modalities with a tensor outer product into a high-dimensional tensor representation that captures the interactions between modalities. Because this tensor contains redundant information, the authors bring in multi-layer tensor convolution fusion. As the name suggests, convolution fusion uses convolutions to fuse. Unlike the single outer product of TFN, MCF first builds a multimodal "image" (through an outer product) and then extracts features with 2D convolutions. This way, high-level features of the fused modalities can be extracted from several angles, just like processing an image, and redundancy is reduced step by step.

**What could be improved:**

**Task:** MSA

**Datasets:** MOSI, MOSEI, SIMS

**Results:** quite high

![image-20241012114225268](/images/image-20241012114225268.png)

![image-20241012114240460](/images/image-20241012114240460.png)

**Code:** [https://github.com/Zhudogsi/MCL-MCF](https://github.com/Zhudogsi/MCL-MCF)

### II. Problems, and the methods that address them

1.  Mismatched or conflicting information across modality representations: ① learn the unique and the common information of the modalities through feature decomposition (multi-view); ② use meta-learning to learn unimodal labels. (In sarcasm detection the image may show a happy face while the text is sad. When the modalities conflict, how do we dig out whether the author's sentiment is positive or negative? This corresponds to the low-shared-information case.)
2.  Heterogeneity: reduce the distribution gap. Methods include mapping, translation, **adversarial learning and contrastive learning**. Contrastive learning, for example, can be self-supervised. First, by pulling together different modalities of the same sample (positives) and pushing apart different modalities of different samples (negatives), it aligns the representations of the modalities, enlarges the gap between negatives, and learns more robust features. Second, it projects the data of different modalities into the same feature space and keeps the modalities closely tied within that space. This helps a lot with fusing multimodal features and improving the synergy between modalities.
3.  Data imbalance: researchers have started to use generative adversarial learning to generate new samples that follow the original data distribution. Concretely, earlier work generates new samples by minimising the gap between the data distributions learned by the generator and the discriminator. (Mentioned in the related work of *Adversarial alignment and graph fusion via information bottleneck for multimodal emotion recognition in conversations*.)
4.  Adaptive weights: mainly meta-learning. The strategy learns the weight of each modality from a small amount of hand-annotated data with unimodal labels, and adjusts these weights dynamically to fit different expressions of sentiment. In other words, for each sample the model can adjust the weights of the modalities automatically, according to the differences between modalities and to which modalities are missing. For example, when one modality contributes more to the sentiment prediction, the model gives it a higher weight.

### III. Other tips

1.  Adaptivity
2.  Hierarchy
3.  Supervised and unsupervised
4.  Translation networks: used to convert information between the image and text modalities. For example, a translation network turns the information of the image modality into a text-modality representation. Its goal is to capture the sentiment information shared between modalities, so that when one modality is missing, the translated representation from the other modality can stand in for the missing data.
5.  Learning unimodal labels: training unimodal signals with multimodal labels may introduce noise and hurt performance. Different modalities may convey different aspects of sentiment, so the labels of the modalities within one multimodal sample can disagree, which makes the noisy-label problem worse.
6.  Adversarial learning in stages, or stressing the importance of text, or adapting the modality weights
