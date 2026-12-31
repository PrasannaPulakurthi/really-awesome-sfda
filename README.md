# Awesome Source‑Free Domain Adaptation (SFDA) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Verify citations](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/verify-citations.yml/badge.svg)](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/verify-citations.yml)
[![Link check](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/link-check.yml/badge.svg)](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/link-check.yml)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Source-free domain adaptation** adapts a model to a new domain using only the
trained source model — no source data, because it is often private, proprietary
or simply too large to ship. This list covers SFDA and its neighbours:
test-time adaptation, open-set and continual variants, federated settings, and
the applications they are actually deployed in.

**Every citation here is machine-verified.** Each pull request resolves the
entry's identifiers against publisher records — arXiv, Crossref, and the
proceedings pages of CVF, PMLR, NeurIPS, AAAI and IJCAI — and checks that the
venue, the year and the linked repository all match what the record says. An
entry nothing can confirm is reported as unverified rather than quietly
accepted. Wrong venues and dead links are the usual failure of a paper list, and
this one is built to catch them.

Papers are listed newest first, tagged with venue and year, and linked to code
wherever it exists.

<!--lint disable awesome-github repo-url -->

## Contents
- [Surveys & Theory](#surveys--theory)
- [Applications](#applications)
  - [Image Classification](#image-classification)
  - [Object Detection](#object-detection)
  - [Semantic Segmentation (2D)](#semantic-segmentation-2d)
  - [Remote Sensing](#remote-sensing)
  - [Landmine Detection](#landmine-detection)
  - [3D / Point Cloud](#3d--point-cloud)
  - [Medical Imaging](#medical-imaging)
  - [Video / Action Recognition](#video--action-recognition)
  - [Person Re-Identification](#person-re-identification)
  - [Face Anti-Spoofing](#face-anti-spoofing)
  - [Facial Expression / Emotion Recognition](#facial-expression--emotion-recognition)
  - [Human Pose Estimation](#human-pose-estimation)
  - [Image Super-Resolution](#image-super-resolution)
  - [Time Series & Signals](#time-series--signals)
  - [Fault Diagnosis & Prognostics](#fault-diagnosis--prognostics)
  - [Speech & Audio](#speech--audio)
  - [Natural Language Processing](#natural-language-processing)
  - [Graphs](#graphs)
  - [Other Applications](#other-applications)
- [Settings & Extensions](#settings--extensions)
  - [Test-Time Adaptation (TTA)](#test-time-adaptation-tta)
  - [Open-Set / Class Distribution Shift](#open-set--class-distribution-shift)
  - [Continual / Class-Incremental SFDA](#continual--class-incremental-sfda)
  - [Multi-Source SFDA](#multi-source-sfda)
  - [Federated SFDA](#federated-sfda)
  - [Active SFDA](#active-sfda)
  - [Cross-Domain Few-Shot](#cross-domain-few-shot)
  - [Cross-Modal SFDA](#cross-modal-sfda)
  - [Foundation Models / VLM-based](#foundation-models--vlm-based)
  - [Noisy Labels in SFDA](#noisy-labels-in-sfda)
  - [Security / Privacy](#security--privacy)
  - [Black-Box Adaptation](#black-box-adaptation)
  - [Related Settings](#related-settings)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Contribution](#contribution)

Within each section, entries are sorted by year (descending) and then alphabetically by title.

## Surveys & Theory

#### 2026

- CLIP-Powered Domain Generalization and Domain Adaptation: A Comprehensive Survey [`paper`](https://doi.org/10.1109/tpami.2026.3651700) [`arxiv`](https://arxiv.org/abs/2504.14280) `TPAMI'26`
- On the Learnability of Test-Time Adaptation: A Recovery Complexity Perspective [`paper`](https://proceedings.mlr.press/v306/zhou26be.html) [`code`](https://github.com/WNJXYK/TTA-Learnability) `ICML'26` [![Stars](https://img.shields.io/github/stars/WNJXYK/TTA-Learnability?style=social)](https://github.com/WNJXYK/TTA-Learnability)
- Vicinal Gaussian Transform: Rethinking Source-Free Domain Adaptation Through Source-Informed Label Consistency [`paper`](https://doi.org/10.1109/TPAMI.2025.3621631) `TPAMI'26`

#### 2025

- Unraveling the Mysteries of Label Noise in Source-Free Domain Adaptation: Theory and Practice [`paper`](https://doi.org/10.1109/tpami.2025.3536845) [`code`](https://github.com/xugezheng/labelNoiseInSFDA) `TPAMI'25` [![Stars](https://img.shields.io/github/stars/xugezheng/labelNoiseInSFDA?style=social)](https://github.com/xugezheng/labelNoiseInSFDA)

#### 2024

- A Comprehensive Survey on Source-Free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/10452835) [`arxiv`](https://arxiv.org/abs/2302.11803) `TPAMI'24`
- Understanding and Improving Source-free Domain Adaptation from a Theoretical Perspective [`paper`](https://openaccess.thecvf.com/content/CVPR2024/html/Mitsuzumi_Understanding_and_Improving_Source-free_Domain_Adaptation_from_a_Theoretical_Perspective_CVPR_2024_paper.html) [`code`](https://github.com/nttcslab/improved_sfda) `CVPR'24` [![Stars](https://img.shields.io/github/stars/nttcslab/improved_sfda?style=social)](https://github.com/nttcslab/improved_sfda)
- Unveiling the Superior Paradigm: A Comparative Study of Source-Free Domain Adaptation and Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2411.15844) `arXiv'24`

## Applications

### Image Classification

#### 2026

- A Source-Free Approach for Domain Adaptation via Multiview Image Transformation and Latent Space Consistency [`arxiv`](https://arxiv.org/abs/2601.20284) `arXiv'26`
- Attention Residual Fusion Network with Contrast for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2510.22142) `TCSVT'26`
- Bridging Theory and Practice in Source-Free Domain Adaptation via Adversarial Proxy Perturbation [`paper`](https://doi.org/10.1007/978-3-032-37138-6_12) `ECCV'26`
- CCST: Cross-Modal and Consistency-Aware Self-Training for Source-Free Unsupervised Domain Adaptation in Speech Recognition [`paper`](https://ieeexplore.ieee.org/abstract/document/11461841) `ICASSP'26`
- COSMO: Consensus-Driven Shift Modulation for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2608.04604) `arXiv'26`
- Discretized Density-Guided Source-Free Domain Adaptation for Regression [`paper`](https://proceedings.mlr.press/v306/xu26i.html) [`code`](https://github.com/xugezheng/MERCI_SFDAR) `ICML'26` [![Stars](https://img.shields.io/github/stars/xugezheng/MERCI_SFDAR?style=social)](https://github.com/xugezheng/MERCI_SFDAR)
- FGPLFA: Fine-Grained Pseudo-Labeling and Feature Alignment for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tnnls.2025.3616236) `TNNLS'26`
- Guess to Infer: Causality-Inspired Pseudo-Labeling for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1145/3767308.3835777) `ACM MM'26`
- Measure The Feature Universe: Topology-based Pseudo Labeling and Gravity Consistency for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_Measure_The_Feature_Universe_Topology-based_Pseudo_Labeling_and_Gravity_Consistency_CVPR_2026_paper.html) `CVPR'26`
- ME-SFDA: Marginal Exploration with Pyramidal Atkinson-Shiffrin Memory for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v40i28.39539) `AAAI'26`
- ProCal: Probability Calibration for Neighborhood-Guided Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2603.18764) `arXiv'26`
- Robust Source-Free Domain Adaptation From Non-Robust Source Models [`paper`](https://doi.org/10.1109/TIP.2026.3661392) `TIP'26`
- Safeguarding Mutual Correction in Source-Free Domain Adaptation via Cut Statistics [`paper`](https://neurips.cc/virtual/2026/poster/153109) [`arxiv`](https://arxiv.org/abs/2610.02981) `NeurIPS'26`
- Search2Adapt: Multi-Agent Collaborative Tree Search for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1145/3767308.3835160) `ACM MM'26`
- SfMamba: Efficient Source-Free Domain Adaptation via Selective Scan Modeling [`arxiv`](https://arxiv.org/abs/2601.08608) `Expert Systems with Applications'26`
- Source-Free Domain Adaptation by Optimizing Batch-Wise Cosine Similarity [`arxiv`](https://arxiv.org/abs/2601.17408) `arXiv'26`
- Source-Free Domain Adaptation via Multi-view Contrastive Learning [`paper`](https://doi.org/10.1007/s11227-026-08460-2) [`arxiv`](https://arxiv.org/abs/2507.03321) `J. Supercomputing'26`
- Target-Oriented Multi-Granular Semantic-Aware Network for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2026.3729205) `TPAMI'26`

#### 2025

- A Tale of Two Experts: Cooperative Learning for Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2509.22229) `arXiv'25`
- Adaptive pseudo-label threshold for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00521-024-10697-y) `Neural Computing and Applications'25`
- An Entropy-Based Pseudo-Label Mixup Method for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-981-97-8490-5_8) `PRCV'25`
- Consistent Assistant Domains Transformer for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/TIP.2025.3611799) [`arxiv`](https://arxiv.org/abs/2510.01559) `TIP'25`
- Contrastive prototype source-free adaptation boosted by inherent data structure [`paper`](https://doi.org/10.1007/s10115-025-02385-7) `Knowledge and Information Systems'25`
- Controlled Visual Hallucination via Thalamus-Driven Decoupling Network for Domain Adaptation of Black-Box Predictors [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ce406fcba6401cd90cbded79567e2cf5-Abstract-Conference.html) [`code`](https://github.com/ushengvv/CVH-TDN) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/ushengvv/CVH-TDN?style=social)](https://github.com/ushengvv/CVH-TDN)
- Diffusion-Driven Progressive Target Manipulation for Source-Free Domain Adaptation [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/9cf6139382f98623d08cc595622f3fb1-Abstract-Conference.html) [`arxiv`](https://arxiv.org/abs/2510.25279) `NeurIPS'25`
- Domain-Division Based Progressive Learning for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2607.29202) `TMM'25`
- DUET: Dual-Perspective Pseudo Labeling and Uncertainty-aware Exploration & Exploitation Training for Source-Free Domain Adaptation [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/6c8dfbbd1ba3e22339e58a336cbed52b-Abstract-Conference.html) `NeurIPS'25`
- Effective dual-region augmentation for reduced reliance on large amounts of labeled data (2025) [`paper`](https://doi.org/10.1117/12.3058627) [`arxiv`](https://arxiv.org/abs/2504.13077) [`code`](https://github.com/PrasannaPulakurthi/Foreground-Background-Augmentation) [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/Foreground-Background-Augmentation?style=social)](https://github.com/PrasannaPulakurthi/Foreground-Background-Augmentation)
- Energy-Based Pseudo-Label Refining for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2504.16692) [`code`](https://github.com/Sthen111/EBPR) `Pattern Recognition Letters'25` [![Stars](https://img.shields.io/github/stars/Sthen111/EBPR?style=social)](https://github.com/Sthen111/EBPR)
- Exploring Relational Knowledge for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2024.3484761) `TCSVT'25`
- Fuzzy Domain Adaptation From Heterogeneous Source Teacher Models [`paper`](https://doi.org/10.1109/tfuzz.2025.3541001) `IEEE Transactions on Fuzzy Systems'25`
- General Class-Balanced Multicentric Dynamic Prototype Pseudo-Labeling for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/s11263-024-02335-w) `IJCV'25`
- Grad-CL: Source Free Domain Adaptation with Gradient Guided Feature Disalignment [`arxiv`](https://arxiv.org/abs/2509.10134) `BMVC'25`
- HG-SFDA: HyperGraph Learning Meets Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2025.3631461) `TIP'25`
- Incorporating Pre-training Data Matters in Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2025.3572963) [`arxiv`](https://arxiv.org/abs/2308.03097) `TPAMI'25`
- Intrinsic Consistency Preservation With Adaptively Reliable Samples for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tnnls.2024.3362948) [`code`](https://github.com/CFM-MSG/Code_ICPR) `TNNLS'25` [![Stars](https://img.shields.io/github/stars/CFM-MSG/Code_ICPR?style=social)](https://github.com/CFM-MSG/Code_ICPR)
- Label Calibration in Source Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2025/html/Rai_Label_Calibration_in_Source_Free_Domain_Adaptation_WACV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2501.07072) `WACV'25`
- Leveraging Frozen Batch Normalization for Co-Training in Source-Free Domain Adaptation [`paper`](https://proceedings.mlr.press/v258/deng25c.html) [`code`](https://github.com/SJTU-dxw/BN-SFDA) `AISTATS'25` [![Stars](https://img.shields.io/github/stars/SJTU-dxw/BN-SFDA?style=social)](https://github.com/SJTU-dxw/BN-SFDA)
- Model adaptation via credible local context representation [`paper`](https://doi.org/10.1049/cit2.12228) `CAAI Transactions on Intelligence Technology'25`
- Optimized Category Relation and category individuation for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.neucom.2025.130465) `Neurocomputing'25`
- Overcoming learning bias via Prototypical Feature Compensation for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.111025) `Pattern Recognition'25`
- Proxy Denoising for Source-Free Domain Adaptation [`paper`](https://openreview.net/forum?id=FIj9IEPCKr) [`arxiv`](https://arxiv.org/abs/2406.01658) `ICLR'25`
- Real-World Coarse to Fine-Grained Source-Free Multidomain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-78122-3_29) `ICPR'25`
- Revisiting Source-Free Domain Adaptation: a New Perspective via Uncertainty Control [`paper`](https://iclr.cc/virtual/2025/poster/28386) [`code`](https://github.com/xugezheng/UCon_SFDA) `ICLR'25` [![Stars](https://img.shields.io/github/stars/xugezheng/UCon_SFDA?style=social)](https://github.com/xugezheng/UCon_SFDA)
- Revisiting Source-Free Domain Adaptation: Insights into Representativeness, Generalization, and Variety [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Zhu_Revisiting_Source-Free_Domain_Adaptation_Insights_into_Representativeness_Generalization_and_Variety_CVPR_2025_paper.html) `CVPR'25`
- RrED: Black-box Unsupervised Domain Adaptation via Rectifying-reasoning Errors of Diffusion [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/d6520fa7f71dc8e09ed5939a60a64218-Abstract-Conference.html) `NeurIPS'25`
- Shuffle PatchMix Augmentation with Confidence-Margin Weighted Pseudo-Labels for Enhanced Source-Free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/11084606) [`arxiv`](https://arxiv.org/abs/2505.24216) [`code`](https://github.com/PrasannaPulakurthi/SPM) `ICIP'25` [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/SPM?style=social)](https://github.com/PrasannaPulakurthi/SPM)
- Source-free Domain Adaptation Requires Penalized Diversity [`paper`](https://doi.org/10.1007/s10994-025-06863-5) [`arxiv`](https://arxiv.org/abs/2304.02798) `Machine Learning'25`
- Source-Free Unsupervised Domain Adaptation through Trust-Guided Partitioning and Worst-Case Aligning [`paper`](https://doi.org/10.1016/j.knosys.2025.113493) `Knowledge-Based Systems'25`
- What Has Been Overlooked in Contrastive Source-Free Domain Adaptation: Leveraging Source-Informed Latent Augmentation within Neighborhood Context [`arxiv`](https://arxiv.org/abs/2412.14301) `ICLR'25`

#### 2024

- Aligning Non-Causal Factors for Transformer-Based Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2024/html/Sanyal_Aligning_Non-Causal_Factors_for_Transformer-Based_Source-Free_Domain_Adaptation_WACV_2024_paper.html) `WACV'24`
- Consistency regularization-based mutual alignment for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.eswa.2023.122577) `Expert Systems with Applications'24`
- Cross-domain knowledge collaboration for blending-target domain adaptation [`paper`](https://doi.org/10.1016/j.ipm.2024.103730) `Information Processing & Management'24`
- DCL: Dipolar Confidence Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2023.3332353) `TCSVT'24`
- Direct Distillation between Different Domains [`arxiv`](https://arxiv.org/abs/2401.06826) `arXiv'24`
- Discriminative Pattern Calibration Mechanism for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2024/html/Xia_Discriminative_Pattern_Calibration_Mechanism_for_Source-Free_Domain_Adaptation_CVPR_2024_paper.html) `CVPR'24`
- Dual Classifier Adaptation: Source-Free UDA via Adaptive Pseudo-Labels Learning [`paper`](https://doi.org/10.1007/s11063-024-11627-8) [`code`](https://github.com/MALA-NJUPT/DCA) `Neural Processing Letters'24` [![Stars](https://img.shields.io/github/stars/MALA-NJUPT/DCA?style=social)](https://github.com/MALA-NJUPT/DCA)
- EIANet: A Novel Domain Adaptation Approach to Maximize Class Distinction with Neural Collapse Principles [`arxiv`](https://arxiv.org/abs/2407.16189) [`code`](https://github.com/zichengpan/EIANet) `arXiv'24` [![Stars](https://img.shields.io/github/stars/zichengpan/EIANet?style=social)](https://github.com/zichengpan/EIANet)
- Evidential Graph Contrastive Alignment for Source-Free Blending-Target Domain Adaptation [`arxiv`](https://arxiv.org/abs/2408.07527) `arXiv'24`
- Exploiting multi-level consistency learning for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00530-024-01444-3) [`code`](https://github.com/zzj94/MLCL) `Multimedia Systems'24` [![Stars](https://img.shields.io/github/stars/zzj94/MLCL?style=social)](https://github.com/zzj94/MLCL)
- Feed-Forward Latent Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2024/html/Bohdal_Feed-Forward_Latent_Domain_Adaptation_WACV_2024_paper.html) `WACV'24`
- GALA: Graph Diffusion-based Alignment with Jigsaw for Source-free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/10561561) `TPAMI'24`
- Generation, augmentation, and alignment: A pseudo-source domain based method for source-free domain adaptation [`paper`](https://doi.org/10.1007/s10994-023-06432-8) [`arxiv`](https://arxiv.org/abs/2109.04015) `Machine Learning'24`
- Generation, division and training: A promising method for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.neunet.2024.106142) `Neural Networks'24`
- Global self-sustaining and local inheritance for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.110679) `Pattern Recognition'24`
- Hierarchical Unsupervised Relation Distillation for Source-Free Domain Adaptation [`paper`](https://eccv.ecva.net/virtual/2024/poster/1198) `ECCV'24`
- High-order Neighborhoods Know More: HyperGraph Learning Meets Source-free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2405.06916) `arXiv'24`
- Is user feedback always informative? Retrieval Latent Defending for Semi-Supervised Domain Adaptation without Source Data [`paper`](https://doi.org/10.1007/978-3-031-72698-9_5) [`arxiv`](https://arxiv.org/abs/2407.15383) `ECCV'24`
- Key Design Choices in Source-Free Unsupervised Domain Adaptation: An In-depth Empirical Analysis [`arxiv`](https://arxiv.org/abs/2402.16090) `arXiv'24`
- Learning Invariant Representation with Consistency and Diversity for Semi-supervised Source Hypothesis Transfer [`paper`](https://doi.org/10.1109/icassp48485.2024.10446948) [`arxiv`](https://arxiv.org/abs/2107.03008) [`code`](https://github.com/Wang-Xiaodong1899/SSHT) `ICASSP'24` [![Stars](https://img.shields.io/github/stars/Wang-Xiaodong1899/SSHT?style=social)](https://github.com/Wang-Xiaodong1899/SSHT)
- Making the best of what we have: Novel strategies for training neural networks under restricted labeling information [`paper`](https://keep.lib.asu.edu/items/193841) `PhD Thesis'24`
- Neighborhood-Aware Mutual Information Maximization for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2024.3394971) `TMM'24`
- One Fits Many: Class Confusion Loss for Versatile Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2024.3392565) [`code`](https://github.com/thuml/Transfer-Learning-Library) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/thuml/Transfer-Learning-Library?style=social)](https://github.com/thuml/Transfer-Learning-Library)
- Progressive Source-Aware Transformer for Generalized Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2023.3321421) `TMM'24`
- Pseudo-label refinement via hierarchical contrastive learning for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.patrec.2024.10.006) `Pattern Recognition Letters'24`
- Rectifying self-training with neighborhood consistency and proximity for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.neucom.2024.128425) `Neurocomputing'24`
- Rethinking confidence scores for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1007/s00521-024-09867-9) `Neural Computing and Applications'24`
- Robot Vision over CosGANs to Enhance Performance with Source-Free Domain Adaptation Using Advanced Loss Function [`paper`](https://doi.org/10.32604/iasc.2024.055074) `Intelligent Automation & Soft Computing'24`
- Semisupervised Transfer Boosting (SS-TrBoosting) [`paper`](https://doi.org/10.1109/tai.2024.3350543) `TAI'24`
- SF(DA)²: Source-free Domain Adaptation Through the Lens of Data Augmentation [`paper`](https://openreview.net/pdf?id=kUCgHbmO11) [`arxiv`](https://arxiv.org/abs/2312.08566) [`code`](https://github.com/shinyflight/SFDA2) `ICLR'24` [![Stars](https://img.shields.io/github/stars/shinyflight/SFDA2?style=social)](https://github.com/shinyflight/SFDA2)
- SFDA with Diffusion-Guided Source Data Generation [`paper`](https://arxiv.org/abs/2402.04929) `arXiv'24`
- Shift happens: How can machine learning systems be best prepared? [`paper`](https://era.ed.ac.uk/handle/1842/41628) `PhD Thesis'24`
- Source bias reduction for source-free domain adaptation [`paper`](https://doi.org/10.1007/s11760-024-03200-6) `Signal, Image and Video Processing'24`
- Source Free Domain Adaptation via Adapting to the Enhanced Style [`paper`](https://doi.org/10.1109/cscwd61410.2024.10580674) `CSCWD'24`
- Source-free domain adaptation via dynamic pseudo labeling and Self-supervision [`paper`](https://doi.org/10.1016/j.patcog.2024.110793) [`code`](https://github.com/meowpass/DPLS) `Pattern Recognition'24` [![Stars](https://img.shields.io/github/stars/meowpass/DPLS?style=social)](https://github.com/meowpass/DPLS)
- Source-free domain adaptation with Class Prototype Discovery [`paper`](https://doi.org/10.1016/j.patcog.2023.109974) `Pattern Recognition'24`
- Source-free domain adaptation with unrestricted source hypothesis [`paper`](https://doi.org/10.1016/j.patcog.2023.110246) [`code`](https://github.com/tiggers23/SFADA-main) `Pattern Recognition'24` [![Stars](https://img.shields.io/github/stars/tiggers23/SFADA-main?style=social)](https://github.com/tiggers23/SFADA-main)
- Source-Free Unsupervised Domain Adaptation with Hypothesis Consolidation of Prediction Rationale [`arxiv`](https://arxiv.org/abs/2402.01157) [`code`](https://github.com/GANPerf/HCPR) `arXiv'24` [![Stars](https://img.shields.io/github/stars/GANPerf/HCPR?style=social)](https://github.com/GANPerf/HCPR)
- Towards regression-free and source-free online domain adaptation [`paper`](https://mspace.lib.umanitoba.ca/items/d9190005-e89a-4b46-b2de-f12042436094) `Master Thesis'24`
- Towards Trustworthy Unsupervised Domain Adaptation: A Representation Learning Perspective for Enhancing Robustness, Discrimination, and Generalization [`arxiv`](https://arxiv.org/abs/2406.13180) `arXiv'24`
- Trust And Balance: Few Trusted Samples Pseudo-Labeling and Temperature Scaled Loss for Effective Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2409.00741) `arXiv'24`
- Uncertainty-Aware Pseudo-Label Filtering for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.neucom.2023.127190) [`arxiv`](https://arxiv.org/abs/2403.11256) [`code`](https://github.com/chenxi52/UPA) `Neurocomputing'24` [![Stars](https://img.shields.io/github/stars/chenxi52/UPA?style=social)](https://github.com/chenxi52/UPA)
- Unified multi-level neighbor clustering for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.110533) `Pattern Recognition'24`
- Unified Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2403.07601) [`code`](https://github.com/tntek/source-free-domain-adaptation) `arXiv'24` [![Stars](https://img.shields.io/github/stars/tntek/source-free-domain-adaptation?style=social)](https://github.com/tntek/source-free-domain-adaptation)
- Unleashing Knowledge Potential of Source Hypothesis for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2023.3333190) `TMM'24`
- Visually Source-Free Domain Adaptation via Adversarial Style Matching [`paper`](https://ieeexplore.ieee.org/document/10410236) `TIP'24`

#### 2023

- A source-free unsupervised domain adaptation method based on feature consistency [`paper`](https://doi.org/10.1117/12.2666906) `IWAIT'23`
- Chaos to Order: A Label Propagation Perspective on Source-Free Domain Adaptation [`paper`](https://doi.org/10.1145/3581783.3613821) `ACM MM'23`
- Class Relationship Embedded Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Zhang_Class_Relationship_Embedded_Learning_for_Source-Free_Unsupervised_Domain_Adaptation_CVPR_2023_paper.html) [`code`](https://github.com/zhyx12/CRCo) `CVPR'23` [![Stars](https://img.shields.io/github/stars/zhyx12/CRCo?style=social)](https://github.com/zhyx12/CRCo)
- CODA: Generalizing to Open and Unseen Domains with Compaction and Disambiguation [`paper`](https://doi.org/10.52202/075280-0560) [`code`](https://github.com/yuan-yin/CoDA) `NeurIPS'23` [![Stars](https://img.shields.io/github/stars/yuan-yin/CoDA?style=social)](https://github.com/yuan-yin/CoDA)
- CoNMix for Source-free Single and Multi-target Domain Adaptation [`paper`](https://doi.org/10.1109/wacv56688.2023.00416) [`arxiv`](https://arxiv.org/abs/2211.03876) [`code`](https://github.com/vcl-iisc/CoNMix) `WACV'23` [![Stars](https://img.shields.io/github/stars/vcl-iisc/CoNMix?style=social)](https://github.com/vcl-iisc/CoNMix)
- Consistency Regularization for Generalizable Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2308.01587) `ICCV Workshops'23`
- Contrast and Clustering: Learning Neighborhood Pair Representation for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2301.13428) [`code`](https://github.com/yukilulu/CaC) `arXiv'23` [![Stars](https://img.shields.io/github/stars/yukilulu/CaC?style=social)](https://github.com/yukilulu/CaC)
- Cross-Inferential Networks for Source-free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/icip49359.2023.10222707) [`arxiv`](https://arxiv.org/abs/2306.16957) `ICIP'23`
- C-SFDA: A Curriculum Learning Aided Self-Training Framework for Efficient Source Free Domain Adaptation [`paper`](https://doi.org/10.1109/cvpr52729.2023.02310) `CVPR'23`
- Curriculum Guided Domain Adaptation in the Dark [`arxiv`](https://arxiv.org/abs/2308.00956) `arXiv'23`
- DandelionNet: Domain Composition with Instance Adaptive Classification for Domain Generalization [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Hu_DandelionNet_Domain_Composition_with_Instance_Adaptive_Classification_for_Domain_Generalization_ICCV_2023_paper.html) `ICCV'23`
- Do Machine Learning Models Learn Statistical Rules Inferred from Data? [`paper`](https://openreview.net/forum?id=CtKKqTZFuV) [`arxiv`](https://arxiv.org/abs/2303.01433) `ICML'23`
- Domain-Specificity Inducing Transformers for Source-Free Domain Adaptation (DSiT) [`arxiv`](https://arxiv.org/abs/2308.14023) `ICCV'23`
- Feature Alignment by Uncertainty and Self-Training for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.neunet.2023.02.009) [`arxiv`](https://arxiv.org/abs/2208.14888) `Neural Networks'23`
- Generative Alignment of Posterior Probabilities for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2023/html/Chhabra_Generative_Alignment_of_Posterior_Probabilities_for_Source-Free_Domain_Adaptation_WACV_2023_paper.html) `WACV'23`
- Guiding Pseudo-Labels with Uncertainty Estimation for Source-Free Unsupervised Domain Adaptation (PLUE) [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Litrico_Guiding_Pseudo-Labels_With_Uncertainty_Estimation_for_Source-Free_Unsupervised_Domain_Adaptation_CVPR_2023_paper.html) `CVPR'23`
- Imbalance-Agnostic Source-Free Domain Adaptation via Avatar Prototype Alignment [`arxiv`](https://arxiv.org/abs/2305.12649) `arXiv'23`
- Improving Source-Free Target Adaptation with Vision Transformers Leveraging Domain Representation Images [`arxiv`](https://arxiv.org/abs/2311.12589) `arXiv'23`
- Key Design Choices for Double-Transfer in Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2302.05379) `arXiv'23`
- Nasty-SFDA: Source Free Domain Adaptation from a Nasty Model [`paper`](https://doi.org/10.1109/icassp49357.2023.10094977) `ICASSP'23`
- On the Importance of Attention and Augmentations for Hypothesis Transfer in Domain Adaptation and Generalization [`paper`](https://doi.org/10.3390/s23208409) `Sensors'23`
- ProxyMix: Proxy-based Mixup Training with Label Refinery for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1016/j.neunet.2023.08.005) [`arxiv`](https://arxiv.org/abs/2205.14566) [`code`](https://github.com/YuheD/ProxyMix) `Neural Networks'23` [![Stars](https://img.shields.io/github/stars/YuheD/ProxyMix?style=social)](https://github.com/YuheD/ProxyMix)
- Rethinking the Role of Pre-Trained Networks in Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Zhang_Rethinking_the_Role_of_Pre-Trained_Networks_in_Source-Free_Domain_Adaptation_ICCV_2023_paper.html) `ICCV'23`
- Robust self-supervised learning for source-free domain adaptation [`paper`](https://doi.org/10.1007/s11760-022-02457-z) `Signal, Image and Video Processing'23`
- Self-training solutions for the ICCV 2023 GeoNet Challenge [`arxiv`](https://arxiv.org/abs/2311.16843) `ICCV'23`
- Self-training transformer for source-free domain adaptation [`paper`](https://doi.org/10.1007/s10489-022-04364-9) [`code`](https://github.com/ygjwd12345/TransDA) `Applied Intelligence'23` [![Stars](https://img.shields.io/github/stars/ygjwd12345/TransDA?style=social)](https://github.com/ygjwd12345/TransDA)
- Semi-Supervised Generalized Source-Free Domain Adaptation (SSG-SFDA) [`paper`](https://doi.org/10.1109/ijcnn54540.2023.10191761) `IJCNN'23`
- SIDE: Self-supervised Intermediate Domain Exploration for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2310.08928) [`code`](https://github.com/se111/SIDE) `arXiv'23` [![Stars](https://img.shields.io/github/stars/se111/SIDE?style=social)](https://github.com/se111/SIDE)
- Source Free Domain Adaptation Based on Latent Dirichlet Allocation [`paper`](https://doi.org/10.1109/iccwamtip60502.2023.10387035) `ICCWAMTIP'23`
- Source-Free Domain Adaptation via Target Prediction Distribution Searching (TPDS) [`paper`](https://link.springer.com/article/10.1007/s11263-023-01892-w) `IJCV'23`
- Source-Free Multidomain Adaptation With Fuzzy Rule-Based Deep Neural Networks [`paper`](https://doi.org/10.1109/tfuzz.2023.3276978) `IEEE Transactions on Fuzzy Systems'23`
- Source-free semi-supervised domain adaptation via progressive Mixup [`paper`](https://doi.org/10.1016/j.knosys.2022.110208) `Knowledge-Based Systems'23`
- Source-free unsupervised domain adaptation via bi-classifier confidence score weighting [`paper`](https://doi.org/10.1016/j.compeleceng.2023.108927) `Computers and Electrical Engineering'23`
- Source-free Unsupervised Domain Adaptation with Trusted Pseudo Samples [`paper`](https://doi.org/10.1145/3570510) `ACM Transactions on Intelligent Systems and Technology'23`
- Teacher–Student Mutual Learning for efficient source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.knosys.2022.110204) `Knowledge-Based Systems'23`
- Transcending Domains through Text-to-Image Diffusion: A Source-Free Approach to Domain Adaptation [`arxiv`](https://arxiv.org/abs/2310.01701) `arXiv'23`
- Trust your Good Friends: Source-free Domain Adaptation by Reciprocal Neighborhood Clustering [`paper`](https://doi.org/10.1109/tpami.2023.3310791) [`arxiv`](https://arxiv.org/abs/2309.00528) `TPAMI'23`
- Two-stage structural information enhancement for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00138-023-01472-5) `Machine Vision and Applications'23`
- UC-SFDA: Source-free domain adaptation via uncertainty prediction and evidence-based contrastive learning [`paper`](https://doi.org/10.1016/j.knosys.2023.110728) [`code`](https://github.com/oolown/UC-SFDA) `Knowledge-Based Systems'23` [![Stars](https://img.shields.io/github/stars/oolown/UC-SFDA?style=social)](https://github.com/oolown/UC-SFDA)
- Uncertainty-Induced Transferability Representation for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2023.3258753) [`arxiv`](https://arxiv.org/abs/2208.13986) [`code`](https://github.com/SPIresearch/UTR) `TIP'23` [![Stars](https://img.shields.io/github/stars/SPIresearch/UTR?style=social)](https://github.com/SPIresearch/UTR)
- Upcycling Models under Domain and Category Shift [`paper`](https://doi.org/10.1109/cvpr52729.2023.01917) [`arxiv`](https://arxiv.org/abs/2303.07110) [`code`](https://github.com/ispc-lab/GLC) `CVPR'23` [![Stars](https://img.shields.io/github/stars/ispc-lab/GLC?style=social)](https://github.com/ispc-lab/GLC)

#### 2022

- Adaptive Contrastive Learning with Label Consistency for Source Data Free Unsupervised Domain Adaptation [`paper`](https://pmc.ncbi.nlm.nih.gov/articles/PMC9185254/) `Sensors'22`
- Attracting and Dispersing: A Simple Approach for Source-free Domain Adaptation (AaD) [`arxiv`](https://arxiv.org/abs/2205.04183) [`code`](https://github.com/Albert0147/AaD_SFDA) `NeurIPS'22` [![Stars](https://img.shields.io/github/stars/Albert0147/AaD_SFDA?style=social)](https://github.com/Albert0147/AaD_SFDA)
- Balancing Discriminability and Transferability for Source-Free Domain Adaptation [`paper`](https://proceedings.mlr.press/v162/kundu22a.html) `ICML'22`
- BMD: A General Class-Balanced Multicentric Dynamic Prototype Strategy for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-19830-4_10) [`code`](https://github.com/ispc-lab/BMD) `ECCV'22` [![Stars](https://img.shields.io/github/stars/ispc-lab/BMD?style=social)](https://github.com/ispc-lab/BMD)
- Boosting Source-free Domain Adaptation via Confidence-based Subsets Feature Alignment [`paper`](https://doi.org/10.1109/icpr56361.2022.9956719) `ICPR'22`
- Concurrent Subsidiary Supervision for Unsupervised Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-20056-4_11) [`code`](https://github.com/val-iisc/StickerDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/val-iisc/StickerDA?style=social)](https://github.com/val-iisc/StickerDA)
- Confidence Score for Source-Free Unsupervised Domain Adaptation (CoWA) [`paper`](https://proceedings.mlr.press/v162/lee22c.html) `ICML'22`
- Context-guided entropy minimization for semi-supervised domain adaptation [`paper`](https://doi.org/10.1016/j.neunet.2022.07.011) [`code`](https://github.com/NingMa-AI/DEEM) `Neural Networks'22` [![Stars](https://img.shields.io/github/stars/NingMa-AI/DEEM?style=social)](https://github.com/NingMa-AI/DEEM)
- Denoised Maximum Classiﬁer Discrepancy for Source-Free Unsupervised Domain Adaptation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/19925) `AAAI'22`
- Divide and Contrast: Source-free Domain Adaptation via Adaptive Contrastive Learning (DaC) [`arxiv`](https://arxiv.org/abs/2211.06612) [`code`](https://github.com/ZyeZhang/DaC) `NeurIPS'22` [![Stars](https://img.shields.io/github/stars/ZyeZhang/DaC?style=social)](https://github.com/ZyeZhang/DaC)
- Domain adaptation based on source category prototypes [`paper`](https://doi.org/10.1007/s00521-022-07601-x) `Neural Computing and Applications'22`
- Domain Gap Estimation for Source Free Unsupervised Domain Adaptation with Many Classifiers [`arxiv`](https://arxiv.org/abs/2207.05785) [`code`](https://github.com/hejunzz/damc) `arXiv'22` [![Stars](https://img.shields.io/github/stars/hejunzz/damc?style=social)](https://github.com/hejunzz/damc)
- Dual Moving Average Pseudo-Labeling for Source-Free Inductive Domain Adaptation [`arxiv`](https://arxiv.org/abs/2212.08187) [`code`](https://github.com/cnyanhao/dmapl) `BMVC'22` [![Stars](https://img.shields.io/github/stars/cnyanhao/dmapl?style=social)](https://github.com/cnyanhao/dmapl)
- Exploring Domain-Invariant Parameters for Source Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Exploring_Domain-Invariant_Parameters_for_Source_Free_Domain_Adaptation_CVPR_2022_paper.html) `CVPR'22`
- Feed-Forward Source-Free Domain Adaptation via Class Prototypes [`arxiv`](https://arxiv.org/abs/2307.10787) `ECCV Workshops'22`
- Jacobian Norm for Unsupervised Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2204.03467) `arXiv'22`
- Model Adaptation: Historical Contrastive Learning for Unsupervised Domain Adaptation without Source Data (HCL) [`arxiv`](https://arxiv.org/abs/2110.03374) `NeurIPS'22`
- Model-Induced Generalization Error Bound for Information-Theoretic Representation Learning in Source-Data-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2021.3130530) `TIP'22`
- Polycentric Clustering and Structural Regularization for Source-free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2210.07463) [`code`](https://github.com/Gxinuu/PCSR) `arXiv'22` [![Stars](https://img.shields.io/github/stars/Gxinuu/PCSR?style=social)](https://github.com/Gxinuu/PCSR)
- Prior Knowledge Guided Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-19827-4_37) [`code`](https://github.com/tsun/KUDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/tsun/KUDA?style=social)](https://github.com/tsun/KUDA)
- Reconciling a Centroid-Hypothesis Conflict in Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2212.03795) [`code`](https://github.com/ssi-research/SFDA-RCHC) `arXiv'22` [![Stars](https://img.shields.io/github/stars/ssi-research/SFDA-RCHC?style=social)](https://github.com/ssi-research/SFDA-RCHC)
- Semantic Consistency Learning on Manifold for Source Data-Free Unsupervised Domain Adaptation (SCLM) [`paper`](https://www.sciencedirect.com/science/article/pii/S0893608022001897) `Neural Networks'22`
- Source-Free Adaptation to Measurement Shift via Bottom-Up Feature Restoration [`arxiv`](https://arxiv.org/abs/2107.05446) [`code`](https://github.com/cianeastwood/bufr) `ICLR'22` [![Stars](https://img.shields.io/github/stars/cianeastwood/bufr?style=social)](https://github.com/cianeastwood/bufr)
- Source-Free Domain Adaptation via Distribution Estimation (SFDA-DE) [`arxiv`](https://arxiv.org/abs/2204.11257) `CVPR'22`
- Source-Free Implicit Semantic Augmentation for Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-20865-2_2) `PRICAI'22`
- Source-Free Multi-Domain Adaptation with Generally Auxiliary Model Training [`paper`](https://doi.org/10.1109/ijcnn55064.2022.9892718) `IJCNN'22`
- Source-Free Unsupervised Domain Adaptation in Imbalanced Datasets [`paper`](https://doi.org/10.1109/dsit55514.2022.9943839) [`code`](https://github.com/zju-SWJ/DEB) `DSIT'22` [![Stars](https://img.shields.io/github/stars/zju-SWJ/DEB?style=social)](https://github.com/zju-SWJ/DEB)
- Source-Free Unsupervised Domain Adaptation via Denoising Mutual Learning [`paper`](https://doi.org/10.1109/iccwamtip56608.2022.10016534) `ICCWAMTIP'22`
- Source-free unsupervised domain adaptation with maintaining model balance and diversity [`paper`](https://doi.org/10.1016/j.compeleceng.2022.108408) `Computers and Electrical Engineering'22`
- SS8: Source Data-free Domain Adaptation via Deep Clustering with Weighted Self-labelling [`paper`](https://doi.org/10.1109/icnsc55942.2022.10004109) `ICNSC'22`
- Uncertainty-guided Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2208.07591) [`code`](https://github.com/roysubhankar/uncertainty-sfda) `ECCV'22` [![Stars](https://img.shields.io/github/stars/roysubhankar/uncertainty-sfda?style=social)](https://github.com/roysubhankar/uncertainty-sfda)
- Unsupervised Robust Domain Adaptation Without Source Data [`paper`](https://openaccess.thecvf.com/content/WACV2022/html/Agarwal_Unsupervised_Robust_Domain_Adaptation_Without_Source_Data_WACV_2022_paper.html) `WACV'22`
- Variational Model Perturbation for Source-Free Domain Adaptation (VMP) [`arxiv`](https://arxiv.org/abs/2210.10378) `NeurIPS'22`
- VDM-DA: Virtual Domain Modeling for Source Data-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2021.3111034) `TCSVT'22`

#### 2021

- A Prototype-Oriented Framework for Unsupervised Domain Adaptation [`paper`](https://proceedings.neurips.cc/paper/2021/hash/8edd72158ccd2a879f79cb2538568fdc-Abstract.html) [`code`](https://github.com/korawat-tanwisuth/Proto_DA) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/korawat-tanwisuth/Proto_DA?style=social)](https://github.com/korawat-tanwisuth/Proto_DA)
- Adaptive Adversarial Network for Source-Free Domain Adaptation (A2Net) [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Xia_Adaptive_Adversarial_Network_for_Source-Free_Domain_Adaptation_ICCV_2021_paper.html) `ICCV'21`
- Casting a BAIT for Offline and Online Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2010.12427) `CVIU'21`
- Cross-domain Contrastive Learning for Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2106.05528) `TMM'21`
- Domain Adaptation without Model Transferring [`arxiv`](https://arxiv.org/abs/2107.10174) `arXiv'21`
- Domain Impression: A Source Data Free Domain Adaptation Method [`paper`](https://openaccess.thecvf.com/content/WACV2021/html/Kurmi_Domain_Impression_A_Source_Data_Free_Domain_Adaptation_Method_WACV_2021_paper.html) `WACV'21`
- Exploiting the Intrinsic Neighborhood Structure for Source-free Domain Adaptation (NRC) [`arxiv`](https://arxiv.org/abs/2110.04202) [`code`](https://github.com/Albert0147/NRC_SFDA) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/Albert0147/NRC_SFDA?style=social)](https://github.com/Albert0147/NRC_SFDA)
- Generalized Source-Free Domain Adaptation (G-SFDA) [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Yang_Generalized_Source-Free_Domain_Adaptation_ICCV_2021_paper.html) [`arxiv`](https://arxiv.org/abs/2108.01614) `ICCV'21`
- Hypothesis Disparity Regularized Mutual Information Maximization [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/17003) `AAAI'21`
- If your data distribution shifts, use self-learning [`paper`](https://openreview.net/forum?id=vqRzLv6POg) [`arxiv`](https://arxiv.org/abs/2104.12928) [`code`](https://github.com/bethgelab/robustness) `TMLR'21` [![Stars](https://img.shields.io/github/stars/bethgelab/robustness?style=social)](https://github.com/bethgelab/robustness)
- Imbalanced Source-free Domain Adaptation [`paper`](https://doi.org/10.1145/3474085.3475487) [`code`](https://github.com/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation) `ACM MM'21` [![Stars](https://img.shields.io/github/stars/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation?style=social)](https://github.com/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation)
- Mining Data Impressions from Deep Models as Substitute for the Unavailable Training Data [`paper`](https://doi.org/10.1109/tpami.2021.3112816) [`arxiv`](https://arxiv.org/abs/2101.06069) `TPAMI'21`
- Model Adaptation through Hypothesis Transfer with Gradual Knowledge Distillation (GKD) [`paper`](https://ieeexplore.ieee.org/abstract/document/9636206) `IROS'21`
- Nearest Neighborhood-Based Deep Clustering for Source Data-absent Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2107.12585) [`code`](https://github.com/tntek/N2DCX) `arXiv'21` [![Stars](https://img.shields.io/github/stars/tntek/N2DCX?style=social)](https://github.com/tntek/N2DCX)
- On-target Adaptation [`arxiv`](https://arxiv.org/abs/2109.01087) `arXiv'21`
- SoFA: Source-Data-Free Feature Alignment for Unsupervised Domain Adaptation [`paper`](http://openaccess.thecvf.com/content/WACV2021/html/Yeh_SoFA_Source-Data-Free_Feature_Alignment_for_Unsupervised_Domain_Adaptation_WACV_2021_paper.html) `WACV'21`
- Source Data-absent Unsupervised Domain Adaptation through Hypothesis Transfer and Labeling Transfer (SHOT++) [`paper`](https://ieeexplore.ieee.org/abstract/document/9512429) [`arxiv`](https://arxiv.org/abs/2012.07297) [`code`](https://github.com/tim-learn/SHOT-plus) `TPAMI'21` [![Stars](https://img.shields.io/github/stars/tim-learn/SHOT-plus?style=social)](https://github.com/tim-learn/SHOT-plus)
- Source Free Domain Adaptation by Deep Embedding Clustering [`paper`](https://doi.org/10.1109/iccwamtip53232.2021.9674068) `ICCWAMTIP'21`
- Source-free Domain Adaptation via Avatar Prototype Generation and Adaptation (CPGA) [`arxiv`](https://arxiv.org/abs/2106.15326) `IJCAI'21`
- Source-free Domain Adaptation via Distributional Alignment by Matching Batch Normalization Statistics [`arxiv`](https://arxiv.org/abs/2101.10842) `arXiv'21`
- Source-Free Unsupervised Domain Adaptation with Sample Transport Learning [`paper`](https://doi.org/10.1007/s11390-021-1106-5) `Journal of Computer Science and Technology'21`
- Source-free Unsupervised Domain Adaptation with Surrogate Data Generation [`paper`](https://doi.org/10.5244/c.35.324) `BMVC'21`
- Visualizing Adapted Knowledge in Domain Transfer [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Hou_Visualizing_Adapted_Knowledge_in_Domain_Transfer_CVPR_2021_paper.html) [`code`](https://github.com/hou-yz/DA_visualization) `CVPR'21` [![Stars](https://img.shields.io/github/stars/hou-yz/DA_visualization?style=social)](https://github.com/hou-yz/DA_visualization)

#### 2020

- Do We Really Need to Access the Source Data? Source Hypothesis Transfer for Unsupervised Domain Adaptation (SHOT) [`paper`](http://proceedings.mlr.press/v119/liang20a/liang20a.pdf) [`arxiv`](https://arxiv.org/abs/2002.08546) [`code`](https://github.com/tim-learn/SHOT) `ICML'20` [![Stars](https://img.shields.io/github/stars/tim-learn/SHOT?style=social)](https://github.com/tim-learn/SHOT)
- Domain Adaptation without Source Data [`arxiv`](https://arxiv.org/abs/2007.01524) `arXiv'20`
- Generative Pseudo-label Refinement for Unsupervised Domain Adaptation [`paper`](http://openaccess.thecvf.com/content_WACV_2020/html/Morerio_Generative_Pseudo-label_Refinement_for_Unsupervised_Domain_Adaptation_WACV_2020_paper.html) `WACV'20`
- Model Adaptation: Unsupervised Domain Adaptation Without Source Data [`paper`](https://openaccess.thecvf.com/content_CVPR_2020/html/Li_Model_Adaptation_Unsupervised_Domain_Adaptation_Without_Source_Data_CVPR_2020_paper.html) `CVPR'20`
- Source Free Domain Adaptation with Image Translation [`arxiv`](https://arxiv.org/abs/2008.07514) `arXiv'20`
- Unsupervised Domain Adaptation in the Absence of Source Data [`arxiv`](https://arxiv.org/abs/2007.10233) `arXiv'20`

#### 2019

- Distant Supervised Centroid Shift: A Simple and Efficient Approach to Visual Domain Adaptation [`paper`](https://openaccess.thecvf.com/content_CVPR_2019/html/Liang_Distant_Supervised_Centroid_Shift_A_Simple_and_Efficient_Approach_to_CVPR_2019_paper.html) [`code`](http://liangjian.xyz/publications.html) `CVPR'19`

#### 2018

- Source Free Domain Adaptation Using an Off-the-Shelf Classifier [`paper`](https://doi.org/10.1109/bigdata.2018.8622112) `Big Data'18`

#### 2017

- Unsupervised Domain Adaptation with Random Walks on Target Labelings [`arxiv`](https://arxiv.org/abs/1706.05335) [`code`](https://github.com/twanvl/rwa-da) `arXiv'17` [![Stars](https://img.shields.io/github/stars/twanvl/rwa-da?style=social)](https://github.com/twanvl/rwa-da)

#### 2016

- Domain Adaptation in the Absence of Source Domain Data [`paper`](https://doi.org/10.1145/2939672.2939716) `KDD'16`

### Object Detection

#### 2026

- Adapting with an Open Mind: Leveraging Open-Vocabulary Detectors for Closed Set Source-Free Domain Adaptive Object Detection (CVPR 2026 Findings) [`paper`](https://openaccess.thecvf.com/content/CVPR2026F/html/Borgavi_Adapting_with_an_Open_Mind_Leveraging_Open-Vocabulary_Detectors_for_Closed_CVPRF_2026_paper.html)
- Beyond Boundaries: Leveraging Vision Foundation Models for Source-Free Object Detection [`arxiv`](https://arxiv.org/abs/2511.07301) `AAAI'26`
- Black-Box Domain Adaptation for Object Detection with Retention-Driven Knowledge Compression [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Black-Box_Domain_Adaptation_for_Object_Detection_with_Retention-Driven_Knowledge_Compression_CVPR_2026_paper.html) `CVPR'26`
- CD-Buffer: Complementary Dual-Buffer Framework for Test-Time Adaptation in Adverse Weather Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Song_CD-Buffer_Complementary_Dual-Buffer_Framework_for_Test-Time_Adaptation_in_Adverse_Weather_CVPR_2026_paper.html) [`code`](https://github.com/wkfsksdl99/cd_buffer) `CVPR'26` [![Stars](https://img.shields.io/github/stars/wkfsksdl99/cd_buffer?style=social)](https://github.com/wkfsksdl99/cd_buffer)
- CGSA: Class-Guided Slot-Aware Adaptation for Source-Free Object Detection [`paper`](https://iclr.cc/virtual/2026/poster/10006534) [`arxiv`](https://arxiv.org/abs/2602.22621) `ICLR'26`
- D2-MT: Dynamic Discrepancy-Aware Mean Teacher for Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1145/3767308.3835817) `ACM MM'26`
- Foundation Model Priors Enhance Object Focus in Feature Space for Source-Free Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/VCR_Foundation_Model_Priors_Enhance_Object_Focus_in_Feature_Space_for_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2512.17514) `CVPR'26`
- InsCal: Calibrated Multi-Source Fully Test-Time Prompt Tuning for Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Que_InsCal_Calibrated_Multi-Source_Fully_Test-Time_Prompt_Tuning_for_Object_Detection_CVPR_2026_paper.html) [`code`](https://github.com/wdr123/InsCal) `CVPR'26` [![Stars](https://img.shields.io/github/stars/wdr123/InsCal?style=social)](https://github.com/wdr123/InsCal)
- Real-Time Source-Free Object Detection [`arxiv`](https://arxiv.org/abs/2606.31834) `ECCV'26`
- Self-Teaching for Source-Free Object Detection: Learning by Cross-Examining Target Data [`paper`](https://doi.org/10.1145/3767308.3835429) `ACM MM'26`
- SFDATrack: Generalized Source-Free Domain Adaptive Tracking Under Adverse Weather Conditions [`arxiv`](https://arxiv.org/abs/2607.00369) `ECCV'26`
- Towards Unbiased Source-Free Object Detection via Vision Foundation Models [`arxiv`](https://arxiv.org/abs/2601.12765) `arXiv'26`
- VLOD-TTA: Test-Time Adaptation of Vision-Language Object Detectors [`paper`](https://eccv.ecva.net/virtual/2026/poster/3853) [`arxiv`](https://arxiv.org/abs/2510.00458) [`code`](https://github.com/imatif17/VLOD-TTA) `ECCV'26` [![Stars](https://img.shields.io/github/stars/imatif17/VLOD-TTA?style=social)](https://github.com/imatif17/VLOD-TTA)

#### 2025

- A relation-enhanced mean-teacher framework for source-free domain adaptation of object detection [`paper`](https://doi.org/10.1016/j.aej.2024.12.051) `Alexandria Engineering Journal'25`
- Adaptive Dual Uncertainty Optimization: Boosting Monocular 3D Object Detection under Test-Time Shifts [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Hu_Adaptive_Dual_Uncertainty_Optimization_Boosting_Monocular_3D_Object_Detection_under_ICCV_2025_paper.html) [`dataset`](https://huggingface.co/datasets/hzcar/duo) [`code`](https://github.com/hzcar/DUO) `ICCV'25` [![Stars](https://img.shields.io/github/stars/hzcar/DUO?style=social)](https://github.com/hzcar/DUO)
- Context Aware Grounded Teacher for Source Free Object Detection [`arxiv`](https://arxiv.org/abs/2504.15404) [`project`](https://tajamul21.github.io/Grounded_Teacher/) `IJCV'25`
- Dual-Rate Dynamic Teacher for Source-Free Domain Adaptive Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/He_Dual-Rate_Dynamic_Teacher_for_Source-Free_Domain_Adaptive_Object_Detection_ICCV_2025_paper.html) `ICCV'25`
- Efficient Test-time Adaptive Object Detection via Sensitivity-Guided Pruning [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Efficient_Test-time_Adaptive_Object_Detection_via_Sensitivity-Guided_Pruning_CVPR_2025_paper.html) `CVPR'25`
- Leveraging Confident Image Regions for Source-Free Domain-Adaptive Object Detection [`arxiv`](https://arxiv.org/abs/2501.10081) `arXiv'25`
- MIAdapt: Source-free Few-shot Domain Adaptive Object Detection for Microscopic Images [`arxiv`](https://arxiv.org/abs/2503.03370) `arXiv'25`
- Multi-Level Guided Discrepancy Learning for Source-Free Object Detection in Hazy Conditions [`paper`](https://doi.org/10.1109/tits.2025.3559384) `TITS'25`
- Proposal-level reliable feature-guided contrastive learning for SFOD [`paper`](https://doi.org/10.1007/s11227-024-06773-8) `The Journal of Supercomputing'25`
- SFUOD: Source-Free Unknown Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Park_SFUOD_Source-Free_Unknown_Object_Detection_ICCV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2507.17373) `ICCV'25`
- Source-Free Object Detection with Detection Transformer [`arxiv`](https://arxiv.org/abs/2510.11090) `TIP'25`
- Test-Time Adaptive Object Detection with Foundation Model [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/88c3c482430a62d35e03926a22e4b67e-Abstract-Conference.html) [`code`](https://github.com/gaoyingjay/TTAOD-F) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/gaoyingjay/TTAOD-F?style=social)](https://github.com/gaoyingjay/TTAOD-F)
- TITAN: Query-Token based Domain Adaptive Adversarial Learning [`paper`](https://doi.org/10.1109/iccv51701.2025.00031) [`arxiv`](https://arxiv.org/abs/2506.21484) `ICCV'25`

#### 2024

- Balanced Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1109/tcsvt.2024.3376380) `TCSVT'24`
- Dynamic Retraining-Updating Mean Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1007/978-3-031-72943-0_19) [`arxiv`](https://arxiv.org/abs/2407.16497) [`code`](https://github.com/lbktrinh/DRU) `ECCV'24` [![Stars](https://img.shields.io/github/stars/lbktrinh/DRU?style=social)](https://github.com/lbktrinh/DRU)
- Enhancing Source-Free Domain Adaptive Object Detection with Low-confidence Pseudo Label Distillation [`paper`](https://doi.org/10.1007/978-3-031-72907-2_20) [`arxiv`](https://arxiv.org/abs/2407.13524) [`code`](https://github.com/junia3/LPLD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/junia3/LPLD?style=social)](https://github.com/junia3/LPLD)
- Improving Online Source-free Domain Adaptation for Object Detection by Unsupervised Data Acquisition [`arxiv`](https://arxiv.org/abs/2310.19258) `ECCV Workshops'24`
- Multi-Prototype Guided Source-Free Domain Adaptive Object Detection for Autonomous Driving [`paper`](https://doi.org/10.1109/tiv.2023.3337795) `IEEE Transactions on Intelligent Vehicles'24`
- Multi-source-free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1007/s11263-024-02170-z) `IJCV'24`
- S 3 AHI: Source-Free Domain Adaptive Small Object Detection with Slicing Aided Hyper Inference [`paper`](https://doi.org/10.1109/ijcnn60899.2024.10651365) `IJCNN'24`
- Simplifying Source-Free Domain Adaptation for Object Detection [`paper`](https://link.springer.com/chapter/10.1007/978-3-031-72949-2_12) [`arxiv`](https://arxiv.org/abs/2407.07586) [`code`](https://github.com/EPFL-IMOS/simple-SFOD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/EPFL-IMOS/simple-SFOD?style=social)](https://github.com/EPFL-IMOS/simple-SFOD)
- Source-free Domain Adaptation for Video Object Detection Under Adverse Image Conditions [`paper`](https://doi.org/10.1109/cvprw63382.2024.00507) [`arxiv`](https://arxiv.org/abs/2404.15252) `CVPR Workshops'24`
- Source-Free Domain Adaptation for YOLO Object Detection [`paper`](https://dl.acm.org/doi/10.1007/978-3-031-91672-4_14) [`arxiv`](https://arxiv.org/pdf/2409.16538) [`code`](https://github.com/vs-cv/sf-yolo) `ECCV'24` [![Stars](https://img.shields.io/github/stars/vs-cv/sf-yolo?style=social)](https://github.com/vs-cv/sf-yolo)

#### 2023

- 1st Place Solution for ECCV 2022 OOD-CV Challenge Object Detection Track [`arxiv`](https://arxiv.org/abs/2301.04796) `arXiv'23`
- Adversarial Alignment for Source Free Object Detection [`arxiv`](https://arxiv.org/abs/2301.04265) `arXiv'23`
- Entropy-minimization Mean Teacher for Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1007/978-3-031-30105-6_43) `ICONIP'23`
- Exploiting Low-confidence Pseudo-labels for Source-free Object Detection [`paper`](https://doi.org/10.1145/3581783.3612273) [`arxiv`](https://arxiv.org/abs/2310.12705) `ACM MM'23`
- Gradient Adjusted and Weight Rectified Mean Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1007/978-3-031-44195-0_9) `ICANN'23`
- Periodically Exchange Teacher-Student for Source-Free Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Liu_Periodically_Exchange_Teacher-Student_for_Source-Free_Object_Detection_ICCV_2023_paper.html) `ICCV'23`
- Refined Pseudo labeling for Source-free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icassp49357.2023.10096635) [`arxiv`](https://arxiv.org/abs/2303.03728) `ICASSP'23`
- Run and Chase: Towards Accurate Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icme55011.2023.00418) `ICME'23`
- SF-FSDA: Source-Free Few-Shot Domain Adaptive Object Detection with Efficient Labeled Data Factory [`arxiv`](https://arxiv.org/abs/2306.04385) `arXiv'23`
- Source-Free Domain Adaptive Detection of Concealed Objects in Passive Millimeter-Wave Images [`paper`](https://doi.org/10.1109/tim.2023.3237816) `TIM'23`
- TeST: Test-time Self-Training under Distribution Shift [`paper`](https://doi.org/10.1109/wacv56688.2023.00278) [`arxiv`](https://arxiv.org/abs/2209.11459) `WACV'23`
- Towards Online Domain Adaptive Object Detection [`paper`](https://openaccess.thecvf.com/content/WACV2023/html/VS_Towards_Online_Domain_Adaptive_Object_Detection_WACV_2023_paper.html) `WACV'23`

#### 2022

- Instance Relation Graph Guided Source-Free Domain Adaptive Object Detection [`arxiv`](https://arxiv.org/abs/2203.15793) [`code`](https://github.com/Vibashan/irg-sfda) `CVPR'22` [![Stars](https://img.shields.io/github/stars/Vibashan/irg-sfda?style=social)](https://github.com/Vibashan/irg-sfda)
- Learning Domain Adaptive Object Detection with Probabilistic Teacher [`paper`](https://proceedings.mlr.press/v162/chen22b.html) [`code`](https://github.com/hikvision-research/ProbabilisticTeacher) `ICML'22` [![Stars](https://img.shields.io/github/stars/hikvision-research/ProbabilisticTeacher?style=social)](https://github.com/hikvision-research/ProbabilisticTeacher)
- Mixture of Teacher Experts for Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icip46576.2022.9897795) `ICIP'22`
- Simulation-and-Mining: Towards Accurate Source-Free Unsupervised Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icassp43922.2022.9746269) `ICASSP'22`
- Source data-free domain adaptation for a faster R-CNN [`paper`](https://doi.org/10.1016/j.patcog.2021.108436) [`code`](https://github.com/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN) `Pattern Recognition'22` [![Stars](https://img.shields.io/github/stars/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN?style=social)](https://github.com/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN)
- Source-Free Object Detection by Learning To Overlook Domain Style (LODS) [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Li_Source-Free_Object_Detection_by_Learning_To_Overlook_Domain_Style_CVPR_2022_paper.html) `CVPR'22`
- Source-Free Unsupervised Cross-Domain Pedestrian Detection via Pseudo Label Mining and Screening [`paper`](https://doi.org/10.1109/icme52920.2022.9859707) `ICME'22`

#### 2021

- A Free Lunch for Unsupervised Domain Adaptive Object Detection without Source Data [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/17029) `AAAI'21`
- Source data‐free domain adaptation of object detector through domain‐specific perturbation [`paper`](https://doi.org/10.1002/int.22434) `International Journal of Intelligent Systems'21`
- Source-Style Transferred Mean Teacher for Source-data Free Object Detection [`paper`](https://doi.org/10.1145/3469877.3490584) `ACM Multimedia Asia'21`

#### 2019

- Automatic Adaptation of Object Detectors to New Domains Using Self-Training [`paper`](https://openaccess.thecvf.com/content_CVPR_2019/html/RoyChowdhury_Automatic_Adaptation_of_Object_Detectors_to_New_Domains_Using_Self-Training_CVPR_2019_paper.html) [`code`](https://github.com/AruniRC/detectron-self-train) `CVPR'19` [![Stars](https://img.shields.io/github/stars/AruniRC/detectron-self-train?style=social)](https://github.com/AruniRC/detectron-self-train)

#### 2018

- Deep Face Detector Adaptation Without Negative Transfer or Catastrophic Forgetting [`paper`](https://openaccess.thecvf.com/content_cvpr_2018/html/Jamal_Deep_Face_Detector_CVPR_2018_paper.html) `CVPR'18`

### Semantic Segmentation (2D)

#### 2026

- Bootstrapping Video Semantic Segmentation Model via Distillation-assisted Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_Bootstrapping_Video_Semantic_Segmentation_Model_via_Distillation-assisted_Test-Time_Adaptation_CVPR_2026_paper.html) [`code`](https://github.com/jihun1998/DiTTA) `CVPR'26` [![Stars](https://img.shields.io/github/stars/jihun1998/DiTTA?style=social)](https://github.com/jihun1998/DiTTA)
- Denoise and Align: Towards Source-Free UDA for Robust Panoramic Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Chang_Denoise_and_Align_Towards_Source-Free_UDA_for_Robust_Panoramic_Semantic_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2603.25131) `CVPR'26`
- Hyperbolic Prototype Learning with Uncertainty-Aware Consistency for Continual Test-Time Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Gole_Hyperbolic_Prototype_Learning_with_Uncertainty-Aware_Consistency_for_Continual_Test-Time_Segmentation_CVPR_2026_paper.html) `CVPR'26`
- Mixture of Prototypes for Test-time Adaptive Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Mixture_of_Prototypes_for_Test-time_Adaptive_Segmentation_CVPR_2026_paper.html) `CVPR'26`
- Towards Stable Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1007/s11263-026-02929-6) `IJCV'26`

#### 2025

- 360SFUDA++: Towards Source-Free UDA for Panoramic Segmentation by Learning Reliable Category Prototypes [`paper`](https://doi.org/10.1109/TPAMI.2024.3490619) `TPAMI'25`
- DC-TTA: Divide-and-Conquer Framework for Test-Time Adaptation of Interactive Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_DC-TTA_Divide-and-Conquer_Framework_for_Test-Time_Adaptation_of_Interactive_Segmentation_ICCV_2025_paper.html) [`code`](https://github.com/jihun1998/DCTTA) `ICCV'25` [![Stars](https://img.shields.io/github/stars/jihun1998/DCTTA?style=social)](https://github.com/jihun1998/DCTTA)
- FreeDNA: Endowing Domain Adaptation of Diffusion-Based Dense Prediction with Training-Free Domain Noise Alignment [`paper`](https://doi.org/10.1109/iccv51701.2025.00313) [`arxiv`](https://arxiv.org/abs/2506.22509) [`code`](https://github.com/xuhang07/FreeDNA) `ICCV'25` [![Stars](https://img.shields.io/github/stars/xuhang07/FreeDNA?style=social)](https://github.com/xuhang07/FreeDNA)
- Lost in Translation? Vocabulary Alignment for Source-Free Adaptation in Open-Vocabulary Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2509.15225) [`code`](https://github.com/Sisso16/VocAlign) `BMVC'25` [![Stars](https://img.shields.io/github/stars/Sisso16/VocAlign?style=social)](https://github.com/Sisso16/VocAlign)
- Mutual Learning for SAM Adaptation: A Dual Collaborative Network Framework for Source-Free Domain Transfer [`paper`](https://proceedings.mlr.press/v267/liu25ca.html) `ICML'25`
- Supportive Negatives Spectral Augmentation for Source-Free Cross-Domain Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i10.33148) `AAAI'25`
- Test-Time Adaptation of Vision-Language Models for Open-Vocabulary Semantic Segmentation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6c5b82193c5d8e6aa5806239676ddc97-Abstract-Conference.html) [`code`](https://github.com/dosowiechi/MLMP) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/dosowiechi/MLMP?style=social)](https://github.com/dosowiechi/MLMP)
- Towards Source-free Domain Adaptive Semantic Segmentation via Importance-aware and Prototype-contrast Learning [`paper`](https://doi.org/10.1109/tiv.2024.3383157) [`arxiv`](https://arxiv.org/abs/2306.01598) [`code`](https://github.com/yihong-97/Source-free_IAPC) `IEEE Transactions on Intelligent Vehicles'25` [![Stars](https://img.shields.io/github/stars/yihong-97/Source-free_IAPC?style=social)](https://github.com/yihong-97/Source-free_IAPC)
- Unlocking Constraints: Source-Free Occlusion-Aware Seamless Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Cao_Unlocking_Constraints_Source-Free_Occlusion-Aware_Seamless_Segmentation_ICCV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2506.21198) [`code`](https://github.com/yihong-97/UNLOCK) `ICCV'25` [![Stars](https://img.shields.io/github/stars/yihong-97/UNLOCK?style=social)](https://github.com/yihong-97/UNLOCK)

#### 2024

- A Curriculum-style Self-training Approach for Source-Free Semantic Segmentation [`paper`](https://doi.org/10.1109/tpami.2024.3432168) [`arxiv`](https://arxiv.org/abs/2106.11653) [`code`](https://github.com/yxiwang/ATP) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/yxiwang/ATP?style=social)](https://github.com/yxiwang/ATP)
- Black-box model adaptation for semantic segmentation [`paper`](https://doi.org/10.1016/j.imavis.2024.105233) `Image and Vision Computing'24`
- CONDA: Continual Unsupervised Domain Adaptation Learning in Visual Perception for Self-Driving Cars [`arxiv`](https://arxiv.org/abs/2212.00621) `CVPR Workshops'24`
- Crots: Cross-Domain Teacher–Student Learning for Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1007/s11263-023-01863-1) `IJCV'24`
- Exploring Prototype-Anchor Contrast for Semantic Segmentation [`paper`](https://doi.org/10.1109/tcsvt.2024.3370570) `TCSVT'24`
- FREST: Feature RESToration for Semantic Segmentation under Multiple Adverse Conditions [`paper`](https://doi.org/10.1007/978-3-031-73397-0_1) [`arxiv`](https://arxiv.org/abs/2407.13437) `ECCV'24`
- Generalized Source-Free Domain-adaptive Segmentation via Reliable Knowledge Propagation [`paper`](https://doi.org/10.1145/3664647.3680567) `ACM MM'24`
- Online Continual Domain Adaptation for Semantic Image Segmentation Using Internal Representations [`arxiv`](https://arxiv.org/abs/2401.01035) `arXiv'24`
- PIG: Prompt Images Guidance for Night-Time Scene Parsing [`paper`](https://doi.org/10.1109/tip.2024.3415963) [`arxiv`](https://arxiv.org/abs/2406.10531) [`code`](https://github.com/qiurui4shu/PIG) `TIP'24` [![Stars](https://img.shields.io/github/stars/qiurui4shu/PIG?style=social)](https://github.com/qiurui4shu/PIG)
- SAM-guided contrast based self-training for source-free cross-domain semantic segmentation [`paper`](https://doi.org/10.1007/s00530-024-01426-5) `Multimedia Systems'24`
- Self-Mining the Confident Prototypes for Source-Free Unsupervised Domain Adaptation in Image Segmentation [`paper`](https://doi.org/10.1109/tmm.2024.3370678) `TMM'24`
- Semantics, Distortion, and Style Matter: Towards Source-free UDA for Panoramic Segmentation [`paper`](https://doi.org/10.1109/cvpr52733.2024.02634) [`arxiv`](https://arxiv.org/abs/2403.12505) [`code`](https://github.com/zhengxujosh/360SFUDA) `CVPR'24` [![Stars](https://img.shields.io/github/stars/zhengxujosh/360SFUDA?style=social)](https://github.com/zhengxujosh/360SFUDA)
- SFDA for RGB-D Semantic Segmentation with Vision Transformers [`paper`](https://arxiv.org/abs/2305.14269) `arXiv'24`
- Source-free domain adaptation for semantic image segmentation using internal representations [`paper`](https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2024.1359317/full) `Frontiers in Big Data'24`
- Stable Neighbor Denoising for Source-free Domain Adaptive Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhao_Stable_Neighbor_Denoising_for_Source-free_Domain_Adaptive_Segmentation_CVPR_2024_paper.pdf) [`arxiv`](https://arxiv.org/abs/2406.06813) [`code`](https://github.com/DZhaoXd/SND) `CVPR'24` [![Stars](https://img.shields.io/github/stars/DZhaoXd/SND?style=social)](https://github.com/DZhaoXd/SND)

#### 2023

- Bootstrap The Original Latent: Learning a Private Model from a Black-box Model [`arxiv`](https://arxiv.org/abs/2303.03709) `arXiv'23`
- Cal-SFDA: Source-Free Domain-adaptive Semantic Segmentation with Differentiable Expected Calibration Error [`paper`](https://doi.org/10.1145/3581783.3611808) [`arxiv`](https://arxiv.org/abs/2308.03003) [`code`](https://github.com/Jo-wang/Cal-SFDA) `ACM MM'23` [![Stars](https://img.shields.io/github/stars/Jo-wang/Cal-SFDA?style=social)](https://github.com/Jo-wang/Cal-SFDA)
- Contrastive Model Adaptation for Cross-Condition Robustness in Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2303.05194) [`code`](https://github.com/brdav/cma) `ICCV'23` [![Stars](https://img.shields.io/github/stars/brdav/cma?style=social)](https://github.com/brdav/cma)
- Cross-Domain Transfer Learning with CoRTe: Consistent and Reliable Transfer from Black-Box to Lightweight Segmentation Model [`paper`](https://openaccess.thecvf.com/content/ICCV2023W/RCV/html/Cuttano_Cross-Domain_Transfer_Learning_with_CoRTe_Consistent_and_Reliable_Transfer_from_ICCVW_2023_paper.html) `ICCV Workshops'23`
- CrossMatch: Source-Free Domain Adaptive Semantic Segmentation via Cross-Modal Consistency Training [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Yin_CrossMatch_Source-Free_Domain_Adaptive_Semantic_Segmentation_via_Cross-Modal_Consistency_Training_ICCV_2023_paper.html) `ICCV'23`
- Generating Reliable Pixel-Level Labels for Source Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2307.00893) `arXiv'23`
- Improving the Generalization of Segmentation Foundation Model under Distribution Shift via Weakly Supervised Adaptation [`arxiv`](https://arxiv.org/abs/2312.03502) [`code`](https://github.com/Zhang-Haojie/WeSAM) `arXiv'23` [![Stars](https://img.shields.io/github/stars/Zhang-Haojie/WeSAM?style=social)](https://github.com/Zhang-Haojie/WeSAM)
- Iterative Loop Method Combining Active and Semi-Supervised Learning for Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2301.13361) [`code`](https://github.com/licongguan/STAL) `arXiv'23` [![Stars](https://img.shields.io/github/stars/licongguan/STAL?style=social)](https://github.com/licongguan/STAL)
- Label Calibration for Semantic Segmentation Under Domain Shift [`arxiv`](https://arxiv.org/abs/2307.10842) `ICLR Workshops'23`
- Prompting Diffusion Representations for Cross-Domain Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2307.02138) `arXiv'23`
- Spatio-Temporal Pixel-Level Contrastive Learning-based Source-Free Domain Adaptation for Video Semantic Segmentation [`paper`](https://doi.org/10.1109/cvpr52729.2023.01015) [`arxiv`](https://arxiv.org/abs/2303.14361) `CVPR'23`
- Towards Better Stability and Adaptability: Improve Online Self-Training for Model Adaptation in Semantic Segmentation [`paper`](https://doi.org/10.1109/cvpr52729.2023.01129) `CVPR'23`
- Uncertainty-Aware Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1109/tip.2023.3295929) `TIP'23`
- Unsupervised Continual Semantic Adaptation Through Neural Rendering [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Liu_Unsupervised_Continual_Semantic_Adaptation_Through_Neural_Rendering_CVPR_2023_paper.html) `CVPR'23`
- When Masked Image Modeling Meets Source-free Unsupervised Domain Adaptation: Dual-Level Masked Network for Semantic Segmentation [`paper`](https://doi.org/10.1145/3581783.3612521) `ACM MM'23`
- When Visual Prompt Tuning Meets Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.52202/075280-0293) `NeurIPS'23`

#### 2022

- Improving Model Adaptation for Semantic Segmentation by Learning Model-Invariant Features with Multiple Source-Domain Models [`paper`](https://doi.org/10.1109/icip46576.2022.9897487) `ICIP'22`
- Multi-Level Consistency Learning for Source-Free Model Adaptation [`paper`](https://doi.org/10.1109/lra.2022.3216997) `IEEE Robotics and Automation Letters'22`
- Online Domain Adaptation for Semantic Segmentation in Ever-Changing Conditions [`paper`](https://doi.org/10.1007/978-3-031-19830-4_8) [`code`](https://github.com/theo2021/OnDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/theo2021/OnDA?style=social)](https://github.com/theo2021/OnDA)
- Revealing Task-Relevant Model Memorization for Source-Protected Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tifs.2022.3149397) `TIFS'22`
- Self-training via Metric Learning for Source-Free Domain Adaptation of Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2212.04227) `arXiv'22`
- SimT: Handling Open-Set Noise for Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Guo_SimT_Handling_Open-Set_Noise_for_Domain_Adaptive_Semantic_Segmentation_CVPR_2022_paper.html) [`code`](https://github.com/CUHK-AIM-Group/SimT) `CVPR'22` [![Stars](https://img.shields.io/github/stars/CUHK-AIM-Group/SimT?style=social)](https://github.com/CUHK-AIM-Group/SimT)
- Source Free Domain Adaptation for Semantic Segmentation via Distribution Transfer and Adaptive Class-Balanced Self-Training [`paper`](https://doi.org/10.1109/icme52920.2022.9859581) `ICME'22`
- Source-Free Open Compound Domain Adaptation in Semantic Segmentation [`paper`](https://doi.org/10.1109/tcsvt.2022.3179021) [`code`](https://github.com/HeliosZhao/SFOCDA) `TCSVT'22` [![Stars](https://img.shields.io/github/stars/HeliosZhao/SFOCDA?style=social)](https://github.com/HeliosZhao/SFOCDA)
- Towards Fewer Annotations: Active Learning via Region Impurity and Prediction Uncertainty for Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Xie_Towards_Fewer_Annotations_Active_Learning_via_Region_Impurity_and_Prediction_CVPR_2022_paper.html) [`code`](https://github.com/BIT-DA/RIPU) `CVPR'22` [![Stars](https://img.shields.io/github/stars/BIT-DA/RIPU?style=social)](https://github.com/BIT-DA/RIPU)
- Union-Set Multi-source Model Adaptation for Semantic Segmentation [`paper`](https://doi.org/10.1007/978-3-031-19818-2_33) [`code`](https://github.com/lzy7976/union-set-model-adaptation) `ECCV'22` [![Stars](https://img.shields.io/github/stars/lzy7976/union-set-model-adaptation?style=social)](https://github.com/lzy7976/union-set-model-adaptation)
- Unsupervised BatchNorm Adaptation (UBNA): A Domain Adaptation Method for Semantic Segmentation Without Using Source Domain Representations [`paper`](https://openaccess.thecvf.com/content/WACV2022W/DNOW/html/Klingner_Unsupervised_BatchNorm_Adaptation_UBNA_A_Domain_Adaptation_Method_for_Semantic_WACVW_2022_paper.html) [`code`](https://github.com/ifnspaml/UBNA) `WACV Workshops'22` [![Stars](https://img.shields.io/github/stars/ifnspaml/UBNA?style=social)](https://github.com/ifnspaml/UBNA)

#### 2021

- AUGCO: Augmentation Consistency-guided Self-training for Source-free Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2107.10140) `arXiv'21`
- Domain Adaptive Semantic Segmentation without Source Data [`paper`](https://doi.org/10.1145/3474085.3475482) [`arxiv`](https://arxiv.org/abs/2110.06484) [`code`](https://github.com/fumyou13/LDBE) `ACM MM'21` [![Stars](https://img.shields.io/github/stars/fumyou13/LDBE?style=social)](https://github.com/fumyou13/LDBE)
- Exploiting Negative Learning for Implicit Pseudo Label Rectification in Source-Free Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2106.12123) `arXiv'21`
- Generalize Then Adapt: Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Kundu_Generalize_Then_Adapt_Source-Free_Domain_Adaptive_Semantic_Segmentation_ICCV_2021_paper.html) `ICCV'21`
- Source Data-free Unsupervised Domain Adaptation for Semantic Segmentation [`paper`](https://doi.org/10.1145/3474085.3475384) `ACM MM'21`
- Source-Free Domain Adaptation for Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Liu_Source-Free_Domain_Adaptation_for_Semantic_Segmentation_CVPR_2021_paper.html) `CVPR'21`
- Uncertainty Reduction for Model Adaptation in Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/S_Uncertainty_Reduction_for_Model_Adaptation_in_Semantic_Segmentation_CVPR_2021_paper.html?ref=https://githubhelp.com) [`code`](https://github.com/idiap/model-uncertainty-for-adaptation) `CVPR'21` [![Stars](https://img.shields.io/github/stars/idiap/model-uncertainty-for-adaptation?style=social)](https://github.com/idiap/model-uncertainty-for-adaptation)
- Unsupervised Adaptation of Semantic Segmentation Models without Source Data [`arxiv`](https://arxiv.org/abs/2112.02359) `arXiv'21`
- Unsupervised Model Adaptation for Continual Semantic Segmentation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/16362) [`code`](https://github.com/serbanstan/mas3-continual) `AAAI'21` [![Stars](https://img.shields.io/github/stars/serbanstan/mas3-continual?style=social)](https://github.com/serbanstan/mas3-continual)

### Remote Sensing

#### 2026

- Prototype-Based Pseudo-Label Denoising for Source-Free Domain Adaptation in Remote Sensing Semantic Segmentation [`paper`](https://doi.org/10.1109/icassp55912.2026.11464091) [`arxiv`](https://arxiv.org/abs/2509.16942) `ICASSP'26`
- Source-Free Domain Adaptive Semantic Segmentation of Remote Sensing Images with Diffusion-Guided Label Enrichment [`paper`](https://doi.org/10.1109/jstars.2026.3693002) [`arxiv`](https://arxiv.org/abs/2509.18502) `JSTARS'26`
- VFM-Guided Semi-Supervised Detection Transformer under Source-Free Constraints for Remote Sensing Object Detection [`paper`](https://doi.org/10.1109/jstars.2026.3689075) [`arxiv`](https://arxiv.org/abs/2508.11167) `JSTARS'26`

#### 2025

- Machine Unlearning for Source-Free Unsupervised Partial-Domain Adaptation in Remote Sensing [`paper`](https://doi.org/10.1109/TGRS.2025.3637240) `TGRS'25`
- Multi-level domain perturbation for source-free object detection in remote sensing images [`paper`](https://doi.org/10.1080/10095020.2024.2378920) `Geo-spatial Information Science'25`
- Ship Detection in SAR Images via Source-Free Domain Adaptation From Optical Image Domain [`paper`](https://doi.org/10.1109/lgrs.2025.3542495) `GRSL'25`
- Source-Free Cross-Domain Scene Classification of Remote Sensing Images via Statistics Matching and Noise Adaptation [`paper`](https://doi.org/10.1109/TGRS.2025.3590697) `TGRS'25`
- Source-Free Domain Adaptation for Remote Sensing Object Detection Using Low-Confidence Pseudolabels [`paper`](https://doi.org/10.1109/LGRS.2025.3557816) `GRSL'25`

#### 2024

- A source-free unsupervised domain adaptation method for cross-regional and cross-time crop mapping from satellite image time series [`paper`](https://doi.org/10.1016/j.rse.2024.114385) [`code`](https://github.com/Sina-Mohammadi/SFUDA-CropMapping) `Remote Sensing of Environment'24` [![Stars](https://img.shields.io/github/stars/Sina-Mohammadi/SFUDA-CropMapping?style=social)](https://github.com/Sina-Mohammadi/SFUDA-CropMapping)
- Attention Prompt-Driven Source-Free Adaptation for Remote Sensing Images Semantic Segmentation [`paper`](https://doi.org/10.1109/lgrs.2024.3422805) `GRSL'24`
- CLIP-Guided Source-Free Object Detection in Aerial Images [`paper`](https://doi.org/10.1109/igarss53475.2024.10642376) [`arxiv`](https://arxiv.org/abs/2401.05168) `IGARSS'24`
- SFDA-CD: A Source-Free Unsupervised Domain Adaptation for VHR Image Change Detection [`paper`](https://doi.org/10.3390/rs16071274) `Remote Sensing'24`
- Source-free Domain Adaptive Object Detection in Remote Sensing Images [`arxiv`](https://arxiv.org/abs/2401.17916) `arXiv'24`
- Taking it further: leveraging pseudo labels for field delineation across label-scarce smallholder regions [`paper`](https://doi.org/10.1016/j.jag.2024.104149) [`arxiv`](https://arxiv.org/abs/2312.08384) `International Journal of Applied Earth Observation and Geoinformation'24`

#### 2023

- MViT-PCD: A Lightweight ViT-Based Network for Martian Surface Topographic Change Detection [`paper`](https://doi.org/10.1109/lgrs.2023.3234645) `GRSL'23`
- Open-Set Black-Box Domain Adaptation for Remote Sensing Image Scene Classification [`paper`](https://doi.org/10.1109/lgrs.2023.3303084) `GRSL'23`
- Universal Domain Adaptation for Remote Sensing Image Scene Classification [`paper`](https://doi.org/10.1109/tgrs.2023.3235988) [`arxiv`](https://arxiv.org/abs/2301.11387) [`code`](https://github.com/zhu-xlab/UniDA) `TGRS'23` [![Stars](https://img.shields.io/github/stars/zhu-xlab/UniDA?style=social)](https://github.com/zhu-xlab/UniDA)

#### 2022

- Source-Free Domain Adaptation for Cross-Scene Hyperspectral Image Classification [`paper`](https://doi.org/10.1109/igarss46834.2022.9883053) `IGARSS'22`

### Landmine Detection

#### 2026

- SULAND v2: A Refined RGB Dataset and Deep Learning Object Detection Benchmark for UAV/UGV-Based SUrface LANDmine Detection Under Domain Shift [`arxiv`](https://arxiv.org/abs/2607.28996) [`dataset`](https://huggingface.co/datasets/SagarLekhak/SULAND_v2_RGB_Surface_Landmine_Dataset) [`code`](https://github.com/PrasannaPulakurthi/SULAND_v2) `arXiv'26` [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/SULAND_v2?style=social)](https://github.com/PrasannaPulakurthi/SULAND_v2)

### 3D / Point Cloud

#### 2026

- Crossing Modalities, Closing Domains: Source-Free Indoor 3D Object Detection from Synthetic to Real Adaptation [`paper`](https://doi.org/10.1145/3767308.3836248) `ACM MM'26`
- GOOD: Geometry-guided Out-of-Distribution Modeling for Open-set Test-time Adaptation in Point Cloud Semantic Segmentation [`paper`](https://iclr.cc/virtual/2026/poster/10010350) `ICLR'26`
- Source-Free Domain Adaptation for Geospatial Point Cloud Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2601.08375) `arXiv'26`
- Source-Free Domain Adaptation for LiDAR Point Cloud Semantic Segmentation via Spatially Aware Prototype Learning [`paper`](https://doi.org/10.1109/tip.2026.3729463) `TIP'26`

#### 2025

- 3D Test-time Adaptation via Graph Spectral Driven Point Shift [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Wei_3D_Test-time_Adaptation_via_Graph_Spectral_Driven_Point_Shift_ICCV_2025_paper.html) `ICCV'25`
- CodeMerge: Codebook-Guided Model Merging for Robust Test-Time Adaptation in Autonomous Driving [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/463a91da3c832bd28912cd0d1b8d9974-Abstract-Conference.html) [`code`](https://github.com/UQHTy/CodeMerge) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/UQHTy/CodeMerge?style=social)](https://github.com/UQHTy/CodeMerge)
- D^3CTTA: Domain-Dependent Decorrelation for Continual Test-Time Adaption of 3D LiDAR Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_D3CTTA_Domain-Dependent_Decorrelation_for_Continual_Test-Time_Adaption_of_3D_LiDAR_CVPR_2025_paper.html) [`code`](https://github.com/ZhaoJichun1/D3CTTA) `CVPR'25` [![Stars](https://img.shields.io/github/stars/ZhaoJichun1/D3CTTA?style=social)](https://github.com/ZhaoJichun1/D3CTTA)
- DSPF: Dual-Stage Preservation and Fusion for Source-Free Domain Adaptive Point Cloud Completion [`paper`](https://doi.org/10.1145/3746027.3755493) `ACM MM'25`
- MOS: Model Synergy for Test-Time Adaptation on LiDAR-Based 3D Object Detection [`paper`](https://iclr.cc/virtual/2025/poster/29272) [`code`](https://github.com/zhuoxiao-chen/MOS) `ICLR'25` [![Stars](https://img.shields.io/github/stars/zhuoxiao-chen/MOS?style=social)](https://github.com/zhuoxiao-chen/MOS)
- Omni-Query Active Learning for Source-Free Domain Adaptive Cross-Modality 3D Semantic Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i8.32941) `AAAI'25`
- Point-Cache: Test-time Dynamic and Hierarchical Cache for Robust and Generalizable Point Cloud Analysis [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_Point-Cache_Test-time_Dynamic_and_Hierarchical_Cache_for_Robust_and_Generalizable_CVPR_2025_paper.html) [`dataset`](https://huggingface.co/datasets/auniquesun/Point-Cache) [`code`](https://github.com/auniquesun/Point-Cache) `CVPR'25` [![Stars](https://img.shields.io/github/stars/auniquesun/Point-Cache?style=social)](https://github.com/auniquesun/Point-Cache)
- PointSFDA: Source-free Domain Adaptation for Point Cloud Completion [`arxiv`](https://arxiv.org/abs/2503.15144) [`code`](https://github.com/Starak-x/PointSFDA) `arXiv'25` [![Stars](https://img.shields.io/github/stars/Starak-x/PointSFDA?style=social)](https://github.com/Starak-x/PointSFDA)

#### 2024

- Attentive Prototypes for Source-free Unsupervised Domain Adaptive 3D Object Detection [`paper`](https://doi.org/10.1109/wacv57701.2024.00304) [`arxiv`](https://arxiv.org/abs/2111.15656) [`code`](https://github.com/deeptibhegde/AttentivePrototypeSFUDA) `WACV'24` [![Stars](https://img.shields.io/github/stars/deeptibhegde/AttentivePrototypeSFUDA?style=social)](https://github.com/deeptibhegde/AttentivePrototypeSFUDA)
- GeoAdapt: Self-Supervised Test-Time Adaptation in LiDAR Place Recognition Using Geometric Priors [`paper`](https://doi.org/10.1109/lra.2023.3337698) [`arxiv`](https://arxiv.org/abs/2308.04638) `IEEE Robotics and Automation Letters'24`
- Source-Free Domain Adaptation for Point Cloud Semantic Segmentation [`paper`](https://doi.org/10.1109/icme57554.2024.10687489) `ICME'24`
- Train Till You Drop: Towards Stable and Robust Source-free Unsupervised 3D Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-72661-3_1) [`arxiv`](https://arxiv.org/abs/2409.04409) [`code`](https://github.com/valeoai/TTYD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/valeoai/TTYD?style=social)](https://github.com/valeoai/TTYD)

#### 2023

- LiDAR-UDA: Self-ensembling Through Time for Unsupervised LiDAR Domain Adaptation [`paper`](https://doi.org/10.1109/iccv51070.2023.01812) [`arxiv`](https://arxiv.org/abs/2309.13523) [`code`](https://github.com/JHLee0513/LiDARUDA) `ICCV'23` [![Stars](https://img.shields.io/github/stars/JHLee0513/LiDARUDA?style=social)](https://github.com/JHLee0513/LiDARUDA)
- Source-free Unsupervised Domain Adaptation for 3D Object Detection in Adverse Weather [`paper`](https://doi.org/10.1109/icra48891.2023.10161341) [`code`](https://github.com/deeptibhegde/UncertaintyAwareMeanTeacher) `ICRA'23` [![Stars](https://img.shields.io/github/stars/deeptibhegde/UncertaintyAwareMeanTeacher?style=social)](https://github.com/deeptibhegde/UncertaintyAwareMeanTeacher)

#### 2022

- Exploiting Playbacks in Unsupervised Domain Adaptation for 3D Object Detection in Self-Driving Cars [`paper`](https://doi.org/10.1109/icra46639.2022.9811722) `ICRA'22`
- GIPSO: Geometrically Informed Propagation for Online Adaptation in 3D LiDAR Segmentation [`paper`](https://doi.org/10.1007/978-3-031-19827-4_33) [`code`](https://github.com/saltoricristiano/gipso-sfouda) `ECCV'22` [![Stars](https://img.shields.io/github/stars/saltoricristiano/gipso-sfouda?style=social)](https://github.com/saltoricristiano/gipso-sfouda)

#### 2021

- ST3D: Self-Training for Unsupervised Domain Adaptation on 3D Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Yang_ST3D_Self-Training_for_Unsupervised_Domain_Adaptation_on_3D_Object_Detection_CVPR_2021_paper.html) [`code`](https://github.com/CVMI-Lab/ST3D) `CVPR'21` [![Stars](https://img.shields.io/github/stars/CVMI-Lab/ST3D?style=social)](https://github.com/CVMI-Lab/ST3D)

#### 2020

- SF-UDA$^{3D}$: Source-Free Unsupervised Domain Adaptation for LiDAR-Based 3D Object Detection [`paper`](https://doi.org/10.1109/3dv50981.2020.00087) [`arxiv`](https://arxiv.org/abs/2010.08243) [`code`](https://github.com/saltoricristiano/SF-UDA-3DV) `3DV'20` [![Stars](https://img.shields.io/github/stars/saltoricristiano/SF-UDA-3DV?style=social)](https://github.com/saltoricristiano/SF-UDA-3DV)

### Medical Imaging

#### 2026

- Active Source-Free Domain Adaptation in Open-Set Medical Image Segmentation via Decomposed Uncertainty and Prototype Discrepancy [`paper`](https://doi.org/10.1007/978-3-032-38072-2_1) `MICCAI'26`
- Adapting Without Access: Black-Box Bayesian Adaptation for Trustworthy Cross-Center Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38079-1_1) `MICCAI'26`
- Aligning What You Separate: Denoised Patch Mixing for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1109/icassp55912.2026.11463987) [`arxiv`](https://arxiv.org/abs/2510.25227) `ICASSP'26`
- Anatomy-Texture Aware Safe Gradient Guidance for Source-Free Domain Adaptive Echocardiography Video Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_4) `MICCAI'26`
- BrainRiem: Riemannian Prototype Learning for Source-Free Cross-Site Brain Network Diagnosis [`paper`](https://eccv.ecva.net/virtual/2026/poster/5246) [`arxiv`](https://arxiv.org/abs/2606.29200) `ECCV'26`
- Consistency-Guided Uncertainty Estimation for Source-Free Medical Image Segmentation [`paper`](https://doi.org/10.1109/tip.2026.3732294) `TIP'26`
- Cross-Domain Distribution Alignment for Segmentation of Private Unannotated 3D Medical Images [`paper`](https://doi.org/10.1145/3822597) [`arxiv`](https://arxiv.org/abs/2410.09210) `ACM Transactions on Computing for Healthcare'26`
- DiffuSAM: Diffusion-Based Prompt-Free SAM2 for Few-Shot and Source-Free Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2604.24719) `arXiv'26`
- Federated Spatial Prior-Based Source-Free Domain Adaptation for White Matter Hyperintensities Segmentation [`paper`](https://doi.org/10.1109/JBHI.2025.3612029) `JBHI'26`
- Forgetting-Resistant and Lesion-Aware Source-Free Domain Adaptive Fundus Image Analysis with Vision-Language Model [`arxiv`](https://arxiv.org/abs/2602.19471) `arXiv'26`
- Geometric Correspondence Constrained Pseudo-Label Alignment for Source-Free Domain Adaptive Fundus Image Segmentation [`paper`](https://doi.org/10.1609/aaai.v40i6.42502) `AAAI'26`
- Memory-Supported Synergistic Adaptation for Training-Free Test-Time Medical Image Segmentation [`paper`](https://eccv.ecva.net/virtual/2026/poster/3417) [`arxiv`](https://arxiv.org/abs/2607.17693) [`code`](https://github.com/LinGrayy/MSSA-code) `ECCV'26` [![Stars](https://img.shields.io/github/stars/LinGrayy/MSSA-code?style=social)](https://github.com/LinGrayy/MSSA-code)
- PARDA: A Perceive-Act-Reflect-Distill Agent for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tmi.2026.3744091) `TMI'26`
- Protocol-Manifold Coverage Learning (PMCL): Source-Free Active Adaptation for Multi-center Nasopharyngeal Carcinoma MRI Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_43) [`code`](https://github.com/seatrees104/PMCL2026) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/seatrees104/PMCL2026?style=social)](https://github.com/seatrees104/PMCL2026)
- Source-Free Active Domain Adaptation via Influential-Points-Guided Progressive Teacher for Medical Image Segmentation [`paper`](https://doi.org/10.1109/TMI.2025.3619837) `TMI'26`
- Source-Free Domain Adaptation for Medical Image Segmentation Via LLM-Agent Collaboration [`paper`](https://doi.org/10.1007/978-3-032-38072-2_50) [`code`](https://github.com/TianyuZhang-hdu/RaMA) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/TianyuZhang-hdu/RaMA?style=social)](https://github.com/TianyuZhang-hdu/RaMA)
- SPEGC: Continual Test-Time Adaptation via Semantic-Prompt-Enhanced Graph Clustering for Medical Image Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Du_SPEGC_Continual_Test-Time_Adaptation_via_Semantic-Prompt-Enhanced_Graph_Clustering_for_Medical_CVPR_2026_paper.html) [`code`](https://github.com/Jwei-Z/SPEGC-for-MIS) `CVPR'26` [![Stars](https://img.shields.io/github/stars/Jwei-Z/SPEGC-for-MIS?style=social)](https://github.com/Jwei-Z/SPEGC-for-MIS)
- Tri-KA: Tri-level Knowledge Anchoring Test-Time Adaptation for Source-Free Cross-Site MRI Rectal Cancer Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_56) [`code`](https://github.com/WayneBo98/Tri-KA) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/WayneBo98/Tri-KA?style=social)](https://github.com/WayneBo98/Tri-KA)
- Unified and Semantically Grounded Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1109/tmi.2026.3672802) [`arxiv`](https://arxiv.org/abs/2508.08660) [`code`](https://github.com/wxdrizzle/remind) `TMI'26` [![Stars](https://img.shields.io/github/stars/wxdrizzle/remind?style=social)](https://github.com/wxdrizzle/remind)
- Unsupervised Source-Free Ranking of Biomedical Segmentation Models Under Distribution Shift [`paper`](https://doi.org/10.1007/978-3-032-36839-3_23) [`arxiv`](https://arxiv.org/abs/2503.00450) `ECCV'26`
- Versatile Source-Free Active Domain Adaptation for multi-center and multi-rater medical image segmentation [`paper`](https://doi.org/10.1016/j.inffus.2025.103586) `Information Fusion'26`
- Zero-LEAD: Source-Free Universal Domain Adaptation for Abdominal Multi-Organ Segmentation [`paper`](https://openaccess.thecvf.com/content/WACV2026/html/El-Sayed_Zero-LEAD_Source-Free_Universal_Domain_Adaptation_for_Abdominal_Multi-Organ_Segmentation_WACV_2026_paper.html) `WACV'26`

#### 2025

- Active Source-Free Cross-Domain and Cross-Modality Adaptation for Volumetric Medical Image Segmentation by Image Sensitivity and Organ Heterogeneity Sampling [`paper`](https://doi.org/10.1007/978-3-032-04978-0_1) `MICCAI'25`
- AIF-SFDA: Autonomous Information Filter-driven Source-Free Domain Adaptation for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2501.03074) [`code`](https://github.com/JingHuaMan/AIF-SFDA) `AAAI'25` [![Stars](https://img.shields.io/github/stars/JingHuaMan/AIF-SFDA?style=social)](https://github.com/JingHuaMan/AIF-SFDA)
- C$$^2$$MAL: cascaded network-guided class-balanced multi-prototype auxiliary learning for source-free domain adaptive medical image segmentation [`paper`](https://doi.org/10.1007/s11517-025-03287-0) `Medical & Biological Engineering & Computing'25`
- Continual source-free active domain adaptation for nasopharyngeal carcinoma tumor segmentation across multiple hospitals [`paper`](https://doi.org/10.1016/j.neunet.2025.107869) `Neural Networks'25`
- Cross-center Model Adaptive Tooth segmentation [`paper`](https://doi.org/10.1016/j.media.2024.103443) `MIA'25`
- D2SA: Dual-Stage Distribution and Slice Adaptation for Efficient Test-Time Adaptation in MRI Reconstruction [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a41a0bb8185ddb8cf37c29ef9c83e5ac-Abstract-Conference.html) [`code`](https://github.com/uceclz0/D2SA-MRI-Recon) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/uceclz0/D2SA-MRI-Recon?style=social)](https://github.com/uceclz0/D2SA-MRI-Recon)
- DDFP: Data-dependent Frequency Prompt for Source Free Domain Adaptation of Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2505.09927) `arXiv'25`
- DiT-SFDA: A source-free domain adaptation method for intelligent diagnosis of cardiovascular diseases with limited heart sound samples [`paper`](https://doi.org/10.1016/j.eswa.2025.128118) `Expert Systems with Applications'25`
- Domain Adaptive Diabetic Retinopathy Grading with Model Absence and Flowing Data [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Su_Domain_Adaptive_Diabetic_Retinopathy_Grading_with_Model_Absence_and_Flowing_CVPR_2025_paper.html) [`code`](https://github.com/tntek/GUES) `CVPR'25` [![Stars](https://img.shields.io/github/stars/tntek/GUES?style=social)](https://github.com/tntek/GUES)
- Dual Knowledge-Aware Guidance for Source-Free Domain Adaptive Fundus Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04978-0_18) `MICCAI'25`
- Enhancing source-free domain adaptation in Medical Image Segmentation via regulated model self-training [`paper`](https://doi.org/10.1016/j.media.2025.103543) `MIA'25`
- Gradient Alignment Improves Test-Time Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i3.32244) [`code`](https://github.com/Chen-Ziyang/GraTa) `AAAI'25` [![Stars](https://img.shields.io/github/stars/Chen-Ziyang/GraTa?style=social)](https://github.com/Chen-Ziyang/GraTa)
- GrInAdapt: Source-Free Multi-target Domain Adaptation for Retinal Vessel Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04971-1_21) [`arxiv`](https://arxiv.org/abs/2503.05991) `MICCAI'25`
- HEAL: Learning-Free Source Free Unsupervised Domain Adaptation for Cross-Modality Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2511.17958) `BMVC'25`
- HyDA: Hypernetworks for Test Time Domain Adaptation in Medical Imaging Analysis [`paper`](https://doi.org/10.1007/978-3-032-04971-1_24) [`code`](https://github.com/doronser/hyda) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/doronser/hyda?style=social)](https://github.com/doronser/hyda)
- IPLC+: SAM-Guided Iterative Pseudo Label Correction for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1109/jbhi.2025.3613497) [`code`](https://github.com/HiLab-git/IPLC) `JBHI'25` [![Stars](https://img.shields.io/github/stars/HiLab-git/IPLC?style=social)](https://github.com/HiLab-git/IPLC)
- Leveraging Anatomical Consistency for Multi-Object Detection in Ultrasound Images via Source-free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v39i6.32700) [`code`](https://github.com/xmed-lab/AATS) `AAAI'25` [![Stars](https://img.shields.io/github/stars/xmed-lab/AATS?style=social)](https://github.com/xmed-lab/AATS)
- Leveraging Diffusion Models for Continual Test-Time Adaptation in Fundus Image Classification [`paper`](https://doi.org/10.1007/978-3-032-04971-1_32) [`code`](https://github.com/mingsiliu557/DiffCTA) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/mingsiliu557/DiffCTA?style=social)](https://github.com/mingsiliu557/DiffCTA)
- Leveraging Segment Anything Model for Source-Free Domain Adaptation via Dual Feature Guided Auto-Prompting [`arxiv`](https://arxiv.org/abs/2505.08527) `TMI'25`
- Migration of Deep Learning Models Across Ultrasound Scanners [`paper`](https://doi.org/10.1109/tbme.2025.3564567) `IEEE Transactions on Biomedical Engineering'25`
- Multicentric prototype and pseudo-labeling based source-free domain adaptation for Alzheimer’s disease classification [`paper`](https://doi.org/10.1016/j.bspc.2024.107483) `Biomedical Signal Processing and Control'25`
- Progressive pseudo-labels enhancement for source-free domain adaptation medical image segmentation [`paper`](https://doi.org/10.1016/j.bspc.2025.108053) [`code`](https://github.com/ggllllll/ESFDA) `Biomedical Signal Processing and Control'25` [![Stars](https://img.shields.io/github/stars/ggllllll/ESFDA?style=social)](https://github.com/ggllllll/ESFDA)
- Progressive Test Time Energy Adaptation for Medical Image Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_Progressive_Test_Time_Energy_Adaptation_for_Medical_Image_Segmentation_ICCV_2025_paper.html) `ICCV'25`
- ProSFDA: Source-free Domain Adaptation Using Prompt Learning for Medical Image Segmentation [`paper`](https://doi.org/10.1016/j.patcog.2025.112290) [`code`](https://github.com/ShishuaiHu/ProSFDA) `Pattern Recognition'25` [![Stars](https://img.shields.io/github/stars/ShishuaiHu/ProSFDA?style=social)](https://github.com/ShishuaiHu/ProSFDA)
- RIOG: Rectify-to-Match Gradient for Source-Free Domain Adaptive Medical Image Segmentation [`paper`](https://doi.org/10.1109/jsen.2025.3563683) [`code`](https://github.com/dogeONE-bit/RIOG) `IEEE Sensors Journal'25` [![Stars](https://img.shields.io/github/stars/dogeONE-bit/RIOG?style=social)](https://github.com/dogeONE-bit/RIOG)
- Robust Source-Free Domain Adaptation for Medical Image Segmentation based on Curriculum Learning [`arxiv`](https://arxiv.org/abs/2510.08393) `arXiv'25`
- Sequence-Independent Continual Test-Time Adaptation with Mixture of Incremental Experts for Cross-Domain Segmentation [`paper`](https://doi.org/10.1007/978-3-032-05325-1_48) [`code`](https://github.com/dyxu-cuhkcse/MoIE) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/dyxu-cuhkcse/MoIE?style=social)](https://github.com/dyxu-cuhkcse/MoIE)
- Single Image Test-Time Adaptation via Multi-View Co-Training [`paper`](https://doi.org/10.1007/978-3-032-04978-0_59) [`code`](https://github.com/smriti-joshi/muvi) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/smriti-joshi/muvi?style=social)](https://github.com/smriti-joshi/muvi)
- Source Free Domain Adaptation with Pseudo-Labeling Quality Assessed by Sam in Fundus Image Segmentation [`paper`](https://doi.org/10.1109/isbi60581.2025.10981183) `ISBI'25`
- Source-Free Active Domain Adaptation for Efficient Medical Video Polyp Segmentation [`paper`](https://doi.org/10.1007/978-3-032-05127-1_48) `MICCAI'25`
- Source-Free Collaborative Domain Adaptation via Multi-Perspective Feature Enrichment for Functional MRI Analysis [`paper`](https://doi.org/10.1016/j.patcog.2024.110912) [`arxiv`](https://arxiv.org/abs/2308.12495) `Pattern Recognition'25`
- Source-Free Domain Adaptation for Cross-Modality Cardiac Image Segmentation with Contrastive Class Relationship Consistency [`paper`](https://doi.org/10.1007/978-3-032-04971-1_54) `MICCAI'25`
- Source-free domain adaptation framework based on confidence constrained mean teacher for fundus image segmentation [`paper`](https://doi.org/10.1016/j.neucom.2024.129262) `Neurocomputing'25`
- SRPL-SFDA: SAM-Guided Reliable Pseudo-Labels for Source-Free Domain Adaptation in Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2506.09403) `Neurocomputing'25`
- Strict source-free domain adaptation with simple assumptions for cardiac segmentation [`paper`](https://doi.org/10.1117/12.3057249) `IWAIT'25`
- TEGDA: Test-Time Evaluation-Guided Dynamic Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04978-0_60) [`code`](https://github.com/HiLab-git/TEGDA) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/HiLab-git/TEGDA?style=social)](https://github.com/HiLab-git/TEGDA)
- Test-time Adaptation for Foundation Medical Segmentation Model Without Parametric Updates [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_Test-time_Adaptation_for_Foundation_Medical_Segmentation_Model_Without_Parametric_Updates_ICCV_2025_paper.html) `ICCV'25`
- TopoTTA: Topology-Enhanced Test-Time Adaptation for Tubular Structure Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_TopoTTA_Topology-Enhanced_Test-Time_Adaptation_for_Tubular_Structure_Segmentation_ICCV_2025_paper.html) `ICCV'25`
- VP-SFDA: Visual Prompt Source-Free Domain Adaptation for Cross-Modal Medical Image Segmentation [`paper`](https://spj.science.org/doi/10.34133/hds.0143) `Health Data Science'25`

#### 2024

- Asymmetric Source-Free Unsupervised Domain Adaptation for Medical Image Diagnosis [`paper`](https://doi.org/10.1109/cai59869.2024.00051) `CAI'24`
- Black-Box Unsupervised Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-031-45857-6_3) `MICCAI Workshops'24`
- Cross-domain additive learning of new knowledge rather than replacement [`paper`](https://doi.org/10.1007/s13534-024-00399-8) `Biomedical Engineering Letters'24`
- Data privacy protection domain adaptation by roughing and finishing stage [`paper`](https://doi.org/10.1007/s00371-023-02794-1) `The Visual Computer'24`
- Day-Night Adaptation: An Innovative Source-free Adaptation Framework for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2410.13472) `arXiv'24`
- Decoupled Unbiased Teacher for Source-Free Domain Adaptive Medical Object Detection [`paper`](https://doi.org/10.1109/tnnls.2023.3272389) [`code`](https://github.com/CUHK-AIM-Group/Decoupled-Unbiased-Teacher) `TNNLS'24` [![Stars](https://img.shields.io/github/stars/CUHK-AIM-Group/Decoupled-Unbiased-Teacher?style=social)](https://github.com/CUHK-AIM-Group/Decoupled-Unbiased-Teacher)
- Diffusion-driven Dual-flow Source-Free Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1109/bibm62325.2024.10821827) `BIBM'24`
- Domain-Centroid-Guided Progressive Teacher-Based Knowledge Distillation for Source-Free Domain Adaptation of Histopathological Images [`paper`](https://doi.org/10.1109/tai.2023.3305331) `TAI'24`
- Enhancing and Adapting in the Clinic: Source-Free Unsupervised Domain Adaptation for Medical Image Enhancement [`paper`](https://doi.org/10.1109/tmi.2023.3335651) [`code`](https://github.com/liamheng/Annotation-free-Medical-Image-Enhancement) `TMI'24` [![Stars](https://img.shields.io/github/stars/liamheng/Annotation-free-Medical-Image-Enhancement?style=social)](https://github.com/liamheng/Annotation-free-Medical-Image-Enhancement)
- Generalizing Segmentation Foundation Model Under Sim-to-real Domain-shift for Guidewire Segmentation in X-ray Fluoroscopy [`arxiv`](https://arxiv.org/abs/2410.07460) `arXiv'24`
- IPLC: Iterative Pseudo Label Correction Guided by SAM for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-031-72120-5_33) [`code`](https://github.com/HiLab-git/IPLC) `MICCAI'24` [![Stars](https://img.shields.io/github/stars/HiLab-git/IPLC?style=social)](https://github.com/HiLab-git/IPLC)
- Refining boundaries of the segment anything model in medical images using an active contour model [`paper`](https://doi.org/10.1117/12.3006255) `SPIE Medical Imaging'24`
- Reliable Source Approximation: Source-Free Unsupervised Domain Adaptation for Vestibular Schwannoma MRI Segmentation [`arxiv`](https://arxiv.org/abs/2405.16102) `MICCAI'24`
- Robust Source-Free Domain Adaptation for Fundus Image Segmentation [`paper`](https://openaccess.thecvf.com/content/WACV2024/papers/Li_Robust_Source-Free_Domain_Adaptation_for_Fundus_Image_Segmentation_WACV_2024_paper.pdf) [`code`](https://github.com/LinGrayy/PLPB) `WACV'24` [![Stars](https://img.shields.io/github/stars/LinGrayy/PLPB?style=social)](https://github.com/LinGrayy/PLPB)
- SFDA-rPPG: Source-Free Domain Adaptive Remote Physiological Measurement with Spatio-Temporal Consistency [`arxiv`](https://arxiv.org/abs/2409.12040) [`code`](https://github.com/XieYiping66/SFDA-rPPG) `arXiv'24` [![Stars](https://img.shields.io/github/stars/XieYiping66/SFDA-rPPG?style=social)](https://github.com/XieYiping66/SFDA-rPPG)
- Source free domain adaptation for kidney and tumor image segmentation with wavelet style mining [`paper`](https://doi.org/10.1038/s41598-024-75972-3) `Scientific Reports'24`
- Source-Free Domain Adaptation of Weakly-Supervised Object Localization Models for Histology [`paper`](https://doi.org/10.1109/cvprw63382.2024.00008) [`arxiv`](https://arxiv.org/abs/2404.19113) [`code`](https://github.com/AlexisGuichemerreCode/survey_hist_wsol_sfda) `CVPR Workshops'24` [![Stars](https://img.shields.io/github/stars/AlexisGuichemerreCode/survey_hist_wsol_sfda?style=social)](https://github.com/AlexisGuichemerreCode/survey_hist_wsol_sfda)
- Source-free unsupervised adaptive segmentation for knee joint MRI [`paper`](https://doi.org/10.1016/j.bspc.2024.106028) `Biomedical Signal Processing and Control'24`
- Uncertainty-Guided Asymmetric Consistency Domain Adaptation for Histopathological Image Classification [`paper`](https://doi.org/10.3390/app14072900) `Applied Sciences'24`

#### 2023

- A Chebyshev Confidence Guided Source-Free Domain Adaptation Framework for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2310.18087) `arXiv'23`
- Advancing Delineation of Gross Tumor Volume Based on Magnetic Resonance Imaging by Performing Source-Free Domain Adaptation in Nasopharyngeal Carcinoma [`paper`](https://doi.org/10.1007/978-3-031-45087-7_8) `CMMCA Workshop'23`
- Black-box Domain Adaptative Cell Segmentation via Multi-source Distillation [`paper`](https://doi.org/10.1007/978-3-031-43907-0_71) [`code`](https://github.com/NeuronXJTU/MBDA-CellSeg) `MICCAI'23` [![Stars](https://img.shields.io/github/stars/NeuronXJTU/MBDA-CellSeg?style=social)](https://github.com/NeuronXJTU/MBDA-CellSeg)
- Black-box Source-free Domain Adaptation via Two-stage Knowledge Distillation [`arxiv`](https://arxiv.org/abs/2305.07881) `IJCAI Workshops'23`
- Context-Aware Pseudo-Label Refinement for Source-Free Domain Adaptive Fundus Image Segmentation [`paper`](https://doi.org/10.1007/978-3-031-43990-2_58) [`arxiv`](https://arxiv.org/abs/2308.07731) [`code`](https://github.com/xmed-lab/CPR) `MICCAI'23` [![Stars](https://img.shields.io/github/stars/xmed-lab/CPR?style=social)](https://github.com/xmed-lab/CPR)
- Cross Domain Pulmonary Nodule Detection Without Source Data [`paper`](https://doi.org/10.1007/978-981-99-8388-9_13) `Australasian AI'23`
- Cross-platform privacy-preserving CT image COVID-19 diagnosis based on source-free domain adaptation [`paper`](https://doi.org/10.1016/j.knosys.2023.110324) `Knowledge-Based Systems'23`
- Dual-Reference Source-Free Active Domain Adaptation for Nasopharyngeal Carcinoma Tumor Segmentation across Multiple Hospitals [`arxiv`](https://arxiv.org/abs/2309.13401) `arXiv'23`
- Entropy-driven Adversarial Training For Source-free Medical Image Segmentation [`paper`](https://doi.org/10.1109/embc40787.2023.10341033) `EMBC'23`
- FVP: Fourier Visual Prompting for Source-Free Unsupervised Domain Adaptation of Medical Image Segmentation [`paper`](https://doi.org/10.1109/tmi.2023.3306105) [`arxiv`](https://arxiv.org/abs/2304.13672) `TMI'23`
- Local-Global Pseudo-label Correction for Source-free Domain Adaptive Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2308.14312) `arXiv'23`
- Memory Consistent Unsupervised Off-the-Shelf Model Adaptation for Source-Relaxed Medical Image Segmentation [`paper`](https://doi.org/10.1016/j.media.2022.102641) [`arxiv`](https://arxiv.org/abs/2209.07910) `MIA'23`
- M-MSSEU: source-free domain adaptation for multi-modal stroke lesion segmentation using shadowed sets and evidential uncertainty [`paper`](https://doi.org/10.1007/s13755-023-00247-6) `Health Information Science and Systems'23`
- Model Adaptive Tooth Segmentation [`paper`](https://proceedings.mlr.press/v227/chen24b.html) `MIDL'23`
- Privacy-Preserving Multi-Source Domain Adaptation for Medical Data [`paper`](https://doi.org/10.1109/jbhi.2022.3175071) `JBHI'23`
- Scale-aware Test-time Click Adaptation for Pulmonary Nodule and Mass Segmentation [`paper`](https://doi.org/10.1007/978-3-031-43898-1_65) [`arxiv`](https://arxiv.org/abs/2307.15645) [`code`](https://github.com/SplinterLi/SaTTCA) `MICCAI'23` [![Stars](https://img.shields.io/github/stars/SplinterLi/SaTTCA?style=social)](https://github.com/SplinterLi/SaTTCA)
- Self-Supervised Domain Adaptive Segmentation of Breast Cancer via Test-Time Fine-Tuning [`paper`](https://doi.org/10.1007/978-3-031-43907-0_52) `MICCAI'23`
- SFHarmony: Source Free Domain Adaptation for Distributed Neuroimaging Analysis [`paper`](https://doi.org/10.1109/iccv51070.2023.01056) [`arxiv`](https://arxiv.org/abs/2303.15965) [`code`](https://github.com/nkdinsdale/SFHarmony) `ICCV'23` [![Stars](https://img.shields.io/github/stars/nkdinsdale/SFHarmony?style=social)](https://github.com/nkdinsdale/SFHarmony)
- SL: Stable Learning in Source-Free Domain Adaption for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2307.12580) `arXiv'23`
- Source-Data-Free Cross-Domain Knowledge Transfer for Semantic Segmentation [`paper`](https://doi.org/10.1109/ojsp.2023.3340616) `IEEE Open Journal of Signal Processing'23`
- Source-free Active Domain Adaptation for Diabetic Retinopathy Grading Based on Ultra-wide-field Fundus Image [`arxiv`](https://arxiv.org/abs/2309.10619) [`code`](https://github.com/JinyeRAN/SFADA) `arXiv'23` [![Stars](https://img.shields.io/github/stars/JinyeRAN/SFADA?style=social)](https://github.com/JinyeRAN/SFADA)
- Source-Free Domain Adaptation for Medical Image Segmentation via Prototype-Anchored Feature Alignment and Contrastive Learning [`paper`](https://doi.org/10.1007/978-3-031-43990-2_1) [`arxiv`](https://arxiv.org/abs/2307.09769) [`code`](https://github.com/CSCYQJ/MICCAI23-ProtoContra-SFDA) `MICCAI'23` [![Stars](https://img.shields.io/github/stars/CSCYQJ/MICCAI23-ProtoContra-SFDA?style=social)](https://github.com/CSCYQJ/MICCAI23-ProtoContra-SFDA)
- Source-Free Domain Adaptation for Medical Image Segmentation via Selectively Updated Mean Teacher [`paper`](https://doi.org/10.1007/978-3-031-34048-2_18) `IPMI'23`
- Source-free Domain Adaptation via Multicentric Prototype for Alzheimer's Disease Detection [`paper`](https://doi.org/10.1109/iccece58074.2023.10135388) `ICCECE'23`
- Source-Free Domain Adaptive Fundus Image Segmentation with Class-Balanced Mean Teacher [`paper`](https://doi.org/10.1007/978-3-031-43907-0_65) [`arxiv`](https://arxiv.org/abs/2307.09973) [`code`](https://github.com/lloongx/SFDA-CBMT) `MICCAI'23` [![Stars](https://img.shields.io/github/stars/lloongx/SFDA-CBMT?style=social)](https://github.com/lloongx/SFDA-CBMT)
- Source-free domain adaptive object detection based on pseudo-supervised mean teacher [`paper`](https://doi.org/10.1007/s11227-022-04915-4) `The Journal of Supercomputing'23`
- Source-free domain adaptive segmentation with class-balanced complementary self-training [`paper`](https://doi.org/10.1016/j.artmed.2023.102694) `Artificial Intelligence in Medicine'23`
- Superpixel-guided class-level denoising for unsupervised domain adaptive fundus image segmentation without source data [`paper`](https://doi.org/10.1016/j.compbiomed.2023.107061) `Computers in Biology and Medicine'23`
- Tailored Multi-Organ Segmentation with Model Adaptation and Ensemble [`arxiv`](https://arxiv.org/abs/2304.07123) `arXiv'23`
- Toward Source-Free Cross Tissues Histopathological Cell Segmentation via Target-Specific Finetuning [`paper`](https://doi.org/10.1109/tmi.2023.3263465) [`code`](https://github.com/NeuronXJTU/SFDA-CellSeg) `TMI'23` [![Stars](https://img.shields.io/github/stars/NeuronXJTU/SFDA-CellSeg?style=social)](https://github.com/NeuronXJTU/SFDA-CellSeg)
- Transferability-Guided Multi-source Model Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-031-43895-0_66) `MICCAI'23`
- Unsupervised Adaptation of Polyp Segmentation Models via Coarse-to-Fine Self-Supervision [`paper`](https://doi.org/10.1007/978-3-031-34048-2_20) `IPMI'23`
- Unsupervised Cross-domain Pulmonary Nodule Detection without Source Data [`arxiv`](https://arxiv.org/abs/2304.01085) `arXiv'23`
- UPL-SFDA: Uncertainty-aware Pseudo Label Guided Source-Free Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1109/tmi.2023.3318364) [`arxiv`](https://arxiv.org/abs/2309.10244) `TMI'23`
- UPL-TTA: Uncertainty-Aware Pseudo Label Guided Fully Test Time Adaptation for Fetal Brain Segmentation [`paper`](https://doi.org/10.1007/978-3-031-34048-2_19) `IPMI'23`

#### 2022

- A Source-Free Domain Adaptive Polyp Detection Framework With Style Diversification Flow [`paper`](https://doi.org/10.1109/tmi.2022.3150435) [`code`](https://github.com/CUHK-AIM-Group/SFPolypDA) `TMI'22` [![Stars](https://img.shields.io/github/stars/CUHK-AIM-Group/SFPolypDA?style=social)](https://github.com/CUHK-AIM-Group/SFPolypDA)
- Adaptive Pseudo Labeling for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1109/icassp43922.2022.9746286) `ICASSP'22`
- Alleviating Style Sensitivity then Adapting: Source-free Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1145/3503161.3548426) `ACM MM'22`
- Denoising for Relaxing: Unsupervised Domain Adaptive Fundus Image Segmentation Without Source Data [`paper`](https://doi.org/10.1007/978-3-031-16443-9_21) `MICCAI'22`
- Domain Adaptation for Medical Image Classification without Source Data [`paper`](https://doi.org/10.1109/bibm55620.2022.9995395) `BIBM'22`
- FUSION: Fully Unsupervised Test-Time Stain Adaptation via Fused Normalization Statistics [`paper`](https://doi.org/10.1007/978-3-031-25082-8_38) [`arxiv`](https://arxiv.org/abs/2208.14206) `ECCV Workshops'22`
- IOP-FL: Inside-Outside Personalization for Federated Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2204.08467) `TMI'22`
- MetaTeacher: Coordinating Multi-Model Domain Adaptation for Medical Image Classification [`paper`](https://doi.org/10.52202/068431-1514) [`code`](https://github.com/wongzbb/metateacher) `NeurIPS'22` [![Stars](https://img.shields.io/github/stars/wongzbb/metateacher?style=social)](https://github.com/wongzbb/metateacher)
- ProSFDA: Prompt Learning based Source-free Domain Adaptation for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2211.11514) [`code`](https://github.com/ShishuaiHu/ProSFDA) `arXiv'22` [![Stars](https://img.shields.io/github/stars/ShishuaiHu/ProSFDA?style=social)](https://github.com/ShishuaiHu/ProSFDA)
- Source free domain adaptation for medical image segmentation with fourier style mining [`paper`](https://doi.org/10.1016/j.media.2022.102457) [`code`](https://github.com/CUHK-AIM-Group/SFDA-FSM) `MIA'22` [![Stars](https://img.shields.io/github/stars/CUHK-AIM-Group/SFDA-FSM?style=social)](https://github.com/CUHK-AIM-Group/SFDA-FSM)
- Source Protection Domain Adaptation by Gumbel-Min-Max Entropy Minimization [`paper`](https://doi.org/10.2139/ssrn.4220604) `SSRN'22`
- Source-Free Domain Adaptation for Image Segmentation [`paper`](https://doi.org/10.1016/j.media.2022.102617) [`arxiv`](https://arxiv.org/abs/2108.03152) [`code`](https://github.com/mathilde-b/SFDA) `MIA'22` [![Stars](https://img.shields.io/github/stars/mathilde-b/SFDA?style=social)](https://github.com/mathilde-b/SFDA)
- Source-free unsupervised domain adaptation for cross-modality abdominal multi-organ segmentation [`paper`](https://doi.org/10.1016/j.knosys.2022.109155) [`arxiv`](https://arxiv.org/abs/2111.12221) [`code`](https://github.com/Captain-Hong/SFUDA_AOS) `Knowledge-Based Systems'22` [![Stars](https://img.shields.io/github/stars/Captain-Hong/SFUDA_AOS?style=social)](https://github.com/Captain-Hong/SFUDA_AOS)
- Source-Free Unsupervised Domain Adaptation with Norm and Shape Constraints for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2209.01300) `arXiv'22`
- Target and Task specific Source-Free Domain Adaptive Image Segmentation [`arxiv`](https://arxiv.org/abs/2203.15792) [`code`](https://github.com/Vibashan/tt-sfuda) `arXiv'22` [![Stars](https://img.shields.io/github/stars/Vibashan/tt-sfuda?style=social)](https://github.com/Vibashan/tt-sfuda)
- Unsupervised Black-Box Model Domain Adaptation for Brain Tumor Segmentation [`paper`](https://www.frontiersin.org/articles/10.3389/fnins.2022.837646/full?amp;amp) `Frontiers in Neuroscience'22`

#### 2021

- Adapting Off-the-Shelf Source Segmenter for Target Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2106.12497) `MICCAI'21`
- Domain Adaptation for the Segmentation of Confidential Medical Images [`arxiv`](https://arxiv.org/abs/2101.00522) `arXiv'21`
- Source-Free Domain Adaptive Fundus Image Segmentation with Denoised Pseudo-Labeling [`paper`](https://doi.org/10.1007/978-3-030-87240-3_22) [`arxiv`](https://arxiv.org/abs/2109.09735) [`code`](https://github.com/cchen-cc/SFDA-DPL) `MICCAI'21` [![Stars](https://img.shields.io/github/stars/cchen-cc/SFDA-DPL?style=social)](https://github.com/cchen-cc/SFDA-DPL)

#### 2020

- Source-Relaxed Domain Adaptation for Image Segmentation [`paper`](https://doi.org/10.1007/978-3-030-59710-8_48) [`arxiv`](https://arxiv.org/abs/2005.03697) [`code`](https://github.com/mathilde-b/SFDA) `MICCAI'20` [![Stars](https://img.shields.io/github/stars/mathilde-b/SFDA?style=social)](https://github.com/mathilde-b/SFDA)

### Video / Action Recognition

#### 2026

- Bridging and Perceiving Domain Gaps for Source-Free Video Domain Adaptation from the Keyframe Sampling Perspective [`paper`](https://doi.org/10.1145/3767308.3835690) `ACM MM'26`
- Condensed Test-Time Adaptation of VLMs for Action Recognition [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Ge_Condensed_Test-Time_Adaptation_of_VLMs_for_Action_Recognition_CVPR_2026_paper.html) `CVPR'26`
- Co-STAR: Collaborative Curriculum Self-Training with Adaptive Regularization for Source-Free Video Domain Adaptation [`paper`](https://doi.org/10.1109/WACV61042.2026.00755) [`arxiv`](https://arxiv.org/abs/2504.11669) `WACV'26`

#### 2025

- Source-free Video Domain Adaptation by Learning from Noisy Labels [`paper`](https://www.sciencedirect.com/science/article/abs/pii/S0031320324010793) [`code`](https://github.com/avijit9/CleanAdapt) `Pattern Recognition'25` [![Stars](https://img.shields.io/github/stars/avijit9/CleanAdapt?style=social)](https://github.com/avijit9/CleanAdapt)
- Test-Time Adaptation for Combating Missing Modalities in Egocentric Videos [`paper`](https://iclr.cc/virtual/2025/poster/31208) [`code`](https://github.com/meryusha/midl_tta) `ICLR'25` [![Stars](https://img.shields.io/github/stars/meryusha/midl_tta?style=social)](https://github.com/meryusha/midl_tta)

#### 2023

- LCMV: Lightweight Classification Module for Video Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-43153-1_23) `ICIAP'23`
- SF-Adapter: Computational-Efficient Source-Free Domain Adaptation for Human Activity Recognition [`paper`](https://doi.org/10.1145/3631428) `IMWUT'23`
- Source-Free Video Domain Adaptation With Spatial-Temporal-Historical Consistency Learning [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Li_Source-Free_Video_Domain_Adaptation_With_Spatial-Temporal-Historical_Consistency_Learning_CVPR_2023_paper.html) `CVPR'23`
- The Unreasonable Effectiveness of Large Language-Vision Models for Source-free Video Domain Adaptation [`paper`](https://doi.org/10.1109/iccv51070.2023.00946) [`arxiv`](https://arxiv.org/abs/2308.09139) [`code`](https://github.com/giaczara/dallv) `ICCV'23` [![Stars](https://img.shields.io/github/stars/giaczara/dallv?style=social)](https://github.com/giaczara/dallv)

#### 2022

- Overcoming Label Noise for Source-free Unsupervised Video Domain Adaptation [`paper`](https://doi.org/10.1145/3571600.3571621) `ICVGIP'22`
- Relative Alignment Network for Source-Free Multimodal Video Domain Adaptation [`paper`](https://doi.org/10.1145/3503161.3548009) `ACM MM'22`
- Source-free Temporal Attentive Domain Adaptation for Video Action Recognition [`paper`](https://doi.org/10.1145/3512527.3531392) `ICMR'22`
- Source-free Video Domain Adaptation by Learning Temporal Consistency for Action Recognition (ATCoN) [`arxiv`](https://arxiv.org/abs/2203.04559) [`code`](https://github.com/xuyu0010/ATCoN) `ECCV'22` [![Stars](https://img.shields.io/github/stars/xuyu0010/ATCoN?style=social)](https://github.com/xuyu0010/ATCoN)
- Test-Time Adaptation for Egocentric Action Recognition [`paper`](https://doi.org/10.1007/978-3-031-06433-3_18) [`code`](https://github.com/EgocentricVision/RNA-TTA) `ICIAP'22` [![Stars](https://img.shields.io/github/stars/EgocentricVision/RNA-TTA?style=social)](https://github.com/EgocentricVision/RNA-TTA)

### Person Re-Identification

#### 2026

- AIDA-ReID: Adaptive Intermediate Domain Adaptation for Generalizable and Source-Free Person Re-Identification [`arxiv`](https://arxiv.org/abs/2605.00111) `arXiv'26`

#### 2025

- Doubly Contrastive Learning for Source-Free Domain Adaptive Person Search [`paper`](https://doi.org/10.1609/aaai.v39i4.32413) `AAAI'25`
- Learning Source-Free Domain Adaptation for Visible-Infrared Person Re-Identification [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/1d6dfe3f64546be88741e05302e42860-Abstract-Conference.html) `NeurIPS'25`
- RULER: Source-free Domain Adaptive Person Re-identification via Uncertain Label Refinery [`paper`](https://doi.org/10.1007/s11633-025-1543-7) `Machine Intelligence Research'25`
- SecureDA: Privacy-Preserving Source-Free Domain Adaptation for Person Re-Identification [`paper`](https://doi.org/10.1109/TMM.2025.3599094) `TMM'25`
- Source-free domain adaptive person search [`paper`](https://doi.org/10.1016/j.patcog.2024.111317) `Pattern Recognition'25`

#### 2024

- AAMT: Adversarial Attack-Driven Mutual Teaching for Source-Free Domain-Adaptive Person Reidentification [`paper`](https://doi.org/10.1109/tmm.2024.3379096) `TMM'24`
- Instance-level Adversarial Source-free Domain Adaptive Person Re-identification [`paper`](https://doi.org/10.1145/3649900) `TOMM'24`
- Source-free Style-diversity Adversarial Domain Adaptation with Privacy-preservation for person re-identification [`paper`](https://doi.org/10.1016/j.knosys.2023.111150) `Knowledge-Based Systems'24`

#### 2023

- Unsupervised Vehicle Re-Identification Method Based on Source-Free Knowledge Transfer [`paper`](https://doi.org/10.3390/app131911013) `Applied Sciences'23`

#### 2022

- Source-free unsupervised multi-source domain adaptation via proxy task for person re-identification [`paper`](https://doi.org/10.1007/s00371-021-02246-8) `The Visual Computer'22`

#### 2019

- Distilled Person Re-Identification: Towards a More Scalable System [`paper`](https://openaccess.thecvf.com/content_CVPR_2019/html/Wu_Distilled_Person_Re-Identification_Towards_a_More_Scalable_System_CVPR_2019_paper.html) `CVPR'19`

### Face Anti-Spoofing

#### 2025

- Optimal Transport-Guided Source-Free Adaptation for Face Anti-Spoofing [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Li_Optimal_Transport-Guided_Source-Free_Adaptation_for_Face_Anti-Spoofing_CVPR_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2503.22984) `CVPR'25`

#### 2024

- Source-Free Domain Adaptation With Domain Generalized Pretraining for Face Anti-Spoofing [`paper`](https://doi.org/10.1109/TPAMI.2024.3370721) `TPAMI'24`

#### 2022

- Generative Domain Adaptation for Face Anti-Spoofing [`paper`](https://doi.org/10.1007/978-3-031-20065-6_20) [`arxiv`](https://arxiv.org/abs/2207.10015) `ECCV'22`
- Source-Free Domain Adaptation with Contrastive Domain Alignment and Self-supervised Exploration for Face Anti-spoofing [`paper`](https://link.springer.com/chapter/10.1007/978-3-031-19775-8_30) `ECCV'22`

#### 2021

- Combining Dynamic Image and Prediction Ensemble for Cross-Domain Face Anti-Spoofing [`paper`](https://doi.org/10.1109/icassp39728.2021.9413926) `ICASSP'21`
- Self-Domain Adaptation for Face Anti-Spoofing [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/16379) `AAAI'21`

### Facial Expression / Emotion Recognition

#### 2026

- Fuzzy-Aware Loss for Source-Free Domain Adaptation in Visual Emotion Recognition [`arxiv`](https://arxiv.org/abs/2501.15519) `IEEE Transactions on Fuzzy Systems'26`
- Personalized Feature Translation for Expression Recognition: An Efficient Source-Free Domain Adaptation Method [`paper`](https://iclr.cc/virtual/2026/poster/10011889) [`arxiv`](https://arxiv.org/abs/2508.09202) `ICLR'26`

#### 2025

- Bridge then Begin Anew: Generating Target-relevant Intermediate Model for Source-free Visual Emotion Adaptation [`arxiv`](https://arxiv.org/abs/2412.13577) `AAAI'25`
- Disentangled Source-Free Personalization for Facial Expression Recognition with Neutral Target Data [`arxiv`](https://arxiv.org/abs/2503.20771) `FG'25`

#### 2024

- LTVAL: Label Transfer Virtual Adversarial Learning framework for source-free facial expression recognition [`paper`](https://doi.org/10.1007/s11042-023-15297-x) `Multimedia Tools and Applications'24`

#### 2022

- Cluster-level pseudo-labelling for source-free cross-domain facial expression recognition [`arxiv`](https://arxiv.org/abs/2210.05246) [`code`](https://github.com/altndrr/clup) `arXiv'22` [![Stars](https://img.shields.io/github/stars/altndrr/clup?style=social)](https://github.com/altndrr/clup)

### Human Pose Estimation

#### 2026

- Lifelong Domain Adaptive 3D Human Pose Estimation [`arxiv`](https://arxiv.org/abs/2512.23860) `AAAI'26`

#### 2025

- Semantics-aware Test-time Adaptation for 3D Human Pose Estimation [`paper`](https://proceedings.mlr.press/v267/lin25d.html) `ICML'25`

#### 2024

- MAPS: A Noise-Robust Progressive Learning Approach for Source-Free Domain Adaptive Keypoint Detection [`paper`](https://doi.org/10.1109/tcsvt.2023.3294963) [`arxiv`](https://arxiv.org/abs/2302.04589) [`code`](https://github.com/YuheD/MAPS) `TCSVT'24` [![Stars](https://img.shields.io/github/stars/YuheD/MAPS?style=social)](https://github.com/YuheD/MAPS)
- Source-Free and Image-Only Unsupervised Domain Adaptation for Category Level Object Pose Estimation [`arxiv`](https://arxiv.org/abs/2401.10848) `ICLR'24`

#### 2023

- Anatomy-guided domain adaptation for 3D in-bed human pose estimation [`paper`](https://doi.org/10.1016/j.media.2023.102887) [`arxiv`](https://arxiv.org/abs/2211.12193) [`code`](https://github.com/multimodallearning/da-3dhpe-anatomy) `MIA'23` [![Stars](https://img.shields.io/github/stars/multimodallearning/da-3dhpe-anatomy?style=social)](https://github.com/multimodallearning/da-3dhpe-anatomy)
- Prior-guided Source-free Domain Adaptation for Human Pose Estimation [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Raychaudhuri_Prior-guided_Source-free_Domain_Adaptation_for_Human_Pose_Estimation_ICCV_2023_paper.html) `ICCV'23`
- Source-free Domain Adaptive Human Pose Estimation [`paper`](https://doi.org/10.1109/iccv51070.2023.00445) [`arxiv`](https://arxiv.org/abs/2308.03202) `ICCV'23`

### Image Super-Resolution

#### 2026

- Uncertainty-Aware Source-Free Adaptive Image Restoration with State Space Augmentation [`paper`](https://doi.org/10.1007/s11263-026-02848-6) `IJCV'26`

#### 2024

- Uncertainty-Aware Source-Free Adaptive Image Super-Resolution with Wavelet Augmentation Transformer [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Ai_Uncertainty-Aware_Source-Free_Adaptive_Image_Super-Resolution_with_Wavelet_Augmentation_Transformer_CVPR_2024_paper.pdf) [`arxiv`](https://arxiv.org/abs/2303.17783) [`code`](https://github.com/shallowdream204/SODA-SR) `CVPR'24` [![Stars](https://img.shields.io/github/stars/shallowdream204/SODA-SR?style=social)](https://github.com/shallowdream204/SODA-SR)

### Time Series & Signals

#### 2026

- Bayesian Test-Time Adaptation via Dirichlet feature projection and GMM-Driven Inference for Motor Imagery EEG Decoding [`paper`](https://iclr.cc/virtual/2026/poster/10009162) [`code`](https://github.com/luo-huan-123/BTTA-DG) `ICLR'26` [![Stars](https://img.shields.io/github/stars/luo-huan-123/BTTA-DG?style=social)](https://github.com/luo-huan-123/BTTA-DG)
- COSA: Context-aware Output-Space Adapter for Test-Time Adaptation in Time Series Forecasting [`paper`](https://iclr.cc/virtual/2026/poster/10010061) [`code`](https://github.com/bigbases/COSA_ICLR2026) `ICLR'26` [![Stars](https://img.shields.io/github/stars/bigbases/COSA_ICLR2026?style=social)](https://github.com/bigbases/COSA_ICLR2026)
- Evidentially Calibrated Source-Free Time-Series Domain Adaptation With Temporal Imputation [`paper`](https://doi.org/10.1109/TKDE.2025.3621774) `TKDE'26`
- Foundation Model Guided Dual-Branch Co-Adaptation for Source-Free EEG Decoding [`paper`](https://doi.org/10.1145/3767308.3835689) [`arxiv`](https://arxiv.org/abs/2605.00857) `ACM MM'26`
- Invariant Representation Learning for Source-Free Time Series Forecasting with LLM-Centric Proxy Denoising [`paper`](https://icml.cc/virtual/2026/poster/66175) [`arxiv`](https://arxiv.org/abs/2510.05589) [`code`](https://github.com/decisionintelligence/TimeID) `ICML'26` [![Stars](https://img.shields.io/github/stars/decisionintelligence/TimeID?style=social)](https://github.com/decisionintelligence/TimeID)
- Position regularization-based temporal-spectral imputation for source-free time-series domain adaptation [`paper`](https://doi.org/10.1016/j.neucom.2025.131981) `Neurocomputing'26`
- Probability Distribution Alignment and Low-Rank Weight Decomposition for Source-Free Domain Adaptive Brain Decoding [`paper`](https://doi.org/10.1609/aaai.v40i32.39939) `AAAI'26`
- Source-Free Domain Adaptation with complex distribution considerations for time series data [`paper`](https://doi.org/10.1016/j.datak.2025.102501) `Data & Knowledge Engineering'26`
- Source-Free Open-World RF Fingerprint Identification [`paper`](https://proceedings.mlr.press/v306/li26bl.html) [`code`](https://github.com/likunling-jingjing/SFOW_RFFI) `ICML'26` [![Stars](https://img.shields.io/github/stars/likunling-jingjing/SFOW_RFFI?style=social)](https://github.com/likunling-jingjing/SFOW_RFFI)
- Source-free time series domain adaptation with class-aware temporal imputation [`paper`](https://doi.org/10.1016/j.ipm.2026.104658) `Information Processing & Management'26`
- Source-Free Time-Series Domain Adaptation With Prior Evaluation of Model Salience [`paper`](https://doi.org/10.1109/TNNLS.2025.3641830) `TNNLS'26`
- Spectral Energy Allocation Enables Source-Free Domain Adaptation in Time Series Forecasting [`paper`](https://neurips.cc/virtual/2026/poster/154914) [`arxiv`](https://arxiv.org/abs/2612.27960) `NeurIPS'26`
- Temporal Source Recovery for Time-Series Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/TPAMI.2026.3681762) [`arxiv`](https://arxiv.org/abs/2409.19635) `TPAMI'26`
- Toward Practical Emotion Recognition: An Unsupervised Source-Free Approach for EEG Domain Adaptation [`paper`](https://doi.org/10.1109/taffc.2026.3713402) [`arxiv`](https://arxiv.org/abs/2504.03707) `IEEE Transactions on Affective Computing'26`

#### 2025

- A contrastive self-supervised learning method for source-free EEG emotion recognition [`paper`](https://doi.org/10.1007/s11257-024-09424-y) `User Modeling and User-Adapted Interaction'25`
- Classifier ensemble based source-free domain adaptation for time series classification [`paper`](https://doi.org/10.1016/j.knosys.2025.114584) `Knowledge-Based Systems'25`
- E-BATS: Efficient Backpropagation-Free Test-Time Adaptation for Speech Foundation Models [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ce6326ac4794bb04d5eb16f597446baf-Abstract-Conference.html) [`code`](https://github.com/JiahengDong/E-BATS) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/JiahengDong/E-BATS?style=social)](https://github.com/JiahengDong/E-BATS)
- Efficient Source-Free Time-Series Adaptation via Parameter Subspace Disentanglement [`paper`](https://iclr.cc/virtual/2025/poster/29710) `ICLR'25`
- Learning Compositional Transferability of Time Series for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2504.14994) `arXiv'25`
- Lightweight Source-Free Domain Adaptation Based on Adaptive Euclidean Alignment for Brain-Computer Interfaces [`paper`](https://doi.org/10.1109/jbhi.2024.3463737) `JBHI'25`
- Personalized Sleep Staging Leveraging Source-free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v39i13.33592) `AAAI'25`
- Source-Free Domain Adaptation for RFFI via Multi-Neighborhood Semantic Consistency and Spatial Adjacency [`paper`](https://doi.org/10.1109/lcomm.2025.3569684) `IEEE Communications Letters'25`
- Source-Free Domain Adaptation for SSVEP-based Brain-Computer Interfaces [`paper`](https://doi.org/10.1088/1741-2552/ae0c3d) [`arxiv`](https://arxiv.org/abs/2305.17403) `Journal of Neural Engineering'25`
- Source-free time series domain adaptation with wavelet-based multi-scale temporal imputation [`paper`](https://doi.org/10.1016/j.neunet.2025.107428) `Neural Networks'25`
- SPDIM: Source-Free Unsupervised Conditional and Label Shift Adaptation in EEG [`paper`](https://iclr.cc/virtual/2025/poster/30495) [`code`](https://github.com/fightlesliefigt/SPDIM) `ICLR'25` [![Stars](https://img.shields.io/github/stars/fightlesliefigt/SPDIM?style=social)](https://github.com/fightlesliefigt/SPDIM)
- Temporal Restoration and Spatial Rewiring for Source-Free Multivariate Time Series Domain Adaptation [`paper`](https://doi.org/10.1145/3711896.3737150) [`arxiv`](https://arxiv.org/abs/2505.21525) `KDD'25`
- Time and frequency synergy for source-free time-series domain adaptations [`paper`](https://doi.org/10.1016/j.ins.2024.121734) `Information Sciences'25`

#### 2024

- Dual Contrastive Training and Transferability-Aware Adaptation for Multisource Privacy-Preserving Motor Imagery Classification [`paper`](https://doi.org/10.1109/tim.2023.3341121) `TIM'24`
- Leveraging Generative Models for Unsupervised Alignment of Neural Time Series Data [`paper`](https://iclr.cc/virtual/2024/poster/19278) `ICLR'24`
- Multi-Source and Test-Time Domain Adaptation on Multivariate Signals using Spatio-Temporal Monge Alignment [`arxiv`](https://arxiv.org/abs/2407.14303) `arXiv'24`
- Physics-informed and Unsupervised Riemannian Domain Adaptation for Machine Learning on Heterogeneous EEG Datasets [`arxiv`](https://arxiv.org/abs/2403.15415) `arXiv'24`
- Privacy-Preserving Attention-Weighted Multi-Source Domain Adaptation for EEG Motor Imagery [`paper`](https://doi.org/10.1109/icassp48485.2024.10447934) `ICASSP'24`
- Reliable Source-Free Domain Adaptation for Cross-User Myoelectric Pattern Recognition [`paper`](https://doi.org/10.1109/jsen.2024.3475818) `IEEE Sensors Journal'24`
- Single/Multi-Source Black-Box Domain Adaption for Sensor Time Series Data [`paper`](https://doi.org/10.1109/tcyb.2023.3300832) `TCYB'24`
- Source-Free Domain Adaptation for Millimeter Wave Radar Based Human Activity Recognition [`paper`](https://doi.org/10.1109/icassp48485.2024.10446797) `ICASSP'24`
- Source-Free Domain Adaptation for Privacy-Preserving Seizure Prediction [`paper`](https://doi.org/10.1109/tii.2023.3297323) `TII'24`
- SPARK: A High-Efficiency Black-Box Domain Adaptation Framework for Source Privacy-Preserving Drowsiness Detection [`paper`](https://doi.org/10.1109/jbhi.2024.3377373) `JBHI'24`
- SpGesture: Source-Free Domain-adaptive sEMG-based Gesture Recognition with Jaccard Attentive Spiking Neural Network [`arxiv`](https://arxiv.org/abs/2405.14398) `NeurIPS'24`
- Unsupervised domain adaptation without source data for estimating occupancy and recognizing activities in smart buildings [`paper`](https://doi.org/10.1016/j.enbuild.2023.113808) `Energy and Buildings'24`

#### 2023

- Attention-based multi-source-free domain adaptation for EEG emotion recognition [`paper`](https://ir.lib.uwo.ca/etd/9154) `Master Thesis'23`
- Lightweight Source-Free Transfer for Privacy-Preserving Motor Imagery Classification [`paper`](https://doi.org/10.1109/tcds.2022.3193731) `IEEE Transactions on Cognitive and Developmental Systems'23`
- Location Agnostic Source-Free Domain Adaptive Learning to Predict Solar Power Generation [`paper`](https://doi.org/10.1109/etfg55873.2023.10407265) [`arxiv`](https://arxiv.org/abs/2401.14422) `ETFG'23`
- Privacy-Preserving Domain Adaptation for Intracranial EEG Classification via Information Maximization and Gaussian Mixture Model [`paper`](https://doi.org/10.1109/jsen.2023.3319449) `IEEE Sensors Journal'23`
- Source-Free Domain Adaptation (SFDA) for Privacy-Preserving Seizure Subtype Classification [`paper`](https://doi.org/10.1109/tnsre.2023.3274563) `TNSRE'23`
- Source-Free Domain Adaptation with Temporal Imputation for Time Series Data [`paper`](https://doi.org/10.1145/3580305.3599507) [`arxiv`](https://arxiv.org/abs/2307.07542) [`code`](https://github.com/mohamedr002/MAPU_SFDA_TS) `KDD'23` [![Stars](https://img.shields.io/github/stars/mohamedr002/MAPU_SFDA_TS?style=social)](https://github.com/mohamedr002/MAPU_SFDA_TS)
- Target-oriented augmentation privacy-protection domain adaptation for imbalanced ECG beat classification [`paper`](https://doi.org/10.1016/j.bspc.2023.105308) `Biomedical Signal Processing and Control'23`
- Unsupervised domain adaptation with and without access to source data for estimating occupancy and recognizing activities in smart buildings [`paper`](https://doi.org/10.1016/j.buildenv.2023.110651) `Building and Environment'23`

#### 2022

- Meta-Learning for Fast and Privacy-Preserving Source Knowledge Transfer of EEG-Based BCIs [`paper`](https://doi.org/10.1109/mci.2022.3199622) `IEEE Computational Intelligence Magazine'22`
- Multi-Source Decentralized Transfer for Privacy-Preserving BCIs [`paper`](https://doi.org/10.1109/tnsre.2022.3207494) `TNSRE'22`
- Privacy-Preserving Domain Adaptation for Motor Imagery-Based Brain-Computer Interfaces [`paper`](https://doi.org/10.1109/tbme.2022.3168570) [`code`](https://github.com/xkazm/ASFA) `IEEE Transactions on Biomedical Engineering'22` [![Stars](https://img.shields.io/github/stars/xkazm/ASFA?style=social)](https://github.com/xkazm/ASFA)

#### 2021

- Towards Cross-Environment Human Activity Recognition Based on Radar Without Source Data [`paper`](https://doi.org/10.1109/tvt.2021.3115877) `IEEE Transactions on Vehicular Technology'21`

### Fault Diagnosis & Prognostics

#### 2025

- A novel source-free domain adaptation network for intelligent diagnosis of bearings under unknown faults [`paper`](https://doi.org/10.1088/1361-6501/adc6a6) `Measurement Science and Technology'25`
- A robust source-free unsupervised domain adaptation method based on uncertainty measure and adaptive calibration for rotating machinery fault diagnosis [`paper`](https://doi.org/10.1016/j.ress.2024.110516) `Reliability Engineering & System Safety'25`
- A Two-Stage Privacy-Preserving Domain Adaptation for Industrial Time-Series Prediction [`paper`](https://doi.org/10.1109/tetci.2024.3502418) `IEEE Transactions on Emerging Topics in Computational Intelligence'25`
- An adaptive source-free unsupervised domain adaptation method for mechanical fault detection [`paper`](https://doi.org/10.1016/j.ymssp.2025.112475) `Mechanical Systems and Signal Processing'25`
- Calibrated source-free adaptation for intelligent diagnosis [`paper`](https://doi.org/10.1016/j.ymssp.2025.112582) `Mechanical Systems and Signal Processing'25`
- CoUDA: Continual Unsupervised Domain Adaptation for Industrial Fault Diagnosis Under Dynamic Working Conditions [`paper`](https://doi.org/10.1109/tii.2025.3538135) `TII'25`
- Digital twin-driven source-free adaptation diagnosis for rolling element bearing under data privacy [`paper`](https://doi.org/10.1016/j.ress.2025.111454) `Reliability Engineering & System Safety'25`
- Source-Free Black-Box Adaptation for Machine Fault Diagnosis [`paper`](https://doi.org/10.1109/tii.2024.3524785) `TII'25`
- Source-free domain adaptation framework for rotating machinery fault diagnosis by reliable self-learning and auxiliary contrastive learning [`paper`](https://doi.org/10.1016/j.ress.2025.111228) `Reliability Engineering & System Safety'25`
- Source-free universal domain adaptation for compressor component fault diagnosis guided by hybrid clustering strategy [`paper`](https://doi.org/10.1016/j.ymssp.2025.112771) `Mechanical Systems and Signal Processing'25`
- Time- and frequency-domain fusion for source-free adaptation fault diagnosis [`paper`](https://doi.org/10.1016/j.inffus.2024.102875) `Information Fusion'25`

#### 2024

- A Clustering-Guided Source-Free Domain Transfer Learning Diagnostic Method for Rotating Machinery [`paper`](https://doi.org/10.1109/i2mtc60896.2024.10561161) `I2MTC'24`
- A novel generalized source-free domain adaptation approach for cross-domain industrial fault diagnosis [`paper`](https://doi.org/10.1016/j.ress.2023.109891) `Reliability Engineering & System Safety'24`
- A source free robust domain adaptation approach with pseudo-labels uncertainty estimation for rolling bearing fault diagnosis under limited sample conditions [`paper`](https://doi.org/10.1016/j.knosys.2024.112443) `Knowledge-Based Systems'24`
- Adaptive centroid prototype-based domain adaptation for fault diagnosis of rotating machinery without source data [`paper`](https://doi.org/10.1016/j.ress.2024.110393) `Reliability Engineering & System Safety'24`
- Anti-forgetting source-free domain adaptation method for machine fault diagnosis [`paper`](https://doi.org/10.1016/j.knosys.2024.112672) `Knowledge-Based Systems'24`
- Continuous Test-time Domain Adaptation for Efficient Fault Detection under Evolving Operating Conditions [`arxiv`](https://arxiv.org/abs/2406.06607) `arXiv'24`
- EverAdapt: Continuous Adaptation for Dynamic Machine Fault Diagnosis Environments [`arxiv`](https://arxiv.org/abs/2407.17117) [`code`](https://anonymous.4open.science/r/EverAdapt-4876/README.md) `arXiv'24`
- Fast Online Fault Diagnosis for PMSM Based on Adaptation Model [`paper`](https://doi.org/10.1109/jsen.2024.3414425) `IEEE Sensors Journal'24`
- Imbalanced Source-Free Adaptation Diagnosis for Rotating Machinery [`paper`](https://doi.org/10.1109/tim.2024.3400354) `TIM'24`
- Mitigating Negative Transfer Learning in Source Free-Unsupervised Domain Adaptation for Rotating Machinery Fault Diagnosis [`paper`](https://doi.org/10.1109/tim.2024.3476610) `TIM'24`
- Multi-source weighted source-free domain transfer method for rotating machinery fault diagnosis [`paper`](https://doi.org/10.1016/j.eswa.2023.121585) `Expert Systems with Applications'24`
- Reinforced fuzzy domain adaptation: Revolutionizing data-unaccessible rotating machinery fault diagnosis across multiple domains [`paper`](https://doi.org/10.1016/j.eswa.2024.124094) `Expert Systems with Applications'24`
- Semi-supervised source-free domain adaptation method via diffusive label propagation for rotating machinery fault diagnosis [`paper`](https://doi.org/10.1016/j.ress.2024.110408) `Reliability Engineering & System Safety'24`
- SFDA-T: A novel source-free domain adaptation method with strong generalization ability for fault diagnosis [`paper`](https://doi.org/10.1016/j.aei.2024.102903) `Advanced Engineering Informatics'24`
- Source-free cross-domain fault diagnosis of rotating machinery using the Siamese framework [`paper`](https://doi.org/10.1016/j.knosys.2024.112179) `Knowledge-Based Systems'24`
- Source-free domain adaptation for transferable remaining useful life prediction of machine considering source data absence [`paper`](https://doi.org/10.1016/j.ress.2024.110079) `Reliability Engineering & System Safety'24`
- Source-free domain adaptation method for fault diagnosis of rotation machinery under partial information [`paper`](https://doi.org/10.1016/j.ress.2024.110181) `Reliability Engineering & System Safety'24`
- Source-Free Domain Adaptation With Self-Supervised Learning for Nonintrusive Load Monitoring [`paper`](https://doi.org/10.1109/tim.2024.3480230) `TIM'24`
- Source-free Open-set Domain Adaptation Network for Emerging Fault Diagnosis of Planetary Gearbox [`paper`](https://doi.org/10.1109/i2mtc60896.2024.10561232) `I2MTC'24`
- Temporal Attention Source-Free Adaptation for Chemical Processes Fault Diagnosis [`paper`](https://doi.org/10.1109/tii.2023.3312409) `TII'24`
- Towards Efficient Multi-Domain Knowledge Fusion Adaptation via Low-Rank Reparameterization and Noisy Label Learning: Application to Source-Free Cross-Domain Fault Diagnosis in IIoT [`paper`](https://doi.org/10.1109/jiot.2024.3471410) `IEEE Internet of Things Journal'24`
- Uncertainty Estimation Pseudo-Labels Guided Source-Free Domain Adaptation for Cross-Domain Remaining Useful Life Prediction in IIoT [`paper`](https://doi.org/10.1109/jiot.2024.3464854) `IEEE Internet of Things Journal'24`
- Weighted Multiple Source-Free Domain Adaptation Ensemble Network in Intelligent Machinery Fault Diagnosis [`paper`](https://doi.org/10.1007/978-981-97-5495-3_16) `KSEM'24`

#### 2023

- Federated transfer learning in fault diagnosis under data privacy with target self-adaptation [`paper`](https://doi.org/10.1016/j.jmsy.2023.05.006) `Journal of Manufacturing Systems'23`
- Multiple Source-Free Domain Adaptation Network Based on Knowledge Distillation for Machinery Fault Diagnosis [`paper`](https://doi.org/10.1109/tim.2023.3292942) `TIM'23`
- Privacy-Preserving Adaptive Remaining Useful Life Prediction via Source-Free Domain Adaption [`paper`](https://doi.org/10.1109/tim.2023.3309381) [`code`](https://github.com/TL-UESTC/Privacy-Preserving-Adaptive-Remaining-Useful-Life-Prediction-via-Source-Free-Domain-Adaption) `TIM'23` [![Stars](https://img.shields.io/github/stars/TL-UESTC/Privacy-Preserving-Adaptive-Remaining-Useful-Life-Prediction-via-Source-Free-Domain-Adaption?style=social)](https://github.com/TL-UESTC/Privacy-Preserving-Adaptive-Remaining-Useful-Life-Prediction-via-Source-Free-Domain-Adaption)
- Single-source UDA for privacy-preserving intelligent fault diagnosis based on domain augmentation [`paper`](https://doi.org/10.1088/1361-6501/acf3ff) `Measurement Science and Technology'23`
- Source free unsupervised domain adaptation for electro-mechanical actuator fault diagnosis [`paper`](https://doi.org/10.1016/j.cja.2023.02.028) `Chinese Journal of Aeronautics'23`
- Source-Free Adaptation Diagnosis for Rotating Machinery [`paper`](https://doi.org/10.1109/tii.2022.3231414) `TII'23`
- Source-Free Cluster Adaptation for Privacy-Preserving Machinery Fault Diagnosis [`paper`](https://doi.org/10.1109/tim.2023.3312468) `TIM'23`
- Source-Free Cross-Domain State of Charge Estimation of Lithium-Ion Batteries at Different Ambient Temperatures [`paper`](https://doi.org/10.1109/tpel.2023.3251568) [`code`](https://github.com/DeepBCI/Deep-BCI) `IEEE Transactions on Power Electronics'23` [![Stars](https://img.shields.io/github/stars/DeepBCI/Deep-BCI?style=social)](https://github.com/DeepBCI/Deep-BCI)
- Source-free domain adaptation framework for fault diagnosis of rotation machinery under data privacy [`paper`](https://doi.org/10.1016/j.ress.2023.109468) `Reliability Engineering & System Safety'23`
- Source-free domain adaptation network for rolling bearing fault diagnosis [`paper`](https://doi.org/10.1109/icma57826.2023.10216194) `ICMA'23`
- Universal source-free domain adaptation method for cross-domain fault diagnosis of machines [`paper`](https://doi.org/10.1016/j.ymssp.2023.110159) `Mechanical Systems and Signal Processing'23`
- Unsupervised Continual Source-Free Network for Fault Diagnosis of Machines Under Multiple Diagnostic Domains [`paper`](https://doi.org/10.1109/jsen.2023.3256060) `IEEE Sensors Journal'23`

#### 2022

- Source-Free Domain Adaptation for Rotating Machinery Cross-Domain Fault Diagnosis with Neighborhood Reciprocity Clustering [`paper`](https://doi.org/10.1109/cac57257.2022.10055182) `CAC'22`
- Source-free Unsupervised Domain Adaptation for Privacy-Preserving Intelligent Fault Diagnosis [`paper`](https://doi.org/10.1109/icsmd57530.2022.10058437) `ICSMD'22`

### Speech & Audio

#### 2025

- Joint Source-Environment Adaptation of Data-Driven Underwater Acoustic Source Ranging Based on Model Uncertainty [`arxiv`](https://arxiv.org/abs/2503.23258) `arXiv'25`

#### 2024

- Confidence-aware Hypothesis Transfer Networks for Source-Free Cross-Corpus Speech Emotion Recognition [`paper`](https://doi.org/10.21437/interspeech.2024-1956) `INTERSPEECH'24`
- Emotion-Aware Contrastive Adaptation Network for Source-Free Cross-Corpus Speech Emotion Recognition [`paper`](https://doi.org/10.1109/icassp48485.2024.10446541) [`arxiv`](https://arxiv.org/abs/2401.12925) `ICASSP'24`
- Prompt Tuning for Audio Deepfake Detection: Computationally Efficient Test-time Domain Adaptation with Limited Target Dataset [`paper`](https://doi.org/10.21437/interspeech.2024-81) `INTERSPEECH'24`
- Self-Taught Recognizer: Toward Unsupervised Adaptation for Speech Foundation Models [`paper`](https://proceedings.neurips.cc/paper_files/paper/2024/hash/347110fb894281e5e937f6ccd998a6eb-Abstract-Conference.html) [`arxiv`](https://arxiv.org/abs/2405.14161) [`code`](https://github.com/YUCHEN005/STAR-Adapt) `NeurIPS'24` [![Stars](https://img.shields.io/github/stars/YUCHEN005/STAR-Adapt?style=social)](https://github.com/YUCHEN005/STAR-Adapt)
- Self-Train Before You Transcribe [`paper`](https://doi.org/10.21437/interspeech.2024-858) [`arxiv`](https://arxiv.org/abs/2406.12937) `INTERSPEECH'24`
- Source -Free Domain Adaptation for Speaker Verification in Data-Scarce Languages and Noisy Channels [`arxiv`](https://arxiv.org/abs/2406.05863) `arXiv'24`
- Source-Free Domain Adaptation for Optical Music Recognition [`paper`](https://doi.org/10.1007/978-3-031-70552-6_1) [`code`](https://github.com/OMR-PRAIG-UA-ES/SFDA-OMR) `ICDAR'24` [![Stars](https://img.shields.io/github/stars/OMR-PRAIG-UA-ES/SFDA-OMR?style=social)](https://github.com/OMR-PRAIG-UA-ES/SFDA-OMR)

#### 2023

- Adaptive Speech Recognition via Dual-Level Sequential Pseudo Labels [`paper`](https://doi.org/10.1145/3625343.3625366) `AIMLR'23`
- Consistency Based Unsupervised Self-Training for ASR Personalisation [`paper`](https://doi.org/10.1109/asru57964.2023.10389677) `ASRU'23`

### Natural Language Processing

#### 2025

- Composable Cross-prompt Essay Scoring by Merging Models [`paper`](https://doi.org/10.18653/v1/2025.emnlp-main.1240) [`arxiv`](https://arxiv.org/abs/2505.18548) `EMNLP'25`

#### 2024

- Improving Self-training with Prototypical Learning for Source-Free Domain Adaptation on Clinical Text [`paper`](https://doi.org/10.18653/v1/2024.bionlp-1.1) `BioNLP Workshop'24`
- Source-free Domain Adaptation for Aspect-based Sentiment Analysis [`paper`](https://doi.org/10.63317/45c7w9kmrfrd) `LREC'24`
- Source-Free Domain Adaptation for Question Answering with Masked Self-training [`paper`](https://doi.org/10.1162/tacl_a_00669) [`arxiv`](https://arxiv.org/abs/2212.09563) `Transactions of the Association for Computational Linguistics'24`
- Source-Free Unsupervised Domain Adaptation for Question Answering via Prompt-Assisted Self-learning [`paper`](https://doi.org/10.18653/v1/2024.findings-naacl.44) `Findings of NAACL'24`

#### 2023

- Knowledge Distillation with Source-free Unsupervised Domain Adaptation for BERT Model Compression [`paper`](https://doi.org/10.1109/cscwd57460.2023.10152760) `CSCWD'23`
- Leveraging Multiple Teachers for Test-Time Adaptation of Language-Guided Classifiers [`paper`](https://doi.org/10.18653/v1/2023.findings-emnlp.471) [`arxiv`](https://arxiv.org/abs/2311.07538) `Findings of EMNLP'23`
- Source-Free Unsupervised Domain Adaptation for Question Answering [`paper`](https://doi.org/10.1109/icassp49357.2023.10095248) `ICASSP'23`
- Test-time Adaptation for Machine Translation Evaluation by Uncertainty Minimization [`paper`](https://doi.org/10.18653/v1/2023.acl-long.47) `ACL'23`

#### 2022

- A Privacy-Preserving Unsupervised Domain Adaptation Framework for Clinical Text Analysis [`arxiv`](https://arxiv.org/abs/2201.07317) `arXiv'22`
- IDANI: Inference-time Domain Adaptation via Neuron-level Interventions [`paper`](https://doi.org/10.18653/v1/2022.deeplo-1.3) [`code`](https://github.com/technion-cs-nlp/idani) `DeepLo Workshop'22` [![Stars](https://img.shields.io/github/stars/technion-cs-nlp/idani?style=social)](https://github.com/technion-cs-nlp/idani)
- Unsupervised Cross-Lingual Transfer of Structured Predictors without Source Data [`paper`](https://doi.org/10.18653/v1/2022.naacl-main.149) [`code`](https://github.com/kmkurn/uxtspwsd) `NAACL'22` [![Stars](https://img.shields.io/github/stars/kmkurn/uxtspwsd?style=social)](https://github.com/kmkurn/uxtspwsd)

#### 2021

- PPT: Parsimonious Parser Transfer for Unsupervised Cross-Lingual Adaptation [`paper`](https://doi.org/10.18653/v1/2021.eacl-main.254) [`code`](https://github.com/kmkurn/ppt-eacl2021) `EACL'21` [![Stars](https://img.shields.io/github/stars/kmkurn/ppt-eacl2021?style=social)](https://github.com/kmkurn/ppt-eacl2021)
- SemEval-2021 Task 10: Source-Free Domain Adaptation for Semantic Processing [`paper`](https://doi.org/10.18653/v1/2021.semeval-1.42) `SemEval'21`
- The University of Arizona at SemEval-2021 Task 10: Applying Self-training, Active Learning and Data Augmentation to Source-free Domain Adaptation [`paper`](https://doi.org/10.18653/v1/2021.semeval-1.56) `SemEval'21`

#### 2020

- Rethinking domain adaptation for machine learning over clinical language [`paper`](https://doi.org/10.1093/jamiaopen/ooaa010) `JAMIA Open'20`

### Graphs

#### 2026

- Freeze, Prompt, and Adapt: A Framework for Source-free Unsupervised GNN Prompting [`arxiv`](https://arxiv.org/abs/2505.16903) `TMLR'26`
- Robust Cross Supervision With Target Mining for Source-Free Graph Domain Adaptation [`paper`](https://doi.org/10.1109/tkde.2026.3659905) `TKDE'26`
- USBD: Universal Structural Basis Distillation for Source-Free Graph Domain Adaptation [`paper`](https://doi.org/10.1145/3770855.3817842) [`arxiv`](https://arxiv.org/abs/2602.08431) `KDD'26`

#### 2025

- Aggregate to Adapt: Node-Centric Aggregation for Multi-Source-Free Graph Domain Adaptation [`paper`](https://doi.org/10.1145/3696410.3714605) [`code`](https://github.com/cszhangzhen/GraphATA) `WWW'25` [![Stars](https://img.shields.io/github/stars/cszhangzhen/GraphATA?style=social)](https://github.com/cszhangzhen/GraphATA)
- Matcha: Mitigating Graph Structure Shifts with Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2410.06976) `ICLR'25`

#### 2024

- Collaborate to Adapt: Source-Free Graph Domain Adaptation via Bi-directional Adaptation [`paper`](https://doi.org/10.1145/3589334.3645507) [`arxiv`](https://arxiv.org/abs/2403.01467) [`code`](https://github.com/cszhangzhen/GraphCTA) `WWW'24` [![Stars](https://img.shields.io/github/stars/cszhangzhen/GraphCTA?style=social)](https://github.com/cszhangzhen/GraphCTA)
- Rank and Align: Towards Effective Source-free Graph Domain Adaptation [`paper`](https://doi.org/10.24963/ijcai.2024/520) [`arxiv`](https://arxiv.org/abs/2408.12185) `IJCAI'24`
- Source Free Graph Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1145/3616855.3635802) `WSDM'24`

#### 2023

- FLOOD: A Flexible Invariant Learning Framework for Out-of-Distribution Generalization on Graphs [`paper`](https://doi.org/10.1145/3580305.3599355) `KDD'23`
- Privacy-Preserving Cross-Area Traffic Forecasting in ITS: A Transferable Spatial-Temporal Graph Neural Network Approach [`paper`](https://doi.org/10.1109/tits.2022.3215326) `TITS'23`

### Other Applications

#### 2025

- Contrastive Learning-Based Secure Unsupervised Domain Adaptation Framework and its Application in Cross-Factory Intelligent Manufacturing [`paper`](https://doi.org/10.1109/lra.2025.3557669) `IEEE Robotics and Automation Letters'25`
- Harmonizing Flows: Leveraging normalizing flows for unsupervised and source-free MRI harmonization [`paper`](https://doi.org/10.1016/j.media.2025.103483) [`arxiv`](https://arxiv.org/abs/2407.15717) [`code`](https://github.com/farzad-bz/Harmonizing-Flows) `MIA'25` [![Stars](https://img.shields.io/github/stars/farzad-bz/Harmonizing-Flows?style=social)](https://github.com/farzad-bz/Harmonizing-Flows)
- Progressive Contrastive Label Optimization for Source-Free Universal 3D Model Retrieval [`paper`](https://doi.org/10.1109/tcsvt.2024.3478740) `TCSVT'25`
- Reducing bias in source-free unsupervised domain adaptation for regression [`paper`](https://doi.org/10.1016/j.neunet.2025.107161) `Neural Networks'25`

#### 2024

- Align, Minimize and Diversify: A Source-Free Unsupervised Domain Adaptation Method for Handwritten Text Recognition [`arxiv`](https://arxiv.org/abs/2404.18260) `arXiv'24`
- Collaborative Contrastive Learning for Hypothesis Domain Adaptation [`paper`](https://doi.org/10.21437/interspeech.2024-1800) `INTERSPEECH'24`
- Deep Transductive Outlier Detection [`arxiv`](https://arxiv.org/abs/2404.03495) [`code`](https://anonymous.4open.science/r/doust-15EE/README.md) `arXiv'24`
- Discrepancy and Structure-Based Contrast for Test-Time Adaptive Retrieval [`paper`](https://doi.org/10.1109/tmm.2024.3381337) `TMM'24`
- Dual Test-time Training for Out-of-distribution Recommender System [`arxiv`](https://arxiv.org/abs/2407.15620) `arXiv'24`
- Exploring source-free domain adaption in multiple object tracking [`paper`](https://www.ite.or.jp/ken/paper/20240219GAMb/eng/) `ITE Technical Report'24`
- The Art of the Steal: Purloining Deep Learning Models Developed for an Ultrasound Scanner to a Competitor Machine [`arxiv`](https://arxiv.org/abs/2407.03512) `arXiv'24`
- Uncertainty guided test-time training for face forgery detection [`paper`](https://doi.org/10.1016/j.cviu.2024.104185) `CVIU'24`
- Wireless IoT Monitoring System in Hong Kong–Zhuhai–Macao Bridge and Edge Computing for Anomaly Detection [`paper`](https://doi.org/10.1109/jiot.2023.3300073) `IEEE Internet of Things Journal'24`

#### 2023

- Bootstrap Fine-Grained Vision-Language Alignment for Unified Zero-Shot Anomaly Localization [`arxiv`](https://arxiv.org/abs/2308.15939) `arXiv'23`
- DARTH: Holistic Test-time Adaptation for Multiple Object Tracking [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Segu_DARTH_Holistic_Test-time_Adaptation_for_Multiple_Object_Tracking_ICCV_2023_paper.html) [`code`](https://github.com/mattiasegu/darth) `ICCV'23` [![Stars](https://img.shields.io/github/stars/mattiasegu/darth?style=social)](https://github.com/mattiasegu/darth)
- In Search for a Generalizable Method for Source Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2302.06658) `ICML'23`
- POV: Prompt-Oriented View-Agnostic Learning for Egocentric Hand-Object Interaction in the Multi-view World [`paper`](https://doi.org/10.1145/3581783.3612484) `ACM MM'23`
- Source-Free Adaptive Gaze Estimation by Uncertainty Reduction [`paper`](https://doi.org/10.1109/cvpr52729.2023.02110) `CVPR'23`
- Test-Time Adaptation for Visual Document Understanding [`arxiv`](https://arxiv.org/abs/2206.07240) `TMLR'23`
- Train/Test-Time Adaptation with Retrieval [`paper`](https://doi.org/10.1109/cvpr52729.2023.01527) [`arxiv`](https://arxiv.org/abs/2303.14333) `CVPR'23`

#### 2022

- A Comparison of Strategies for Source-Free Domain Adaptation [`paper`](https://doi.org/10.18653/v1/2022.acl-long.572) [`code`](https://github.com/xinsu626/SourceFreeDomainAdaptation) `ACL'22` [![Stars](https://img.shields.io/github/stars/xinsu626/SourceFreeDomainAdaptation?style=social)](https://github.com/xinsu626/SourceFreeDomainAdaptation)
- An Unsupervised Domain Adaptation Method for Compressed Video Quality Enhancement [`paper`](https://doi.org/10.1109/iccwamtip56608.2022.10016616) `ICCWAMTIP'22`
- Free Lunch for Cross-Domain Occluded Face Recognition without Source Data [`paper`](https://doi.org/10.1109/icassp43922.2022.9746642) `ICASSP'22`
- scEMAIL: Universal and Source-Free Annotation Method for scRNA-Seq Data with Novel Cell-Type Perception [`paper`](https://doi.org/10.1016/j.gpb.2022.12.008) [`code`](https://github.com/aster-ww/scEMAIL) `Genomics, Proteomics & Bioinformatics'22` [![Stars](https://img.shields.io/github/stars/aster-ww/scEMAIL?style=social)](https://github.com/aster-ww/scEMAIL)
- Source-Free Domain Adaptation for Real-world Image Dehazing [`paper`](https://doi.org/10.1145/3503161.3548410) [`arxiv`](https://arxiv.org/abs/2207.06644) `ACM MM'22`
- Source-free Unsupervised Domain Adaptation for Blind Image Quality Assessment [`arxiv`](https://arxiv.org/abs/2207.08124) `arXiv'22`

#### 2021

- Keep Learning: Self-supervised Meta-learning for Learning from Inference [`paper`](https://doi.org/10.18653/v1/2021.eacl-main.6) `EACL'21`
- Matching Distributions between Model and Data: Cross-domain Knowledge Distillation for Unsupervised Domain Adaptation [`paper`](https://doi.org/10.18653/v1/2021.acl-long.421) `ACL'21`
- Sign Segmentation With Changepoint-Modulated Pseudo-Labelling [`paper`](https://openaccess.thecvf.com/content/CVPR2021W/ChaLearn/html/Renz_Sign_Segmentation_With_Changepoint-Modulated_Pseudo-Labelling_CVPRW_2021_paper.html) [`code`](https://github.com/RenzKa/sign-segmentation) `CVPR Workshops'21` [![Stars](https://img.shields.io/github/stars/RenzKa/sign-segmentation?style=social)](https://github.com/RenzKa/sign-segmentation)
- SS-SFDA: Self-Supervised Source-Free Domain Adaptation for Road Segmentation in Hazardous Environments [`paper`](https://openaccess.thecvf.com/content/ICCV2021W/AVVision/html/Kothandaraman_SS-SFDA_Self-Supervised_Source-Free_Domain_Adaptation_for_Road_Segmentation_in_Hazardous_ICCVW_2021_paper.html) [`code`](https://github.com/divyakraman/SS-SFDA-Self-Supervised-Source-Free-Domain-Adaptation-for-Road-Segmentation-in-Hazardous-Environme) `ICCV Workshops'21` [![Stars](https://img.shields.io/github/stars/divyakraman/SS-SFDA-Self-Supervised-Source-Free-Domain-Adaptation-for-Road-Segmentation-in-Hazardous-Environme?style=social)](https://github.com/divyakraman/SS-SFDA-Self-Supervised-Source-Free-Domain-Adaptation-for-Road-Segmentation-in-Hazardous-Environme)

## Settings & Extensions

### Test-Time Adaptation (TTA)

#### 2026

- Blocking the Leakage: Manifold-Aware Gradient Projection for Long-Horizon Test-Time Adaptation [`paper`](https://proceedings.mlr.press/v306/xiong26l.html) `ICML'26`
- Cross-Architecture Adaptation: Cloud-Edge Continual Test-Time Adaptation with Dynamic Sampling and Heterogeneous Distillation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Cross-Architecture_Adaptation_Cloud-Edge_Continual_Test-Time_Adaptation_with_Dynamic_Sampling_and_CVPR_2026_paper.html) `CVPR'26`
- Dance Across Shifts: Forward-Facilitation Continual Test-Time Adaptation through Dynamic Style Bridging [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_Dance_Across_Shifts_Forward-Facilitation_Continual_Test-Time_Adaptation_through_Dynamic_Style_CVPR_2026_paper.html) [`dataset`](https://huggingface.co/datasets/Adaptation99/DAS_SYN_DATASET) [`code`](https://github.com/z1358/DAS) `CVPR'26` [![Stars](https://img.shields.io/github/stars/z1358/DAS?style=social)](https://github.com/z1358/DAS)
- Discriminator-Guided Adaptive Diffusion for Source-Free Test-Time Adaptation under Image Corruptions [`arxiv`](https://arxiv.org/abs/2604.23636) `ICPR'26`
- Distill Once, Adapt Life-Long: Exploring Dataset Distillation for Continual Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2606.20196) `ECCV'26`
- Leveraging Pathology Co-occurrence for Test-Time Adaptation in Chest X-Ray Diagnosis [`paper`](https://doi.org/10.1007/978-3-032-38072-2_32) [`arxiv`](https://arxiv.org/abs/2607.03715) `MICCAI'26`
- MIRA: Mutual Information guided calibration for Reliable Test-Time Adaptation [`paper`](https://neurips.cc/virtual/2026/poster/148843) [`arxiv`](https://arxiv.org/abs/2611.02003) `NeurIPS'26`
- Prototype-Rectified Iterative Self-supervised Manifold Denoising under Severe Acoustic Shift [`paper`](https://doi.org/10.1145/3799682.3840694) [`arxiv`](https://arxiv.org/abs/2608.15037) `CIKM'26`
- Ramen: Robust Test-Time Adaptation of Vision-Language Models with Active Sample Selection [`paper`](https://doi.org/10.1109/cvprf71909.2026.00922) [`arxiv`](https://arxiv.org/abs/2604.21728) [`code`](https://github.com/baowenxuan/Ramen) `Findings of CVPR'26` [![Stars](https://img.shields.io/github/stars/baowenxuan/Ramen?style=social)](https://github.com/baowenxuan/Ramen)
- SaTeen: Learning Structural Alignment for Continual Test-Time Adaptation [`paper`](https://proceedings.mlr.press/v306/liu26gh.html) [`code`](https://github.com/scienceliuc/SaTeen) `ICML'26` [![Stars](https://img.shields.io/github/stars/scienceliuc/SaTeen?style=social)](https://github.com/scienceliuc/SaTeen)
- Source-Free Controlled Adaptation of Teachers for Continual Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2607.23735) `arXiv'26`
- TestMate: Test-Time Domain Adaptation Aided by Lightweight Vision Foundation Model [`arxiv`](https://arxiv.org/abs/2607.03810) `arXiv'26`
- Test-Time Adaptation without Source Data for Out-of-Domain Bioactivity Prediction [`paper`](https://iclr.cc/virtual/2026/poster/10011942) `ICLR'26`
- The Golden Subspace: Where Efficiency Meets Generalization in Continual Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_The_Golden_Subspace_Where_Efficiency_Meets_Generalization_in_Continual_Test-Time_CVPR_2026_paper.html) [`code`](https://github.com/AIGNLAI/GOLD) `CVPR'26` [![Stars](https://img.shields.io/github/stars/AIGNLAI/GOLD?style=social)](https://github.com/AIGNLAI/GOLD)
- TiME: Test-Time Mixture-of-Experts Routing via Asymmetric CO-Optimal Transport for Continual Test-Time Adaptation [`paper`](https://proceedings.mlr.press/v306/liu26ec.html) [`code`](https://github.com/coyil-hub/TiME) `ICML'26` [![Stars](https://img.shields.io/github/stars/coyil-hub/TiME?style=social)](https://github.com/coyil-hub/TiME)
- Topology-Aware Optimal Transport for Source-Free Test-Time Adaptation in Anomaly Segmentation [`paper`](https://neurips.cc/virtual/2026/poster/150154) [`arxiv`](https://arxiv.org/abs/2601.20333) `NeurIPS'26`
- When and Where to Reset Matters for Long-Term Test-Time Adaptation [`paper`](https://iclr.cc/virtual/2026/poster/10011949) [`code`](https://github.com/YonseiML/asr) `ICLR'26` [![Stars](https://img.shields.io/github/stars/YonseiML/asr?style=social)](https://github.com/YonseiML/asr)

#### 2025

- Backpropagation-Free Test-Time Adaptation via Probabilistic Gaussian Alignment [`paper`](https://neurips.cc/virtual/2025/poster/115767) [`code`](https://github.com/AIM-SKKU/ADAPT) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/AIM-SKKU/ADAPT?style=social)](https://github.com/AIM-SKKU/ADAPT)
- Bayesian Weight Enhancement with Steady-State Adaptation for Test-time Adaptation in Dynamic Environments [`paper`](https://proceedings.mlr.press/v267/lee25b.html) `ICML'25`
- Class-aware Domain Knowledge Fusion and Fission for Continual Test-Time Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/50c456f7c4c22fc4f203f94eeb62fc3d-Abstract-Conference.html) [`code`](https://github.com/zhoujiahuan1991/NeurIPS2025-KFF) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/zhoujiahuan1991/NeurIPS2025-KFF?style=social)](https://github.com/zhoujiahuan1991/NeurIPS2025-KFF)
- DPCore: Dynamic Prompt Coreset for Continual Test-Time Adaptation [`paper`](https://proceedings.mlr.press/v267/zhang25bf.html) [`code`](https://github.com/yunbeizhang/DPCore) `ICML'25` [![Stars](https://img.shields.io/github/stars/yunbeizhang/DPCore?style=social)](https://github.com/yunbeizhang/DPCore)
- Hybrid-TTA: Continual Test-time Adaptation via Dynamic Domain Shift Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Park_Hybrid-TTA_Continual_Test-time_Adaptation_via_Dynamic_Domain_Shift_Detection_ICCV_2025_paper.html) [`code`](https://github.com/hhhyyeee/Hybrid-TTA) `ICCV'25` [![Stars](https://img.shields.io/github/stars/hhhyyeee/Hybrid-TTA?style=social)](https://github.com/hhhyyeee/Hybrid-TTA)
- Lifelong Test-Time Adaptation via Online Learning in Tracked Low-Dimensional Subspace [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1b6f528fe522a956dce80d5b98be8cd5-Abstract-Conference.html) [`code`](https://github.com/ThunderDavid/LCoTTA) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/ThunderDavid/LCoTTA?style=social)](https://github.com/ThunderDavid/LCoTTA)
- Maintaining Consistent Inter-Class Topology in Continual Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Ni_Maintaining_Consistent_Inter-Class_Topology_in_Continual_Test-Time_Adaptation_CVPR_2025_paper.html) [`code`](https://github.com/Successybbdwm/TCA) `CVPR'25` [![Stars](https://img.shields.io/github/stars/Successybbdwm/TCA?style=social)](https://github.com/Successybbdwm/TCA)
- PAID: Pairwise Angular-Invariant Decomposition for Continual Test-Time Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/44956951349095f74492a5471128a7e0-Abstract-Conference.html) [`code`](https://github.com/wangkunyu241/PAID) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/wangkunyu241/PAID?style=social)](https://github.com/wangkunyu241/PAID)
- Purge-Gate: Backpropagation-Free Test-Time Adaptation for Point Clouds Classification via Token Purging [`paper`](https://doi.org/10.1109/iccv51701.2025.02566) [`arxiv`](https://arxiv.org/abs/2509.09785) `ICCV'25`
- Ranked Entropy Minimization for Continual Test-Time Adaptation [`paper`](https://proceedings.mlr.press/v267/han25e.html) [`code`](https://github.com/pilsHan/rem) `ICML'25` [![Stars](https://img.shields.io/github/stars/pilsHan/rem?style=social)](https://github.com/pilsHan/rem)
- ReservoirTTA: Prolonged Test-time Adaptation for Evolving and Recurring Domains [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5bbad04316ed2f2be0f1304d50fe8283-Abstract-Conference.html) [`code`](https://github.com/LTS5/ReservoirTTA) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/LTS5/ReservoirTTA?style=social)](https://github.com/LTS5/ReservoirTTA)
- RobIA: Robust Instance-aware Continual Test-time Adaptation for Deep Stereo [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/4241fec6e94221526b0a9b24828bb774-Abstract-Conference.html) [`code`](https://github.com/0ju-un/RobIA) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/0ju-un/RobIA?style=social)](https://github.com/0ju-un/RobIA)
- SloMo-Fast: Slow-Momentum and Fast-Adaptive Teachers for Source-Free Continual Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2511.18468) `arXiv'25`
- SPACE: SPike-Aware Consistency Enhancement for Test-Time Adaptation in Spiking Neural Networks [`paper`](https://doi.org/10.52202/085713-1437) [`arxiv`](https://arxiv.org/abs/2504.02298) [`code`](https://github.com/ethanxyluo/SPACE) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/ethanxyluo/SPACE?style=social)](https://github.com/ethanxyluo/SPACE)
- Test-Time Adaptation by Causal Trimming [`arxiv`](https://arxiv.org/abs/2510.11133) [`code`](https://github.com/NancyQuris/TACT) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/NancyQuris/TACT?style=social)](https://github.com/NancyQuris/TACT)
- Uncertainty-Calibrated Test-Time Model Adaptation Without Forgetting [`paper`](https://doi.org/10.1109/tpami.2025.3560696) `TPAMI'25`

#### 2024

- Addressing Data Distribution Shifts in Online Machine Learning Powered Smart City Applications Using Augmented Test-Time Adaptation [`paper`](https://doi.org/10.1109/iotm.001.2300135) [`arxiv`](https://arxiv.org/abs/2211.01315) `IEEE Internet of Things Magazine'24`
- Category-Aware Test-Time Training Domain Adaptation [`paper`](https://doi.org/10.1109/cai59869.2024.00065) `CAI'24`
- Cross-Device Collaborative Test-Time Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2024/file/de0e668df3fe63ec89e5a7e68f3d350f-Paper-Conference.pdf) [`code`](https://github.com/Cascol-Chen/COLA) `NeurIPS'24` [![Stars](https://img.shields.io/github/stars/Cascol-Chen/COLA?style=social)](https://github.com/Cascol-Chen/COLA)
- L-TTA: Lightweight Test-Time Adaptation Using a Versatile Stem Layer [`paper`](https://proceedings.neurips.cc/paper_files/paper/2024/file/458d9f2dd5c7565af60143630dc62f10-Paper-Conference.pdf) `NeurIPS'24`
- PCoTTA: Continual Test-Time Adaptation for Multi-Task Point Cloud Understanding [`arxiv`](https://arxiv.org/abs/2411.00632) [`code`](https://github.com/Jinec98/PCoTTA) `NeurIPS'24` [![Stars](https://img.shields.io/github/stars/Jinec98/PCoTTA?style=social)](https://github.com/Jinec98/PCoTTA)
- Protected Test-Time Adaptation via Online Entropy Matching: A Betting Approach [`paper`](https://neurips.cc/virtual/2024/poster/93486) `NeurIPS'24`

#### 2023

- DELTA: Degradation-Free Fully Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2301.13018) `ICLR'23`
- EcoTTA: Memory-Efficient Continual Test-Time Adaptation via Self-Distilled Regularization [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Song_EcoTTA_Memory-Efficient_Continual_Test-Time_Adaptation_via_Self-Distilled_Regularization_CVPR_2023_paper.html) `CVPR'23`
- SODA: Robust Training of Test-Time Data Adaptors [`paper`](https://doi.org/10.52202/075280-1910) [`arxiv`](https://arxiv.org/abs/2310.11093) `NeurIPS'23`
- Tackling Model Mismatch with Mixup Regulated Test-Time Training [`paper`](https://doi.org/10.1109/dsaa60987.2023.10302565) `DSAA'23`
- Towards Stable Test-Time Adaptation in Dynamic Wild World (SAR) [`arxiv`](https://arxiv.org/abs/2302.12400) `ICLR'23`

#### 2022

- Continual Test-Time Domain Adaptation (CoTTA) [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Continual_Test-Time_Domain_Adaptation_CVPR_2022_paper.html) [`code`](https://github.com/qinenergy/cotta) `CVPR'22` [![Stars](https://img.shields.io/github/stars/qinenergy/cotta?style=social)](https://github.com/qinenergy/cotta)
- Contrastive Test-Time Adaptation (AdaContrast) [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Chen_Contrastive_Test-Time_Adaptation_CVPR_2022_paper.html) [`code`](https://github.com/DianCh/AdaContrast) `CVPR'22` [![Stars](https://img.shields.io/github/stars/DianCh/AdaContrast?style=social)](https://github.com/DianCh/AdaContrast)
- Domain Alignment Meets Fully Test-Time Adaptation [`arxiv`](https://arxiv.org/abs/2207.04185) [`code`](https://github.com/kowshikthopalli/CATTAn) `arXiv'22` [![Stars](https://img.shields.io/github/stars/kowshikthopalli/CATTAn?style=social)](https://github.com/kowshikthopalli/CATTAn)
- Efficient Test-Time Model Adaptation without Forgetting (EATA) [`paper`](https://proceedings.mlr.press/v162/niu22a.html) [`code`](https://github.com/mr-eggplant/EATA) `ICML'22` [![Stars](https://img.shields.io/github/stars/mr-eggplant/EATA?style=social)](https://github.com/mr-eggplant/EATA)
- MEMO: Test Time Robustness via Adaptation and Augmentation [`arxiv`](https://arxiv.org/abs/2110.09506) `NeurIPS'22`
- NOTE: Robust Continual Test-time Adaptation Against Temporal Correlation [`arxiv`](https://arxiv.org/abs/2208.05117) `NeurIPS'22`

#### 2021

- Tent: Fully Test-Time Adaptation by Entropy Minimization [`arxiv`](https://arxiv.org/abs/2006.10726) `ICLR'21`
- TTT++: When Does Self-Supervised Test-Time Training Fail or Thrive? [`paper`](https://proceedings.neurips.cc/paper_files/paper/2021/hash/b618c3210e934362ac261db280128c22-Abstract.html) [`code`](https://github.com/vita-epfl/ttt-plus-plus) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/vita-epfl/ttt-plus-plus?style=social)](https://github.com/vita-epfl/ttt-plus-plus)

### Open-Set / Class Distribution Shift

#### 2026

- Back to Source: Open-Set Continual Test-Time Adaptation via Domain Compensation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Back_to_Source_Open-Set_Continual_Test-Time_Adaptation_via_Domain_Compensation_CVPR_2026_paper.html) [`dataset`](https://huggingface.co/datasets/ekyleyang/DOCO-LAION-C) [`code`](https://github.com/ekyle0522/DOCO) `CVPR'26` [![Stars](https://img.shields.io/github/stars/ekyle0522/DOCO?style=social)](https://github.com/ekyle0522/DOCO)
- Beyond Retraining: Training-Free Unknown Class Filtering for Source-Free Open Set Domain Adaptation of Vision-Language Models [`paper`](https://doi.org/10.1609/aaai.v40i28.39495) [`arxiv`](https://arxiv.org/abs/2504.14224) `AAAI'26`
- Exploring Generic Knowledge and Reactivating Source Model for Source-Free Universal Domain Adaptation [`paper`](https://doi.org/10.1109/TMM.2026.3651024) `TMM'26`
- LFM: Leveraging Foundation Models for Source-Free Universal Domain Adaptation [`arxiv`](https://arxiv.org/abs/2607.17653) `TMM'26`
- Open-Set Test-Time Adaptation in VLMs via Noise-Immune Self-Purification [`paper`](https://doi.org/10.24963/ijcai.2026/477) [`code`](https://github.com/njustkmg/IJCAI26-NISP) `IJCAI'26` [![Stars](https://img.shields.io/github/stars/njustkmg/IJCAI26-NISP?style=social)](https://github.com/njustkmg/IJCAI26-NISP)
- Uncertainty-guided Open-Set Source-Free Unsupervised Domain Adaptation with Target-private Class Segregation [`paper`](https://doi.org/10.1007/s11263-025-02683-1) `IJCV'26`

#### 2025

- Active source-free open-set domain adaptation [`paper`](https://doi.org/10.1016/j.knosys.2025.114342) `Knowledge-Based Systems'25`
- ADU: Adaptive Detection of Unknown Categories in Black-Box Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Lai_ADU_Adaptive_Detection_of_Unknown_Categories_in_Black-Box_Domain_Adaptation_CVPR_2025_paper.html) `CVPR'25`
- Analysis of Pseudo-Labeling for Online Source-Free Universal Domain Adaptation [`arxiv`](https://arxiv.org/abs/2504.11992) `EUSIPCO'25`
- Distinguish Then Exploit: Source-free Open Set Domain Adaptation via Weight Barcode Estimation and Sparse Label Assignment [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_Distinguish_Then_Exploit_Source-free_Open_Set_Domain_Adaptation_via_Weight_CVPR_2025_paper.html) [`pdf`](https://openaccess.thecvf.com/content/CVPR2025/papers/Liu_Distinguish_Then_Exploit_Source-free_Open_Set_Domain_Adaptation_via_Weight_CVPR_2025_paper.pdf) `CVPR'25`
- DM-POSA: Enhancing Open-World Test-Time Adaptation with Dual-Mode Matching and Prompt-Based Open Set Adaptation [`paper`](https://doi.org/10.24963/ijcai.2025/790) `IJCAI'25`
- Dynamic Target Distribution Estimation for Source-Free Open-Set Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v39i21.34380) `AAAI'25`
- ESBN: Estimation Shift of Batch Normalization for Source-free Universal Domain Adaptation [`paper`](https://doi.org/10.24963/ijcai.2025/155) `IJCAI'25`
- GLC++: Source-Free Universal Domain Adaptation Through Global-Local Clustering and Contrastive Affinity Learning [`paper`](https://doi.org/10.1109/tpami.2025.3593669) [`code`](https://github.com/sii-pilab/GLC-plus) `TPAMI'25` [![Stars](https://img.shields.io/github/stars/sii-pilab/GLC-plus?style=social)](https://github.com/sii-pilab/GLC-plus)
- Gradient-Based Sample Selection for Black-Box Universal Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v39i16.33881) `AAAI'25`
- Memory-Efficient Pseudo-Labeling for Online Source-Free Universal Domain Adaptation using a Gaussian Mixture Model [`paper`](https://doi.org/10.1109/wacv61041.2025.00626) [`arxiv`](https://arxiv.org/abs/2407.14208) [`code`](https://github.com/pascalschlachter/GMM) `WACV'25` [![Stars](https://img.shields.io/github/stars/pascalschlachter/GMM?style=social)](https://github.com/pascalschlachter/GMM)
- OOD-Barrier: Build a Middle-Barrier for Open-Set Single-Image Test Time Adaptation via Vision Language Models [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/dd391150be8cec625434323f6b1f9d14-Abstract-Conference.html) `NeurIPS'25`
- Open-Set Domain Adaptation with Visual-Language Foundation Models [`paper`](https://doi.org/10.1016/j.cviu.2024.104230) [`arxiv`](https://arxiv.org/abs/2307.16204) `CVIU'25`
- Recall and Refine: A Simple but Effective Source-free Open-set Domain Adaptation Framework [`arxiv`](https://arxiv.org/abs/2411.12558) `TMLR'25`
- Separation of Unknown Features and Samples for Unbiased Source-free Open Set Domain Adaptation [`paper`](https://doi.org/10.1016/j.patcog.2025.111661) `Pattern Recognition'25`
- Towards Robust Multimodal Open-set Test-time Adaptation via Adaptive Entropy-aware Optimization [`paper`](https://iclr.cc/virtual/2025/poster/28748) [`code`](https://github.com/donghao51/AEO) `ICLR'25` [![Stars](https://img.shields.io/github/stars/donghao51/AEO?style=social)](https://github.com/donghao51/AEO)

#### 2024

- COCA: Classifier-Oriented Calibration via Textual Prototype for Source-Free Universal Domain Adaptation [`paper`](https://doi.org/10.1007/978-981-96-0963-5_20) [`arxiv`](https://arxiv.org/abs/2308.10450) [`code`](https://github.com/XHomL/COCA) `ACCV'24` [![Stars](https://img.shields.io/github/stars/XHomL/COCA?style=social)](https://github.com/XHomL/COCA)
- Distill-SODA: Distilling Self-Supervised Vision Transformer for Source-Free Open-Set Domain Adaptation in Computational Pathology [`paper`](https://doi.org/10.1109/tmi.2024.3355645) [`arxiv`](https://arxiv.org/abs/2307.04596) `TMI'24`
- LEAD: Learning Decomposition for Source-free Universal Domain Adaptation [`paper`](https://doi.org/10.1109/cvpr52733.2024.02202) [`arxiv`](https://arxiv.org/abs/2403.03421) [`code`](https://github.com/ispc-lab/LEAD) `CVPR'24` [![Stars](https://img.shields.io/github/stars/ispc-lab/LEAD?style=social)](https://github.com/ispc-lab/LEAD)
- Robust Nearest Neighbors for Source-Free Domain Adaptation under Class Distribution Shift [`paper`](https://eccv.ecva.net/virtual/2024/poster/833) [`code`](https://github.com/CyberAgentAILab/Robust_Nearest_Neighbors_SFDA-CDS) `ECCV'24` [![Stars](https://img.shields.io/github/stars/CyberAgentAILab/Robust_Nearest_Neighbors_SFDA-CDS?style=social)](https://github.com/CyberAgentAILab/Robust_Nearest_Neighbors_SFDA-CDS)
- Unknown Sample Discovery for Source Free Open Set Domain Adaptation [`paper`](https://doi.org/10.1109/cvprw63382.2024.00113) [`arxiv`](https://arxiv.org/abs/2312.03767) `CVPR Workshops'24`
- Unveiling the Unknown: Unleashing the Power of Unknown to Known in Open-Set Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Wan_Unveiling_the_Unknown_Unleashing_the_Power_of_Unknown_to_Known_CVPR_2024_paper.pdf) [`code`](https://github.com/xdwfl/UPUK) `CVPR'24` [![Stars](https://img.shields.io/github/stars/xdwfl/UPUK?style=social)](https://github.com/xdwfl/UPUK)
- USDAP: universal source-free domain adaptation based on prompt learning [`paper`](https://doi.org/10.1117/1.jei.33.5.053015) `Journal of Electronic Imaging'24`

#### 2023

- Attention-Bridging TS Fuzzy Rules for Universal Multi-Domain Adaptation Without Source Data [`paper`](https://doi.org/10.1109/fuzz52849.2023.10309671) `FUZZ'23`
- Collaborative Learning of Diverse Experts for Source-free Universal Domain Adaptation [`paper`](https://doi.org/10.1145/3581783.3612211) `ACM MM'23`
- E2: Entropy Discrimination and Energy Optimization for Source-free Universal Domain Adaptation [`paper`](https://doi.org/10.1109/icme55011.2023.00460) `ICME'23`
- Universal Model Adaptation by Style Augmented Open-set Consistency [`paper`](https://doi.org/10.1007/s10489-023-04731-0) `Applied Intelligence'23`
- Universal Semi-supervised Model Adaptation via Collaborative Consistency Training [`arxiv`](https://arxiv.org/abs/2307.03449) `arXiv'23`
- Unknown Class Feature Transformation for Open Set Domain Adaptation Without Source Data [`paper`](https://doi.org/10.1109/icip49359.2023.10222226) `ICIP'23`

#### 2022

- Source-Free Progressive Graph Learning for Open-Set Domain Adaptation [`arxiv`](https://arxiv.org/abs/2202.06174) [`code`](https://github.com/Luoyadan/SF-PGL) `arXiv'22` [![Stars](https://img.shields.io/github/stars/Luoyadan/SF-PGL?style=social)](https://github.com/Luoyadan/SF-PGL)

#### 2021

- Open-Set Hypothesis Transfer With Semantic Consistency [`paper`](https://doi.org/10.1109/tip.2021.3093393) `TIP'21`
- Providing Domain Specific Model via Universal No Data Exchange Domain Adaptation [`paper`](https://doi.org/10.1088/1742-6596/1827/1/012154) `Journal of Physics: Conference Series'21`
- UMAD: Universal Model Adaptation under Domain and Category Shift [`arxiv`](https://arxiv.org/abs/2112.08553) `arXiv'21`

#### 2020

- Towards Inheritable Models for Open-Set Domain Adaptation [`paper`](https://openaccess.thecvf.com/content_CVPR_2020/html/Kundu_Towards_Inheritable_Models_for_Open-Set_Domain_Adaptation_CVPR_2020_paper.html) [`code`](https://github.com/val-iisc/InheriTune) `CVPR'20` [![Stars](https://img.shields.io/github/stars/val-iisc/InheriTune?style=social)](https://github.com/val-iisc/InheriTune)
- Universal Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content_CVPR_2020/html/Kundu_Universal_Source-Free_Domain_Adaptation_CVPR_2020_paper.html) `CVPR'20`

### Continual / Class-Incremental SFDA

#### 2026

- Generalized Incremental Learning under Concept Drift across Evolving Data Streams [`paper`](https://doi.org/10.1145/3774904.3792379) [`arxiv`](https://arxiv.org/abs/2506.05736) `WWW'26`
- GMM-COMET: Continual Source-Free Universal Domain Adaptation via a Mean Teacher and Gaussian Mixture Model-Based Pseudo-Labeling [`arxiv`](https://arxiv.org/abs/2601.11161) `arXiv'26`

#### 2025

- A novel method for surface defect inspection: Unsupervised continual learning for gradually varying domains [`paper`](https://doi.org/10.1016/j.engappai.2025.111150) `Engineering Applications of Artificial Intelligence'25`
- CLMS: Bridging domain gaps in medical imaging segmentation with source-free continual learning for robust knowledge transfer and adaptation [`paper`](https://doi.org/10.1016/j.media.2024.103404) `MIA'25`
- Multi-Granularity Class Prototype Topology Distillation for Class-Incremental Source-Free Unsupervised Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Deng_Multi-Granularity_Class_Prototype_Topology_Distillation_for_Class-Incremental_Source-Free_Unsupervised_Domain_CVPR_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2411.16064) `CVPR'25`
- Quantifying Samples with Invariance for Source-Free Class Incremental Domain Adaptation [`paper`](https://doi.org/10.1145/3746027.3755053) `ACM MM'25`
- SCoDA: Self-supervised Continual Domain Adaptation [`paper`](https://doi.org/10.1145/3774521.3774553) [`arxiv`](https://arxiv.org/abs/2509.09935) `ICVGIP'25`

#### 2024

- Continual Domain Adversarial Adaptation via Double-Head Discriminators [`arxiv`](https://arxiv.org/abs/2402.03588) `arXiv'24`
- Continual Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1007/978-981-97-1025-6_5) [`arxiv`](https://arxiv.org/abs/2304.07374) `Machine Learning: Foundations, Methodologies, and Applications'24`
- Continual Unsupervised Domain Adaptation in Data-Constrained Environments [`paper`](https://doi.org/10.1109/tai.2022.3233791) `TAI'24`
- Continuous Unsupervised Domain Adaptation Using Stabilized Representations and Experience Replay [`arxiv`](https://arxiv.org/abs/2402.00580) [`code`](https://github.com/rostami-m/LDACID) `arXiv'24` [![Stars](https://img.shields.io/github/stars/rostami-m/LDACID?style=social)](https://github.com/rostami-m/LDACID)
- Source-Free Continual Adaptive Learning With Limited Labels on Evolving Data Drifts [`paper`](https://doi.org/10.1109/icip51287.2024.10648016) `ICIP'24`

#### 2023

- Complementary Domain Adaptation and Generalization for Unsupervised Continual Domain Shift Learning [`paper`](https://doi.org/10.1109/iccv51070.2023.01051) [`arxiv`](https://arxiv.org/abs/2303.15833) `ICCV'23`
- Continual domain adaptation through knowledge distillation [`paper`](https://scholarworks.rit.edu/theses/11545/) `Master Thesis'23`
- Continual Domain Adaptation through Pruning-aided Domain-specific Weight Modulation [`paper`](https://doi.org/10.1109/cvprw59228.2023.00244) [`arxiv`](https://arxiv.org/abs/2304.07560) [`code`](https://github.com/PrasannaB29/PACDA) `CVPR Workshops'23` [![Stars](https://img.shields.io/github/stars/PrasannaB29/PACDA?style=social)](https://github.com/PrasannaB29/PACDA)
- CoSDA: Continual Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2304.06627) `ICLR'23`
- Generative appearance replay for continual unsupervised domain adaptation [`arxiv`](https://arxiv.org/abs/2301.01211) `arXiv'23`
- Robust Batch Relation Preserving for Lifelong Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/ieir59294.2023.10391241) `IEIR'23`

#### 2021

- Lifelong Domain Adaptation via Consolidated Internal Distribution [`paper`](https://proceedings.neurips.cc/paper_files/paper/2021/hash/5caf41d62364d5b41a893adc1a9dd5d4-Abstract.html) [`code`](https://openreview.net/forum?id=lpW-UP8VKcg) `NeurIPS'21`

### Multi-Source SFDA

#### 2025

- Adaptive integrated weight unsupervised multi-source domain adaptation without source data [`paper`](https://doi.org/10.1007/s40747-025-01871-3) `Complex & Intelligent Systems'25`
- Consistency-guided Multi-Source-Free Domain Adaptation [`paper`](https://doi.org/10.1016/j.engappai.2024.109497) `Engineering Applications of Artificial Intelligence'25`
- Multi source-free domain adaptation based on pseudo-label knowledge mining [`paper`](https://doi.org/10.1016/j.patrec.2024.11.014) `Pattern Recognition Letters'25`
- Mutual supervision multi-source-free domain adaptation of image classification [`paper`](https://doi.org/10.1016/j.asoc.2025.113479) `Applied Soft Computing'25`
- Selection, Ensemble, and Adaptation: Advancing Multi-Source-Free Domain Adaptation via Architecture Zoo [`paper`](https://doi.org/10.1109/TPAMI.2025.3593943) `TPAMI'25`

#### 2024

- Agile Multi-Source-Free Domain Adaptation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/29272) `AAAI'24`
- Evidential Multi-Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2024.3361978) [`code`](https://github.com/SPIresearch/EAAF) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/SPIresearch/EAAF?style=social)](https://github.com/SPIresearch/EAAF)
- Multi-source-free Domain Adaptation via Uncertainty-aware Adaptive Distillation [`paper`](https://doi.org/10.1109/isbi56570.2024.10635548) [`arxiv`](https://arxiv.org/abs/2402.06213) `ISBI'24`
- Privacy-preserving multi-source semi-supervised domain adaptation for seizure prediction [`paper`](https://doi.org/10.1007/s11571-023-10026-4) `Cognitive Neurodynamics'24`
- SepRep-Net: Multi-source Free Domain Adaptation via Model Separation and Reparameterization [`paper`](https://arxiv.org/abs/2402.08249) `arXiv'24`

#### 2023

- Discriminability and Transferability Estimation: A Bayesian Source Importance Estimation Approach for Multi-Source-Free Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v37i6.25946) `AAAI'23`
- FREEDOM: Target Label & Source Data & Domain Information-Free Multi-Source Domain Adaptation for Unsupervised Personalization [`arxiv`](https://arxiv.org/abs/2307.02493) `arXiv'23`
- Misalignment-Free Relation Aggregation for Multi-Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/ICCVW60793.2023.00466) `ICCV Workshops'23`
- On Balancing Bias and Variance in Unsupervised Multi-Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2202.00796) `ICML'23`
- Target-Discriminability-Induced Multi-Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/icip49359.2023.10222016) `ICIP'23`
- Transformer-Based Multi-Source Domain Adaptation Without Source Data [`paper`](https://doi.org/10.1109/ijcnn54540.2023.10191276) `IJCNN'23`

#### 2021

- Confident Anchor-Induced Multi-Source Free Domain Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2021/hash/168908dd3227b8358eababa07fcaf091-Abstract.html) [`code`](https://github.com/Learning-group123/CAiDA) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/Learning-group123/CAiDA?style=social)](https://github.com/Learning-group123/CAiDA)
- Secure Domain Adaptation with Multiple Sources [`arxiv`](https://arxiv.org/abs/2106.12124) `arXiv'21`
- Unsupervised Multi-Source Domain Adaptation Without Access to Source Data [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Ahmed_Unsupervised_Multi-Source_Domain_Adaptation_Without_Access_to_Source_Data_CVPR_2021_paper.html) `CVPR'21`

#### 2020

- Unsupervised Domain Expansion from Multiple Sources [`arxiv`](https://arxiv.org/abs/2005.12544) `arXiv'20`

### Federated SFDA

#### 2026

- FedPAT: Federated Test-Time Adaptation via Prototype Affinity Topology [`paper`](https://proceedings.mlr.press/v306/guo26m.html) `ICML'26`
- FedSCAl: Leveraging Server and Client Alignment for Unsupervised Federated Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/WACV61042.2026.00400) [`arxiv`](https://arxiv.org/abs/2512.06738) `WACV'26`
- Source-free domain adaptation for cross-domain remaining useful life prediction: A distributed federated learning perspective [`paper`](https://doi.org/10.1016/j.ress.2026.112271) `Reliability Engineering & System Safety'26`
- Towards Stable Federated Continual Test-Time Adaptation in Wild World [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Towards_Stable_Federated_Continual_Test-Time_Adaptation_in_Wild_World_CVPR_2026_paper.html) [`code`](https://github.com/ahuteam/BPFedCTTA) `CVPR'26` [![Stars](https://img.shields.io/github/stars/ahuteam/BPFedCTTA?style=social)](https://github.com/ahuteam/BPFedCTTA)

#### 2025

- Federated Hallucination Translation and Source-Free Regularization Adaptation in Decentralized Domain Adaptation for Foggy Scene Understanding [`paper`](https://doi.org/10.1109/TMM.2024.3521711) `TMM'25`
- Federated Source-Free Domain Adaptation for Classification: Weighted Cluster Aggregation for Unlabeled Data [`paper`](https://openaccess.thecvf.com/content/WACV2025/papers/Mori_Federated_Source-Free_Domain_Adaptation_for_Classification_Weighted_Cluster_Aggregation_for_WACV_2025_paper.pdf) `WACV'25`
- Fed-SMTDA: A Novel Framework for Federated Source-Free Multi-Target Domain Adaptation Using Feature Clustering and Adaptive Aggregation [`paper`](https://doi.org/10.1109/IJCNN64981.2025.11227772) `IJCNN'25`
- Latte: Collaborative Test-Time Adaptation of Vision-Language Models in Federated Learning [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Bao_Latte_Collaborative_Test-Time_Adaptation_of_Vision-Language_Models_in_Federated_Learning_ICCV_2025_paper.html) [`code`](https://github.com/baowenxuan/Latte) `ICCV'25` [![Stars](https://img.shields.io/github/stars/baowenxuan/Latte?style=social)](https://github.com/baowenxuan/Latte)
- Rethinking the Backbone in Class Imbalanced Federated Source Free Domain Adaptation: The Utility of Vision Foundation Models [`paper`](https://doi.org/10.1109/ICIPW68931.2025.11386111) [`arxiv`](https://arxiv.org/abs/2509.08372) `ICIP Workshops'25`
- When Cars Meet Drones: Hyperbolic Federated Learning for Source-Free Domain Adaptation in Adverse Weather [`paper`](https://doi.org/10.1109/WACV61041.2025.00162) `WACV'25`

#### 2024

- Crossing Domain Borders with Federated Few-Shot Adaptation [`paper`](https://doi.org/10.5220/0012351900003654) `ICPRAM'24`
- Multi-Source Collaborative Gradient Discrepancy Minimization for Federated Domain Generalization [`paper`](https://doi.org/10.1609/aaai.v38i14.29510) [`arxiv`](https://arxiv.org/abs/2401.10272) [`code`](https://github.com/weiyikang/FedGM_torch) `AAAI'24` [![Stars](https://img.shields.io/github/stars/weiyikang/FedGM_torch?style=social)](https://github.com/weiyikang/FedGM_torch)

#### 2023

- Is Heterogeneity Notorious? Taming Heterogeneity to Handle Test-Time Shift in Federated Learning [`paper`](https://doi.org/10.52202/075280-1183) `NeurIPS'23`
- Learning Across Domains and Devices: Style-Driven Source-Free Domain Adaptation in Clustered Federated Learning [`arxiv`](https://arxiv.org/abs/2210.02326) `WACV'23`
- UFDA: Universal Federated Domain Adaptation with Practical Assumptions [`arxiv`](https://arxiv.org/abs/2311.15570) `arXiv'23`

### Active SFDA

#### 2026

- DAM: Dual Active Learning with Multimodal Foundation Model for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/icassp55912.2026.11463823) [`arxiv`](https://arxiv.org/abs/2509.24896) `ICASSP'26`
- Energy-guided active source-free domain adaptation [`paper`](https://doi.org/10.1007/s11042-026-21692-x) `Multimedia Tools and Applications'26`
- Exposing Mixture and Annotating Confusion for Active Universal Test-Time Adaptation [`paper`](https://iclr.cc/virtual/2026/poster/10011223) `ICLR'26`

#### 2025

- Active source-free domain adaptation for intracranial EEG classification via neighborhood uncertainty and diversity [`paper`](https://doi.org/10.1016/j.bspc.2024.107464) `Biomedical Signal Processing and Control'25`
- Effortless Active Labeling for Long-Term Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Effortless_Active_Labeling_for_Long-Term_Test-Time_Adaptation_CVPR_2025_paper.html) [`code`](https://github.com/flash1803/EATTA) `CVPR'25` [![Stars](https://img.shields.io/github/stars/flash1803/EATTA?style=social)](https://github.com/flash1803/EATTA)
- Propensity-driven Uncertainty Learning for Sample Exploration in Source-Free Active Domain Adaptation [`arxiv`](https://arxiv.org/abs/2501.13517) `arXiv'25`
- Source-Free Active Domain Adaptation via Augmentation-Based Sample Query and Progressive Model Adaptation [`paper`](https://doi.org/10.1109/TNNLS.2023.3338294) `TNNLS'25`
- Structure-Based Uncertainty Estimation for Source-Free Active Domain Adaptation [`paper`](https://doi.org/10.1049/cvi2.70020) `IET Computer Vision'25`
- Test-Time Adaptation with Binary Feedback [`paper`](https://proceedings.mlr.press/v267/lee25g.html) [`code`](https://github.com/taeckyung/bitta) `ICML'25` [![Stars](https://img.shields.io/github/stars/taeckyung/bitta?style=social)](https://github.com/taeckyung/bitta)

#### 2024

- BIAS: Bridging Inactive and Active Samples for active source free domain adaptation [`paper`](https://doi.org/10.1016/j.knosys.2023.111151) `Knowledge-Based Systems'24`
- Learn from the Learnt: Source-Free Active Domain Adaptation via Contrastive Sampling and Visual Persistence [`paper`](https://doi.org/10.1007/978-3-031-73232-4_13) [`arxiv`](https://arxiv.org/abs/2407.18899) `ECCV'24`
- You only label once: A self‐adaptive clustering‐based method for source‐free active domain adaptation [`paper`](https://doi.org/10.1049/ipr2.13025) `IET Image Processing'24`

#### 2023

- Divide and Adapt: Active Domain Adaptation via Customized Learning [`paper`](https://doi.org/10.1109/cvpr52729.2023.00739) `CVPR'23`
- Feature mixing and self-training for source-free active domain adaptation [`paper`](https://doi.org/10.1016/j.compeleceng.2023.108966) `Computers and Electrical Engineering'23`
- MHPL: Minimum Happy Points Learning for Active Source Free Domain Adaptation [`paper`](https://doi.org/10.1109/cvpr52729.2023.01916) `CVPR'23`
- SALAD: Source-free Active Label-Agnostic Domain Adaptation for Classification, Segmentation and Detection [`paper`](https://doi.org/10.1109/wacv56688.2023.00046) [`arxiv`](https://arxiv.org/abs/2205.12840) [`code`](https://github.com/divyakraman/SALAD_SourcefreeActiveLabelAgnosticDomainAdaptation) `WACV'23` [![Stars](https://img.shields.io/github/stars/divyakraman/SALAD_SourcefreeActiveLabelAgnosticDomainAdaptation?style=social)](https://github.com/divyakraman/SALAD_SourcefreeActiveLabelAgnosticDomainAdaptation)

#### 2022

- Source-Free Active Domain Adaptation via Energy-Based Locality Preserving Transfer [`paper`](https://doi.org/10.1145/3503161.3548152) `ACM MM'22`

### Cross-Domain Few-Shot

#### 2026

- Addressing Exacerbated Attention Sink for Source-Free Cross-Domain Few-Shot Learning [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Yi_Addressing_Exacerbated_Attention_Sink_for_Source-Free_Cross-Domain_Few-Shot_Learning_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2605.25799) `CVPR'26`
- Domain knowledge adaptive normalization for source-free cross-domain few-shot learning [`paper`](https://doi.org/10.1016/j.dsp.2026.106191) `Digital Signal Processing'26`
- Improving CLIP Adaptation by Breaking Tail Alignment for Source-Free Cross-Domain Few-Shot Learning [`arxiv`](https://arxiv.org/abs/2605.29776) `arXiv'26`
- Mind the Discriminability Trap in Source-Free Cross-domain Few-shot Learning [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Mind_the_Discriminability_Trap_in_Source-Free_Cross-domain_Few-shot_Learning_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2603.13341) `CVPR'26`
- Reclaiming Lost Text Layers for Source-Free Cross-Domain Few-Shot Learning [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Reclaiming_Lost_Text_Layers_for_Source-Free_Cross-Domain_Few-Shot_Learning_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2603.05235) `CVPR'26`
- Reviving In-domain Fine-tuning Methods for Source-Free Cross-domain Few-shot Learning [`arxiv`](https://arxiv.org/abs/2605.11659) `arXiv'26`
- SeGDP: Source-free Cross-domain Few-shot Learning via Semantic Guided Diversity Prompting [`paper`](https://doi.org/10.1145/3796719) `TOMM'26`
- Step-Wise Distribution-Aligned Style Prompt Tuning for Source-Free Cross-Domain Few-Shot Learning [`paper`](https://doi.org/10.1109/TPAMI.2025.3610039) [`arxiv`](https://arxiv.org/abs/2411.10070) `TPAMI'26`
- When Semantics Saturate or Emerge: Adaptation-Conditional Semantic Utility in Source-Free Cross-Domain Few-Shot Learning [`arxiv`](https://arxiv.org/abs/2608.06673) `arXiv'26`

#### 2025

- Asymmetric Co-Training for Source-Free Few-Shot Domain Adaptation [`arxiv`](https://arxiv.org/abs/2502.14214) `arXiv'25`
- Textual and Visual Guided Task Adaptation for Source-Free Cross-Domain Few-Shot Segmentation [`paper`](https://doi.org/10.1145/3746027.3755772) [`arxiv`](https://arxiv.org/abs/2508.05213) `ACM MM'25`

#### 2024

- Prompt as Free Lunch: Enhancing Diversity in Source-Free Cross-domain Few-shot Learning through Semantic-Guided Prompting [`arxiv`](https://arxiv.org/abs/2412.00767) `arXiv'24`

#### 2023

- Few-shot Fine-tuning is All You Need for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2304.00792) `arXiv'23`

#### 2022

- Visual Domain Bridge: A Source-Free Domain Adaptation for Cross-Domain Few-Shot Learning [`paper`](https://openaccess.thecvf.com/content/CVPR2022W/FaDE-TCV/html/Yazdanpanah_Visual_Domain_Bridge_A_Source-Free_Domain_Adaptation_for_Cross-Domain_Few-Shot_CVPRW_2022_paper.html) [`code`](https://github.com/MosyMosy/VDB) `CVPR Workshops'22` [![Stars](https://img.shields.io/github/stars/MosyMosy/VDB?style=social)](https://github.com/MosyMosy/VDB)

### Cross-Modal SFDA

#### 2026

- Audio-Visual Continual Test-Time Adaptation without Forgetting [`paper`](https://eccv.ecva.net/virtual/2026/poster/4051) [`arxiv`](https://arxiv.org/abs/2602.18528) `ECCV'26`
- Decoupling Stability and Plasticity for Multi-Modal Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/He_Decoupling_Stability_and_Plasticity_for_Multi-Modal_Test-Time_Adaptation_CVPR_2026_paper.html) [`code`](https://github.com/he4cs/DASP) `CVPR'26` [![Stars](https://img.shields.io/github/stars/he4cs/DASP?style=social)](https://github.com/he4cs/DASP)
- Multi-modal Test-time Adaptation via Adaptive Probabilistic Gaussian Calibration [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Multi-modal_Test-time_Adaptation_via_Adaptive_Probabilistic_Gaussian_Calibration_CVPR_2026_paper.html) [`code`](https://github.com/XuJinglinn/AdaPGC) `CVPR'26` [![Stars](https://img.shields.io/github/stars/XuJinglinn/AdaPGC?style=social)](https://github.com/XuJinglinn/AdaPGC)

#### 2025

- Partition-Then-Adapt: Combating Prediction Bias for Reliable Multi-Modal Test-Time Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/03cb2cb0ede9aad27b6f3d759fed71cb-Abstract-Conference.html) [`code`](https://github.com/MPI-Lab/PTA) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/MPI-Lab/PTA?style=social)](https://github.com/MPI-Lab/PTA)
- PLATO-TTA: Prototype-Guided Pseudo-Labeling and Adaptive Tuning for Multi-Modal Test-Time Adaptation of 3D Segmentation [`paper`](https://doi.org/10.1145/3746027.3755793) [`code`](https://github.com/Kylin-XJX/PLATO-TTA) `ACM MM'25` [![Stars](https://img.shields.io/github/stars/Kylin-XJX/PLATO-TTA?style=social)](https://github.com/Kylin-XJX/PLATO-TTA)
- Smoothing the Shift: Towards Stable Test-Time Adaptation under Complex Multimodal Noises [`paper`](https://iclr.cc/virtual/2025/poster/28200) [`code`](https://github.com/zrguo/SuMi) `ICLR'25` [![Stars](https://img.shields.io/github/stars/zrguo/SuMi?style=social)](https://github.com/zrguo/SuMi)
- Source-Free Cross-Modal Knowledge Transfer by Unleashing the Potential of Task-Irrelevant Data [`paper`](https://doi.org/10.1109/tip.2025.3561670) `TIP'25`
- Test-time Adaptation for Cross-modal Retrieval with Query Shift [`paper`](https://iclr.cc/virtual/2025/poster/30549) [`code`](https://github.com/XLearning-SCU/2025-ICLR-TCR) `ICLR'25` [![Stars](https://img.shields.io/github/stars/XLearning-SCU/2025-ICLR-TCR?style=social)](https://github.com/XLearning-SCU/2025-ICLR-TCR)
- Test-Time Selective Adaptation for Uni-Modal Distribution Shift in Multi-Modal Data [`paper`](https://icml.cc/virtual/2025/poster/46389) [`code`](https://github.com/chenmc1996/Uni-Modal-Distribution-Shift) `ICML'25` [![Stars](https://img.shields.io/github/stars/chenmc1996/Uni-Modal-Distribution-Shift?style=social)](https://github.com/chenmc1996/Uni-Modal-Distribution-Shift)

#### 2024

- EventDance: Unsupervised Source-free Cross-modal Adaptation for Event-based Object Recognition [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Zheng_EventDance_Unsupervised_Source-free_Cross-modal_Adaptation_for_Event-based_Object_Recognition_CVPR_2024_paper.pdf) [`code`](https://github.com/zhengxujosh/EventDance) `CVPR'24` [![Stars](https://img.shields.io/github/stars/zhengxujosh/EventDance?style=social)](https://github.com/zhengxujosh/EventDance)

#### 2023

- Source-free Depth for Object Pop-out [`arxiv`](https://arxiv.org/abs/2212.05370) `ICCV'23`
- SUMMIT: Source-Free Adaptation of Uni-Modal Models to Multi-Modal Targets [`paper`](https://doi.org/10.1109/iccv51070.2023.00120) [`arxiv`](https://arxiv.org/abs/2308.11880) [`code`](https://github.com/csimo005/SUMMIT) `ICCV'23` [![Stars](https://img.shields.io/github/stars/csimo005/SUMMIT?style=social)](https://github.com/csimo005/SUMMIT)

#### 2022

- Cross-Modal Knowledge Transfer Without Task-Relevant Source Data [`paper`](https://doi.org/10.1007/978-3-031-19830-4_7) [`code`](https://github.com/merlresearch/SOCKET) `ECCV'22` [![Stars](https://img.shields.io/github/stars/merlresearch/SOCKET?style=social)](https://github.com/merlresearch/SOCKET)

### Foundation Models / VLM-based

#### 2026

- Closing the Confusion Loop: CLIP-Guided Alignment for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2602.08730) `arXiv'26`
- Data-Efficient CLIP-Powered Dual-Branch Networks for Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2410.15811) `Expert Systems with Applications'26`
- DSSG: Dual-Stream Semantic Guidance for Source-Fully-Free Adaptation of Vision-Language Models [`paper`](https://doi.org/10.24963/ijcai.2026/211) `IJCAI'26`
- Empowering Source-Free Domain Adaptation via MLLM-Guided Reliability-Based Curriculum Learning [`paper`](https://doi.org/10.1109/WACV61042.2026.00415) `WACV'26`
- Rethinking the Need for Source Models: Source-Free Domain Adaptation from Scratch Guided by a Vision-Language Model [`arxiv`](https://arxiv.org/abs/2605.02604) `arXiv'26`
- Source-Free Domain Adaptation with Vision-Language Prior [`arxiv`](https://arxiv.org/abs/2604.17748) `arXiv'26`
- Source-Free Graph Foundation Model Adaptation via Pseudo-Source Reconstruction [`paper`](https://doi.org/10.1609/aaai.v40i32.39975) [`code`](https://github.com/ninghui048/SFGAR) `AAAI'26` [![Stars](https://img.shields.io/github/stars/ninghui048/SFGAR?style=social)](https://github.com/ninghui048/SFGAR)
- Tell2Adapt: A Unified Framework for Source Free Unsupervised Domain Adaptation via Vision Foundation Model [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_Tell2Adapt_A_Unified_Framework_for_Source_Free_Unsupervised_Domain_Adaptation_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2603.05012) `CVPR'26`
- Vision-Language Model Guided Source-Free Domain Adaptation via Optimal Transport [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Han_Vision-Language_Model_Guided_Source-Free_Domain_Adaptation_via_Optimal_Transport_CVPR_2026_paper.html) `CVPR'26`

#### 2025

- Classifier-guided CLIP Distillation for Unsupervised Multi-label Classification [`paper`](https://doi.org/10.1109/cvpr52734.2025.00439) [`arxiv`](https://arxiv.org/abs/2503.16873) `CVPR'25`
- Collaborative Learning with Multiple Foundation Models for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2511.19147) `arXiv'25`
- DPA: Dual Prototypes Alignment for Unsupervised Adaptation of Vision-Language Models [`arxiv`](https://arxiv.org/abs/2408.08855) `WACV'25`
- Efficient and Context-Aware Label Propagation for Zero-/Few-Shot Training-Free Adaptation of Vision-Language Model [`paper`](https://iclr.cc/virtual/2025/poster/30482) [`arxiv`](https://arxiv.org/abs/2412.18303) `ICLR'25`
- Generate, Transduct, Adapt: Iterative Transduction with VLMs [`arxiv`](https://arxiv.org/abs/2501.06031) `arXiv'25`
- Language-guided Alignment and Distillation for Source-free Domain Adaptation [`paper`](https://doi.org/10.1016/j.neucom.2025.130501) `Neurocomputing'25`
- Learning to Adapt Frozen CLIP for Few-Shot Test-Time Domain Adaptation [`paper`](https://iclr.cc/virtual/2025/poster/29558) [`arxiv`](https://arxiv.org/abs/2506.17307) `ICLR'25`
- OT-VP: Optimal Transport-guided Visual Prompting for Test-Time Adaptation [`paper`](https://doi.org/10.1109/wacv61041.2025.00117) [`arxiv`](https://arxiv.org/abs/2407.09498) [`code`](https://github.com/yunbeizhang/OT-VP) `WACV'25` [![Stars](https://img.shields.io/github/stars/yunbeizhang/OT-VP?style=social)](https://github.com/yunbeizhang/OT-VP)
- Supplementary Prompt Learning for Vision-Language Models [`paper`](https://doi.org/10.1007/s11263-025-02451-1) `IJCV'25`
- Task-to-Instance Prompt Learning for Vision-Language Models at Test Time [`paper`](https://doi.org/10.1109/tip.2025.3546840) [`code`](https://github.com/zhiheLu/TIPPLE) `TIP'25` [![Stars](https://img.shields.io/github/stars/zhiheLu/TIPPLE?style=social)](https://github.com/zhiheLu/TIPPLE)
- Training-Free Test-Time Adaptation via Shape and Style Guidance for Vision-Language Models [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/e07ad202df8672e3cf9d0203d86f5a55-Abstract-Conference.html) `NeurIPS'25`
- ViLAaD: Enhancing "Attracting and Dispersing" Source-Free Domain Adaptation with Vision-and-Language Model [`arxiv`](https://arxiv.org/abs/2503.23529) `arXiv'25`

#### 2024

- Adapting to Distribution Shift by Visual Domain Prompt Generation [`paper`](https://iclr.cc/virtual/2024/poster/17646) [`arxiv`](https://arxiv.org/abs/2405.02797) [`code`](https://github.com/Guliisgreat/VDPG) `ICLR'24` [![Stars](https://img.shields.io/github/stars/Guliisgreat/VDPG?style=social)](https://github.com/Guliisgreat/VDPG)
- Boosting Vision-Language Models with Transduction [`paper`](https://proceedings.neurips.cc/paper_files/paper/2024/hash/71d7dbe2652bd4662d29fa269f059db4-Abstract-Conference.html) [`arxiv`](https://arxiv.org/abs/2406.01837) [`code`](https://github.com/MaxZanella/transduction-for-vlms) `NeurIPS'24` [![Stars](https://img.shields.io/github/stars/MaxZanella/transduction-for-vlms?style=social)](https://github.com/MaxZanella/transduction-for-vlms)
- Candidate Pseudolabel Learning: Enhancing Vision-Language Models by Prompt Tuning with Unlabeled Data [`paper`](https://proceedings.mlr.press/v235/zhang24bo.html) [`code`](https://github.com/vanillaer/Candidate_Pseudolabel_Learning-ICML2024) `ICML'24` [![Stars](https://img.shields.io/github/stars/vanillaer/Candidate_Pseudolabel_Learning-ICML2024?style=social)](https://github.com/vanillaer/Candidate_Pseudolabel_Learning-ICML2024)
- CLIP-guided black-box domain adaptation of image classification [`paper`](https://doi.org/10.1007/s11760-024-03101-8) `Signal, Image and Video Processing'24`
- Enhancing Zero-Shot Vision Models by Label-Free Prompt Distribution Learning and Bias Correcting [`paper`](https://doi.org/10.52202/079017-0064) [`arxiv`](https://arxiv.org/abs/2410.19294) `NeurIPS'24`
- Label Propagation for Zero-shot Classification with Vision-Language Models [`paper`](https://doi.org/10.1109/cvpr52733.2024.02190) [`arxiv`](https://arxiv.org/abs/2404.04072) [`code`](https://github.com/vladan-stojnic/ZLaP) `CVPR'24` [![Stars](https://img.shields.io/github/stars/vladan-stojnic/ZLaP?style=social)](https://github.com/vladan-stojnic/ZLaP)
- LatteCLIP: Unsupervised CLIP Fine-Tuning via LMM-Synthetic Texts [`arxiv`](https://arxiv.org/abs/2410.08211) `arXiv'24`
- Noise-Tolerant Few-Shot Unsupervised Adapter for Vision-Language Models [`arxiv`](https://arxiv.org/abs/2309.14928) `BMVC'24`
- Question Type-Aware Debiasing for Test-Time Visual Question Answering Model Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2024.3410041) `TCSVT'24`
- Realistic Unsupervised CLIP Fine-tuning with Universal Entropy Optimization [`paper`](https://proceedings.mlr.press/v235/liang24e.html) [`code`](https://github.com/tim-learn/UEO) `ICML'24` [![Stars](https://img.shields.io/github/stars/tim-learn/UEO?style=social)](https://github.com/tim-learn/UEO)
- ReCLIP: Refine Contrastive Language Image Pre-Training with SFDA [`paper`](https://openaccess.thecvf.com/content/WACV2024/papers/Hu_ReCLIP_Refine_Contrastive_Language_Image_Pre-Training_With_Source_Free_Domain_WACV_2024_paper.pdf) [`arxiv`](https://arxiv.org/abs/2308.03793) [`code`](https://github.com/michiganleon/ReCLIP_WACV) `WACV'24` [![Stars](https://img.shields.io/github/stars/michiganleon/ReCLIP_WACV?style=social)](https://github.com/michiganleon/ReCLIP_WACV)
- Source-Free Domain Adaptation Guided by Vision and Vision-Language Pre-training [`paper`](https://link.springer.com/article/10.1007/s11263-024-02215-3) `IJCV'24`
- Source-Free Domain Adaptation with Frozen Multimodal Foundation Model [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Tang_Source-Free_Domain_Adaptation_with_Frozen_Multimodal_Foundation_Model_CVPR_2024_paper.pdf) [`arxiv`](https://arxiv.org/abs/2311.16510) [`code`](https://github.com/tntek/source-free-domain-adaptation) `CVPR'24` [![Stars](https://img.shields.io/github/stars/tntek/source-free-domain-adaptation?style=social)](https://github.com/tntek/source-free-domain-adaptation)
- Towards Dynamic-Prompting Collaboration for Source-Free Domain Adaptation [`paper`](https://doi.org/10.24963/ijcai.2024/182) `IJCAI'24`
- Training-Free Unsupervised Prompt for Vision-Language Models [`arxiv`](https://arxiv.org/abs/2404.16339) [`code`](https://github.com/wlb12345/TFUP) `arXiv'24` [![Stars](https://img.shields.io/github/stars/wlb12345/TFUP?style=social)](https://github.com/wlb12345/TFUP)
- uCAP: An Unsupervised Prompting Method for Vision-Language Models [`paper`](https://doi.org/10.1007/978-3-031-72904-1_25) `ECCV'24`

#### 2023

- CDUL: CLIP-Driven Unsupervised Learning for Multi-Label Image Classification [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Abdelfattah_CDUL_CLIP-Driven_Unsupervised_Learning_for_Multi-Label_Image_Classification_ICCV_2023_paper.html) [`code`](https://github.com/cs-mshah/CDUL) `ICCV'23` [![Stars](https://img.shields.io/github/stars/cs-mshah/CDUL?style=social)](https://github.com/cs-mshah/CDUL)
- Enhancing CLIP with CLIP: Exploring Pseudolabeling for Limited-Label Prompt Tuning [`paper`](https://doi.org/10.52202/075280-2665) [`code`](https://github.com/BatsResearch/menghini-neurips23-code) `NeurIPS'23` [![Stars](https://img.shields.io/github/stars/BatsResearch/menghini-neurips23-code?style=social)](https://github.com/BatsResearch/menghini-neurips23-code)
- POUF: Prompt-oriented unsupervised fine-tuning for large pre-trained models [`arxiv`](https://arxiv.org/abs/2305.00350) [`code`](https://github.com/korawat-tanwisuth/POUF) `ICML'23` [![Stars](https://img.shields.io/github/stars/korawat-tanwisuth/POUF?style=social)](https://github.com/korawat-tanwisuth/POUF)

#### 2022

- Unsupervised Prompt Learning for Vision-Language Models [`arxiv`](https://arxiv.org/abs/2204.03649) [`code`](https://github.com/tonyhuang2022/UPL) `arXiv'22` [![Stars](https://img.shields.io/github/stars/tonyhuang2022/UPL?style=social)](https://github.com/tonyhuang2022/UPL)
- Visual Prompt Tuning for Test-time Domain Adaptation [`arxiv`](https://arxiv.org/abs/2210.04831) `arXiv'22`

### Noisy Labels in SFDA

#### 2026

- NRFP: A Noise-Robust Feature Plugin for Source-Free Domain Adaptation (CVPR 2026 Findings) [`paper`](https://openaccess.thecvf.com/content/CVPR2026F/html/Zou_NRFP_A_Noise-Robust_Feature_Plugin_for_Source-Free_Domain_Adaptation_CVPRF_2026_paper.html)

#### 2025

- Adaptive Neighbors and Uncertainty Estimation for Source-Free Unsupervised Domain Adaptation with Noisy Labels [`paper`](https://doi.org/10.1145/3746027.3755099) `ACM MM'25`
- DRIVE: Dual-Robustness via Information Variability and Entropic Consistency in Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2411.15976) `arXiv'25`
- ElimPCL: Eliminating Noise Accumulation with Progressive Curriculum Labeling for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2503.23712) `ICME'25`

#### 2024

- De-Confusing Pseudo-Labels in Source-Free Domain Adaptation [`paper`](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/10138.pdf) [`arxiv`](https://arxiv.org/abs/2401.01650) [`code`](https://github.com/ssi-research/DCPL_SFDA) `ECCV'24` [![Stars](https://img.shields.io/github/stars/ssi-research/DCPL_SFDA?style=social)](https://github.com/ssi-research/DCPL_SFDA)

#### 2023

- When Source-Free Domain Adaptation Meets Learning with Noisy Labels [`arxiv`](https://arxiv.org/abs/2301.13381) [`code`](https://github.com/liyi01827/SFDA_LLN) `ICLR'23` [![Stars](https://img.shields.io/github/stars/liyi01827/SFDA_LLN?style=social)](https://github.com/liyi01827/SFDA_LLN)

#### 2022

- Cleaning Noisy Labels by Negative Ensemble Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2022/html/Ahmed_Cleaning_Noisy_Labels_by_Negative_Ensemble_Learning_for_Source-Free_Unsupervised_WACV_2022_paper.html) `WACV'22`
- Self-Supervised Noisy Label Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/iros47612.2022.9981099) `IROS'22`

### Security / Privacy

#### 2026

- ⊘ Source Models Leak What They Shouldn't ↛: Unlearning Zero-Shot Transfer in Domain Adaptation Through Adversarial Optimization [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Devalapally_oslash_Source_Models_Leak_What_They_Shouldnt_nrightarrow_Unlearning_Zero-Shot_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2604.08238) `CVPR'26`
- Dynamic MAsk-Pruning Strategy for Source-Free Model Intellectual Property Protection [`paper`](https://doi.org/10.1007/s11263-025-02619-9) `IJCV'26`
- Private and Stable Test-time Adaptation with Differential Privacy [`paper`](https://proceedings.mlr.press/v306/li26fy.html) [`code`](https://github.com/van-hammerheads/private-stable-tta) `ICML'26` [![Stars](https://img.shields.io/github/stars/van-hammerheads/private-stable-tta?style=social)](https://github.com/van-hammerheads/private-stable-tta)

#### 2025

- DAD++: Improved Data-free Test Time Adversarial Defense [`paper`](https://doi.org/10.1016/j.neucom.2025.129453) [`arxiv`](https://arxiv.org/abs/2309.05132) `Neurocomputing'25`
- On the Adversarial Risk of Test Time Adaptation: An Investigation into Realistic Test-Time Data Poisoning [`paper`](https://iclr.cc/virtual/2025/poster/30848) [`code`](https://github.com/Gorilla-Lab-SCUT/RTTDP) `ICLR'25` [![Stars](https://img.shields.io/github/stars/Gorilla-Lab-SCUT/RTTDP?style=social)](https://github.com/Gorilla-Lab-SCUT/RTTDP)
- On the Adversarial Vulnerability of Label-Free Test-Time Adaptation [`paper`](https://iclr.cc/virtual/2025/poster/29905) [`code`](https://github.com/Restuccia-Group/tta-adv) `ICLR'25` [![Stars](https://img.shields.io/github/stars/Restuccia-Group/tta-adv?style=social)](https://github.com/Restuccia-Group/tta-adv)
- Protecting Model Adaptation from Trojans in the Unlabeled Data [`paper`](https://doi.org/10.1609/aaai.v39i19.34250) `AAAI'25`
- PTTA: Purifying Malicious Samples for Test-Time Model Adaptation [`paper`](https://proceedings.mlr.press/v267/ma25m.html) [`code`](https://github.com/HAIV-Lab/PTTA) `ICML'25` [![Stars](https://img.shields.io/github/stars/HAIV-Lab/PTTA?style=social)](https://github.com/HAIV-Lab/PTTA)
- Robust source-free domain adaptation with anti-adversarial samples training [`paper`](https://doi.org/10.1016/j.neucom.2024.128777) `Neurocomputing'25`
- Vicinity-Guided Discriminative Latent Diffusion for Privacy-Preserving Domain Adaptation [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/d7152995e5e9ab9ce7dccee054f03dc0-Abstract-Conference.html) [`arxiv`](https://arxiv.org/abs/2510.00478) `NeurIPS'25`

#### 2024

- Adversarial Source Generation for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2023.3337796) `TCSVT'24`

#### 2023

- A Prototype-Oriented Clustering for Domain Shift with Source Privacy [`arxiv`](https://arxiv.org/abs/2302.03807) `arXiv'23`
- A source free domain adaptation model based on adversarial learning for image classification [`paper`](https://doi.org/10.1007/s10489-022-04026-w) `Applied Intelligence'23`
- AdaptGuard: Defending Against Universal Attacks for Model Adaptation [`arxiv`](https://arxiv.org/abs/2303.10594) `ICCV'23`
- Adversarially Robust Source-free Domain Adaptation with Relaxed Adversarial Training [`paper`](https://doi.org/10.1109/icme55011.2023.00456) [`code`](https://github.com/Coxy7/RAT) `ICME'23` [![Stars](https://img.shields.io/github/stars/Coxy7/RAT?style=social)](https://github.com/Coxy7/RAT)
- Domain Adaptation with Adversarial Training on Penultimate Activations [`paper`](https://doi.org/10.1609/aaai.v37i8.26185) [`arxiv`](https://arxiv.org/abs/2208.12853) [`code`](https://github.com/tsun/APA) `AAAI'23` [![Stars](https://img.shields.io/github/stars/tsun/APA?style=social)](https://github.com/tsun/APA)
- SSDA: Secure Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Ahmed_SSDA_Secure_Source-Free_Domain_Adaptation_ICCV_2023_paper.html) [`code`](https://github.com/ML-Security-Research-LAB/SSDA) `ICCV'23` [![Stars](https://img.shields.io/github/stars/ML-Security-Research-LAB/SSDA?style=social)](https://github.com/ML-Security-Research-LAB/SSDA)

#### 2020

- Towards Privacy-Preserving Domain Adaptation [`paper`](https://doi.org/10.1109/lsp.2020.3025112) `IEEE Signal Processing Letters'20`

### Black-Box Adaptation

#### 2025

- Label Space-Induced Pseudo Label Refinement for Multi-Source Black-Box Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2025.3570220) `TIP'25`
- Leveraging multi-level regularization for efficient Domain Adaptation of Black-box Predictors [`paper`](https://doi.org/10.1016/j.patcog.2025.111611) `Pattern Recognition'25`
- Threshold-based exploitation of noisy label in black-box unsupervised domain adaptation [`paper`](https://doi.org/10.1371/journal.pone.0321987) `PLOS One'25`

#### 2024

- A Separation and Alignment Framework for Black-Box Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v38i14.29532) [`code`](https://github.com/MingxuanXia/SEAL) `AAAI'24` [![Stars](https://img.shields.io/github/stars/MingxuanXia/SEAL?style=social)](https://github.com/MingxuanXia/SEAL)
- Adversarial Experts Model for Black-box Domain Adaptation [`paper`](https://doi.org/10.1145/3664647.3681123) `ACM MM'24`
- Classifier Decoupled Training for Black-Box Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1007/978-981-99-8435-0_2) `PRCV'24`
- Domain adaptation in biomedical engineering: unsupervised, source-free, and black box approaches [`paper`](https://doi.org/10.32657/10356/177418) `PhD Thesis'24`
- Handling Class Imbalance in Black-Box Unsupervised Domain Adaptation with Synthetic Minority Over-Sampling [`paper`](https://doi.org/10.1109/vcip63160.2024.10849930) `VCIP'24`
- Incremental Pseudo-Labeling for Black-Box Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2405.16437) `arXiv'24`
- Prototypical Distillation and Debiased Tuning for Black-box Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2412.20670) `arXiv'24`
- Reviewing the Forgotten Classes for Domain Adaptation of Black-Box Predictors [`paper`](https://doi.org/10.1609/aaai.v38i15.29624) [`code`](https://github.com/shaojiezhanglalala/RFC) `AAAI'24` [![Stars](https://img.shields.io/github/stars/shaojiezhanglalala/RFC?style=social)](https://github.com/shaojiezhanglalala/RFC)
- SADA: Self-Adaptive Domain Adaptation From Black-Box Predictors [`paper`](https://doi.org/10.1109/icme57554.2024.10687543) `ICME'24`
- Simplex Clustering via sBeta with Applications to Online Adjustment of Black-Box Predictions [`paper`](https://doi.org/10.1109/tpami.2024.3418776) [`arxiv`](https://arxiv.org/abs/2208.00287) [`code`](https://github.com/fchiaroni/Clustering_Softmax_Predictions) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/fchiaroni/Clustering_Softmax_Predictions?style=social)](https://github.com/fchiaroni/Clustering_Softmax_Predictions)
- Universal domain adaptation from multiple black-box sources [`paper`](https://doi.org/10.1016/j.imavis.2023.104896) `Image and Vision Computing'24`

#### 2023

- Black-box Unsupervised Domain Adaptation with Bi-directional Atkinson-Shiffrin Memory [`paper`](https://doi.org/10.1109/iccv51070.2023.01081) [`arxiv`](https://arxiv.org/abs/2308.13236) [`code`](https://github.com/jingyi0000/BiMem) `ICCV'23` [![Stars](https://img.shields.io/github/stars/jingyi0000/BiMem?style=social)](https://github.com/jingyi0000/BiMem)
- Divide to Adapt: Mitigating Confirmation Bias for Domain Adaptation of Black-Box Predictors [`paper`](https://openreview.net/forum?id=55hyDJypwd) [`arxiv`](https://arxiv.org/abs/2205.14467) [`code`](https://github.com/xyupeng/BETA) `ICLR'23` [![Stars](https://img.shields.io/github/stars/xyupeng/BETA?style=social)](https://github.com/xyupeng/BETA)
- Information Selection-based Domain Adaptation from Black-box Predictors [`paper`](https://doi.org/10.1109/icme55011.2023.00459) `ICME'23`
- RAIN: RegulArization on Input and Network for Black-Box Domain Adaptation [`paper`](https://doi.org/10.24963/ijcai.2023/458) [`code`](https://github.com/davidpengucf/RAIN) `IJCAI'23` [![Stars](https://img.shields.io/github/stars/davidpengucf/RAIN?style=social)](https://github.com/davidpengucf/RAIN)
- Source-free and black-box domain adaptation via distributionally adversarial training [`paper`](https://doi.org/10.1016/j.patcog.2023.109750) [`code`](https://github.com/shiyuchengTJU/BPDA) `Pattern Recognition'23` [![Stars](https://img.shields.io/github/stars/shiyuchengTJU/BPDA?style=social)](https://github.com/shiyuchengTJU/BPDA)

#### 2022

- DINE: Domain Adaptation from Single and Multiple Black-box Predictors [`paper`](https://doi.org/10.1109/cvpr52688.2022.00784) [`arxiv`](https://arxiv.org/abs/2104.01539) [`code`](https://github.com/tim-learn/DINE) `CVPR'22` [![Stars](https://img.shields.io/github/stars/tim-learn/DINE?style=social)](https://github.com/tim-learn/DINE)
- Leveraging Endo- and Exo-Temporal Regularization for Black-box Video Domain Adaptation [`arxiv`](https://arxiv.org/abs/2208.05187) `arXiv'22`
- Self-Alignment for Black-Box Domain Adaptation of Image Classification [`paper`](https://doi.org/10.1109/lsp.2022.3194414) `IEEE Signal Processing Letters'22`

#### 2021

- On Universal Black-Box Domain Adaptation [`arxiv`](https://arxiv.org/abs/2104.04665) [`code`](https://github.com/Gorilla-Lab-SCUT/UB2DA) `arXiv'21` [![Stars](https://img.shields.io/github/stars/Gorilla-Lab-SCUT/UB2DA?style=social)](https://github.com/Gorilla-Lab-SCUT/UB2DA)
- Unsupervised Domain Adaptation of Black-Box Source Models [`paper`](https://doi.org/10.5244/c.35.114) [`code`](https://github.com/zhjscut/IterLNL) `BMVC'21` [![Stars](https://img.shields.io/github/stars/zhjscut/IterLNL?style=social)](https://github.com/zhjscut/IterLNL)

#### 2016

- Transductive Adaptation of Black Box Predictions [`paper`](https://doi.org/10.18653/v1/p16-2053) `ACL'16`

### Related Settings

#### 2026

- AdaRank: Adaptive Rank Pruning for Enhanced Model Merging [`arxiv`](https://arxiv.org/abs/2503.22178) [`code`](https://github.com/david3684/AdaRank) `ICLR'26` [![Stars](https://img.shields.io/github/stars/david3684/AdaRank?style=social)](https://github.com/david3684/AdaRank)

#### 2025

- Adapting In-Domain Few-Shot Segmentation to New Domains without Source Domain Retraining [`arxiv`](https://arxiv.org/abs/2504.21414) `ICCV'25`
- Calibrating Without Labels: Source-Free Conformal Prediction Using Pseudo-Labels [`paper`](https://proceedings.mlr.press/v266/angelman25a.html) `COPA'25`
- MINGLE: Mixture of Null-Space Gated Low-Rank Experts for Test-Time Continual Model Merging [`arxiv`](https://arxiv.org/abs/2505.11883) `NeurIPS'25`
- Model Recycling Framework for Multi-Source Data-Free Supervised Transfer Learning [`arxiv`](https://arxiv.org/abs/2508.02039) `arXiv'25`
- Semi-Supervised Deep Transfer for Regression Without Domain Alignment [`paper`](https://doi.org/10.1109/iccv51701.2025.00085) [`arxiv`](https://arxiv.org/abs/2509.05092) `ICCV'25`

#### 2024

- AdaMerging: Adaptive Model Merging for Multi-Task Learning [`arxiv`](https://arxiv.org/abs/2310.02575) [`code`](https://github.com/EnnengYang/AdaMerging) `ICLR'24` [![Stars](https://img.shields.io/github/stars/EnnengYang/AdaMerging?style=social)](https://github.com/EnnengYang/AdaMerging)
- CamoNet: On-Device Neural Network Adaptation With Zero Interaction and Unlabeled Data for Diverse Edge Environments [`paper`](https://doi.org/10.1109/tmc.2024.3398202) `IEEE Transactions on Mobile Computing'24`
- Enhancing Information Maximization with Distance-Aware Contrastive Learning for Source-Free Cross-Domain Few-Shot Learning [`paper`](https://doi.org/10.1109/tip.2024.3374222) [`arxiv`](https://arxiv.org/abs/2403.01966) [`code`](https://github.com/xuhuali-mxj/IM-DCL) `TIP'24` [![Stars](https://img.shields.io/github/stars/xuhuali-mxj/IM-DCL?style=social)](https://github.com/xuhuali-mxj/IM-DCL)
- LLM Embeddings Improve Test-time Adaptation to Tabular $Y|X$-Shifts [`arxiv`](https://arxiv.org/abs/2410.07395) [`code`](https://github.com/namkoong-lab/LLM-Tabular-Shifts) `arXiv'24` [![Stars](https://img.shields.io/github/stars/namkoong-lab/LLM-Tabular-Shifts?style=social)](https://github.com/namkoong-lab/LLM-Tabular-Shifts)
- Look, Learn and Leverage (L$^3$): Mitigating Visual-Domain Shift and Discovering Intrinsic Relations via Symbolic Alignment [`arxiv`](https://arxiv.org/abs/2408.17363) `arXiv'24`
- MAP: MAsk-Pruning for Source-Free Model Intellectual Property Protection [`paper`](https://doi.org/10.1109/cvpr52733.2024.02226) [`arxiv`](https://arxiv.org/abs/2403.04149) `CVPR'24`
- Merging Multi-Task Models via Weight-Ensembling Mixture of Experts [`paper`](https://proceedings.mlr.press/v235/tang24e.html) [`arxiv`](https://arxiv.org/abs/2402.00433) [`code`](https://github.com/tanganke/weight-ensembling_MoE) `ICML'24` [![Stars](https://img.shields.io/github/stars/tanganke/weight-ensembling_MoE?style=social)](https://github.com/tanganke/weight-ensembling_MoE)
- Online Privacy-Preserving EEG Classification by Source-Free Transfer Learning [`paper`](https://doi.org/10.1109/tnsre.2024.3445115) `TNSRE'24`
- Representation Surgery for Multi-Task Model Merging [`arxiv`](https://arxiv.org/abs/2402.02705) [`code`](https://github.com/EnnengYang/RepresentationSurgery) `ICML'24` [![Stars](https://img.shields.io/github/stars/EnnengYang/RepresentationSurgery?style=social)](https://github.com/EnnengYang/RepresentationSurgery)
- RobustDA: Lightweight Robust Domain Adaptation for Evolving Data at Edge [`paper`](https://doi.org/10.1109/jetcas.2024.3478359) `IEEE Journal on Emerging and Selected Topics in Circuits and Systems'24`
- SurgeryV2: Bridging the Gap Between Model Merging and Multi-Task Learning with Deep Representation Surgery [`arxiv`](https://arxiv.org/abs/2410.14389) [`code`](https://github.com/ennengyang/surgeryv2) `ICML'24` [![Stars](https://img.shields.io/github/stars/ennengyang/surgeryv2?style=social)](https://github.com/ennengyang/surgeryv2)
- Target-agnostic Source-free Domain Adaptation for Regression Tasks [`paper`](https://doi.org/10.1109/icde60146.2024.00121) [`arxiv`](https://arxiv.org/abs/2312.00540) [`code`](https://github.com/Siriusize/TASFAR_DA) `ICDE'24` [![Stars](https://img.shields.io/github/stars/Siriusize/TASFAR_DA?style=social)](https://github.com/Siriusize/TASFAR_DA)
- Test-time Assessment of a Model's Performance on Unseen Domains via Optimal Transport [`arxiv`](https://arxiv.org/abs/2405.01451) `arXiv'24`
- Test-time Specialization of Dynamic Neural Networks [`paper`](https://doi.org/10.1109/cvprw63382.2024.00111) `CVPR Workshops'24`
- Twin-Merging: Dynamic Integration of Modular Expertise in Model Merging [`paper`](https://doi.org/10.52202/079017-2505) [`arxiv`](https://arxiv.org/abs/2406.15479) [`code`](https://github.com/LZY-the-boys/Twin-Merging) `NeurIPS'24` [![Stars](https://img.shields.io/github/stars/LZY-the-boys/Twin-Merging?style=social)](https://github.com/LZY-the-boys/Twin-Merging)

#### 2023

- Adversarial Learning Networks: Source-free Unsupervised Domain Incremental Learning [`arxiv`](https://arxiv.org/abs/2301.12054) `arXiv'23`
- Better Practices for Domain Adaptation [`arxiv`](https://arxiv.org/abs/2309.03879) `arXiv'23`
- Causal Intervention for Few-Shot Hypothesis Adaptation [`paper`](https://doi.org/10.1109/lsp.2023.3306252) `IEEE Signal Processing Letters'23`
- Diversity-enhancing Generative Network for Few-shot Hypothesis Adaptation [`paper`](https://openreview.net/forum?id=8bulKlWxAg) [`arxiv`](https://arxiv.org/abs/2307.05948) `ICML'23`
- Prompt Ensemble Self-training for Open-Vocabulary Domain Adaptation [`arxiv`](https://arxiv.org/abs/2306.16658) `arXiv'23`
- PromptStyler: Prompt-driven Style Generation for Source-free Domain Generalization [`paper`](https://doi.org/10.1109/iccv51070.2023.01439) [`arxiv`](https://arxiv.org/abs/2307.15199) [`code`](https://github.com/PromptStyler/PromptStyler.github.io) `ICCV'23` [![Stars](https://img.shields.io/github/stars/PromptStyler/PromptStyler.github.io?style=social)](https://github.com/PromptStyler/PromptStyler.github.io)
- PseudoCal: A Source-Free Approach to Unsupervised Uncertainty Calibration in Domain Adaptation [`arxiv`](https://arxiv.org/abs/2307.07489) `arXiv'23`
- Representation Transfer Learning via Multiple Pre-trained models for Linear Regression [`arxiv`](https://arxiv.org/abs/2305.16440) `arXiv'23`
- TIDo: Source-free Task Incremental Learning in Non-stationary Environments [`arxiv`](https://arxiv.org/abs/2301.12055) `arXiv'23`
- Unsupervised Accuracy Estimation of Deep Visual Models using Domain-Adaptive Adversarial Perturbation without Source Samples [`paper`](https://doi.org/10.1109/iccv51070.2023.01507) [`arxiv`](https://arxiv.org/abs/2307.10062) `ICCV'23`

#### 2022

- Domain-Adjusted Regression or: ERM May Already Learn Features Sufficient for Out-of-Distribution Generalization [`arxiv`](https://arxiv.org/abs/2202.06856) `arXiv'22`
- Few-Shot Adaptation of Pre-Trained Networks for Domain Shift [`paper`](https://doi.org/10.24963/ijcai.2022/232) [`arxiv`](https://arxiv.org/abs/2205.15234) [`code`](https://github.com/zwenyu/lccs) `IJCAI'22` [![Stars](https://img.shields.io/github/stars/zwenyu/lccs?style=social)](https://github.com/zwenyu/lccs)

#### 2021

- Limitations of Post-Hoc Feature Alignment for Robustness [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Burns_Limitations_of_Post-Hoc_Feature_Alignment_for_Robustness_CVPR_2021_paper.html) [`code`](https://github.com/collin-burns/feature-alignment) `CVPR'21` [![Stars](https://img.shields.io/github/stars/collin-burns/feature-alignment?style=social)](https://github.com/collin-burns/feature-alignment)
- TOHAN: A One-step Approach towards Few-shot Hypothesis Adaptation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2021/hash/af5d5ef24881f3c3049a7b9bfe74d58b-Abstract.html) [`arxiv`](https://arxiv.org/abs/2106.06326) [`code`](https://github.com/Haoang97/TOHAN) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/Haoang97/TOHAN?style=social)](https://github.com/Haoang97/TOHAN)

#### 2020

- Class-Incremental Domain Adaptation [`arxiv`](https://arxiv.org/abs/2008.01389) `ECCV'20`
- Dynamic Knowledge Distillation for Black-box Hypothesis Transfer Learning [`arxiv`](https://arxiv.org/abs/2007.12355) `arXiv'20`

#### 2018

- Geometry-Aware Learning of Maps for Camera Localization [`paper`](https://openaccess.thecvf.com/content_cvpr_2018/html/Brahmbhatt_Geometry-Aware_Learning_of_CVPR_2018_paper.html) `CVPR'18`

#### 2017

- Fast Generalized Distillation for Semi-Supervised Domain Adaptation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/10848) `AAAI'17`

#### 2016

- Revisiting Batch Normalization For Practical Domain Adaptation [`arxiv`](https://arxiv.org/abs/1603.04779) `arXiv'16`

#### 2014

- Learning Categories From Few Examples With Multi Model Knowledge Transfer [`paper`](https://doi.org/10.1109/tpami.2013.197) `TPAMI'14`

#### 2013

- Stability and Hypothesis Transfer Learning [`paper`](https://proceedings.mlr.press/v28/kuzborskij13.html) `ICML'13`

#### 2011

- Tabula rasa: Model transfer for object category detection [`paper`](https://doi.org/10.1109/iccv.2011.6126504) `ICCV'11`

#### 2007

- Cross-domain video concept detection using adaptive svms [`paper`](https://doi.org/10.1145/1291233.1291276) `ACM MM'07`

## Datasets & Benchmarks

Before comparing any two published numbers, check that they were produced the
same way. Most apparent contradictions in this literature come from protocol
differences rather than from method quality.

**Backbone matters more than the method, often.** Office-31 and Office-Home
results are usually ResNet-50, VisDA-C usually ResNet-101, and a paper switching
to a ViT or a CLIP initialisation will beat the field on backbone alone. Check
what was used before attributing a gain to the adaptation.

**VisDA-C is reported as per-class mean, not overall accuracy.** The classes are
heavily imbalanced, so the two differ by several points. Papers occasionally
report overall and the number looks anomalously high.

**Office-31 is saturated.** Reported averages sit near the ceiling and the
spread between methods is comparable to seed variance. Treat it as a sanity
check rather than evidence of an advance.

**DomainNet has two versions.** The full release contains substantial label
noise; most work uses the cleaned subset, and some use only a 4-domain or
7-task subset of it. A DomainNet number without the variant stated is not
comparable to anything.

**Source-free and source-available numbers are not interchangeable.** SFDA
methods start from a model trained on source data and never see it again; UDA
methods see both domains. Tables mixing the two exist, and the comparison
flatters whichever side had more information.

### Image Classification

| Dataset | Classes | Domains | Standard protocol |
|---|---|---|---|
| [Office-31](https://drive.google.com/file/d/0B4IapRTv9pJ1WGZVd1VDMmhwdlE/view?resourcekey=0-gNMHVtZfRAyO_t2_WrOunA) | 31 | 3 — Amazon, DSLR, Webcam | All 6 ordered pairs, averaged. ResNet-50. Saturated. |
| [Office-Home](https://www.hemanthdv.org/officeHomeDataset.html) | 65 | 4 — Art, Clipart, Product, Real World | All 12 ordered pairs, averaged. ResNet-50. The current default. |
| [VisDA-C](https://github.com/VisionLearningGroup/taskcv-2017-public/tree/master/classification) | 12 | synthetic → real | Single direction. ResNet-101. **Per-class mean**, not overall. |
| [DomainNet](http://ai.bu.edu/M3SDA/) | 345 | 6 — Clipart, Infograph, Painting, Quickdraw, Real, Sketch | Cleaned subset; state which domains and tasks. Hardest of the four. |
| [PACS](https://domaingeneralization.github.io/) | 7 | 4 — Photo, Art, Cartoon, Sketch | Leave-one-domain-out. More common in domain generalization than SFDA. |
| [TerraIncognita](https://lila.science/datasets/caltech-camera-traps) | 10 | 4 — camera-trap locations L100, L38, L43, L46 | The DomainBed subset of Caltech Camera Traps, leave-one-domain-out. More common in domain generalization and TTA than SFDA. |
| [Digits](https://huggingface.co/datasets/ylecun/mnist) | 10 | MNIST, USPS, SVHN | Usually 3 directions. Small, and largely superseded. |

### Robustness / Distribution Shift
- [ImageNet-C](https://github.com/hendrycks/robustness) — 15 corruption types at 5 severity levels
- [ImageNet-A](https://github.com/hendrycks/natural-adv-examples) — natural adversarial examples
- [ImageNet-R](https://github.com/hendrycks/imagenet-r) — renditions (art, cartoons, sculptures, etc.)
- [ImageNet-V2](https://huggingface.co/datasets/vaishaal/ImageNetV2/tree/main) — new test set with distribution shift
- [ImageNet-Sketch](https://github.com/HaohanWang/ImageNet-Sketch) — sketch renditions of ImageNet classes

### Semantic Segmentation
- [Cityscapes](https://www.cityscapes-dataset.com/) — 5000 fine-annotated urban driving frames, 30 classes
- [GTA5](https://download.visinf.tu-darmstadt.de/data/from_games/) — 24,966 synthetic frames from Grand Theft Auto V
- [SYNTHIA](https://synthia-dataset.net/) — synthetic urban scenes, 13 classes, multiple seasons/weather

### Object Detection
- [Foggy Cityscapes](https://www.cityscapes-dataset.com/) — Cityscapes with simulated fog (clear → foggy adaptation)
- [KITTI](https://www.cvlibs.net/datasets/kitti/) — autonomous driving benchmark (stereo, flow, detection, segmentation)
- [Clipart / Watercolor / Comic](https://naoto0804.github.io/cross_domain_detection/) — cross-domain detection from VOC to artistic styles

### Landmine Detection
- [SULAND v2](https://huggingface.co/datasets/SagarLekhak/SULAND_v2_RGB_Surface_Landmine_Dataset) — 33,771 RGB UAV/UGV images with 12,433 bounding boxes for surface landmine detection, with in-distribution and out-of-distribution splits for domain-shift evaluation [`paper`](https://arxiv.org/abs/2607.28996)

### Medical Imaging
- [RIGA+](https://zenodo.org/record/6325549) — retinal fundus images (BinRushed, Magrabia, MESSIDOR) for optic disc/cup segmentation
- [SCGM](http://niftyweb.cs.ucl.ac.uk/challenge/index.php) — spinal cord gray matter segmentation, multi-site MRI

### Video / Action Recognition
- [UCF-101](https://www.crcv.ucf.edu/data/UCF101.php) — 101 action classes, 13,320 clips
- [HMDB-51](https://serre-lab.clps.brown.edu/resource/hmdb-a-large-human-motion-database/) — 51 action classes, 6,766 clips

### Document Analysis
- [SFDLA / DLAdapter](https://github.com/s3setewe/sfdla-DLAdapter) — first benchmark for source-free document layout analysis [`paper`](https://arxiv.org/abs/2503.18742)

## Contribution
If you have published a high-quality paper or come across one that you think is valuable, feel free to contribute! To submit a paper, please open an issue and include the following information in the specified format:
```
- Title of the Paper [`paper`](https://example.com/paper) [`code`](https://example.com/code) `Venue'YY`
```
