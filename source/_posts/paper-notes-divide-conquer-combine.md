---
title: 'Paper Reading Notes: Divide, Conquer and Combine: Hierarchical Feature Fusion Network with Local and Global Perspectives for Multimodal Affective Computing'
date: 2023-10-08 17:12:42
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Paper Reading
description: 'As the title says, the core of the method is a hierarchical fusion network that learns local and global information, in three stages: Divide, Conquer and Combine.'
alias: 2023/10/08/论文阅读笔记Divide-Conquer-and-Combine-Hierarchical-Feature-Fusion-Network-with-Local-and-Global-Perspectives-for-Multimodal-Affective-Computing/index.html
---

As the title says, the core of the method is a hierarchical fusion network that learns local and global information. The authors define the process as three stages: Divide, Conquer and Combine.

<!-- more -->

The overall framework is shown below. Features are extracted separately from text, image and audio. The Divide stage adds a sliding window, which in effect "cuts" the features of the three modalities into pieces. The small local chunks then go through an outer product (the same idea as the TFN model). The outer product fuses the local features, and this is the Conquer stage. Finally, the Combine stage uses the proposed ABS-LSTM to extract global features.

![image-20231007190803453](/images/image-20231007190803453.png)

Next, some details of the model, including the ABS-LSTM proposed in the paper.

ABS-LSTM can extract global features because it pays special attention to the interactions and information of the previous t time steps: given the current input, it assigns a weight score to each of the previous t time steps.

The cell and the states at step `L` are computed as follows:

![image-20231007193954999](/images/image-20231007193954999.png)

Then come the LSTM equations:

![image-20231007194913954](/images/image-20231007194913954.png)

Compared with a conventional LSTM, h~l~ and c~l~ replace h~l-1~ and c~l-1~. A conventional LSTM brings in earlier information through the previous step's h~l-1~ and c tensors, whereas ABS-LSTM focuses directly on the previous t time-step states, so the current step attends to them more.

To keep earlier information from being diluted, an attention mechanism, GIA, is added to the computation of the LSTM hidden states:

![image-20231007202145251](/images/image-20231007202145251.png)

The two parameters w~h~ and w~x~ carry the importance of the hidden vector at step l and of the current input. So in the computation of h~l~^a^, W~h2~w~h~ acts as the weight and W~x2~w~x~ as the bias, bringing in both pieces of information.

Results:

![image-20231007204539523](/images/image-20231007204539523.png)

One more small point: the paper analyses the stride s and the size d of the sliding window, and finds that when s is larger than d (that is, when some modality features are left out of the fusion stage) the performance does not change much. This suggests that the modality features contain redundancy.
