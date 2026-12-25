---
title: "HSOD-BIT-V2: A Challenging Benchmark for Hyperspectral Salient Object Detection"
title_zh: HSOD-BIT-V2：一个具有挑战性的高光谱显著目标检测基准
authors: "Yuhao Qiu, Shuyan Bai, Tingfa Xu, Peifu Liu, Haolin Qin, Jianan Li"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/32711/34866"
tags: ["query:hsi-fsod"]
score: 8.0
evidence: 面向遥感场景的高光谱显著目标检测基准
tldr: 针对高光谱显著目标检测缺乏大规模数据集、难以应对小目标与前景背景相似场景的问题，本文提出目前最大且最具挑战性的HSOD基准HSOD-BIT-V2。该基准设计了五项聚焦小目标与前景背景相似性的挑战，并提出高分辨率网络Hyper-HRNet应对。实验验证了光谱信息在困难场景中的优势，为高光谱目标检测提供了评测基准。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-32711
canonical_id: "work:f696cdaab5facd7827f88ff7"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 高光谱显著目标检测缺乏大规模可用数据集，且小目标与前景背景相似场景难以处理。
method: 构建最大最具挑战性的HSOD-BIT-V2基准并设计五项挑战，同时提出高分辨率网络Hyper-HRNet。
result: 实验表明Hyper-HRNet在该基准上有效利用光谱信息，在困难场景中优于RGB类方法。
conclusion: 为高光谱目标检测提供了评测基准与强基线，推动该方向的系统性研究。
---

## 摘要
显著目标检测（SOD）在计算机视觉中至关重要，然而基于RGB的方法在具有挑战性的场景中面临局限，例如小目标和相似颜色特征。高光谱图像通过丰富的光谱信息，为更准确的高光谱显著目标检测（HSOD）提供了有前景的解决方案，但HSOD方法因缺乏大规模且可用的数据集而受到阻碍。在此背景下，我们推出了HSOD-BIT-V2，这是迄今为止规模最大、最具挑战性的HSOD基准数据集。我们设计了五个不同的挑战，聚焦于小目标以及前景-背景相似性，以强调光谱优势和现实世界的复杂性。为应对这些挑战，我们提出了Hyper-HRNet，一种高分辨率HSOD网络。Hyper-HRNet通过捕获自相似光谱特征，在降低维度的同时有效提取、整合并保留有效的光谱信息。此外，它通过融合全面的全局信息和详细的目标显著性表示，传递精细细节并精确定位目标轮廓。实验分析表明，Hyper-HRNet优于现有模型，尤其是在具有挑战性的场景中。

## Abstract
Salient Object Detection (SOD) is crucial in computer vision, yet RGB-based methods face limitations in challenging scenes, such as small objects and similar color features. Hyperspectral images provide a promising solution for more accurate Hyperspectral Salient Object Detection (HSOD) by abundant spectral information, while HSOD methods are hindered by the lack of extensive and available datasets. In this context, we introduce HSOD-BIT-V2, the largest and most challenging HSOD benchmark dataset to date. Five distinct challenges focusing on small objects and foreground-background similarity are designed to emphasize spectral advantages and real-world complexity. To tackle these challenges, we propose Hyper-HRNet, a high-resolution HSOD network. Hyper-HRNet effectively extracts, integrates, and preserves effective spectral information while reducing dimensionality by capturing the self-similar spectral features. Additionally, it conveys fine details and precisely locates object contours by incorporating comprehensive global information and detailed object saliency representations. Experimental analysis demonstrates that Hyper-HRNet outperforms existing models, especially in challenging scenarios.

---

## 论文详细总结（自动生成）

# HSOD-BIT-V2: A New Challenging Benchmark for Hyperspectral Salient Object Detection 论文总结

---

## 1. 核心问题与研究动机

- **问题背景**：显著目标检测（SOD）在计算机视觉中应用广泛，但主流方法依赖 RGB 图像，仅凭形状与颜色特征进行判别。在小目标、前景-背景颜色相近等困难场景下，RGB 方法定位精度急剧下降。
- **高光谱的优势**：高光谱图像（HSI）具有丰富的连续光谱曲线，可刻画目标材质等内在属性，理论上能在颜色相似场景中提供更强的可分性。
- **关键瓶颈**：HSOD 领域严重缺乏大规模、高质量、有挑战性的标注数据集。
  - 早期数据集多来自非专门采集的公开 HSI，标注精度低、数量少；
  - HS-SOD（2018）仅 60 张，场景单一、质量有限；
  - HSOD-BIT（2024）虽扩展到 319 张，但挑战样本少（如小目标仅 5 例）、场景多样性不足，难以充分体现光谱优势。
- **整体含义**：本文同时推进“数据”与“方法”两条线——构建迄今最大、最具挑战性的 HSOD 基准 HSOD-BIT-V2，并提出高分辨率网络 Hyper-HRNet 作为强基线，从而为 HSOD 建立新的评测平台。

---

## 2. 方法论

### 2.1 数据集构建（HSOD-BIT-V2）

- **规模**：500 个 HSI 数据立方体，空间分辨率 1240×1680，200 个波段，光谱分辨率 3nm，覆盖 400–1000nm。
- **多样性**：涵盖 8 类自然背景（草坪、落叶、小路、墙面、操场、天空、雪地、其他），**首次在 HSOD 中引入雪地与落叶场景**；整合并处理了 HSOD-BIT 数据以保持一致性。
- **数据预处理**：暗电流去噪、辐射定标、质量评估，剔除低质量或挑战性不足的样本；生成伪彩色图便于标注，使用 Matlab ImageLabeler 制作 GT。
- **划分**：406 张训练 / 94 张测试。
- **五类挑战属性**：复杂背景（CB）、颜色相似（CS）、高动态范围（HDR）、小目标（SO）、材质相似（MS）。其中 MS 对 HSI 方法尤其困难。
- **统计验证**：挑战属性分布、前景尺度分布（面积 <1% 的小目标占 38.4%）、目标质心空间分布（中心聚集、符合人类视觉偏好），用于论证数据集的科学性与划分合理性。

### 2.2 Hyper-HRNet 总体框架

以 HRNet 为骨干保留高分辨率特征流，整体由两大模块组成：**Hyperspectral Attention Reconstruction (HAR)** 与 **Global Ternary Perception Decoder (GTPD)**。

### 2.3 Hyperspectral Attention Reconstruction (HAR)

- **核心思想**：针对光谱冗余（Hughes 现象）与高光谱自相似性，先做通道插值降维（每 4 个通道插值为 1，C→C′），再用注意力机制**重建**光谱，以重建损失约束信息不丢失，避免 PCA 类方法的硬性信息损失。
- **流程**：3×3 卷积嵌入 → 级联 Hybrid Perceptual Spectral Attention Reconstruction Block (HPSAB) → 3×3 卷积恢复至 C 通道，以原始 HSI 作为监督。
- **HPSA = MSSA（Transformer 分支）+ ASAM（CNN 分支）**：
  - **MSSA（Multi-head Spectral-wise Self-Attention）**：将特征重排为 token，线性投影得 Q/K/V，沿光谱通道维切分为 N 个头；每个光谱表示视为一个 token 计算自注意力，并引入**可学习缩放参数 σ_j** 适应不同波长的光谱密度差异；输出拼接后线性投影并加位置编码（两个深度可分离 3×3 卷积 + GELU）。
    - 公式：`A_j = softmax(σ_j K_jᵀ Q_j)`，`SSA_j = V_j A_j`；`M = (Σ SSA_j)W + f_p(V)`
  - **ASAM（Adaptive Spectral Attention Mechanism）**：沿光谱维做最大池化（高频/判别性特征 F_max）与平均池化（低频/整体特征 F_avg），用可学习参数 α、β 加权融合，经 1D 自适应核卷积 + Sigmoid 生成权重并与输入逐元素相乘。
    - 公式：`F_add = ½(F_avg ⊕ F_max) ⊕ α⊗F_avg ⊕ β⊗F_max`；`S = F_in × δ(f_k(F_add))`
  - 最终光谱注意力特征 `H = S + M`（逐元素求和）。

### 2.4 Global Ternary Perception Decoder (GTPD)

- **CMFI（Cross-level Multi-scale Feature Interaction）**：基于 Split-Transform-Merge 策略，将 HRNet 多尺度特征沿通道分为两支：一支用 GCN（全局卷积网络）扩大感受野捕捉局部上下文，另一支做跨尺度（深层语义 + 浅层细节）交互，最后拼接得到解码特征 D_i。
- **GAFA（Global Attention Feature Aggregator）**：对多尺度特征做 PixelShuffle 统一到 20×20 空间尺度并融合，经 Transformer 自注意力与 MLP 生成**全局显著性图 G_m**；GT 侧用 Pixel Unshuffle + 沿通道取最大值生成对应监督 GT_m，以弥补多尺度 CNN 解码中细节丢失与长程依赖不足。
- **TAW（Ternary-Aware Weight）**：将显著性预测划分为三类区域——目标（1）、背景（0）、**不确定区域/轮廓（2）**，生成 Trimap 作为下一层解码的权重，逐层强化轮廓定位精度。
- **损失函数**：`L_m = L_s + L_sod + L_g`，分别为光谱重建损失、显著性检测损失、全局显著性图引导损失。

---

## 3. 实验设计

- **数据集 / 场景**：
  - 自建 **HSOD-BIT-V2**（主评测集，含 5 类挑战属性子集评测）；
  - **HSOD-BIT**（对比验证泛化）；
  - **HS-SOD**（沿用既有划分：48 张训练，其余测试）。
- **评测指标**：MAE↓、Precision↑、Recall↑、avgF1↑、AUC↑、CC↑，并报告参数量与 FLOPs。
- **对比方法**：
  - RGB-based SOD：Itti (1998)、BASNet、U2Net、SelfReformer；
  - HSI-based HSOD：SAD、SED、SG、SED-SAD、SED-SG（传统方法）、SUDF、SMN（SOTA）、DMSSN。
  - 所有方法在相同条件下独立训练与测试，以保证公平性。
- **消融实验**：
  - 关键组件消融（HAR / GTPD 各自及组合）；
  - 降维策略对比（无降维、插值、PCA、卷积层、HAR）；
  - HAR 内部消融（w/o MSSA、w/o ASAM、替换为 ViT 自注意力、MSST 光谱-空间混合注意力）；
  - GTPD 内部消融（w/o CMFI、w/o GAFA、w/o TAW）。
- **可视化分析**：HSOD-BIT-V2/HSOD-BIT/HS-SOD 定性结果对比；HAR 光谱注意力特征可视化。

---

## 4. 资源与算力

- 正文**未明确说明** GPU 型号、数量、训练轮数或训练时长等算力细节（作者称“更多实验与细节见补充材料”，但本文档中未提供）。
- 文中仅给出模型复杂度数据：Hyper-HRNet 为 29.57M 参数 / 18.96G FLOPs；轻量版 Hyper-HRNet-Lite（Lite-HRNet 骨干）为 7.24M / 7.85G。
- 因此，**可复现性方面的算力信息不足**，需查阅补充材料才能确认训练开销。

---

## 5. 实验数量与充分性

- **实验组数（约 7 张主表 + 多组可视化）**：
  1. 表 2：HSOD-BIT-V2 与 HSOD-BIT 上 14 种方法 × 6 指标的定量对比 + 效率指标；
  2. 表 3：5 类挑战属性 × 5 种方法的属性级评测；
  3. 表 4：HS-SOD 上 10 种方法对比；
  4. 表 5：关键组件消融（3 组）；
  5. 表 6：5 种降维方案对比；
  6. 表 7：HAR/HPSA 内部消融（4 组）；
  7. 表 8：GTPD 三模块逐一移除（3 组）；
  8. 图 5、图 6、图 7 的定性可视化。
- **充分性评价**：
  - 优点：覆盖 3 个数据集、跨 RGB/HSI 两类方法、含属性级细粒度评测与多层次消融，整体较完整。
  - 待加强之处：消融实验**仅在 HSOD-BIT-V2 上进行**，未在 HSOD-BIT/HS-SOD 上重复验证；未报告多次随机种子实验的均值/方差或显著性检验；对比方法中缺少近年基于 Transformer 的 RGB SOD 强基线；HSI 类深度方法仅有 SMN、DMSSN 两个近期代表，对比面偏窄。
  - 客观性：所有方法采用统一训练/测试配置，指标齐全，属性级评测避免了“单一总体指标掩盖困难场景表现”的问题，设计较为客观。

---

## 6. 主要结论与发现

- **性能领先**：Hyper-HRNet 在 HSOD-BIT-V2 上 MAE 0.028、avgF1 0.589、AUC 0.988、CC 0.737；相较 SOTA HSI 方法 SMN 提升 REC 0.051、CC 0.098、AUC 0.073，相较 RGB 方法 U2Net 提升 REC 0.266、CC 0.207、AUC 0.040。
- **数据集难度验证**：所有方法在 HSOD-BIT-V2 上的性能显著低于 HSOD-BIT，证明新数据集确实更具挑战性；HSOD-BIT-V2 因去噪更充分使传统 HSI 方法表现出现波动。
- **属性级发现**：在 CB、CS、HDR、SO 四类属性上全面领先；在 **MS（材质相似）** 属性上，HSI 方法普遍受挫，Hyper-HRNet 略逊于 U2Net（AUC +0.005，MAE 差 0.010），但仍显著优于 SMN（AUC +0.137，MAE −0.012）。这揭示了“化学材质相似”是当前 HSOD 的硬骨头。
- **RGB 伪彩色路线的局限**：RGB 方法在简单样本上尚可，在困难场景下显著退化，说明把 HSI 转为伪彩色会丢弃关键光谱判别信息。
- **HAR 有效性**：相比卷积降维，HAR 使 AUC 提升 0.050、CC 提升 0.183、MAE 降低 0.045，并大幅优于 PCA 与插值；HPSA 优于 ViT 空间注意力与 MSST 混合注意力。
- **GTPD 有效性**：CMFI、GAFA、TAW 三者逐一移除均导致性能下降，三者组合最优。
- **效率权衡**：Hyper-HRNet-Lite 以 7.24M 参数 / 7.85G FLOPs 达到与 SMN 相当的性能。

---

## 7. 优点

- **数据层面的贡献突出**：规模最大（500 张、200 波段、1240×1680）、场景最多（8 类，首创雪地与落叶）、挑战属性最全（5 类），并给出完整的统计验证（属性分布、尺度分布、质心分布），符合“基准数据集”应有的规范。
- **强调“光谱优势”的评测导向**：挑战属性专门针对“小目标”和“前景-背景相似性”设计，使评测能真正检验光谱信息是否被利用，而非仅看平均指标。
- **方法设计有针对性**：以插值降维 + 重建监督替代 PCA，规避硬性信息损失；CNN 与 Transformer 双分支协同建模光谱自相似性；MSSA 引入可学习缩放 σ_j 适配不同波段光谱密度，思路合理。
- **轮廓建模创新**：TAW 的“三值（目标/背景/不确定轮廓）”加权策略，与 SOD 的边界敏感特性契合；GAFA 用 PixelShuffle 构造全局分支并以 Pixel Unshuffle 生成配套 GT，保证监督完整性。
- **提供轻量版本**：Hyper-HRNet-Lite 兼顾效率与精度，增强实用性。
- **消融链路完整**：从整体组件到模块内部（MSSA/ASAM、CMFI/GAFA/TAW）逐层验证，且做了与 ViT/MSST 等替代注意力的横向比较。

---

## 8. 不足与局限

- **文本内部数值不一致**：正文称“包含 417 个挑战样本”，而表 1 中 HSOD-BIT-V2 的 Challenges 为 459；属性缩写也在正文（CS、MS）与表 3（SC、SM）间不一致，影响数据严谨性。
- **算力与训练细节缺失**：未报告 GPU 型号、数量、训练时长、优化器与超参设置（如 PixelShuffle 到 20×20 的选取依据），可复现性受限。
- **统计显著性不足**：未提供多次运行的均值±方差或置信区间，单次结果的领先幅度（尤其 MS 属性上与 U2Net 的微小差距）缺乏统计意义检验。
- **数据集来源偏差风险**：HSOD-BIT-V2 部分数据由 HSOD-BIT 整合扩充而来，与前一版本存在同源关系；8 类背景虽已扩展，但距离真实遥感/自然界的全覆盖仍有差距；测试集仅 94 张，规模偏小，指标方差可能较大。
- **对比覆盖不足**：RGB 类基线多为 2020 年前后的方法，缺少最新 Transformer 类 SOD 基线；HSI 类深度方法仅 SMN 与 DMSSN，横向对比面窄；属性级对比表仅选 4 个基线。
- **消融范围局限**：全部消融仅在 HSOD-BIT-V2 上完成，跨数据集的稳健性未验证；对 HAR 中插值倍率（4→1）、σ_j 初始化、ASAM 核大小 k 等关键超参缺少敏感性分析。
- **应用限制**：高光谱数据采集成本高、成像受天气与光照影响；模型参数较大（29.57M）且依赖 HRNet 高分辨率流，在边缘设备上的实时部署能力有限；MS 属性上尚未超越最优 RGB 方法，说明材质相似场景仍是开放问题。
- **结论外推谨慎**：作者也指出未来工作需继续扩展数据集与改进高光谱降维/重建，暗示当前基准与方法仍属阶段性成果。

---

（完）
