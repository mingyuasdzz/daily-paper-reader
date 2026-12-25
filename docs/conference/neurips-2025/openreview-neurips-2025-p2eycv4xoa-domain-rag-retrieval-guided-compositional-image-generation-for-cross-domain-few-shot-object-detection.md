---
title: "Domain-RAG: Retrieval-Guided Compositional Image Generation for Cross-Domain Few-Shot Object Detection"
title_zh: Domain-RAG：面向跨域少样本目标检测的检索引导式组合图像生成
authors: "Yu Li, Xingyu Qiu, Yuqian Fu, Jie Chen, Tianwen Qian, Xu Zheng, Danda Pani Paudel, Yanwei Fu, Xuanjing Huang, Luc Van Gool, Yu-Gang Jiang"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/d8af9a23bf25dedfb32433597c462045-Paper-Conference.pdf"
tags: ["query:hsi-fsod"]
score: 7.0
evidence: 跨域少样本目标检测与极少标注样本
tldr: 跨域少样本目标检测需在仅有个位数标注样本的新域中识别新类别，但复制粘贴与文生图增广难以同时保证类别正确与域风格一致。本文提出无需训练的检索引导组合式图像生成框架Domain-RAG，利用检索到的目标域背景与前景组合生成真实且域对齐的训练样本。实验表明其在跨域少样本检测设定下明显优于现有增广策略，为稀缺标注场景的数据合成提供了新思路。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-p2eycv4xoa
canonical_id: "work:b1714a2b1c49bf431b92bc09"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/d8af9a23bf25dedfb32433597c462045-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/d8af9a23bf25dedfb32433597c462045-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 480, \"height\": 337}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 436, \"height\": 322}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 462, \"height\": 324}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 471, \"height\": 331}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 375, \"height\": 500}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 448, \"height\": 446}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-p2eycv4xoa/fig-010.webp\", \"caption\": \"\", \"page\": 10, \"index\": 10, \"width\": 404, \"height\": 629}]"
motivation: 跨域少样本目标检测中现有增广与生成方法难以兼顾视觉真实性与目标域对齐，容易破坏类别语义。
method: 提出免训练的检索引导组合生成框架Domain-RAG，检索目标域背景并与前景组合合成类别正确、域一致的样本。
result: 在跨域少样本检测基准上优于复制粘贴和文生图等增广策略，显著提升新类别检测性能。
conclusion: 检索引导的组合生成可有效缓解跨域少样本检测的数据稀缺与域偏移问题。
---

## 摘要
跨域少样本目标检测（CD-FSOD）旨在仅利用来自此前未见域的少量标注样本检测新类别目标。尽管数据增强与生成式方法在少样本学习中展现出潜力，但由于需要同时保证视觉真实性与域对齐，其在CD-FSOD中的有效性仍不明确。现有策略（如复制粘贴增强和文本到图像生成）往往无法保持正确的目标类别，或无法生成与目标域一致的背景，使其难以直接应用于CD-FSOD。为应对这些挑战，我们提出Domain-RAG，一种无需训练、检索引导且专为CD-FSOD设计的组合图像生成框架。Domain-RAG包括三个阶段：域感知背景检索、域引导背景生成以及前景-背景组合。具体而言，首先将输入图像分解为前景和背景区域；随后检索语义和风格相似的图像，以原始上下文与检索上下文为条件，引导生成模型合成新背景；最后，将保留的前景与新生成的域对齐背景组合，形成生成图像。无需任何额外监督或训练，Domain-RAG即可在多种任务中生成高质量、域一致的样本，包括CD-FSOD、遥感FSOD和伪装FSOD。大量实验表明，该方法在强基线上取得一致提升，并取得了新的最先进结果。代码将在录用后发布。源代码与使用说明见 https://github.com/LiYu0524/Domain-RAG。

## Abstract
Cross-Domain Few-Shot Object Detection (CD-FSOD) aims to detect novel objects with only a handful of labeled samples from previously unseen domains. While data augmentation and generative methods have shown promise in few-shot learning, their effectiveness for CD-FSOD remains unclear due to the need for both visual realism and domain alignment. Existing strategies, such as copy-paste augmentation and text-to-image generation, often fail to preserve the correct object category or produce backgrounds coherent with the target domain, making them non-trivial to apply directly to CD-FSOD. To address these challenges, we propose Domain-RAG, a training-free, retrieval-guided compositional image generation framework tailored for CD-FSOD. Domain-RAG consists of three stages: domain-aware background retrieval, domain-guided background generation, and foreground-background composition. Specifically, the input image is first decomposed into foreground and background regions. We then retrieve semantically and stylistically similar images to guide a generative model in synthesizing a new background, conditioned on both the original and retrieved contexts. Finally, the preserved foreground is composed with the newly generated domain-aligned background to form the generated image. Without requiring any additional supervision or training, Domain-RAG produces high-quality, domain-consistent samples across diverse tasks, including CD-FSOD, remote sensing FSOD, and camouflaged FSOD. Extensive experiments show consistent improvements over strong baselines and establish new state-of-the-art results. Codes will be released upon acceptance.The source code and instructions are available at https://github.com/LiYu0524/Domain-RAG.