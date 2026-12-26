---
title: 'Paper Reading Notes: UniMSE: Towards Unified Multimodal Sentiment Analysis and Emotion Recognition'
date: 2023-10-07 10:50:07
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Paper Reading
  - Emotion Recognition
description: 'This paper effectively combines two tasks: multimodal sentiment analysis and emotion recognition. Published at EMNLP 2022.'
alias: 2023/10/07/论文阅读笔记UniMSE-Towards-Unified-Multimodal-Sentiment-Analysis-and-Emotion-Recognition/index.html
---

This paper effectively combines two tasks: multimodal sentiment analysis and emotion recognition.

Published at: EMNLP 2022

<!-- more -->

~~This was the first paper I ever presented to my advisor. Writing notes on it again now feels a bit like eating something I already threw up :joy:~~

The notes cover the following five parts:

### Research Background

![image-20231007163658519](/images/image-20231007163658519.png)

- From a psychological and cognitive point of view, people express sentiment (the MSA task) and emotion (the ERC task) in the same way, so intuitively the two tasks can be linked and can complement each other. Existing work, however, usually studies them separately and does not connect them.
- Definitions of sentiment and emotion: sentiment lasts longer, and the model predicts a polarity label (positive, 1.6); emotion is short-lived, and the model predicts an emotion category (joy).
- Figure 1 gives a first impression that sentiment and emotion can share one unified representation space. Concretely, a unified label is decided by the similarity between samples that have the same sentiment label.

### Contributions

![image-20231007164203289](/images/image-20231007164203289.png)

### Method

This part can be split into five pieces: Method - Overall Architecture, Method - Task Formalization, Method - Pre-trained Modality Fusion (PMF), **Method - Inter-modality Contrastive Learning**, and Method - Grounding UL to MSA and ERC.

1.  **Method - Overall Architecture**

![image-20231007164416156](/images/image-20231007164416156.png)

![image-20231007164437307](/images/image-20231007164437307.png)

A few things to notice in Figure 2: the training set uses both MSA and ERC datasets, brought together through the UL (universal label). The fusion part then introduces contrastive learning. Contrastive learning takes an anchor as the reference, pulls the anchor and its positive samples closer in feature space, and pushes the anchor and its negative samples further apart. In this model, the text modality (the little purple one) is the anchor: within the same sample, the representations of the three modalities are made similar (pull close), and across different samples the three modalities are pushed far apart. So there is 1 positive sample and n negative samples here.

2.  **Method - Task Formalization**

![image-20231007164806498](/images/image-20231007164806498.png)

Audio modality: librosa turns the raw audio input into a numerical sequence vector, and the Mel spectrogram is extracted as the audio feature.

Video modality: a fixed number of T frames is extracted from each clip, and an EfficientNet pre-trained (supervised) on the VGGface 4 and AFEW datasets produces the video features.

![image-20231007164821984](/images/image-20231007164821984.png)

Pay attention to why MSA and ERC samples can be divided into positive, neutral and negative sets by sentiment polarity. I was confused about this for a long time: I thought the labels in ERC datasets were only emotion categories, so where would sentiment polarity come from? In fact, the ERC datasets used here do have sentiment polarity, while the MSA datasets have no emotion labels. That is roughly the idea; see the code and the datasets for details.

3.  **Method - Pre-trained Modality Fusion (PMF)**

![image-20231007164854172](/images/image-20231007164854172.png)

M~i~ is the modality representation obtained after the LSTM.

4.  **Method - Inter-modality Contrastive Learning**

![image-20231007164908541](/images/image-20231007164908541.png)

5.  **Method - Grounding UL to MSA and ERC**

![image-20231007164948129](/images/image-20231007164948129.png)

### Experiments

![image-20231007165412671](/images/image-20231007165412671.png)

The last two datasets use ACC and WF1.

![image-20231007165435291](/images/image-20231007165435291.png)

The results are really, really good.

![image-20231007165449012](/images/image-20231007165449012.png)

![image-20231007165500944](/images/image-20231007165500944.png)

### Conclusion & Limitations

![image-20231007165512816](/images/image-20231007165512816.png)

![image-20231007165523868](/images/image-20231007165523868.png)

On the limitation: sample similarity is computed from the text modality only, without using the other modalities, so the authors think the similarity computation can still be improved.

My takeaway: feature fusion could probably be improved as well. This part still mainly relies on concatenation:

![image-20231007172822666](/images/image-20231007172822666.png)
