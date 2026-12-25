# HSI-FSOD · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251225-20261224-starter-hsi-fsod/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251225-20261224-starter-hsi-fsod/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：查找与高光谱少样本目标检测相关的论文
- **覆盖范围**：arXiv 2025-12-25 ~ 2026-12-24；顶会近 24 个月（2024-12-25 ~ 2026-12-24）
- **精选论文**：共 50 篇（精读 16 篇 · 速读 34 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

高光谱少样本目标检测（HSI-FSOD）旨在仅有少量标注样本的条件下，利用高光谱图像丰富的光谱-空间信息实现目标定位与识别。当前研究主要沿三条脉络展开：一是将少样本目标检测（FSOD）中的原型学习、元学习与视觉-语言模型适配迁移至高光谱场景；二是针对高光谱数据特性设计光谱-空间协同表征与频域建模方法；三是构建专用基准与评测协议以应对小目标、伪装与跨域等挑战。关键挑战在于光谱维度高、标注极度稀缺、跨传感器域偏移严重，以及如何在有限样本下兼顾光谱判别性与空间定位精度。

**核心代表论文：**

- [Physics-Aligned Spectral Mamba: Decoupling Semantics and Dynamics for Few-Shot Hyperspectral Target Detection](/20251225-20261224-starter-hsi-fsod/2604.05562v1-physics-aligned-spectral-mamba-decoupling-semantics-and-dynamics-for-few-shot-hyperspectral-target-detection)（`Arxiv2604` · 10.0分） — 物理对齐的光谱Mamba：解耦语义与动态以实现少样本高光谱目标检测
- [Rethinking Prototype-based Similarity Learning for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2606.23069v3-rethinking-prototype-based-similarity-learning-for-few-shot-object-detection)（`Arxiv2606` · 9.0分） — 重新审视面向少样本目标检测的基于原型的相似性学习
- [HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection](/conference/aaai-2025/aaai-2025-32711-hsod-bit-v2-a-challenging-benchmark-for-hyperspectral-salient-object-detection)（`AAAI25` · 8.0分） — HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准
- [Cross-Domain Few-Shot Learning for Hyperspectral Image Classification Based on Mixup Foundation Model](/20251225-20261224-starter-hsi-fsod/2601.22581v2-cross-domain-few-shot-learning-for-hyperspectral-image-classification-based-on-mixup-foundation-model)（`Arxiv2601` · 9.0分） — 基于Mixup基础模型的跨域小样本高光谱图像分类
- [Spectral-Spatial Synergistic Guided Network for Hyperspectral Salient Object Detection](/20251225-20261224-starter-hsi-fsod/2607.21032v1-spectral-spatial-synergistic-guided-network-for-hyperspectral-salient-object-detection)（`Arxiv2607` · 7.0分） — 面向高光谱显著目标检测的光谱-空间协同引导网络

## 1. 少样本目标检测的原型与相似度学习范式

原型学习是少样本检测的核心范式，通过将查询特征与类原型匹配实现新类识别。近期工作从不同角度改进该范式：ReSet指出原型相似度存在类间边界塌缩与空间定位线索不足两大局限，引入文本锚定语义掩码扩大类间间隔，并以分层自回归回归器逐步精化边界框；Struct2Det则将类别结构图锚定到视觉证据，通过组件查询与验证引导精修区分外观相似但局部组件不同的类别；LMP面向跨域场景，构建视觉原型并动态生成困难负原型，与文本分支联合训练以弥补纯文本提示缺失的域内视觉信息。这些方法共同表明，原型质量与空间定位的协同设计是提升少样本检测性能的关键。

**相关论文：**

- [Rethinking Prototype-based Similarity Learning for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2606.23069v3-rethinking-prototype-based-similarity-learning-for-few-shot-object-detection)（`Arxiv2606` · 9.0分） — 重新审视面向少样本目标检测的基于原型的相似性学习
- [Struct2Det: Grounding Category Structure in Visual Evidence for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2611.30469v1-struct2det-grounding-category-structure-in-visual-evidence-for-few-shot-object-detection)（`Arxiv2611` · 8.0分） — Struct2Det：将类别结构锚定于视觉证据的小样本目标检测
- [Learning Multi-Modal Prototypes for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2602.18811v1-learning-multi-modal-prototypes-for-cross-domain-few-shot-object-detection)（`Arxiv2602` · 8.0分） — 面向跨域少样本目标检测的多模态原型学习

## 2. 高光谱少样本检测的光谱-空间表征与频域建模

高光谱数据的核心优势在于连续光谱签名，但少样本条件下如何高效提取光谱-空间特征仍是难点。SpecMamba针对全参数微调易过拟合且忽略频域结构的问题，在冻结Transformer上引入离散余弦变换Mamba适配器，显式建模全局光谱依赖与谱段连续性，并以实验室光谱先验引导适配器优化；S3GNet以结构感知为核心，通过参数无关的光谱结构感知模块提取对光照变化鲁棒的本征光谱特征，并以跨流注意力实现光谱-空间协同；Hyper-HRNet则通过捕获自相似光谱特征降低维度同时保留有效光谱信息，结合全局与细节显著性表示精确定位目标轮廓。这些工作说明，光谱连续性与频域结构先验是少样本高光谱检测中值得深入利用的归纳偏置。

**相关论文：**

- [Physics-Aligned Spectral Mamba: Decoupling Semantics and Dynamics for Few-Shot Hyperspectral Target Detection](/20251225-20261224-starter-hsi-fsod/2604.05562v1-physics-aligned-spectral-mamba-decoupling-semantics-and-dynamics-for-few-shot-hyperspectral-target-detection)（`Arxiv2604` · 10.0分） — 物理对齐的光谱Mamba：解耦语义与动态以实现少样本高光谱目标检测
- [Spectral-Spatial Synergistic Guided Network for Hyperspectral Salient Object Detection](/20251225-20261224-starter-hsi-fsod/2607.21032v1-spectral-spatial-synergistic-guided-network-for-hyperspectral-salient-object-detection)（`Arxiv2607` · 7.0分） — 面向高光谱显著目标检测的光谱-空间协同引导网络
- [HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection](/conference/aaai-2025/aaai-2025-32711-hsod-bit-v2-a-challenging-benchmark-for-hyperspectral-salient-object-detection)（`AAAI25` · 8.0分） — HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准

## 3. 跨域少样本检测与基础模型适配

跨域少样本检测（CD-FSOD）要求模型在仅有少量目标域标注时适应严重域偏移。基础模型因其强泛化能力成为重要依托：MIFOMO基于遥感基础模型，通过聚合投影快速适配下游任务并以Mixup域适应缓解域间差异；TARPLE利用视觉-语言模型的对齐编码器学习目标感知语义原型，发现语义原型在图像退化下比视觉原型更稳定；FSOD-VFM融合通用候选框网络、SAM2掩码与DINOv2特征，并以图扩散重加权抑制碎片化误检；LAB-Det则探索免训练单样本域泛化，以语言作为域不变桥梁引导冻结检测器。这些方法共同指向一个趋势：冻结或轻量适配基础模型，以语义先验替代大规模参数更新。

**相关论文：**

- [Cross-Domain Few-Shot Learning for Hyperspectral Image Classification Based on Mixup Foundation Model](/20251225-20261224-starter-hsi-fsod/2601.22581v2-cross-domain-few-shot-learning-for-hyperspectral-image-classification-based-on-mixup-foundation-model)（`Arxiv2601` · 9.0分） — 基于Mixup基础模型的跨域小样本高光谱图像分类
- [TARPLE: Target-Aware Semantic Prompt Learning for Few-Shot Object Detection in Remote Sensing](/20251225-20261224-starter-hsi-fsod/2612.08219v1-tarple-target-aware-semantic-prompt-learning-for-few-shot-object-detection-in-remote-sensing)（`Arxiv2612` · 8.0分） — TARPLE：面向遥感小样本目标检测的目标感知语义提示学习
- [FSOD-VFM: Few-Shot Object Detection with Vision Foundation Models and Graph Diffusion](/20251225-20261224-starter-hsi-fsod/2602.03137v1-fsod-vfm-few-shot-object-detection-with-vision-foundation-models-and-graph-diffusion)（`Arxiv2602` · 7.0分） — FSOD-VFM：基于视觉基础模型与图扩散的少样本目标检测
- [LAB-Det: Language as a Domain-Invariant Bridge for Training-Free One-Shot Domain Generalization in Object Detection](/20251225-20261224-starter-hsi-fsod/2602.06474v1-lab-det-language-as-a-domain-invariant-bridge-for-training-free-one-shot-domain-generalization-in-object-detection)（`Arxiv2602` · 7.0分） — LAB-Det：以语言作为域不变桥梁实现目标检测的免训练单样本域泛化

## 4. 数据增强、伪标签与生成式样本扩充

在标注极度稀缺时，数据增强与伪标签是扩充监督信号的直接手段。GiPL通过零样本推理生成可靠伪标注并与真值融合迭代自训练，同时以生成式增强合成域对齐的多目标图像；ProtoRAG从少量支持样本构建判别性原型视觉记忆，并仅对模糊实例调用多模态推理；MPAD从前景-前景与前景-背景关系出发，利用扩散模型合成典型与困难样本；Domain-RAG以检索引导的组合式生成保持目标类别正确与域风格一致。这些方法的共同挑战在于合成样本的真实性与域一致性，以及伪标签噪声的控制。

**相关论文：**

- [GiPL: Generative augmented iterative Pseudo-Labeling for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2605.29539v2-gipl-generative-augmented-iterative-pseudo-labeling-for-cross-domain-few-shot-object-detection)（`Arxiv2605` · 8.0分） — GiPL：面向跨域少样本目标检测的生成式增强迭代伪标签方法
- [ProtoRAG: Prototype-Based Retrieval Augmentation for Few-Shot Fine-Grained Remote Sensing Object Detection](/20251225-20261224-starter-hsi-fsod/2609.05953v1-protorag-prototype-based-retrieval-augmentation-for-few-shot-fine-grained-remote-sensing-object-detection)（`Arxiv2609` · 8.0分） — ProtoRAG：基于原型的检索增强少样本细粒度遥感目标检测
- [Multi-Perspective Data Augmentation for Few-shot Object Detection](/conference/iclr-2025/openreview-iclr-2025-qg0wcahze0-multi-perspective-data-augmentation-for-few-shot-object-detection)（`ICLR25` · 7.0分） — 面向少样本目标检测的多视角数据增强
- [Domain-RAG: Retrieval-Guided Compositional Image Generation for Cross-Domain Few-Shot Object Detection](/conference/neurips-2025/openreview-neurips-2025-p2eycv4xoa-domain-rag-retrieval-guided-compositional-image-generation-for-cross-domain-few-shot-object-detection)（`NeurIPS25` · 7.0分） — Domain-RAG：面向跨域少样本目标检测的检索引导式组合图像生成

## 5. 高光谱目标检测基准与评测协议

专用基准的缺失长期制约高光谱目标检测研究。HSOD-BIT-V2是目前最大且最具挑战性的高光谱显著目标检测基准，围绕小目标与前景背景相似性设计五项挑战，并配套高分辨率网络Hyper-HRNet；HyperCOD则发布首个高光谱伪装目标检测基准，包含350幅高分辨率图像，覆盖小目标、复杂形状、严重遮挡与动态光照等场景，并提供基于SAM的基线HSC-SAM。这些基准为少样本设定下的方法比较提供了统一平台，但其标注规模与少样本评测协议仍需进一步细化。

**相关论文：**

- [HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection](/conference/aaai-2025/aaai-2025-32711-hsod-bit-v2-a-challenging-benchmark-for-hyperspectral-salient-object-detection)（`AAAI25` · 8.0分） — HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准
- [HyperCOD: The First Challenging Benchmark and Baseline for Hyperspectral Camouflaged Object Detection](/20251225-20261224-starter-hsi-fsod/2601.03736v1-hypercod-the-first-challenging-benchmark-and-baseline-for-hyperspectral-camouflaged-object-detection)（`Arxiv2601` · 7.0分） — HyperCOD：面向高光谱伪装目标检测的首个挑战性基准与基线

## 6. 高光谱少样本分类与检测的交叉借鉴

高光谱少样本分类与目标检测共享标注稀缺与光谱-空间建模的核心难题，分类领域的进展可为检测提供方法借鉴。FOSSeL以自监督特征学习结合空间感知图标签传播，在开集少样本像素级分类中取得竞争力；AMP以类别无关光谱原型调制CLIP注意力，实现免训练零样本分类；MBTI通过多分支LoRA微调保留全波段光谱连续性；SSFT以轻量光谱-空间双通路Transformer在标注有限时保持稳健。这些工作提示，光谱原型构建、频域约束与参数高效适配等策略可迁移至少样本目标检测。

**相关论文：**

- [Few-Shot Open-Set Hyperspectral Pixel-Wise Classification with Spatial Aware Label Propagation](/20251225-20261224-starter-hsi-fsod/2611.17974v1-few-shot-open-set-hyperspectral-pixel-wise-classification-with-spatial-aware-label-propagation)（`Arxiv2611` · 8.0分） — 基于空间感知标签传播的小样本开集高光谱逐像素分类
- [Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification](/20251225-20261224-starter-hsi-fsod/2612.19830v1-associate-match-and-propagate-full-spectrum-guidance-for-training-free-zero-shot-hyperspectral-classification)（`Arxiv2612` · 7.0分） — 关联、匹配与传播：免训练零样本高光谱分类的全光谱引导
- [MBTI: A Multi-Branch Efficient Fine-Tuning Framework for Hyperspectral Image Classification with Foundation Models](/20251225-20261224-starter-hsi-fsod/2607.12782v1-mbti-a-multi-branch-efficient-fine-tuning-framework-for-hyperspectral-image-classification-with-foundation-models)（`Arxiv2607` · 7.0分） — MBTI：一种结合基础模型的高光谱图像分类多分支高效微调框架
- [SSFT: A Lightweight Spectral-Spatial Fusion Transformer for Generic Hyperspectral Classification](/20251225-20261224-starter-hsi-fsod/2604.15828v1-ssft-a-lightweight-spectral-spatial-fusion-transformer-for-generic-hyperspectral-classification)（`Arxiv2604` · 7.0分） — SSFT：一种用于通用高光谱分类的轻量级光谱-空间融合Transformer

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection](/conference/aaai-2025/aaai-2025-32711-hsod-bit-v2-a-challenging-benchmark-for-hyperspectral-salient-object-detection)（HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准）
   - **推荐理由**：作为高光谱显著目标检测的代表性基准，先读可了解该领域的数据形态、评测方式与小目标、前景背景相似等核心挑战。
   - **信息与链接**：`AAAI25` · 2025 · 评分 8.0 · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/32711/34866) / [原文](https://ojs.aaai.org/index.php/AAAI/article/view/32711)

2. [HyperCOD: The First Challenging Benchmark and Baseline for Hyperspectral Camouflaged Object Detection](/20251225-20261224-starter-hsi-fsod/2601.03736v1-hypercod-the-first-challenging-benchmark-and-baseline-for-hyperspectral-camouflaged-object-detection)（HyperCOD：面向高光谱伪装目标检测的首个挑战性基准与基线）
   - **推荐理由**：首个高光谱伪装目标检测基准，帮助理解高光谱目标检测在复杂场景下的任务设定与基线方法。
   - **信息与链接**：`Arxiv2601` · 2026-01-07 · 评分 7.0 · [PDF](https://arxiv.org/pdf/2601.03736v1) / [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37221/41183) / [原文](https://ojs.aaai.org/index.php/AAAI/article/view/37221)

3. [Rethinking Prototype-based Similarity Learning for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2606.23069v3-rethinking-prototype-based-similarity-learning-for-few-shot-object-detection)（重新审视面向少样本目标检测的基于原型的相似性学习）
   - **推荐理由**：系统梳理原型相似度学习在少样本检测中的局限与改进，是理解FSOD核心范式的良好起点。
   - **信息与链接**：`Arxiv2606` · 2026-06-22 · 评分 9.0 · [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9171.pdf) / [原文](https://eccv.ecva.net/virtual/2026/poster/5171) / [PDF](https://arxiv.org/pdf/2606.23069v3)

### 第二阶段 · 进阶精读

4. [Physics-Aligned Spectral Mamba: Decoupling Semantics and Dynamics for Few-Shot Hyperspectral Target Detection](/20251225-20261224-starter-hsi-fsod/2604.05562v1-physics-aligned-spectral-mamba-decoupling-semantics-and-dynamics-for-few-shot-hyperspectral-target-detection)（物理对齐的光谱Mamba：解耦语义与动态以实现少样本高光谱目标检测）
   - **推荐理由**：直接命中高光谱少样本目标检测主题，展示如何以频域Mamba适配器实现参数高效的光谱自适应。
   - **信息与链接**：`Arxiv2604` · 2026-04-07 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.05562v1)

5. [Spectral-Spatial Synergistic Guided Network for Hyperspectral Salient Object Detection](/20251225-20261224-starter-hsi-fsod/2607.21032v1-spectral-spatial-synergistic-guided-network-for-hyperspectral-salient-object-detection)（面向高光谱显著目标检测的光谱-空间协同引导网络）
   - **推荐理由**：提供光谱-空间协同引导的鲁棒表征思路，有助于理解高光谱检测中如何抑制偶然光谱变化。
   - **信息与链接**：`Arxiv2607` · 2026-07-23 · 评分 7.0 · [PDF](https://arxiv.org/pdf/2607.21032v1)

6. [Learning Multi-Modal Prototypes for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2602.18811v1-learning-multi-modal-prototypes-for-cross-domain-few-shot-object-detection)（面向跨域少样本目标检测的多模态原型学习）
   - **推荐理由**：展示多模态原型学习在跨域少样本检测中的设计，其视觉原型与困难负原型构建可迁移至高光谱场景。
   - **信息与链接**：`Arxiv2602` · 2026-02-21 · 评分 8.0 · [PDF](https://arxiv.org/pdf/2602.18811v1)

7. [TARPLE: Target-Aware Semantic Prompt Learning for Few-Shot Object Detection in Remote Sensing](/20251225-20261224-starter-hsi-fsod/2612.08219v1-tarple-target-aware-semantic-prompt-learning-for-few-shot-object-detection-in-remote-sensing)（TARPLE：面向遥感小样本目标检测的目标感知语义提示学习）
   - **推荐理由**：面向遥感少样本检测的目标感知语义提示学习，体现视觉-语言模型在低标注遥感场景中的适配方式。
   - **信息与链接**：`Arxiv2612` · 2026-12-04 · 评分 8.0 · [原文](https://arxiv.org/pdf/2612.08219v1)

8. [Cross-Domain Few-Shot Learning for Hyperspectral Image Classification Based on Mixup Foundation Model](/20251225-20261224-starter-hsi-fsod/2601.22581v2-cross-domain-few-shot-learning-for-hyperspectral-image-classification-based-on-mixup-foundation-model)（基于Mixup基础模型的跨域小样本高光谱图像分类）
   - **推荐理由**：以遥感基础模型为核心的跨域少样本分类框架，可了解基础模型适配与Mixup域适应的结合方式。
   - **信息与链接**：`Arxiv2601` · 2026-01-30 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2601.22581v2)

### 第三阶段 · 专题拓展

9. [FSOD-VFM: Few-Shot Object Detection with Vision Foundation Models and Graph Diffusion](/20251225-20261224-starter-hsi-fsod/2602.03137v1-fsod-vfm-few-shot-object-detection-with-vision-foundation-models-and-graph-diffusion)（FSOD-VFM：基于视觉基础模型与图扩散的少样本目标检测）
   - **推荐理由**：展示视觉基础模型与图扩散在少样本检测中的免训练组合，适合作为基础模型路线的专题阅读。
   - **信息与链接**：`Arxiv2602` · 2026-02-03 · 评分 7.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03b1043052700b1a471996b0baf309d4-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=jHlAq2rYUw) / [PDF](https://arxiv.org/pdf/2602.03137v1)

10. [GiPL: Generative augmented iterative Pseudo-Labeling for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2605.29539v2-gipl-generative-augmented-iterative-pseudo-labeling-for-cross-domain-few-shot-object-detection)（GiPL：面向跨域少样本目标检测的生成式增强迭代伪标签方法）
   - **推荐理由**：迭代伪标签与生成式增强的双分支设计，为少样本检测中的自训练与数据扩充提供系统方案。
   - **信息与链接**：`Arxiv2605` · 2026-05-28 · 评分 8.0 · [PDF](https://arxiv.org/pdf/2605.29539v2)

11. [ProtoRAG: Prototype-Based Retrieval Augmentation for Few-Shot Fine-Grained Remote Sensing Object Detection](/20251225-20261224-starter-hsi-fsod/2609.05953v1-protorag-prototype-based-retrieval-augmentation-for-few-shot-fine-grained-remote-sensing-object-detection)（ProtoRAG：基于原型的检索增强少样本细粒度遥感目标检测）
   - **推荐理由**：原型检索增强与多模态推理结合，体现细粒度少样本遥感检测中解耦定位与识别的思路。
   - **信息与链接**：`Arxiv2609` · 2026-09-05 · 评分 8.0 · [原文](https://arxiv.org/pdf/2609.05953v1)

12. [Multi-Perspective Data Augmentation for Few-shot Object Detection](/conference/iclr-2025/openreview-iclr-2025-qg0wcahze0-multi-perspective-data-augmentation-for-few-shot-object-detection)（面向少样本目标检测的多视角数据增强）
   - **推荐理由**：从前景-前景与前景-背景关系出发的多视角数据增强，补充少样本检测中合成样本多样性的专题视角。
   - **信息与链接**：`ICLR25` · 2025 · 评分 7.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a4628e9fbd3002a554923642f74d5d6b-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=qG0WCAhZE0)

13. [Few-Shot Open-Set Hyperspectral Pixel-Wise Classification with Spatial Aware Label Propagation](/20251225-20261224-starter-hsi-fsod/2611.17974v1-few-shot-open-set-hyperspectral-pixel-wise-classification-with-spatial-aware-label-propagation)（基于空间感知标签传播的小样本开集高光谱逐像素分类）
   - **推荐理由**：自监督特征学习结合空间感知图标签传播，为高光谱少样本开集分析提供无需监督训练的参考路径。
   - **信息与链接**：`Arxiv2611` · 2026-11-13 · 评分 8.0 · [原文](https://arxiv.org/pdf/2611.17974v1)

14. [Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification](/20251225-20261224-starter-hsi-fsod/2612.19830v1-associate-match-and-propagate-full-spectrum-guidance-for-training-free-zero-shot-hyperspectral-classification)（关联、匹配与传播：免训练零样本高光谱分类的全光谱引导）
   - **推荐理由**：免训练零样本高光谱分类中的光谱原型引导，可启发少样本检测中的光谱先验利用方式。
   - **信息与链接**：`Arxiv2612` · 2026-12-12 · 评分 7.0 · [原文](https://arxiv.org/pdf/2612.19830v1)

15. [MBTI: A Multi-Branch Efficient Fine-Tuning Framework for Hyperspectral Image Classification with Foundation Models](/20251225-20261224-starter-hsi-fsod/2607.12782v1-mbti-a-multi-branch-efficient-fine-tuning-framework-for-hyperspectral-image-classification-with-foundation-models)（MBTI：一种结合基础模型的高光谱图像分类多分支高效微调框架）
   - **推荐理由**：多分支LoRA高效微调保留全波段光谱连续性，为跨传感器少样本高光谱适配提供参数高效方案。
   - **信息与链接**：`Arxiv2607` · 2026-07-14 · 评分 7.0 · [PDF](https://arxiv.org/pdf/2607.12782v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（16 篇）

1. [Rethinking Prototype-based Similarity Learning for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2606.23069v3-rethinking-prototype-based-similarity-learning-for-few-shot-object-detection)（`Arxiv2606` · 9.0分）
   - 重新审视面向少样本目标检测的基于原型的相似性学习
   - 少样本目标检测与原型相似度学习
2. [Physics-Aligned Spectral Mamba: Decoupling Semantics and Dynamics for Few-Shot Hyperspectral Target Detection](/20251225-20261224-starter-hsi-fsod/2604.05562v1-physics-aligned-spectral-mamba-decoupling-semantics-and-dynamics-for-few-shot-hyperspectral-target-detection)（`Arxiv2604` · 10.0分）
   - 物理对齐的光谱Mamba：解耦语义与动态以实现少样本高光谱目标检测
   - 面向少样本高光谱目标检测的元学习与光谱适配方法
3. [Cross-Domain Few-Shot Learning for Hyperspectral Image Classification Based on Mixup Foundation Model](/20251225-20261224-starter-hsi-fsod/2601.22581v2-cross-domain-few-shot-learning-for-hyperspectral-image-classification-based-on-mixup-foundation-model)（`Arxiv2601` · 9.0分）
   - 基于Mixup基础模型的跨域小样本高光谱图像分类
   - 面向高光谱图像分类的跨域少样本学习
4. [HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection](/conference/aaai-2025/aaai-2025-32711-hsod-bit-v2-a-challenging-benchmark-for-hyperspectral-salient-object-detection)（`AAAI25` · 8.0分）
   - HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准
   - 面向遥感场景的高光谱显著目标检测基准
5. [DBOD: Drift-Budgeted Source-Free Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2612.20793v1-dbod-drift-budgeted-source-free-few-shot-object-detection)（`Arxiv2612` · 8.0分）
   - DBOD：预算约束漂移的无源少样本目标检测
   - 无源少样本目标检测，用少量样本扩展检测器到新类别
6. [TARPLE: Target-Aware Semantic Prompt Learning for Few-Shot Object Detection in Remote Sensing](/20251225-20261224-starter-hsi-fsod/2612.08219v1-tarple-target-aware-semantic-prompt-learning-for-few-shot-object-detection-in-remote-sensing)（`Arxiv2612` · 8.0分）
   - TARPLE：面向遥感小样本目标检测的目标感知语义提示学习
   - 面向遥感少样本目标检测的原型化语义提示学习
7. [Struct2Det: Grounding Category Structure in Visual Evidence for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2611.30469v1-struct2det-grounding-category-structure-in-visual-evidence-for-few-shot-object-detection)（`Arxiv2611` · 8.0分）
   - Struct2Det：将类别结构锚定于视觉证据的小样本目标检测
   - 利用类别结构引导视觉证据的少样本目标检测方法
8. [Few-Shot Open-Set Hyperspectral Pixel-Wise Classification with Spatial Aware Label Propagation](/20251225-20261224-starter-hsi-fsod/2611.17974v1-few-shot-open-set-hyperspectral-pixel-wise-classification-with-spatial-aware-label-propagation)（`Arxiv2611` · 8.0分）
   - 基于空间感知标签传播的小样本开集高光谱逐像素分类
   - 高光谱少样本像素级分类，标注稀缺
9. [ProtoRAG: Prototype-Based Retrieval Augmentation for Few-Shot Fine-Grained Remote Sensing Object Detection](/20251225-20261224-starter-hsi-fsod/2609.05953v1-protorag-prototype-based-retrieval-augmentation-for-few-shot-fine-grained-remote-sensing-object-detection)（`Arxiv2609` · 8.0分）
   - ProtoRAG：基于原型的检索增强少样本细粒度遥感目标检测
   - 面向少样本细粒度遥感目标检测的原型检索增强
10. [Few-Shot Hyperspectral Aphid Detection via FastGAN Synthetic Data Generation, Transformer-Based Classification and Explainable AI](/20251225-20261224-starter-hsi-fsod/2606.21267v1-few-shot-hyperspectral-aphid-detection-via-fastgan-synthetic-data-generation-transformer-based-classification-and-explainable-ai)（`Arxiv2606` · 8.0分）
   - 基于FastGAN合成数据生成、Transformer分类与可解释AI的小样本高光谱蚜虫检测
   - 小样本高光谱数据分析，采用GAN增强与Transformer分类
11. [Proposal Refinement for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2606.09245v1-proposal-refinement-for-few-shot-object-detection)（`Arxiv2606` · 8.0分）
   - 少样本目标检测中的提议精炼
   - 直接研究少样本目标检测及新类与基类候选框不均衡
12. [GiPL: Generative augmented iterative Pseudo-Labeling for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2605.29539v2-gipl-generative-augmented-iterative-pseudo-labeling-for-cross-domain-few-shot-object-detection)（`Arxiv2605` · 8.0分）
   - GiPL：面向跨域少样本目标检测的生成式增强迭代伪标签方法
   - 稀缺目标样本下的跨域少样本目标检测与伪标注
13. [A Closer Look at Cross-Domain Few-Shot Object Detection: Fine-Tuning Matters and Parallel Decoder Helps](/20251225-20261224-starter-hsi-fsod/2603.28182v1-a-closer-look-at-cross-domain-few-shot-object-detection-fine-tuning-matters-and-parallel-decoder-helps)（`Arxiv2603` · 8.0分）
   - 深入探讨跨域少样本目标检测：微调至关重要，并行解码器有所助益
   - 面向样本稀缺的少样本目标检测与微调策略
14. [Remedying Target-Domain Astigmatism for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2603.18541v1-remedying-target-domain-astigmatism-for-cross-domain-few-shot-object-detection)（`Arxiv2603` · 8.0分）
   - 面向跨域少样本目标检测的目标域散光问题矫正
   - 跨域少样本目标检测，目标域标注有限
15. [Learning Multi-Modal Prototypes for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2602.18811v1-learning-multi-modal-prototypes-for-cross-domain-few-shot-object-detection)（`Arxiv2602` · 8.0分）
   - 面向跨域少样本目标检测的多模态原型学习
   - 基于少量标注样本构建多模态类别原型的少样本目标检测
16. [Practical Insights into Semi-Supervised Object Detection Approaches](/20251225-20261224-starter-hsi-fsod/2601.13380v2-practical-insights-into-semi-supervised-object-detection-approaches)（`Arxiv2601` · 8.0分）
   - 半监督目标检测方法的实践洞察
   - 少量标注下的少样本目标检测，采用半监督方法比较

### 速读区（34 篇）

1. [DON’T NEED RETRAINING: A Mixture of DETR and Vision Foundation Models for Cross-Domain Few-Shot Object Detection](/conference/neurips-2025/openreview-neurips-2025-5ttuwjgqht-dont-need-retraining-a-mixture-of-detr-and-vision-foundation-models-for-cross-domain-few-shot-object-detection)（`NeurIPS25` · 7.0分）
   - 无需重新训练：一种用于跨域少样本目标检测的 DETR 与视觉基础模型混合方法
   - 利用少量目标域标注的跨域少样本目标检测
2. [Multi-Perspective Data Augmentation for Few-shot Object Detection](/conference/iclr-2025/openreview-iclr-2025-qg0wcahze0-multi-perspective-data-augmentation-for-few-shot-object-detection)（`ICLR25` · 7.0分）
   - 面向少样本目标检测的多视角数据增强
   - 面向少样本目标检测，通过合成样本增强与支持样本刻画新类边界
3. [Domain-RAG: Retrieval-Guided Compositional Image Generation for Cross-Domain Few-Shot Object Detection](/conference/neurips-2025/openreview-neurips-2025-p2eycv4xoa-domain-rag-retrieval-guided-compositional-image-generation-for-cross-domain-few-shot-object-detection)（`NeurIPS25` · 7.0分）
   - Domain-RAG：面向跨域少样本目标检测的检索引导式组合图像生成
   - 跨域少样本目标检测与极少标注样本
4. [Learning Class Prototypes for Unified Sparse-Supervised 3D Object Detection](/conference/cvpr-2025/cvpr-2025-zhu-learning-class-prototypes-for-unified-sparse-supervised-3d-object-detection-cvpr-2025-paper-learning-class-prototypes-for-unified-sparse-supervised-3d-object-detection)（`CVPR25` · 7.0分）
   - 面向统一稀疏监督3D目标检测的类原型学习
   - 基于类原型的稀疏监督目标检测，适用于标注稀缺场景
5. [Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification](/20251225-20261224-starter-hsi-fsod/2612.19830v1-associate-match-and-propagate-full-spectrum-guidance-for-training-free-zero-shot-hyperspectral-classification)（`Arxiv2612` · 7.0分）
   - 关联、匹配与传播：免训练零样本高光谱分类的全光谱引导
   - 免训练光谱原型学习用于无标注高光谱分类
6. [SED-FOD: Scattering-Aware Expert Decomposition for Few-Shot Cross-Sensor SAR Object Detection](/20251225-20261224-starter-hsi-fsod/2608.18755v1-sed-fod-scattering-aware-expert-decomposition-for-few-shot-cross-sensor-sar-object-detection)（`Arxiv2608` · 7.0分）
   - SED-FOD：用于少样本跨传感器SAR目标检测的散射感知专家分解
   - 少样本跨传感器SAR目标检测，目标域标注稀缺
7. [Prompt-Driven Simulation with Feature Perturbation for Cross-Domain Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2608.01348v2-prompt-driven-simulation-with-feature-perturbation-for-cross-domain-few-shot-object-detection)（`Arxiv2608` · 7.0分）
   - 用于跨域少样本目标检测的提示驱动仿真与特征扰动
   - 少样本目标检测，应对标注稀缺与域偏移
8. [Spectral-Spatial Synergistic Guided Network for Hyperspectral Salient Object Detection](/20251225-20261224-starter-hsi-fsod/2607.21032v1-spectral-spatial-synergistic-guided-network-for-hyperspectral-salient-object-detection)（`Arxiv2607` · 7.0分）
   - 面向高光谱显著目标检测的光谱-空间协同引导网络
   - 高光谱显著目标检测，谱-空协同特征建模
9. [MBTI: A Multi-Branch Efficient Fine-Tuning Framework for Hyperspectral Image Classification with Foundation Models](/20251225-20261224-starter-hsi-fsod/2607.12782v1-mbti-a-multi-branch-efficient-fine-tuning-framework-for-hyperspectral-image-classification-with-foundation-models)（`Arxiv2607` · 7.0分）
   - MBTI：一种结合基础模型的高光谱图像分类多分支高效微调框架
   - 有限标注样本下的高光谱图像分析与光谱-空间表征
10. [Data Efficient Complex Feature Fusion Network For Hyperspectral Image Classification](/20251225-20261224-starter-hsi-fsod/2606.04710v1-data-efficient-complex-feature-fusion-network-for-hyperspectral-image-classification)（`Arxiv2606` · 7.0分）
   - 面向高光谱图像分类的数据高效复数特征融合网络
   - 数据高效的高光谱分类，融合光谱-空间复数特征
11. [FUN: A Focal U-Net Combining Reconstruction and Object Detection for Snapshot Spectral Imaging](/20251225-20261224-starter-hsi-fsod/2604.27653v1-fun-a-focal-u-net-combining-reconstruction-and-object-detection-for-snapshot-spectral-imaging)（`Arxiv2604` · 7.0分）
   - FUN：一种面向快照光谱成像、结合重建与目标检测的焦点U-Net
   - 与光谱图像重建耦合的高光谱目标检测
12. [SSFT: A Lightweight Spectral-Spatial Fusion Transformer for Generic Hyperspectral Classification](/20251225-20261224-starter-hsi-fsod/2604.15828v1-ssft-a-lightweight-spectral-spatial-fusion-transformer-for-generic-hyperspectral-classification)（`Arxiv2604` · 7.0分）
   - SSFT：一种用于通用高光谱分类的轻量级光谱-空间融合Transformer
   - 面向标注稀缺的高光谱分类光谱-空间Transformer
13. [DetPO: In-Context Learning with Multi-Modal LLMs for Few-Shot Object Detection](/20251225-20261224-starter-hsi-fsod/2603.23455v2-detpo-in-context-learning-with-multi-modal-llms-for-few-shot-object-detection)（`Arxiv2603` · 7.0分）
   - DetPO：面向少样本目标检测的多模态大语言模型上下文学习
   - 面向少样本目标检测的上下文学习提示方法
14. [LAB-Det: Language as a Domain-Invariant Bridge for Training-Free One-Shot Domain Generalization in Object Detection](/20251225-20261224-starter-hsi-fsod/2602.06474v1-lab-det-language-as-a-domain-invariant-bridge-for-training-free-one-shot-domain-generalization-in-object-detection)（`Arxiv2602` · 7.0分）
   - LAB-Det：以语言作为域不变桥梁实现目标检测的免训练单样本域泛化
   - 标注稀缺条件下的单样本免训练目标检测
15. [FSOD-VFM: Few-Shot Object Detection with Vision Foundation Models and Graph Diffusion](/20251225-20261224-starter-hsi-fsod/2602.03137v1-fsod-vfm-few-shot-object-detection-with-vision-foundation-models-and-graph-diffusion)（`Arxiv2602` · 7.0分）
   - FSOD-VFM：基于视觉基础模型与图扩散的少样本目标检测
   - 面向少样本标注的少样本目标检测框架
16. [DSXFormer: Dual-Pooling Spectral Squeeze-Expansion and Dynamic Context Attention Transformer for Hyperspectral Image Classification](/20251225-20261224-starter-hsi-fsod/2602.01906v1-dsxformer-dual-pooling-spectral-squeeze-expansion-and-dynamic-context-attention-transformer-for-hyperspectral-image-classification)（`Arxiv2602` · 7.0分）
   - DSXFormer：用于高光谱图像分类的双池化光谱压缩-扩展与动态上下文注意力Transformer
   - 有限标注样本下的高光谱分类与光谱-空间Transformer
17. [Cross-Domain Transfer with Self-Supervised Spectral-Spatial Modeling for Hyperspectral Image Classification](/20251225-20261224-starter-hsi-fsod/2601.18088v1-cross-domain-transfer-with-self-supervised-spectral-spatial-modeling-for-hyperspectral-image-classification)（`Arxiv2601` · 7.0分）
   - 用于高光谱图像分类的自监督光谱-空间建模跨域迁移方法
   - 基于自监督光谱-空间迁移的高光谱少样本分类适配
18. [Adaptive Multi-Scale Correlation Meta-Network for Few-Shot Remote Sensing Image Classification](/20251225-20261224-starter-hsi-fsod/2601.12308v1-adaptive-multi-scale-correlation-meta-network-for-few-shot-remote-sensing-image-classification)（`Arxiv2601` · 7.0分）
   - 面向少样本遥感图像分类的自适应多尺度相关性元网络
   - 面向少样本遥感图像分类的关联引导元学习
19. [HyperCOD: The First Challenging Benchmark and Baseline for Hyperspectral Camouflaged Object Detection](/20251225-20261224-starter-hsi-fsod/2601.03736v1-hypercod-the-first-challenging-benchmark-and-baseline-for-hyperspectral-camouflaged-object-detection)（`Arxiv2601` · 7.0分）
   - HyperCOD：面向高光谱伪装目标检测的首个挑战性基准与基线
   - 首个高光谱目标检测大规模基准与基线，面向遥感场景
20. [As Pseudo-Label Free as Possible: Leveraging Adaptive Feature Generation for Sparsely Annotated Object Detection](/conference/aaai-2025/aaai-2025-33020-as-pseudo-label-free-as-possible-leveraging-adaptive-feature-generation-for-sparsely-annotated-object-detection)（`AAAI25` · 6.0分）
   - 尽可能避免使用伪标签：利用自适应特征生成实现稀疏标注目标检测
   - 稀疏标注目标检测与特征生成
21. [Open-World Objectness Modeling Unifies Novel Object Detection](/conference/cvpr-2025/cvpr-2025-zhang-open-world-objectness-modeling-unifies-novel-object-detection-cvpr-2025-paper-open-world-objectness-modeling-unifies-novel-object-detection)（`CVPR25` · 6.0分）
   - 开放世界目标性建模统一新颖目标检测
   - 以类无关目标性建模应对标注不足下的新类泛化
22. [Multispectral Pedestrian Detection with Sparsely Annotated Label](/conference/aaai-2025/aaai-2025-32472-multispectral-pedestrian-detection-with-sparsely-annotated-label)（`AAAI25` · 6.0分）
   - 稀疏标注标签下的多光谱行人检测
   - 多光谱影像中稀疏标注条件下的目标检测
23. [ManiOOV: Dual-Sided Manifold Learning for Few-Shot Out-of-Vocabulary Object Detection](/20251225-20261224-starter-hsi-fsod/2612.36264v1-manioov-dual-sided-manifold-learning-for-few-shot-out-of-vocabulary-object-detection)（`Arxiv2612` · 6.0分）
   - ManiOOV：面向少样本词表外目标检测的双侧流形学习
   - 少样本目标检测与有限标注，但设定为开放词表
24. [Annotator-Free Object Detection via Foundation Model Collaboration](/20251225-20261224-starter-hsi-fsod/2611.06195v1-annotator-free-object-detection-via-foundation-model-collaboration)（`Arxiv2611` · 6.0分）
   - 基于基础模型协作的免标注目标检测
   - 无需人工标注的目标检测，借助基础模型协作降低标注依赖
25. [Spectral-spatial vision test-time training for hyperspectral image classification](/20251225-20261224-starter-hsi-fsod/2611.02364v1-spectral-spatial-vision-test-time-training-for-hyperspectral-image-classification)（`Arxiv2611` · 6.0分）
   - 面向高光谱图像分类的光谱-空间视觉测试时训练
   - 有限标注下的高光谱光谱-空间表示与分类
26. [SCDM-HTD: Spectral-Wise Conditional Diffusion Model for Hyperspectral Target Detection](/20251225-20261224-starter-hsi-fsod/2610.32768v1-scdm-htd-spectral-wise-conditional-diffusion-model-for-hyperspectral-target-detection)（`Arxiv2610` · 6.0分）
   - SCDM-HTD：面向高光谱目标检测的光谱维条件扩散模型
   - 基于生成式建模的高光谱目标检测
27. [SGLDet: Spectral-aware Global-Local Dynamic Modeling for Multispectral Aerial Object Detection](/20251225-20261224-starter-hsi-fsod/2610.27883v2-sgldet-spectral-aware-global-local-dynamic-modeling-for-multispectral-aerial-object-detection)（`Arxiv2610` · 6.0分）
   - SGLDet：面向多光谱航空目标检测的光谱感知全局-局部动态建模
   - 光谱感知的全局-局部动态建模用于光谱-空间航空目标检测
28. [Material and Defocus Cues for Occluded Object Localization in Single Hyperspectral Images: An Exploratory Study](/20251225-20261224-starter-hsi-fsod/2610.23733v1-material-and-defocus-cues-for-occluded-object-localization-in-single-hyperspectral-images-an-exploratory-study)（`Arxiv2610` · 6.0分）
   - 单幅高光谱图像中遮挡目标定位的材质与离焦线索：一项探索性研究
   - 高光谱图像遮挡目标定位与边界框提取
29. [HyperSAM: A Promptable Foundation Model for Hyperspectral Remote Sensing](/20251225-20261224-starter-hsi-fsod/2609.37340v1-hypersam-a-promptable-foundation-model-for-hyperspectral-remote-sensing)（`Arxiv2609` · 6.0分）
   - HyperSAM：一种面向高光谱遥感的可提示基础模型
   - 面向高光谱遥感标注稀缺的可提示基础模型
30. [Graph-Based Semi-Supervised Hyperspectral Image Classification with Distance-Aware Spatial Measure](/20251225-20261224-starter-hsi-fsod/2609.29367v1-graph-based-semi-supervised-hyperspectral-image-classification-with-distance-aware-spatial-measure)（`Arxiv2609` · 6.0分）
   - 具有距离感知空间度量的基于图的半监督高光谱图像分类
   - 仅需少量标注像素的图半监督高光谱分类
31. [Aligned Consensus Teaching for Label-Efficient Oriented Object Detection in Weakly-Aligned Visible-Infrared Imagery](/20251225-20261224-starter-hsi-fsod/2609.18124v1-aligned-consensus-teaching-for-label-efficient-oriented-object-detection-in-weakly-aligned-visible-infrared-imagery)（`Arxiv2609` · 6.0分）
   - 弱对齐可见光-红外图像中标签高效有向目标检测的对齐共识教学
   - 仅少量标注图像对下的标签高效旋转目标检测
32. [Fermat Active Laplace Learning for Semi-Supervised Hyperspectral Image Classification](/20251225-20261224-starter-hsi-fsod/2608.02483v1-fermat-active-laplace-learning-for-semi-supervised-hyperspectral-image-classification)（`Arxiv2608` · 6.0分）
   - 用于半监督高光谱图像分类的费马主动拉普拉斯学习
   - 面向极少标注样本的高光谱主动半监督分类
33. [Foundation-Assisted Active Learning for Object Detection Annotation](/20251225-20261224-starter-hsi-fsod/2607.16671v1-foundation-assisted-active-learning-for-object-detection-annotation)（`Arxiv2607` · 6.0分）
   - 基础模型辅助的目标检测标注主动学习
   - 以主动学习与半自动标注降低遥感检测标注成本
34. [Fully Rotation-Equivariant Spectral-Spatial Learning for Multispectral Object Detection](/20251225-20261224-starter-hsi-fsod/2607.05148v2-fully-rotation-equivariant-spectral-spatial-learning-for-multispectral-object-detection)（`Arxiv2607` · 6.0分）
   - 面向多光谱目标检测的全旋转等变光谱-空间学习
   - 面向多光谱目标检测的光谱-空间融合学习
