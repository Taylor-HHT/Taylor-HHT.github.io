---
title: Baselines on MSA Datasets
date: 2025-03-03 22:14:00
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Datasets
description: A survey of the baselines on the classic MSA datasets, split into three-modality (video) and two-modality (image-text) datasets.
alias: 2025/03/03/调研MSA数据集中的baselines/index.html
---

A survey of the baselines on the classic MSA datasets, split into three-modality (video) and two-modality (image-text) datasets.

<!-- more -->

## Three-modality (video) datasets

### MOSEI

1.  UniMSE: Towards Unified Multimodal Sentiment Analysis and Emotion Recognition
2.  Speech-Text Dialog Pre-training for Spoken Dialog Understanding with Explicit Cross-Modal Alignment
3.  Multi-Modality Multi-Loss Fusion Network
4.  A Transformer-based joint-encoding for Emotion Recognition and Sentiment Analysis
5.  Multilogue-Net: A Context Aware RNN for Multi-modal Emotion Detection and Sentiment Analysis in Conversation

| Model                                                                                                         | Accuracy | MAE   | F1    | Ref Type | Code |
|---------------------------------------------------------------------------------------------------------------|----------|-------|-------|----------|------|
| [UniMSE](https://paperswithcode.com/paper/unimse-towards-unified-multimodal-sentiment)                        | 87.50    | 0.523 | 87.46 | 2022     | √    |
| [SPECTRA](https://paperswithcode.com/paper/speech-text-dialog-pre-training-for-spoken)                        | 87.34    |       |       | 2023     | √    |
| [MMML](https://paperswithcode.com/paper/multi-modality-multi-loss-fusion-network)                             | 86.73    | 0.517 | 86.49 | 2023     |      |
| [Transformer-based joint-encoding](https://paperswithcode.com/paper/a-transformer-based-joint-encoding-for-1) | 82.48    |       |       | 2020     | √    |
| [MMLatch](https://paperswithcode.com/paper/mmlatch-bottom-up-top-down-fusion-for)                             | 82.4     | 0.7   |       | 2021     | √    |

### MOSI

1.  Speech-Text Dialog Pre-training for Spoken Dialog Understanding with Explicit Cross-Modal Alignment
2.  UniMSE: Towards Unified Multimodal Sentiment Analysis and Emotion Recognition
3.  Cross-Modal BERT for Text-Audio Sentiment Analysis
4.  Gated Mechanism for Attention Based Multimodal Sentiment Analysis
5.  Multimodal Transformer for Unaligned Multimodal Language Sequences

| Model                                                                                                          | Accuracy | MAE | F1    | Ref Type | Code |
|----------------------------------------------------------------------------------------------------------------|----------|-----|-------|----------|------|
| [SPECTRA](https://paperswithcode.com/paper/speech-text-dialog-pre-training-for-spoken)                         | 87.50    |     |       | 2023     | √    |
| [UniMSE](https://paperswithcode.com/paper/unimse-towards-unified-multimodal-sentiment)                         | 86.9     |     | 86.42 | 2022     | √    |
| [CM-BERT](https://paperswithcode.com/paper/cross-modal-bert-for-text-audio-sentiment)                          | 84.5%    |     | 84.5% | 2020     | √    |
| [Proposed: B2 + B4 w/ multimodal fusion](https://paperswithcode.com/paper/gated-mechanism-for-attention-based) | 83.91%   |     | 81.17 | 2020     |      |
| [MulT](https://paperswithcode.com/paper/190600295)                                                             | 83%      |     | 82.8  | 2019     | √    |

### MELD

Multimodal EmotionLines Dataset (MELD) has been created by enhancing and extending EmotionLines dataset. MELD contains the same dialogue instances available in EmotionLines, but it also **encompasses audio and visual modality** along with text. **MELD has more than 1400 dialogues and 13000 utterances from Friends TV series**. Multiple speakers participated in the dialogues. Each utterance in a dialogue has been **labeled by any of these seven emotions – Anger, Disgust, Sadness, Joy, Neutral, Surprise and Fear. MELD also has sentiment (positive, negative and neutral)** annotation for each utterance.

[https://affective-meld.github.io/](https://affective-meld.github.io/)

1.  InstructERC: Reforming Emotion Recognition in Conversation with a Retrieval Multi-task LLMs Framework

2.  Supervised Prototypical Contrastive Learning for Emotion Recognition in Conversation

3.  Hierarchical Dialogue Understanding with Special Tokens and Turn-level Attention

4.  A Facial Expression-Aware Multimodal Multi-task Learning Framework for Emotion Recognition in Multi-party Conversations

5.  M2FNet: Multi-modal Fusion Network for Emotion Recognition in Conversation

6.  CFN-ESA: A Cross-Modal Fusion Network with Emotion-Shift Awareness for Dialogue Emotion Recognition

| Model                                                                                        | F1    | Accuracy | Ref Type    | Code |
|----------------------------------------------------------------------------------------------|-------|----------|-------------|------|
| [InstructERC](https://paperswithcode.com/paper/instructerc-reforming-emotion-recognition-in) | 69.15 |          | *arXiv*2023 | √    |
| [SPCL-CL-ERC](https://paperswithcode.com/paper/supervised-prototypical-contrastive-learning) | 67.25 |          | acl2022     | √    |
| DF-ERC                                                                                       | 67.03 |          | *arXiv*2023 |      |
| [HiDialog](https://paperswithcode.com/paper/hierarchical-dialogue-understanding-with-1)      | 66.96 |          | *arXiv*2023 | √    |
| DualGATs                                                                                     | 66.9  |          | ACL2023     |      |
| MultiEMO                                                                                     | 66.74 |          | ACL2023     |      |
| [FacialMMT](https://paperswithcode.com/paper/a-facial-expression-aware-multimodal-multi)     | 66.73 |          | acl2023     | √    |
| [M2FNet](https://paperswithcode.com/paper/m2fnet-multi-modal-fusion-network-for-emotion)     | 66.71 | 67.85    | CVPR2022    |      |
| [CFN-ESA](https://paperswithcode.com/paper/cfn-esa-a-cross-modal-fusion-network-with)        | 66.70 | 67.85    | *arXiv*2023 |      |
| UniMSE                                                                                       | 65.51 |          | acl2022     |      |
| SACL-LSTM                                                                                    | 58.44 |          | ACL2023     |      |

MultiEMO: An Attention-Based Correlation-Aware Multimodal Fusion Framework for Emotion Recognition in Conversations ACL2023

66.74

![image-20231030181210261](/images/image-20231030181210261.png)

DualGATs: Dual Graph Attention Networks for Emotion Recognition in Conversations acl2023

66.9

![image-20231030182920474](/images/image-20231030182920474.png)

Supervised Adversarial Contrastive Learning for Emotion Recognition in Conversations acl2023

58.44

![image-20231030183144555](/images/image-20231030183144555.png)

Revisiting Disentanglement and Fusion on Modality and Context in Conversational Multimodal Emotion Recognition(*arXiv*2023)

67.03

![image-20231030183223356](/images/image-20231030183223356.png)

## Two-modality (image-text) datasets

### yelp

Original dataset paper: VistaNet: Visual aspect attention network for multimodal sentiment analysis

| Model       | Accuracy | Ref Type                      | Code |
|-------------|----------|-------------------------------|------|
| UsbVisdaNet | 62.83    | mdpi2023                      |      |
| VisdaNet    | 62.32    | mdpi2023                      |      |
| SFNN        | 60.8     | *CACRE*2020                   |      |
| GAFN        | 60.1     | *Knowledge-Based Systems*2022 |      |
| VistaNet\*  | 59.91    | AAAI2019                      |      |
| HAN         | 57.33    | NAACL2016                     |      |

UsbVisdaNet: User Behavior Visual Distillation and Attention Network for Multimodal Sentiment Classification

![image-20231012182908372](/images/image-20231012182908372.png)

VisdaNet: Visual Distillation and Attention Network for Multimodal Sentiment Classification

![image-20231011232040761](/images/image-20231011232040761.png)

SFNN: Semantic Features Fusion Neural Network for Multimodal Sentiment Analysis

![image-20231012184838921](/images/image-20231012184838921.png)

Gated attention fusion network for multimodal sentiment classification

![image-20231011230448945](/images/image-20231011230448945.png)

[Concept-oriented transformers for visual sentiment analysis](https://dl.acm.org/doi/abs/10.1145/3539597.3570437) ACM WSDM2023

70.3

![image-20231030143908609](/images/image-20231030143908609.png)

[Learning disentangled representation for multimodal cross-domain sentiment analysis](https://ieeexplore.ieee.org/abstract/document/9718029/) IEEE TNNLS2022

69.1

![image-20231030150022824](/images/image-20231030150022824.png)

[Exploring Semantic Relations for Social Media Sentiment Analysis](https://ieeexplore.ieee.org/abstract/document/10149413/) IEEE/ACM TASLP2023

65.03

![image-20231030144213868](/images/image-20231030144213868.png)

[HGLNET: A Generic Hierarchical Global-Local Feature Fusion Network for Multi-Modal Classification](https://ieeexplore.ieee.org/abstract/document/9859834/) ICME2022

63.92

![image-20231030151610923](/images/image-20231030151610923.png)

[LD-MAN: Layout-driven multimodal attention network for online news sentiment recognition](https://ieeexplore.ieee.org/abstract/document/9121752/) *IEEE Transactions on Multimedia*2020

61.22

![image-20231030152115001](/images/image-20231030152115001.png)

[Hybrid Representation and Decision Fusion towards Visual-textual Sentiment](https://dl.acm.org/doi/abs/10.1145/3583076)*ACM Transactions on Intelligent Systems and Technology*2023

(Could not find the code 😅)

### MVSA

**MVSA-multiple**

**MVSA-single**

ACL2023 Tackling Modality Heterogeneity with Multi-View Calibration Network for Multimodal Sentiment Detection

Original dataset paper: Sentiment analysis on multi-view social data

| Model         | single-a | single-f1 | mul-a | mul-f1 | ref type | code |
|---------------|----------|-----------|-------|--------|----------|------|
| DVW Bert      |          |           | 93.66 | 93.48  |          |      |
| MAMN          | 76.57    | 76.08     | 78.34 | 77.92  |          |      |
| ITIN          | 75.19    | 74.97     | 73.52 | 73.49  |          |      |
| MGNNS         | 73.77    | 72.7      | 72.49 | 69.34  |          |      |
| MVAN-M        | 72.98    | 72.98     | 72.36 | 72.3   |          |      |
| CLMLF         | 75.33    | 73.46     | 72    | 69.83  |          |      |
| CMCN          | 73.61    | 75.03     | 70.45 | 74.77  |          |      |
| Co-MN-Hop6    | 70.51    | 70.01     | 68.92 | 68.83  |          |      |
| MultiSentiNet | 69.84    | 69.63     | 68.86 | 68.11  |          |      |

ACL2023 Tackling Modality Heterogeneity with Multi-View Calibration Network for Multimodal Sentiment Detection

72.07

![image-20231030165549886](/images/image-20231030165549886.png)

Multi-Level Attention Map Network for Multimodal Sentiment Analysis

![image-20231014105211675](/images/image-20231014105211675.png)

Multimodal Sentiment Analysis With Image-Text Interaction Network

[https://orca.cardiff.ac.uk/id/eprint/148383/1/ITIN-Final.pdf](https://orca.cardiff.ac.uk/id/eprint/148383/1/ITIN-Final.pdf)

![image-20231011220840269](/images/image-20231011220840269.png)

Multimodal Sentiment Detection Based on Multi-channel Graph Neural Networks

![image-20231013194821967](/images/image-20231013194821967.png)

Image-text Multimodal Emotion Classification via Multi-view Attentional Network

![image-20231013164546125](/images/image-20231013164546125.png)

CLMLF:A Contrastive Learning and Multi-Layer Fusion Method for Multimodal Sentiment Detection

![image-20231013201150207](/images/image-20231013201150207.png)

Cross-Modal Complementary Network with Hierarchical Fusion for Multimodal Sentiment Classification

![image-20231013201308817](/images/image-20231013201308817.png)

A Co-Memory Network for Multimodal Sentiment Analysis

![image-20231013200021586](/images/image-20231013200021586.png)

MultiSentiNet: A Deep Semantic Network for Multimodal Sentiment Analysis

![image-20231013200116329](/images/image-20231013200116329.png)

[Learning disentangled representation for multimodal cross-domain sentiment analysis](https://ieeexplore.ieee.org/abstract/document/9718029/) IEEE TNNLS2022

![image-20231030150022824](/images/image-20231030150022824.png)

MVSA-mul

Sentiment-aware multimodal pre-training for multimodal sentiment analysis

![image-20231013195149777](/images/image-20231013195149777.png)

MVSA-SINGLE

Multi-Model Fusion Framework Using Deep Learning for Visual-Textual Sentiment Classification

![image-20231014100347947](/images/image-20231014100347947.png)

Exploring Multimodal Sentiment Analysis via CBAM Attention and Double-layer BiLSTM Architecture

![image-20231014100839586](/images/image-20231014100839586.png)

Feature-guided Multimodal Sentiment Analysis towards Industry 4.0

![image-20231012190824601](/images/image-20231012190824601.png)

### TumEmo

| Model    | accuracy | f1    | ref type                              | code |
|----------|----------|-------|---------------------------------------|------|
| MLP-FEF  | 77.74    | 77.77 | *arXiv*2022                           |      |
| MULSER   | 77.58    | 77.55 | *IEEE Transactions on Multimedia*2022 |      |
| BIT      | 71.62    | 71.68 | *IJCNN*2023                           |      |
| MCFIT    | 70.85    | 70.79 | *Knowledge-Based Systems*2023         |      |
| MGNNS    | 66.72    | 66.69 | ACL-IJCNLP2021                        |      |
| MVAN-M\* | 66.46    | 63.39 | *IEEE Transactions on Multimedia*2020 |      |

Improving Visual-textual Sentiment Analysis by Fusing Expert Features (*arXiv*2022)

![image-20231016110838142](/images/image-20231016110838142.png)

Multimodal Emotion Classification with Multi-level Semantic Reasoning Network (*IEEE Transactions on Multimedia*2022)

![image-20231016111433167](/images/image-20231016111433167.png)

BIT: Improving Image-text Sentiment Analysis via Learning Bidirectional Image-text Interaction (*IJCNN*2023)

![image-20231016112352137](/images/image-20231016112352137.png)

Collaborative fine-grained interaction learning for image–text sentiment analysis (*Knowledge-Based Systems*2023)

![image-20231016112101644](/images/image-20231016112101644.png)

Multimodal Sentiment Detection Based on Multi-channel Graph Neural Networks (ACL-IJCNLP2021)

![image-20231013194821967](/images/image-20231013194821967.png)

Image-text Multimodal Emotion Classification via Multi-view Attentional Network (*IEEE Transactions on Multimedia*)

![image-20231013164546125](/images/image-20231013164546125.png)

~~Few-Shot Multi-Modal Sentiment Analysis with Prompt-Based Vision-Aware Language Modeling~~

[Few-shot Multimodal Sentiment Analysis based on Multimodal Probabilistic Fusion Prompts](https://arxiv.org/abs/2211.06607) arxiv2022

58.06

![image-20231030160710263](/images/image-20231030160710263.png)

[Unified multi-modal pre-training for few-shot sentiment analysis with prompt-based learning](https://dl.acm.org/doi/abs/10.1145/3503161.3548306) ACM MM2022

(Could not find the code 😅)

### Twitter 15/17

**Focus on mining the relevance between modalities**

Joint multimodal sentiment analysis based on information relevance (Information Processing and Management 2023)

![image-20231012185451218](/images/image-20231012185451218.png)

**Target-Oriented Multimodal Sentiment Classification**

| Model           | t15-a | t15-f1 | t17-a | t17-f1 | ref type |
|-----------------|-------|--------|-------|--------|----------|
| EF-CapTrBert-DE | 77.92 | 73.9   | 72.3  | 70.2   |          |
| CoolNet         | 79.92 | 75.28  | 71.64 | 69.58  |          |
| TomBert         | 76.18 | 71.27  | 70.5  | 68.04  |          |
| ESTR            | 71.36 | 64.28  | 65.8  | 62     |          |

> Adapting BERT for Target-Oriented Multimodal Sentiment Classification
>
> ![image-20231016163709184](/images/image-20231016163709184.png)
>
> Vision-Language Pre-Training for Multimodal Aspect-Based Sentiment Analysis
>
> But this one is aspect-based
>
> ![image-20231016163057378](/images/image-20231016163057378.png)
>
> ![image-20231016163118305](/images/image-20231016163118305.png)
>
> Cross-modal fine-grained alignment and fusion network for multimodal aspect-based sentiment analysis
>
> ![image-20231013205006912](/images/image-20231013205006912.png)
>
> Entity-sensitive attention and fusion network for entity-level multimodal sentiment classification (the original paper)
>
> ![image-20231016155308922](/images/image-20231016155308922.png)
>
> Exploiting BERT For Multimodal Target Sentiment Classification Through Input Space Translation
>
> ![image-20231016163605418](/images/image-20231016163605418.png)

### Multi-ZOL

| Model    | Accuracy | F1    | Ref Type | Code |
|----------|----------|-------|----------|------|
| MAMN     | 75.41    | 74.79 |          |      |
| CMCN     | 74.28    | 71.51 |          |      |
| CJMA     | 70.03    | 68.36 |          |      |
| ModalNet | 62.71    | 60.94 |          |      |
| MIMN     | 61.59    | 60.51 |          |      |

1.  Multi-Level Attention Map Network for Multimodal Sentiment Analysis

![image-20231014105627893](/images/image-20231014105627893.png)

2.  Cross-Modal Complementary Network with Hierarchical Fusion for Multimodal Sentiment Classification

![image-20231013201317958](/images/image-20231013201317958.png)

3.  A Conditioned Joint-Modality Attention Fusion Approach for Multimodal Aspect-Level Sentiment Analysis

![image-20231014110504142](/images/image-20231014110504142.png)

4.  ModalNet: an aspect-level sentiment classification model by exploring multimodal data with fusion discriminant attentional network

![image-20231014170333642](/images/image-20231014170333642.png)

5.  Multi-Interactive Memory Network for Aspect Based Multimodal Sentiment Analysis (the paper that proposed this dataset)

![image-20231014104337227](/images/image-20231014104337227.png)

6.  Visual Enhancement Capsule Network for Aspect-Based Multimodal Sentiment Analysis

![image-20231013214621637](/images/image-20231013214621637.png)
