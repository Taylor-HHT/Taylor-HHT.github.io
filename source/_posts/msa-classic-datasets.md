---
title: Classic Datasets for Multimodal Sentiment Analysis
date: 2025-03-03 22:24:57
updated: 2026-12-27 12:00:00
categories: Papers
tags:
  - MSA
  - Datasets
description: An introduction to the classic MSA datasets, split into two-modality (image-text) and three-modality (video) datasets.
alias: 2025/03/03/介绍MSA中经典数据集/index.html
---

An introduction to the classic MSA datasets, split into two-modality (image-text) and three-modality (video) datasets.

<!-- more -->

## A quick look at dataset samples

The main point is to understand the images, the text and the task labels, and how the samples relate to each other, for example one piece of text that comes with several images.

### Image-text

#### 1. YELP

- Content: collected from the review site Yelp.com. It contains Yelp reviews of restaurants and food from five cities: Boston, Chicago, Los Angeles, New York and San Francisco.
- Size: 44,305 reviews and 244,569 images in total (each review has several images). A review has 13 sentences and 230 words on average.
- Sentiment annotation: each review gets a sentiment score of 1, 2, 3, 4 or 5.

```json
{
    "Rating": 1,
    "BusinessId": "billys-sub-shop-boston",
    "Text": "skip this house of slinging hash it has nothing on the ball the food is thrown on your plate broken yolks burnt home fries etc .|||dont go .",
    "UserId": "4-qeqjN2lgo0yzjYr-Of5Q",
    "City": "Boston",
    "Photos": [
        {
            "Caption": "Photo of Billy's Sub Shop - Boston, MA, United States",
            "_id": "ltEGQJMd4Pu79-tpO-00vQ"
        },
        {
            "Caption": "Two eggs over easy with bacon and home fries",
            "_id": "-d-UehCQJkce1ukqMDXs5Q"
        },
        {
            "Caption": "Eggs home fries and ham",
            "_id": "3XqXPXfLF5bKr0J5qEVzLg"
        }
    ],
    "_id": "XXoVesfwJ-s4pD0EHoLGHA"
}
```

| JSON | PHOTO |
|------|-------|
| 4.04GB compressed, 8.65GB uncompressed | 6.93GB compressed, 7.11GB uncompressed |
| 1 .tgz file compressed<br>1 .pdf file and 5 .json files uncompressed | 1 .tar file compressed<br>1 .json file, 1 text file, 1 .pdf and 1 folder containing 200,100 photos |

- yelp_academic_dataset_business.json
  - Contains business data including location data, attributes, and categories.
- yelp_academic_dataset_review.json
  - Contains full review text data including the user_id that wrote the review and the business_id the review is written for.
- yelp_academic_dataset_user.json
  - User data including the user's friend mapping and all the metadata associated with the user.
- yelp_academic_dataset_checkin.json
  - Checkins on a business.
- yelp_academic_dataset_tip.json
  - Tips written by a user on a business. Tips are shorter than reviews and tend to convey quick suggestions.
- yelp_academic_dataset_photo.json
  - Contains photo data including the caption and classification (one of "food", "drink", "menu", "inside" or "outside").

[https://www.yelp.com/dataset/documentation/main](https://www.yelp.com/dataset/documentation/main)

[Yelp Dataset (kaggle.com)](https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset/data)

[https://github.com/PreferredAI/vista-net](https://github.com/PreferredAI/vista-net)

#### 2. Tumblr

Not open-sourced.

> We cannot redistribute our dataset due to licensing restrictions, but the code to replicate the dataset and the results is available on…

![image-20231015223426255](/images/20210428173803544.png)
![image-20231015223426255](/images/2021042817412246.jpeg)

#### 3. MVSA

Multiple

- labelResultAll.txt

| ID   | text,image        | text,image      | text,image        |
|------|-------------------|-----------------|-------------------|
| 2499 | positive,positive | neutral,neutral | positive,positive |

- /data
  - 2499.jpg
  - 2499.txt: a sentence

**The difference between single and multiple**

![image-20231015223426255](/images/image-20231015223426255.png)

#### 4. MSA-IR

Text shape (4600, 50, 200), with the text already processed; image shape (4600, 224, 224, 3).

Each modality has its own label, and there is also an overall label and an image-text relevance label.

For the protection of copyright, we cannot provide the origin tweets in MSA-IR. Instead, we provide the preprocessed data in the form of **pickles**.

(1) ***Txt_label*** represents the sentiment polarity conveyed by textual description. Each text is given a label from the set {negative (labeled as -1), neutral (0), positive (1)}.
(2) ***Img_label*** represents the sentiment polarity conveyed by visual content. Each image is given a label from the set {negative (-1), neutral (0), positive (1)}.
(3) ***Multi_label*** represents the sentiment polarity conveyed by the whole image-text post. Each multimodal tweet is given a label from the set {negative (-1), neutral (0), positive (1)}.
(4) ***Cor_label*** represents the information relevance between an image and its corresponding text. Each multimodal tweet is given a label from the set {relevant (labeled as y), irrelevant (n)}.

- Note that, because Web users may post tweets without the restriction on image-text correlation, text and image in a message are not necessarily assigned the same sentiment label.
- ***One-hot encoding*** {positive: \[1 0 0\], neutral: \[0 1 0\], negative: \[0 0 1\]; relevant: \[1 0\], irrelevant: \[0 1\]}

#### 5. Twitter 15/17: **aspect-level**

A dataset with image-text relevance labels

image: 0001.jpg, 0002.jpg…

Twitter1517_texts and labels.xlsx:

| ID | txt | new_image_id | original_image_id | txt_label<br>(-1/1/0) | img_label<br>(-1/1/0) | multi_label<br>(-1/1/0) | cor_label<br>(y/n) |
|----|-----|--------------|-------------------|-----------|-----------|-------------|-----------|
| 1 | How Jake Paul is changing the influencer game : | 0001.jpg | 17_06_10389.jpg | 0 | 1 | 1 | n |

An aspect-term dataset

Entity-sensitive attention and fusion network for entity-level multimodal sentiment classification

![image-20231016155105925](/images/image-20231016155105925.png)

- Content: a multimodal dataset of texts and their images. The target entities are annotated, together with the sentiment expressed towards them in the text and image.
- Size: Twitter-15 has (3179/1122/1037) tweets with images, with an average length of 16.7 words; Twitter-17 has (3562/1176/1234) tweets with images (train, dev, test), with an average length of 16.2 words.
- Sentiment annotation: three sentiment classes.

![image-20231016163539151](/images/image-20231016163539151.png)

PS. During training, words are masked out for a fill-in-the-blank task: IJCAI2019_data

Adapting BERT for Target-Oriented Multimodal Sentiment Classification

[jefferyYu/TomBERT: Dataset and codes for our IJCAI 2019 paper "Adapting BERT for Target-Oriented Multimodal Sentiment Classification" (github.com)](https://github.com/jefferyYu/TomBERT)

![image-20231014233145527](/images/image-20231014233145527.png)

#### 6. Multi-ZOL: **aspect-level**

Original paper: Multi-Interactive Memory Network for Aspect Based Multimodal Sentiment Analysis

- Content: reviews of mobile phones collected from ZOL.com, an IT information and business portal.
- Size: the raw data has 12,587 reviews (7,359 single-modal and 5,288 multimodal), covering 114 brands and 1,318 phones. The 5,288 multimodal reviews form the Multi-ZOL dataset. Each multimodal item contains one text, one set of images, and at least one but no more than six aspects.
- Sentiment annotation: the six aspects are price-performance ratio, performance configuration, battery life, appearance and feeling, photographing effect, and screen. This gives 28,469 aspects in total (= 5288 × \[1-6\]). Each aspect has a sentiment score from 1 to 10.

[Multi-ZOL multimodal sentiment analysis dataset (Baidu AI Studio)](https://aistudio.baidu.com/datasetdetail/127654)

A raw sample (the dataset itself is in Chinese):

```json
{

 "brand": "21克手机",
 "cellphone_name": "21克F1",
 "review_title": "目前最好用的老人机，没有之一",
 "review_data": "屏幕清晰，色彩鲜艳（这个价位来说），电池大，而且不厚，按键大而且柔和，回馈力度也刚好。最值得称道的是通话声音，真的很好，浑厚明亮，最大音量也不会出现破音，环境嘈杂也听的一清二楚，适合老人。收音机不需要插耳机就能直接搜台，终于不是鸡肋了，还能接蓝牙耳机听歌。来电铃声也挺大。拔了电池不会错时间，这个比诺基亚的功能机好多了。。1、没有双卡版本，这个后续可以发展。系统字体均比较大，但是拨号界面的字体却不算很大，这个可以改进。。适合拿来做智能机备机，毕竟超长的续航能省不少事，也是和老人专门拿来打电话，操作上还是比较人性化的。。",
 "review_total_score": 9.4,
 "items_score": {
 "性价比": 10.0,
 "性能配置": 8.0,
 "电池续航": 10.0,
 "外观手感": 10.0,
 "拍照效果": 10.0,
 "屏幕效果": 8.0
 },
 "reply_num": 0.0,
 "zan_num": 87.0,
 "img_num": 6,
 "img_path": [
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJlYLs9aIeFs3AC0Ie1J2oNAAADLcQLR2TYALQiT191.jpg",
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJ1YLs9-IFdcmACcidxhfC4wAADLcQOh7NcAJyKP046.jpg",
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJ1YLs-mIZH5DACYEsqcIr-oAADLcgC3cRYAJgTK207.jpg",
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJ1YLs--ICST6ACAewfbwEYcAADLcgGmVS0AIB7Z276.jpg",
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJlYLs_aILUb0ACEadavtNXIAADLcgJH87gAIRqN266.jpg",
 "..\\img\\https___pro-fd.zol-img.com.cn_g5_M00_02_0F_ChMkJ1YLs_-ILNrGACV7aNMa-rEAADLcgMWiYsAJXuA572.jpg"
 ]
}
```

#### 7. Twitter sarcasm dataset: sarcasm detection

The goal of sarcasm detection is to decide whether a piece of text contains a sarcastic expression.

- Twitter sarcasm dataset
  - The dataset is built from Twitter. English tweets that contain an image and certain hashtags (such as #sarcasm) are collected as positive examples, and English tweets with an image but without such hashtags are collected as negative examples.
  - Size: the dataset is split into training, development and test sets with 19,816, 2,410 and 2,409 tweets with images.
  - Sentiment annotation: binary, sarcastic / not sarcastic.

data: [https://github.com/headacheboy/data-of-multimodal-sarcasm-detection](https://github.com/headacheboy/data-of-multimodal-sarcasm-detection)

Implementation: [https://github.com/ZLJ2015106/pytorch-multimodal_sarcasm_detection](https://github.com/ZLJ2015106/pytorch-multimodal_sarcasm_detection)

#### 8. TumEmo

Image-text Multimodal Emotion Classification via Multi-view Attentional Network (IEEE Transactions on Multimedia, 2020)

[YangXiaocui1215/MVAN (github.com)](https://github.com/YangXiaocui1215/MVAN)

id_and_label.txt: Each line is a label of an image-text post corresponding to the ID (0,1,2, etc.).

image-text posts: containing images and texts, with ID being the image and text filename (0,1,2, etc.).

- Content: crawled from Tumblr

![image-20231015232919227](/images/image-20231015232919227.png)

- Size: 195,265 image-text pairs

![image-20231015224908162](/images/image-20231015224908162.png)

- Sentiment annotation: seven emotion classes

```excel
id label
0  Angry
1  Angry
2  Angry
3  Angry
4  Angry
5  Angry
6  Angry
```

### Image-text-audio

#### 9. CMU-MOSI & CMU-MOSEI: review videos

In the SDK each dataset has three sets of content: `highlevel`, `raw` and `labels`. `highlevel` contains the extracted features for each modality (e.g OpenFace facial landmarks, openSMILE acoustic features) while `raw` contains the raw transctripts, phonemes.

Files ending in .csd are a data structure in the SDK called computational sequences.

Taking the high-level data as an example:

```python
from mmsdk import mmdatasdk as md

visual_field = "CMU_MOSI_Visual_Facet_41.csd"
acoustic_field = "CMU_MOSI_OpenSmile_EB10.csd"
text_field = "CMU_MOSI_TimestampedWordVectors.csd"
features = [
  text_field, 
  visual_field, 
  acoustic_field
]
recipe = {feat: os.path.join('F:/files/JupyterProjects/data', feat).replace('\\', '/') for feat in features}

dataset = md.mmdataset(recipe)
```

Each dataset consists of the computational sequences of three modalities. Each computational sequence contains several videos, and every computational sequence has the same number of ids.

The keys of this **dataset** are the three modality_file_name values above. Each modality is again a dictionary: the key is the video id and the value is a tuple (feature, intervals). The former is the feature and the latter gives the start and end time of each timestamp.

Annotations are also computational sequences, since they are also just some values distributed on different time spans (e.g 1-3s is 'angry', 12-26s is 'neutral'). Hence, we just add the label computational sequence to the dataset and then align to the labels.

[CMU-MultimodalSDK-Tutorials/tutorial_interactive.ipynb at master · Justin1904/CMU-MultimodalSDK-Tutorials (github.com)](https://github.com/Justin1904/CMU-MultimodalSDK-Tutorials/blob/master/tutorial_interactive.ipynb)

[CMU-MultiComp-Lab/CMU-MultimodalSDK (github.com)](https://github.com/CMU-MultiComp-Lab/CMU-MultimodalSDK)

- Content: MOSI collects video blogs (vlogs) from YouTube, mostly movie review videos.
- Size: the videos are 2 to 5 minutes long. 93 videos were collected at random, from 89 different speakers (41 female and 48 male). Most speakers are roughly 20 to 30 years old and come from different ethnic backgrounds.
- Sentiment annotation: the videos were annotated by five annotators from Amazon's crowdsourcing platform and the scores were averaged, giving seven sentiment classes from -3 to +3. The annotation is not the viewer's feeling but the sentiment of the reviewer in the video.

- Content: CMU-MOSEI collects monologue videos from YouTube, and videos with too many people in them were removed.
- Size: the final dataset contains 3,228 videos, 23,453 sentences, 1,000 speakers and 250 topics, with a total length of 65 hours.
- Sentiment annotation: the dataset has both sentiment and emotion annotations. The sentiment annotation gives each sentence one of seven classes in \[-3, 3\]. The emotion annotation covers six emotions: happiness, sadness, anger, fear, disgust and surprise.

~~1) YouTube dataset~~

~~2) ICT-MMMO dataset~~

- **Sentiment classification on conversational videos:**

1) MELD

[MELD: A Multimodal Multi-Party Dataset for Emotion Recognition in Conversations](https://paperswithcode.com/paper/meld-a-multimodal-multi-party-dataset-for)

- Content: MELD comes from the EmotionLines dataset, a text-only dialogue dataset from the classic TV series Friends. MELD builds on it and is a multimodal dataset with video, text and audio.
- Size: the final dataset contains 13,709 clips.
- Sentiment annotation: each clip has an emotion annotation with seven classes (fear and so on), and also a three-class sentiment annotation: positive, negative or neutral.

[https://paperswithcode.com/sota/emotion-recognition-in-conversation-on-meld](https://paperswithcode.com/sota/emotion-recognition-in-conversation-on-meld)

2) IEMOCAP

- Content: IEMOCAP is a special case. It was not collected from user-uploaded videos on platforms such as YouTube, nor from well-known TV shows such as Friends. It is a multimodal dataset recorded from 10 actors performing around specific topics: 5 professional male actors and 5 professional female actors acting out conversations on given topics.
- Size: 4,787 improvised utterances and 5,255 scripted utterances in total, with an average duration of 4.5 seconds each and a total length of 11 hours.
- Sentiment annotation: the final annotation is an emotion annotation with ten classes, including fear and sadness.

- **Sentiment classification on news videos:**

1) News Rover Sentiment

- Content: News Rover Sentiment is a dataset from the news domain. It uses videos of various US news programmes and channels recorded between 13 August 2013 and 25 December 2013. The data is categorised by person and occupation, and the videos are limited to between 4 and 15 seconds. The authors argue that it is hard to read people's emotions from very short videos, while videos longer than 15 seconds may contain several statements with different emotions.
- Size: the final dataset has 929 clips.
- Sentiment annotation: each clip has a three-class sentiment annotation.

- **Sarcasm detection on conversational videos:**

~~1) MUStARD~~

- Content: MUStARD is a dataset for multimodal sarcasm detection. Its sources are broad and include well-known TV series such as The Big Bang Theory, Friends and The Golden Girls. The authors collected sarcastic videos from these series and took non-sarcastic videos from MELD.
- Size: the final dataset contains 690 video clips, 345 sarcastic and 345 non-sarcastic.
- Sentiment annotation: whether the clip is sarcastic or not.
