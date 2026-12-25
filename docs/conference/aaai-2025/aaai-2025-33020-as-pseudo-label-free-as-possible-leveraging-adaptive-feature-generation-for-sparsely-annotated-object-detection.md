---
title: "As Pseudo-Label Free as Possible: Leveraging Adaptive Feature Generation for Sparsely Annotated Object Detection"
title_zh: 尽可能避免使用伪标签：利用自适应特征生成实现稀疏标注目标检测
authors: "Shuilian Yao, Yu Liu, Qi Jia, Sihong Chen, Wei Zhuo"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/33020/35175"
tags: ["query:hsi-fsod"]
score: 6.0
evidence: 稀疏标注目标检测与特征生成
tldr: 稀疏标注目标检测因标注不足导致特征多样性匮乏，而现有伪标签方法在极端稀疏下噪声严重。本文提出自适应特征生成模型AdaptFG，将预训练CLIP的语义嵌入经适配器映射到检测器特征空间，由类名驱动VAE生成多样化特征。实验表明该方法在不依赖伪标签的情况下提升了稀疏标注下的检测精度，为少标注检测提供了新途径。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-33020
canonical_id: "work:331266c403d4d32000cd945d"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 稀疏标注下特征多样性不足，且现有伪标签方法在极端稀疏场景中会引入大量噪声。
method: 提出AdaptFG模型，将CLIP语义嵌入通过适配器映射到检测器特征空间，用类名驱动VAE生成特征。
result: 在稀疏标注检测设定下避免了伪标签噪声，并有效提升检测性能与特征多样性。
conclusion: 基于类名的特征生成可替代伪标签，为少标注目标检测提供更干净的监督信号。
---

## 摘要
与全监督目标检测相比，使用稀疏标注进行训练通常因特征多样性不足而导致性能下降。现有的稀疏标注目标检测（SAOD）方法通常依赖伪标签策略，但这些伪标签在极端稀疏条件下容易引入噪声。为了同时避免伪标签噪声的影响并增强特征多样性，我们提出了一种新颖的自适应特征生成（AdaptFG）模型，该模型基于类别名称生成特征。该模型将预训练的 CLIP 集成到基于 VAE 的特征生成器中，其核心创新在于一个自适应地将 CLIP 的语义嵌入映射到目标检测器域的适配器（Adaptor）。此外，我们在检测器中引入类间关系推理，有效缓解了由相似特征导致的误分类。大量实验结果表明，AdaptFG 在 PASCAL VOC 和 MS COCO 基准上始终优于最先进的 SAOD 方法。

## Abstract
Compared to fully supervised object detection, training with sparse annotations typically leads to a decline in performance due to insufficient feature diversity. Existing sparsely annotated object detection (SAOD) methods often rely on pseudo-labeling strategies, but these pseudo-labels tend to introduce noise under extreme sparsity. To simultaneously avoid the impact of pseudo-label noise and enhance feature diversity, we propose a novel Adaptive Feature Generation (AdaptFG) model that generates features based on class names. This model integrates a pre-trained CLIP into a VAE-based feature generator, with its core innovation being an Adaptor that adaptively maps CLIP’s semantic embeddings to the object detector domain. Additionally, we introduce inter-class relationship reasoning in detector, which effectively mitigates misclassifications stemming from similar features. Extensive experimental results demonstrate that AdaptFG consistently outperforms state-of-the-art SAOD methods on the PASCAL VOC and MS COCO benchmarks.