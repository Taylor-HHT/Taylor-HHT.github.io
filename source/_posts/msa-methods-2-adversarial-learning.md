---
title: 'A Survey of MSA Methods (2): Adversarial Learning'
date: 2025-03-03 21:54:45
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Adversarial Learning
description: 'This chapter introduces four classic papers that build on adversarial learning~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.'
alias: 2025/03/03/调研MSA中的方法（二）：对抗学习/index.html
---

This chapter introduces four classic papers that build on adversarial learning~ The series has four chapters: multi-view learning, adversarial learning, meta-learning and contrastive learning.

<!-- more -->

#### 2. Adversarial learning

##### (1) Supervised Adversarial Contrastive Learning for Emotion Recognition in Conversations (ACL 2023)

**Tags:** adversarial learning, contrastive learning

**Problem addressed:** Label-based contrastive learning learns a generalised representation by capturing the similarity between examples within a class and contrasting them with examples from other classes. This works because similar emotions tend to have similar contexts and overlapping feature spaces. But techniques that directly compress the feature space of each class are likely to hurt the fine-grained features of each emotion, which limits generalisation.

**Main work:**

① First, the CAT strategy and the SCL objective are applied to the original samples to obtain "contrast-aware adversarial perturbations". In context-dependent conversations, generating adversarial samples directly would disturb the correlation between utterances and hurt context understanding. The paper therefore proposes a "contextual adversarial training (CAT) strategy" to **adaptively generate context-dependent worst-case samples** and to extract more diverse features from the context:

![image-20241011200245367](/images/image-20241011200245367.png)

The inner max makes the model err as much as possible to find a good adversarial perturbation (the one that fools the model best, i.e. the input on which the model is most fragile); the outer min minimises the loss and makes the model more robust.

![perturbation](/images/sacl-perturbation.png)

$g$ is the gradient direction for sample $u$ and gives the direction of the perturbation; $\epsilon$ is the size of the perturbation and keeps $r_{c\text{-}adv}$ within $\epsilon$. The normalised gradient $\frac{g}{\|g\|_q}$ is a vector of length 1 that keeps the direction of the original gradient $g$ while its norm is scaled to 1. The purpose of this step is to make sure the perturbation follows the gradient direction but has a limited size (controlled by multiplying by $\epsilon$), so that it meets the norm constraint.

② Next, **the perturbation is put on the hidden layer**, which gives "hard positive examples".

![image-20241011194600472](/images/image-20241011194600472.png)

③ A soft SCL is used on both the adversarial samples and the original samples to maximise the agreement between representations of samples with the same label. Under this joint objective the network learns label-consistent features effectively and generalises better:

![image-20241011201456919](/images/image-20241011201456919.png)

![image-20241011202105302](/images/image-20241011202105302.png)

④ Summary: compared with other methods, SACL has adversarial samples and is also softer than CL.

![image-20241011172018085](/images/image-20241011172018085.png)

The figure below shows the training process. On the left are the original samples: different classes are pulled apart and the same class is pulled closer. The original samples produce adversarial perturbations, which are put inside the bidirectional LSTM to produce adversarial samples, and these are learned with soft SCL in the same way. The original and adversarial samples go through an adversarial learning process.

![image-20241011195052638](/images/image-20241011195052638.png)

**What could be improved:**

**Task:** ERC

**Datasets:** IEMOCAP, MELD, EmoryNLP (multi-party conversations; an LSTM extracts party and utterance features)

**Results:**

![image-20241011170951060](/images/image-20241011170951060.png)

![image-20241011171003626](/images/image-20241011171003626.png)

**Code:** [https://github.com/zerohd4869/SACL](https://github.com/zerohd4869/SACL)

##### (2) VLATTACK: Multimodal Adversarial Attacks on Vision-Language Tasks via Pre-trained Models (NeurIPS 2023)

**Tags:** adversarial attack, pre-trained models

**Problem addressed:** Existing work on adversarial attacks for VL tasks is mostly in the white-box setting, where the attacker can access the gradients of the fine-tuned model. In a more realistic scenario, a malicious attacker may only have access to public pre-trained models released by third parties, with no prior knowledge of the parameters of downstream VL models fine-tuned on private datasets. To fill this gap, the paper studies a new but practical attack paradigm: generating adversarial perturbations on a pre-trained VL model to attack various black-box downstream tasks fine-tuned from it.

This attack setting is not simple and faces the following challenges. (1) Task-specific challenge: pre-trained VL models are fine-tuned for different downstream tasks, so **the attack mechanism has to be general and able to attack several tasks**. (2) Model-specific challenge: because the parameters of the fine-tuned model are unknown, **the attack has to learn the adversarial transferability between pre-trained and fine-tuned models on different modalities automatically**. Adversarial transferability across image models has been discussed widely, but **it is still largely unexplored for pre-trained models**, especially **building connections between perturbations on different modalities**.

**Main work:** The paper proposes a new, general vision-language attack strategy (VLATTACK) to explore adversarial transferability between pre-trained and fine-tuned VL models. The whole scheme perturbs images and text at two levels:

① Single-modal level
VLATTACK generates perturbations on each modality independently, in the order "image first, then text", because images can be perturbed in a continuous space. Single-modal attacks can detect the adversarial vulnerability of the image or the text effectively and avoid redundant perturbations on the other modality. To make full use of the image-text interactions stored in the pre-trained model, the paper proposes a **block-wise similarity attack (BSA) for the image modality**, which adds perturbations that **enlarge, block by block, the distance between the original and the perturbed features in the pre-trained model**, corrupting the general image-text representation used for downstream prediction. If BSA fails to change the prediction after querying the fine-tuned black-box model, VLATTACK attacks the text modality with word-level perturbations. **BERT-Attack is used for the text modality**, since its strong performance has been verified in many studies. Finally, if all text perturbations $\{T'_i\}$ fail, VLATTACK builds a list $T$ of perturbed samples and feeds them, together with the perturbed image $I'$, to the multimodal attack.

② Multimodal level
If the attacks above fail to change the prediction, **the image and text perturbations are updated crosswise at the multimodal level**, starting from the previous outputs. The proposed iterative cross-search attack (ICSA) updates the image-text perturbation pair $(I'_i, T'_i)$ iteratively while considering the relations between perturbations on different modalities. ICSA uses a text perturbation $T'_i$ selected from the list $T$ as guidance and updates the perturbed image $I'_i$ with BSA until the new pair $(I'_i, T'_i)$ changes the prediction of the downstream task. In addition, at the multimodal level the text perturbations are cross-searched by their semantic similarity to the benign text, and the degree of modification is increased gradually, so that the original semantics are kept as much as possible.

③ Attack on the image module:

![image-20241011205705613](/images/image-20241011205705613.png)

![image-20241011205716281](/images/image-20241011205716281.png)

##### (3) Adversarial alignment and graph fusion via information bottleneck for multimodal emotion recognition in conversations (Information Fusion 2024)

**Tags:** adversarial learning, contrastive learning

**Problem addressed:** heterogeneity

**Main work:**

![image-20241012141927336](/images/image-20241012141927336.png)

① Each of the three modalities is mapped by an MLP to obtain initial features.

② A text generator and a text discriminator are then built. The input of the text generator is the audio feature $\xi_a$ and the video feature $\xi_v$. The input of the text discriminator is the fused feature produced by the generator, which contains information from the three modalities. Their learning objectives come from the **minimax game** of game theory:

![image-20241012135934457](/images/image-20241012135934457.png)

- The first is the generator loss. The goal of the generator $G_t$ is to generate text good enough that the discriminator $D_t$ cannot tell whether it is real or generated. By design, the generator wants the discriminator to give its generated data a value as close to 1 as possible (that is, to believe it is real). So the generator minimises $\log(1 - D_t(\cdot))$, which means it tries to push the discriminator output $D_t(\cdot)$ towards 1.
- The second is the discriminator loss. The job of the discriminator $D_t$ is to separate the real data $T$ from the fake data produced by the generator, $G_t(\tilde{\xi}_a)$ and $G_t(\tilde{\xi}_v)$. By design, the discriminator wants to judge real data as "real" (the closer $D_t(T)$ is to 1 the better) and to avoid misjudging generated data (so $D_t(G_t(\tilde{\xi}_a))$ and $D_t(G_t(\tilde{\xi}_v))$ should be as close to 0 as possible).

Generators and discriminators for audio and vision are built in the same way.

③ IMCL: Intra-modal and inter-modal contrastive learning via IB

Positive samples: samples of the same class and the same modality

Negative samples: samples of the same class but a different modality

One problem here is that the distance between the anchor and a negative sample can become very large (similarity 0). The distance between positives then hardly affects the loss in Eq. 18 (sometimes samples are pushed "too far" apart and subtle similarities are ignored), because the model is already close to its optimum. So a constraint is added: the similarity of negatives must not be too small and should move towards the value β:

![image-20241012142322838](/images/image-20241012142322838.png)

④ ICCL: Intra-class and inter-class contrastive learning via IB. Positive and negative samples should all be in the same modality; positives are from the same class and negatives from different classes.

**What could be improved:** The paper says contrastive learning needs to minimise the mutual information between views and computes it with IB, but the IB part is barely explained.

**Task:** Multimodal Emotion Recognition in Conversation

**Datasets:** MELD, IEMOCAP

**Results:**

![image-20241012142803496](/images/image-20241012142803496.png)

**Code:** [https://github.com/yuntaoshou/AGF-IB](https://github.com/yuntaoshou/AGF-IB)

##### (4) Modality to Modality Translation: An Adversarial Representation Learning and Graph Fusion Network for Multimodal Fusion (AAAI 2020)

**Tags:** translation network, adversarial learning

**Problem addressed:** modality gap

**Main work:**

![image-20241012144152727](/images/image-20241012144152727.png)

The paper proposes **a novel adversarial encoder-decoder that learns a modality-invariant embedding space**. Because the distributions of different modalities can differ, adversarial training is used so that the encoders turn the distribution of the source modalities into that of the target modality. A reconstruction loss and a classification loss also constrain the embedding space. Once the representations are learned, they are fused. The paper uses a **hierarchical graph neural network** to model unimodal, bimodal and trimodal interactions in several stages.

① Joint Embedding Space Learning

Modality-to-modality translation: the distribution of the source modality is transformed into the distribution of the target modality, which gives a modality-invariant embedding space.

The transformation works like this: by optimising the parameters $\theta_m$, we obtain the distribution $p_{\theta_m}(x_m^e)$ of the transformed modality representation in the learned embedding space.

![image-20241012144529980](/images/image-20241012144529980.png)

However, the distributions of different modalities are complex and differ in nature, and are very hard to match with a simple encoder network. So adversarial training adds a constraint on the transformed distributions. Concretely, the paper draws on modality translation, which gives rise to an adversarial encoding framework: the generator produces a good encoded representation from the features of a single modality, and the discriminator has to tell whether this representation was generated from the target modality.

A discriminator $D$ is defined. Its goal is to classify $p_{\theta_l}(x_l^e)$ as true and $p_{\theta_a}(x_a^e)$ and $p_{\theta_v}(x_v^e)$ as false, while the generators (the encoders $E_a$ and $E_v$) try to fool $D$ into classifying $p_{\theta_a}(x_a^e)$ and $p_{\theta_v}(x_v^e)$ as true. The adversarial loss:

![image-20241012144848967](/images/image-20241012144848967.png)

In Eq. 2, the first term is the generator loss, which makes the discriminator judge the generated distributions of the $v$ and $a$ modalities as true as far as possible; the second term is the discriminator loss, which makes the discriminator classify the $l$ modality correctly and the other modalities ($a$, $v$) as false.

If the discriminator cannot pick out the target (text) modality among all modalities, that is, $D(x_a^e) \approx D(x_v^e) \approx D(x_l^e)$, the distributions of the modalities have been mapped into a modality-invariant embedding space successfully. So adversarial learning can narrow the modality gap.

"Transforming distributions" may lose the unimodal information needed to mine complementary information between modalities. To keep modality-specific information in the learned embedding space, a decoder is defined; together with the encoder this is in fact an auto-encoder:

![image-20241012145048498](/images/image-20241012145048498.png)

In total the loss has four parts: two adversarial losses, one auto-encoder loss, and one MSE loss.

**What could be improved:**

**Task:** MSA

**Datasets:** MOSI, MOSEI, IEMOCAP

**Results:** not good

![image-20241012144410789](/images/image-20241012144410789.png)

**Code:** [https://github.com/TmacMai/ARGF_multimodal_fusion](https://github.com/TmacMai/ARGF_multimodal_fusion)
