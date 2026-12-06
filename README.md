# PhysDGUNet — 导师对接与论文审阅公开主页（IRB 脱敏版）

> **项目定位**：面向广角变焦液态透镜内窥镜（FOV $\approx 135^\circ$–$145^\circ$，$\tau \in [0.20, 0.90]$）的物理耦合深度展开复原网络。  
> **主代码与基准仓库**：[`zhuoxuanliu53-svg/PhysDGUNet-Endo`](https://github.com/zhuoxuanliu53-svg/PhysDGUNet-Endo)（源码、复现脚本、完整定量 JSON/CSV、答辩文档）

> **伦理与隐私合规声明（IRB `2023-S-454`）**：  
> 本公开仓库严格遵循首都医科大学附属北京朝阳医院医学伦理批件 **`2023-S-454`**，**不包含任何临床宫腔镜患者原始影像、`fig8_visual_id_512.png` / `fig9_visual_ood_512.png` 局部放大对比图或 `.pt` 模型权重**。公开版中/英文论文 PDF 中的临床影像页已统一替换为合规占位框；含临床局部放大对比图与权重 checkpoints 的完整版随**离线审阅交付包**单独交予导师与课题组内部归档。

---

## 一、快速审阅导航

| 文档 / 资料 | 用途说明 | 链接 |
| :--- | :--- | :--- |
| **论文初稿（中文公开审阅 PDF）** | 快速审阅核心动机、方法推导、双分辨率实验与局限性（图 9–10 已脱敏占位） | [PhysDGUNet_Paper_Draft_ZH_Public.pdf](paper/PhysDGUNet_Paper_Draft_ZH_Public.pdf) |
| **论文初稿（英文公开审阅 PDF）** | IEEE/CVPR 双栏 LaTeX 学术成稿预览（含 Algorithm 1 与完整 6 表 18 篇文献） | [PhysDGUNet_Paper_Draft_EN_Public.pdf](paper/PhysDGUNet_Paper_Draft_EN_Public.pdf) |
| **LaTeX / Markdown 公开源码** | 便于批注、模板改排与公式修订 | [main_public.tex](paper/latex_public/main_public.tex) · [PhysDGUNet_Paper_Draft_zh_public.md](paper/PhysDGUNet_Paper_Draft_zh_public.md) |
| **导师一对一汇报提纲（5–10 分钟）** | 按“问题 $\to$ 创新 $\to$ 指标 $\to$ 临床短板”梳理的口头汇报主线 | [ADVISOR_TALKING_POINTS.md](briefing/ADVISOR_TALKING_POINTS.md) |
| **待导师拍板决策清单** | 投稿去向、作者署名/基金、后续补实验优先级、大创结题口径 | [DECISIONS_FOR_ADVISOR.md](briefing/DECISIONS_FOR_ADVISOR.md) |
| **线下内部交付清单** | 说明 U 盘 / 课题组内网单独交付的临床对比图、权重与 ComfyUI 插件 | [OFFLINE_DELIVERY_MANIFEST.md](briefing/OFFLINE_DELIVERY_MANIFEST.md) |
| **双分辨率完整数值表** | `test=591` + 8 项 OOD + Step-0 迁移 + 硬件耗时的原始统计表 | [tables_res256.md](tables/tables_res256.md) · [tables_res512.md](tables/tables_res512.md) |

---

## 二、核心实验结论总览（Pure-Real-HS-CMU 协议：`train=4502 / val=697 / test=591`）

| 模型 | 参数量 | `256` 训练显存 | `256` LPIPS ↓ | `256` FPS ↑ | `512` 原生峰值显存 ($B=1$) | `512` LPIPS ↓ | `512` FPS ↑ | Step-0 `256→512` PSNR | `OOD-3b` ($H_0=\delta$) 盲测稳定性 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PhysDGUNet (Ours)** | **7.34M** | **4.11 GB** | **0.1548 (#1)** | **17.42** | **7.93 GB（消费级 8G/T4 可跑）** | **0.1317 (#1)** | 3.84 | **33.50 dB** | **33.90 dB（零塌缩免疫）** |
| **PhysDGUNet (Blind $H_0$)** | **7.34M** | **4.11 GB** | 0.1557 | 13.81 | **7.93 GB** | 0.1347 | **4.17** | — | **33.90 dB** |
| `DGUNet-Shared` (同参消融) | 7.57M | 6.85 GB | 0.1709 | 9.40 | 13.35 GB | 0.1613 | 2.09 | 31.39 dB | 33.81 dB |
| `DGUNet` (CVPR'22) | 17.33M | 10.30 GB | 0.1724 | 3.83 | 20.45 GB (**15G T4 OOM**) | 0.1593 | 0.94 | 32.24 dB | 34.05 dB |
| `MoCE-IR-S` (CVPR'25) | 11.48M | 11.34 GB | 0.1601 | 6.02 | 21.16 GB (**24G L4 实训 OOM**) | 0.1522 | 1.36 | 31.68 dB | 34.36 dB |
| `DGUNet-Calib` (先验拼接对照) | 17.34M | 10.32 GB | 0.1678 | 3.22 | 20.51 GB (**16G OOM**) | 0.1550 | 0.93 | 34.16 dB | **30.72 dB (-3.18 dB 崩溃)** |

**四条关键发现**：
1. **以 42.3% 参数量与 7.93 GB 原生显存打穿高分辨率壁垒**：`PhysDGUNet` 仅用 **7.34M** 参数即可在 **8 GB 消费级显卡 / 15 GB T4** 上原生完成 $512\times 512$ 训练；而 `DGUNet (CVPR'22)`（20.45 GB）与 `MoCE-IR-S (CVPR'25)`（21.16 GB probe $\to$ 24 GB L4 直接 OOM）不开启梯度检查点均无法训练。
2. **感知画质与边缘结构双分辨率全面领先**：在未见临床测试集上取得 **0.1548 (`256`) / 0.1317 (`512`)** 的全场最低 LPIPS；在 $512\times 512$ 全部 9 项（ID + 8 OOD）测试中夺得 **8 项 LPIPS 第一**，在重度离焦临床切片与零样本微血管（`OOD-6`）场景表现尤佳。
3. **黑盒先验拼接塌缩 vs. 概率单纯形盲回退免疫**：`DGUNet-Calib` 直接拼接标定先验特征导致在 `OOD-3b` ($H_0=\delta$) 下出现 **`-3.32 dB` (`256`) / `-3.18 dB` (`512`)** 的灾难性掉点；`PhysDGUNet` 通过 15% Prior Dropout 训练的概率单纯形混合机制实现零塌缩免疫。
4. **跨分辨率泛化最优**：Phase 1 (`256`) 训练完毕直接零样本推理 `512`（Step-0）即达 **33.50 dB / 0.9055 SSIM**，领先同参 `DGUNet-Shared` **+2.11 dB**、领先 `MoCE-IR-S` **+1.83 dB**。

---

## 三、核心统计图与架构图速览（全部为非临床脱敏图表）

### 1. 物理耦合总体架构（Stage 0 + 坐标隔离路由 + Multi-Wiener HQS + 2DGS 直流锁）
![PhysDGUNet 架构图](figures/fig1_architecture.png)

### 2. 512×512 感知画质—速度—显存 Pareto 前沿（未见测试集 `n=591` & 8 项 OOD 均值）
![512 Pareto 前沿](figures/fig6_res512_pareto_efficiency.png)

### 3. 512×512 零样本 8 项 OOD 压力测试与 `DGUNet-Calib` 盲先验崩盘对比
![512 OOD 压力测试](figures/fig7_res512_ood_comparison.png)

### 4. 256→512 零样本迁移与原生 512 显存瓶颈实测
![跨分辨率迁移与显存对比](figures/fig4_zero_shot_256_to_512_and_vram.png)

---

## 四、汇报后待老师确认的核心事项

1. **论文投稿目标期刊/会议定位**（如 IEEE TMI / MedIA / MICCAI / Optics Express 或大创结题先导报告），以便按对应官方 LaTeX 模板调整篇幅与图表密度。
2. **作者署名排序、单位署名、基金资助号与临床致谢规范**（当前初稿均保留匿名占位）。
3. **下一步实验优先级**：优先补充（A）真实液态镜头未配对视频帧推理与临床医生盲评，或（B）针对 `OOD-4` 极端强噪优化高噪保守自适应正则阻尼 $\rho_t(\sigma)$。

详细勾选表见：[DECISIONS_FOR_ADVISOR.md](briefing/DECISIONS_FOR_ADVISOR.md)。
