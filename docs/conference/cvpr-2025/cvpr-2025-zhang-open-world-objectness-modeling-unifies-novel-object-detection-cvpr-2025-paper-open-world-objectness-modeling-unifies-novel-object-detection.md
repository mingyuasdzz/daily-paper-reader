---
title: Open-World Objectness Modeling Unifies Novel Object Detection
title_zh: 开放世界目标性建模统一新颖目标检测
authors: "Zhang, Shan, Ni, Yao, Du, Jinhao, Xue, Yuan, Torr, Philip, Koniusz, Piotr, van den Hengel, Anton"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_Open-World_Objectness_Modeling_Unifies_Novel_Object_Detection_CVPR_2025_paper.pdf"
tags: ["query:hsi-fsod"]
score: 6.0
evidence: 以类无关目标性建模应对标注不足下的新类泛化
tldr: 开放世界与新类检测需要泛化到训练类别分布之外，但未见目标常被误判为已知类或被当作背景，且标注不足时变分后验难以收敛。本文提出类无关的目标性度量，用变分近似显式建模目标性与类别标签的联合分布，并从理论上分析静态先验导致KL不收敛的根源加以改进。实验表明该方法统一了开放世界与新类目标检测并提升了对未见类别的召回，为少标注检测泛化提供原理性支撑。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper
canonical_id: "work:f6d503833ef7b62b8b4c2c85"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 384, \"height\": 385}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 640, \"height\": 425}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 384, \"height\": 385}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 384, \"height\": 385}]"
motivation: 开放世界与新类检测中未见目标易被误分类或判为背景，且标注不足时变分训练难以收敛。
method: 用变分近似显式建模目标性与类别标签的联合分布，构造类无关的目标性度量并改进先验设定。
result: 理论上定位了KL不收敛的根源，实验中统一了开放世界与新类检测并提升未见类召回。
conclusion: 类无关目标性建模为标注受限条件下的新类泛化提供了统一框架。
---

## 摘要
开放世界目标检测的挑战与少样本和零样本学习类似，在于泛化到训练数据的类别分布之外。本文提出一种通用的类别无关目标性度量，以限制对标注样本的偏置。开放世界检测中的一个问题是，先前未见的物体常被分类器误分为已知类别或被过滤为背景。为避免这一问题，我们使用变分近似显式建模目标性与类别标签的联合分布。然而，在缺乏足够标注数据时，最小化估计后验与静态正态先验之间的KL散度无法收敛。我们的理论分析确定了该失败的根源，并促使采用方差根据估计后验动态调整的高斯先验作为替代。为进一步减少误分类，我们引入基于能量的间隔损失，鼓励未知物体向分布的高密度区域移动，从而降低未知检测的不确定性。我们的开放世界目标性建模（OWOBJ）提升了新颖目标检测，尤其是在低数据场景下。OWOBJ是一种灵活的插件，在开放世界、少样本和零样本开放词汇目标检测中优于基线。

## Abstract
The challenge in open-world object detection, similarly to few- and zero-shot learning, is to generalize beyond the class distribution of the training data. In this paper, we propose a general class-agnostic objectness measure to limit bias toward labeled samples. One issue in open-world detection is that previously unseen objects are often misclassified as known categories or filtered as background by classifiers. To prevent this, we explicitly model the joint distribution of objectness and category labels using variational approximation. However, without sufficient labeled data, minimizing the KL divergence between the estimated posterior and a static normal prior fails to converge. Our theoretical analysis identifies the root cause of this failure and motivates adopting a Gaussian prior with variance dynamically adapted to the estimated posterior as a surrogate. To further reduce misclassification, we introduce an energy-based margin loss that encourages unknown objects to move toward high-density regions of the distribution, thus reducing the uncertainty of unknown detections. Our Open-World OBJectness modeling (OWOBJ) boosts novel object detection, especially in low-data regimes. OWOBJ is a flexible plugin that outperforms baselines in Open-World, Few-Shot, and zero-shot Open-Vocabulary Object Detection.