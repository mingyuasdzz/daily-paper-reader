---
title: Multispectral Pedestrian Detection with Sparsely Annotated Label
title_zh: 稀疏标注标签下的多光谱行人检测
authors: "Chan Lee, Seungho Shin, Gyeong-Moon Park, Jung Uk Kim"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/32472/34627"
tags: ["query:hsi-fsod"]
score: 6.0
evidence: 多光谱影像中稀疏标注条件下的目标检测
tldr: 多光谱行人检测中标注往往稀疏，现有稀疏标注目标检测方法既缺少对缺失标注伪标签质量的改进，又受限于固定真值标注导致外观多样性不足。本文提出SAMPD框架，引入多光谱行人感知自适应权重与正伪标签增强模块提升伪标签质量，并扩展训练中的行人外观覆盖。实验表明该方法在稀疏标注条件下提升了检测性能，为少标注多光谱目标检测提供了有效方案。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-32472
canonical_id: "work:90c9be29bdaebb98d8f559c6"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 多光谱稀疏标注检测中伪标签质量不足，且固定真值标注限制外观多样性学习。
method: 提出SAMPD框架，包含多光谱行人感知自适应权重与正伪标签增强模块以改进伪标签并扩展外观。
result: 在稀疏标注的多光谱行人检测场景中取得性能提升。
conclusion: 为少标注多光谱目标检测提供了伪标签质量优化的有效框架。
---

## 摘要
尽管现有的稀疏标注目标检测（SAOD）方法在多光谱域中处理稀疏标注环境（其中仅有部分行人被标注）方面已取得进展，但它们仍存在以下局限：（i）缺乏对提升缺失标注的伪标签质量的考虑；（ii）依赖固定的真实标注，导致在多光谱域中仅能学习有限范围的行人视觉外观。为解决这些问题，我们提出了一种新框架，称为稀疏标注多光谱行人检测（SAMPD）。针对局限（i），我们引入了多光谱行人感知自适应权重（MPAW）和正伪标签增强（PPE）模块。这些模块利用多光谱知识，确保生成高质量伪标签，并根据模态特征提高高质量伪标签的权重，从而实现有效学习。为解决局限（ii），我们提出了自适应行人检索增强（APRA）模块，该模块自适应地融合来自真实标注的行人图像块，并动态地将高质量伪标签与真实标注结合，促进更多样化的行人学习池。大量实验结果表明，我们的SAMPD显著提升了多光谱域稀疏标注环境中的性能。

## Abstract
Although existing Sparsely Annotated Object Detection (SAOD) approches have made progress in handling sparsely annotated environments in multispectral domain, where only some pedestrians are annotated, they still have the following limitations: (i) they lack considerations for improving the quality of pseudo-labels for missing annotations, and (ii) they rely on fixed ground truth annotations, which leads to learning only a limited range of pedestrian visual appearances in the multispectral domain. To address these issues, we propose a novel framework called Sparsely Annotated Multispectral Pedestrian Detection (SAMPD). For limitation (i), we introduce Multispectral Pedestrian-aware Adaptive Weight (MPAW) and Positive Pseudo-label Enhancement (PPE) module. Utilizing multispectral knowledge, these modules ensure the generation of high-quality pseudo-labels and enable effective learning by increasing weights for high-quality pseudo-labels based on modality characteristics. To address limitation (ii), we propose an Adaptive Pedestrian Retrieval Augmentation (APRA) module, which adaptively incorporates pedestrian patches from ground-truth and dynamically integrates high-quality pseudo-labels with the ground-truth, facilitating a more diverse learning pool of pedestrians. Extensive experimental results demonstrate that our SAMPD significantly enhances performance in sparsely annotated environments within the multispectral domain.