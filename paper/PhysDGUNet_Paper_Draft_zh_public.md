# PhysDGUNet：面向广角液态透镜内窥镜的物理耦合深度展开复原网络

> **公开审阅脱敏版（遵循朝阳医院伦理批件 `2023-S-454`，图 9–10 临床原图随离线完整包单独交付）**  
> **英文 LaTeX 原稿**：[main_public.tex](latex_public/main_public.tex) ｜ **参考文献库**：[references.bib](latex_public/references.bib) ｜ **统计图件**：[figures/](../figures/) ｜ **完整评测表**：[tables_res512.md](../tables/tables_res512.md)

**作者**：（项目团队成员，待定稿补全署名与单位）  
**伦理与代码声明**：本研究使用临床宫腔镜影像已获首都医科大学附属北京朝阳医院医学伦理委员会批准（批件号 `2023-S-454`）；公开算法代码、统计脚本与非敏感评测数据发布于 `https://github.com/zhuoxuanliu53-svg/PhysDGUNet-Endo`，导师审阅与对接主页发布于 `https://github.com/zhuoxuanliu53-svg/PhysDGUNet-Advisor-Brief`。为严格保护患者隐私，原图级临床局部放大对比图（原稿图 9–10）在公开仓库中以合规占位说明替代，仅随离线完整审阅包单独交付导师。

---

## 摘要

广角变焦液态透镜内窥镜在微创诊疗中面临非线性鱼眼几何畸变（视场角约 $135^\circ$–$145^\circ$）、随驱动状态 $\tau \in [0.20, 0.90]$ 连续漂移的空变光学像差、径向渐晕衰减以及黏膜表面镜面高光与散粒噪声的多重耦合退化。若在简单双线性去畸变后直接套用通用深度展开网络或视觉 Transformer，不仅在 $512\times 512$ 临床分辨率下出现严重的显存瓶颈（原生训练 $>20\text{ GB}$），而且一旦缺少标称点扩散函数（PSF）先验或发生装配失准，特征拼接模型极易发生灾难性失真。为此，本文提出一种物理耦合外科重构深度展开框架 **PhysDGUNet**，仅需 **7.34M 参数**（仅为原版 `DGUNet` 17.33M 的 42.3%）与 **7.93 GB** 原生 $512\times 512$ 训练峰值显存。首先，设计闭式 4 自由度光度前端模块（`LogPhotometricFieldM0`），实现极速对数域平场渐晕矫正、`2×2 Haar` MAD 盲噪估计及高光饱和降权；其次，构建严格坐标隔离的 $16\times 16$ Top-2 光学区域分诊路由，引导具备 15% 先验随机丢弃训练策略的概率单纯形盲回退 PSF 融合与 $180^\circ$ 共轭对齐保直流多通道 Wiener HQS 数据一致性求解器；最后，在传感器潜特征域展开 4 个共享权重近端阶段（搭载 12 基正交零直流 `ReparamGH-CSFF` 与 float32 Tikhonov `SafeMergeBlock`），并于末端接入单次向量化雅可比感知各向异性 2D 高斯泼溅头（`Continuous2DGSHead`），通过 $\sigma=12$ 正交高通直流锁锚定于 EWA 基准。在严格隔离的 HS-CMU 临床未见测试集（`test=591`）与 8 项零样本分布外（OOD，每项 $n=100$）压力基准上，`PhysDGUNet` 取得全分辨率领先的感知保真度（$256$ LPIPS **0.1548**；$512$ LPIPS **0.1317**，在 $512$ 九项测试中占 8 项第一）、消费级 RTX 4060 实用帧率（$256$ **17.42 FPS**，$512$ **3.84 FPS**）、优异的 $256\to 512$ 零样本迁移（**33.50 dB**），并在缺失 PSF 先验（$H_0=\delta$）时彻底免于对照黑盒网络 `-3.32 dB`（$256$）与 `-3.18 dB`（$512$）的性能塌缩。

**关键词**：计算光学成像；深度展开网络；内窥镜图像复原；液态透镜；Wiener 反卷积；2D 高斯泼溅

---

## Abstract

Wide-angle variable-focus liquid-lens endoscopes suffer from tightly coupled optical degradations involving nonlinear fisheye distortion ($135^\circ$--$145^\circ$ FOV), focus-dependent spatially varying aberrations ($\tau \in [0.20, 0.90]$), radial vignetting, and specular mucosal highlights. Directly applying generic deep unfolding networks or Transformers after naive bilinear rectification incurs severe memory overhead at $512\times 512$ ($>20\text{ GB}$ native VRAM) and collapses when nominal PSF calibration priors are absent or mismatched. We propose **PhysDGUNet**, requiring only **7.34M parameters** (42.3% of official `DGUNet`) and **7.93 GB** native $512\times 512$ training VRAM. Across HS-CMU unseen clinical tests ($n=591$) and 8 zero-shot OOD suites ($n=100$ each), `PhysDGUNet` achieves state-of-the-art perceptual fidelity (**LPIPS 0.1548** at $256$ and **0.1317** at $512$), **17.42 / 3.84 FPS** on RTX 4060, **33.50 dB** zero-shot $256\to 512$ transfer, and complete immunity against blind-PSF collapse where naive prior-concatenated 17.34M baselines drop by **-3.32 / -3.18 dB**.

**Keywords**: Computational Optics; Deep Unfolding Network; Endoscopic Image Restoration; Liquid Lens; Wiener Deconvolution; 2D Gaussian Splatting

---

## 1 引言

广角变焦液态透镜内窥镜无需复杂机械变焦模组即可实现大视场、连续调焦的宫腔微创巡检，但其原始传感器成像在物理机制上与传统针孔相机存在显著差异：第一，广角鱼眼投影（$135^\circ$–$145^\circ$）在边缘视场产生剧烈的非均匀局部雅可比拉伸 $J_{t\to s}$，若前置仅作固定双线性插值去畸变，会模糊高频细血管纹理并放大边缘噪点；第二，液态透镜随驱动电压状态 $\tau$ 连续改变曲率，引发中心（近衍射极限）与边缘（强彗差、像散及横向色差）高度空变的 PSF 退化；第三，临床湿润黏膜组织易产生过曝镜面高光并叠加陡峭的径向渐晕衰减，如 `DWDN` [5] 所揭示，直接频域反卷积会在高光附近产生灾难性振铃伪影。

以 `DGUNet` [1] 为代表的深度广义展开网络将 HQS/PGD 优化步骤与多尺度 U-Net 先验结合，在通用去模糊领域表现突出；而近期 `MoCE-IR` [2] 通过复杂度感知混合专家 Transformer 进一步拓展了多退化图像复原。然而，将此类重型结构直接迁移至广角内窥镜 $512\times 512$ 临床复原面临三项核心障碍：
1. **高分辨率显存与实时性瓶颈**：7 阶段 17.33M 的原版 `DGUNet` 在 $512\times 512$（$B=1$）原生训练需 **20.45 GB** 显存（15 GB T4/16 GB 显卡直接 OOM），RTX 4060 推理仅 **0.94 FPS**；`MoCE-IR-S`（11.48M）原生峰值更达 **21.16 GB**（实际训练突破 24 GB NVIDIA L4 上限直接 OOM）。
2. **黑盒先验拼接的盲场景脆弱性**：简单把几何映射与先验核特征通道拼接喂给 `DGUNet`（构造 17.34M 对照 `DGUNet-Calib`），虽能提升分布内干净图像峰值信噪比，但对标定先验产生病态依赖——当缺失 $H_0$ 先验（$H_0=\delta$）时，在 $256$ 和 $512$ 双分辨率分别发生 **-3.32 dB** 与 **-3.18 dB** 的崩溃。
3. **径向坐标泄漏与跨尺度漂移**：若将径向坐标 $r^2$ 直接暴露给解码器残差支路，网络易走捷径学习全局“径向亮度碗”统计偏置，削弱局部边缘保真度并损害跨分辨率热启动迁移。

为此，本文提出 **PhysDGUNet**（整体架构如图 1 所示），在遵循学术边界规范前提下作出三项针对性技术创新：
- **防死锁单纯形盲回退 Multi-Wiener HQS 展开模块**：前置 4 自由度闭式光度矫正 `LogPhotometricFieldM0` 与 `2×2 Haar` MAD 盲噪估计；在传感器潜特征域构造概率单纯形混合 PSF（15% $H_0$ 先验随机丢弃训练），配合严格 $180^\circ$ 共轭对齐、零频增益 $\text{Gain}(0)\equiv 1$ 的保直流傅里叶 Wiener 闭式数据步，兼得高先验精度与零先验盲测稳健性；
- **坐标与频域双隔离共享近端展开主干**：将全局径向信息严格隔离于 148 参数 $16\times 16$ Top-2 光学分诊路由器；以 4 阶段权重共享 + FiLM 调制 + float32 Tikhonov `SafeMergeBlock` + 12 基正交零直流 `ReparamGH-CSFF` 替代 3.29M 冗余自由 $3\times 3$ 融合卷积，大幅削减 57.7% 参数与 61.3% 原生 $512$ 显存；
- **广角雅可比感知单次连续 `2DGS` 末端耦合头**：借鉴 `ContinuousSR` [9] 与 `EWA Splatting` [14] 理论，在单次向量化前向渲染中显式注入局部雅可比 $J_{t\to s}$、亚像素偏移与 $SO(2)$ 极向朝向，并通过 $\sigma=12$ 正交高通直流锁锚定于 $I_{\text{ewa}}$，在不依赖末尾 CNN 抛光的前提下实现细腻血管结构恢复与消费级实时推理。

![图 1 PhysDGUNet 总体物理耦合深度展开架构](../figures/fig1_architecture.png)

---

## 2 相关工作

**深度展开与空变光学像差复原**：`USRNet` [3] 将 HQS 迭代展开用于空间不变超分；`UABCNet` [4] 率先将其推广至空间变化镜头像差（分块 `RefDeconv`/`RefSR` + 全局 `ResUNet` 投影）；`GKMNet` [6] 采用固定高斯核混合拟合散焦 PSF；`DWDN` [5] 与 `MultiWienerNet` [7] 探索了特征域多通道 Wiener 反卷积（`DWDN` 专门指出高光饱和会引起傅里叶全局振铃）。`DGUNet` [1] 提出可微泛化展开梯度步与跨阶段融合 `CSFF`。本文承继 `DGUNet` 与 `UABCNet`/`MultiWienerNet` 的物理展开骨架，但将其从 7 阶段高分自由残差改进为 4 阶段传感器域光度解耦 + 单纯形盲回退多 Wiener 闭合求逆。

**计算像差校正与通用 MoE 复原**：`OmniLens` [8] 构建多镜头光线追踪库结合领域自适应完成像差校正；`MoCE-IR` [2] 面向通用图像复原设计了基于图像复杂度的 `FFT-WSA` 混合专家。相较于全局自注意力 Transformer，本文基于物理退化不变量的轻量级图块路由在保留空变适应性的同时彻底避免了 $512$ 显存爆炸。

**前馈连续 2D 高斯泼溅与鱼眼几何**：经典 `EWA Splatting` [14] 给出了雅可比协方差推前准则 $\Sigma_T = J\Sigma_S J^\top$，`Fisheye-GS` [13] 与 `Deblurring-3DGS` [12] 将其用于多视角 3DGS 场景重拟合；`GaussianSR` [10]、`ContinuousSR` [9] 与 `GSASR` [11] 将连续 2D 高斯原语引入前馈超分，其中 `ContinuousSR` [9] 第 4.2 节实证了无结构锚定下直接回归协方差会导致崩溃。区别于纯自然图双三次超分或逐场景耗时的迭代拟合，本文把广角雅可比 2DGS 作为物理展开后端的单次渲染头，受正交高通直流锁与 $I_{\text{ewa}}$ 严格约束。

---

## 3 方法原理

### 3.1 广角变焦液态透镜耦合前向退化模型

设无畸变高分目标域临床图像为 $x \in [0,1]^{3\times H_t\times W_t}$，标称鱼眼前后向映射为 $p_{t\to s}, u_{s\to t}$。液态透镜传感器实际观测帧 $y \in [0,1]^{3\times H_s\times W_s}$（$H_s=H_t/2, W_s=W_t/2$）满足耦合退化模型：
$$
y = \Pi_{[0,1]}\!\left( M_{\mathrm{sv}} \odot \left( S_{\mathrm{sh}} \odot (\mathcal{H}_{\tau} \circledast \mathcal{W}_{s\to t}^{-1}(x)) + \eta_{\mathrm{shot}} + \eta_{\mathrm{read}} \right) \right) \tag{1}
$$
其中 $\mathcal{W}_{s\to t}^{-1}$ 为非均匀鱼眼投影，$\mathcal{H}_\tau$ 为受调焦状态 $\tau$ 调控的 $7\times 7$ 空变色散光学 PSF，$S_{\mathrm{sh}}$ 为径向渐晕叠加非对称照明倾斜，$M_{\mathrm{sv}}$ 为圆形有效视场掩膜，$\eta_{\mathrm{shot}}+\eta_{\mathrm{read}}$ 为泊松-高斯混合传感噪声。

### 3.2 Stage 0：闭式 4 自由度光度场 $M_0$ 与盲噪估计

为防止强渐晕与黏膜高光破坏后续频域求解，`LogPhotometricFieldM0`（3,077 参数）执行三步解析预处理：（1）在有效掩膜 $M_{\mathrm{sv}}$ 内利用多项式基 $[1, r_s^2, r_s^4, x_s, y_s]$ 对对数亮度进行掩膜加权最小二乘闭式求解（`poly_gamma_init=-2.5` 确保逆平场增益平稳启动），输出均匀照明底图 $y_{\mathrm{clean}}$；（2）利用正交 $2\times 2$ Haar 高频子带（$HH_1$）中位绝对偏差（MAD）免参估计盲噪底噪图 $\sigma_{\mathrm{calib}}$ 并按平场逆增益空间缩放；（3）构造软饱和降权掩膜 $w_{\mathrm{sat}}$ 与高光指示图 $m_{\mathrm{spec}}$，保护高光过曝区不参与病态反演。

### 3.3 坐标隔离的 $16\times 16$ Top-2 光学分诊路由

为避免全局径向坐标引发“亮度碗”统计作弊，本文实行严格的**坐标隔离准则**：仅在轻量路由端汇总 4 通道旋转与物理不变量 $\mathbf{z}_{\mathrm{inv}} = [r_s^2,\; \log(\sigma_{r,0}/\sigma_{t,0}),\; \log_{10}(\sigma_{\mathrm{calib}}^{-1}),\; m_{\mathrm{spec}}]$，经 $8\times 8$ 池化后由 148 参数的 2 层 MLP（`tile_router`）预测 4 个光学模态的 Top-2 稀疏概率权重 $w_m$，并施加负载均衡约束 $\mathcal{L}_{\mathrm{bal}}=\sum_{m=1}^4(\bar{p}_m-0.25)^2$。主干编解码残差支路彻底屏蔽 $r_s^2$。

### 3.4 单纯形盲回退 PSF 与保直流 Multi-Wiener HQS 展开

针对传统特征拼接模型一旦缺失 $H_0$ 即崩溃的缺陷，每个模态 $m$ 基于局部图像锐度统计量与 $h_{\mathrm{nom},m}$ 在概率单纯形上凸组合可学习盲高斯残差核 $h_{\mathrm{blind},m}$ 与标称核：
$$
h_m = (1 - \alpha_m)\, h_{\mathrm{nom},m} + \alpha_m\, h_{\mathrm{blind},m}, \qquad \sum_{u,v} h_m(u,v) = 1 \tag{2}
$$
训练期对外部 $H_0$ 施加 **15% 先验随机丢弃**（替换为 $5\times 5$ Dirac 脉冲 $\delta$ 或各向同性高斯核），强制盲支路学会独立反卷积。同时由微形变网络估计高斯平滑形变场 $\Delta w_s \in [-0.045, +0.045]^2$ 对齐标称映射得 $p_{t\to s}^{\mathrm{cal}}$ 与 EWA 锚点底图 $I_{\mathrm{ewa}}$。在 $H_s\times W_s$ 潜特征域初始化 $Z^{(0)}=F_y \in \mathbb{R}^{80\times H_s\times W_s}$ 后，交替展开 $K=4$ 轮迭代。采用空间 $180^\circ$ 翻转共轭对齐的零频守恒转换 $H_m = \mathcal{F}(\mathrm{rot}_{180}(h_m))$（$\text{Gain}(0)\equiv 1$），Multi-Wiener HQS 数据一致性闭式更新为：
$$
X_{\mathrm{data}}^{(t)} = \mathcal{F}^{-1}\!\left[ \sum_{m=1}^{4} w_m \odot \frac{H_m^* \odot \mathcal{F}(F_y) + \rho_{t,m} \mathcal{F}(Z^{(t)})}{|H_m|^2 + \rho_{t,m}} \right] \tag{3}
$$
其中 $\rho_{t,m} = \mathrm{softplus}(\mu_{t,m}) + \mathrm{softplus}(\lambda_{t,m})\,\bar{\sigma}_{\mathrm{norm}}$ 根据实时盲估噪平自适应调节高频阻尼。

### 3.5 共享近端主干与雅可比感知 2DGS 末端直流锁

近端步骤在 $K=4$ 阶段全程共享一套 4 尺度 HIN+CAB U-Net 主干（`DGUNetXStage`, $n_{\mathrm{feat}}=80, \mathrm{su}=48$），各阶段仅保留极轻量 FiLM 参数 $(\gamma_t, \beta_t)$，并通过 float32 Tikhonov 正则化（$+10^{-4}I$）改造 `SafeMergeBlock` 消除奇异矩阵 `NaN`。跨阶段融合全面用 `1×1` 点卷积 + 12 基正交零直流 Gauss-Hermite 深度卷积（`ReparamGH-CSFF`）替换原版 $3.29\text{ M}$ 自由 $3\times 3$ 卷积。末端 `Continuous2DGSHead` 在目标坐标 $p_{t\to s}^{\mathrm{cal}}$ 上读取局部雅可比 $J_{t\to s}$、亚像素偏移与 $SO(2)$ 极向朝向，单次向量化双层泼溅渲染高频残差，再经 $\sigma=12$ 正交高通直流锁与 $I_{\mathrm{ewa}}$ 叠加：
$$
\hat{x} = \Pi_{[0,1]}\!\left( M_{\mathrm{tv}} \odot \left( I_{\mathrm{ewa}} + \left(O_{\mathrm{rgb}} - G_{\sigma=12} * O_{\mathrm{rgb}}\right) \right) \right) \tag{4}
$$

总损失函数由多阶段监督与前向物理闭环组成（与对比基线同协议 `Charbonnier + 0.05 EdgeLoss`）：
$$
\mathcal{L}_{\mathrm{total}} = \sum_{t=1}^{K} \gamma_t \left(\mathcal{L}_{\mathrm{Charb}}(\hat{x}_t, x_{\mathrm{gt}}) + 0.05\,\mathcal{L}_{\mathrm{edge}}(\hat{x}_t, x_{\mathrm{gt}})\right) + 0.15\,\mathcal{L}_{\mathrm{cal}} + 0.02\,\mathcal{L}_{\mathrm{bal}} \tag{5}
$$
其中 $\gamma=(1.0, 0.4, 0.25, 0.15)$，$\mathcal{L}_{\mathrm{cal}}$ 对 $w_{\mathrm{sat}}$ 有效区执行前向光学闭合重投影校验。

---

## 4 实验设计与结果分析

### 4.1 数据划分、对比矩阵与公平性披露

实验基于北京朝阳医院真实临床宫腔镜 **HS-CMU** 队列（5,790 帧，伦理 `2023-S-454`），严格隔离划分为 **`train=4502 / val=697 / test=591`**，全程关闭合成血管注入（`phys_vessel_prob=0.0`）。评测涵盖：`Rectified Input`、**`PhysDGUNet (Ours)`** (7.34M)、**`PhysDGUNet (Blind)`**（同权重强制输入 $H_0=\delta$）、同参骨架去冗对照 **`DGUNet-Shared (Control)`** (7.57M，移除 $M_0$/Wiener/2DGS)、原版 **`DGUNet (CVPR'22)`** [1] (17.33M)、输入公平性上界对照 **`DGUNet-Calib`** (17.34M，通道强拼接全部几何先验图) 及 **`MoCE-IR-S (CVPR'25)`** [2] (11.48M)。

两阶段训练：Phase 1 (`res=256`, 6,000 steps, $B_{\mathrm{eff}}=4$) 与 Phase 2 (`res=512` 热启动微调, 3,000 steps, $B=1\times \mathrm{GA}=4$)。所有 $512$ 显存指标均如实区分**标准原生峰值显存（无梯度检查点）**与实际训练显存：仅 `PhysDGUNet` (`7.93 GB`) 与 `DGUNet-Shared` (`13.35 GB`) 可在 L4 原生跑满 $512$；三大重型基线（`20.45 / 20.51 / 21.16 GB` $\to$ L4 实训 OOM）均开启 `--grad-checkpoint` 完成训练。

### 4.2 分布内临床测试结果（`test=591`，`res=256` 与 `res=512`）

| 方法 | 参数 (M) | `256` 训练显存 | `256` PSNR ↑ | `256` SSIM ↑ | `256` Edge ↓ | `256` **LPIPS** ↓ | `256` FPS ↑ | `512` 原生显存 | `512` PSNR ↑ | `512` **LPIPS** ↓ | `512` Edge ↓ | `512` FPS ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Rectified Input | — | — | 24.9656 | 0.7796 | 40.08 | 0.1784 | — | — | 25.2884 | 0.1901 | 36.81 | — |
| **PhysDGUNet (Ours)** | **7.34** | **4.11 GB** | 32.6675 | **0.8223** | **9.56** | **0.1548** | **17.42** | **7.93 GB** | 33.3152 | **0.1317** | 7.61 | 3.84 |
| PhysDGUNet (Blind $H_0$) | **7.34** | **4.11 GB** | 32.6271 | 0.8212 | 9.72 | 0.1557 | 13.81 | **7.93 GB** | 33.1894 | 0.1347 | 8.02 | **4.17** |
| DGUNet-Shared (Ctrl) | 7.57 | 6.85 GB | 32.2780 | 0.8195 | 10.59 | 0.1709 | 9.40 | 13.35 GB | 33.1953 | 0.1613 | 8.01 | 2.09 |
| DGUNet (CVPR'22) [1] | 17.33 | 10.30 GB | 32.4628 | 0.8222 | 10.28 | 0.1724 | 3.83 | 20.45 GB (T4 OOM) | 33.3682 | 0.1593 | 7.76 | 0.94 |
| MoCE-IR-S (CVPR'25) [2] | 11.48 | 11.34 GB | 32.5291 | 0.8191 | 10.13 | 0.1601 | 6.02 | 21.16 GB (L4 OOM!) | 33.4630 | 0.1522 | 7.68 | 1.36 |
| *DGUNet-Calib (17.3M)* | 17.34 | 10.32 GB | **32.7244** | 0.8209 | 9.69 | 0.1678 | 3.22 | 20.51 GB (16G OOM) | **33.8199** | 0.1550 | **6.70** | 0.93 |

由表及图 2–4 可见：在 $256\times 256$ 上，`PhysDGUNet` 全面超越 `DGUNet (CVPR'22)` 与 `MoCE-IR-S (CVPR'25)`，包揽 SSIM (#1)、Edge-MSE (#1)、LPIPS (#1) 与 RTX 4060 速度 (#1, **17.42 FPS**)，即使关闭 $H_0$ 进入纯盲模式（`32.6271 dB`, `13.81 FPS`）仍胜出全部基线；在 $512\times 512$ 上，`PhysDGUNet` 取得断层领先的 **LPIPS 0.1317**（较 `MoCE-IR-S` 降低 13.5%，较 `DGUNet` 降低 17.3%）与 **3.84 FPS** 实用速率（盲模式 **4.17 FPS**，比 `DGUNet` 快 **4.4×**），在轻度离焦临床段（$\tau=0.20$）以 **34.08 dB** 大幅领先 `DGUNet`（33.40 dB）与 `MoCE-IR-S`（33.49 dB）。

![图 2 Phase 1 (256x256) 收敛动态](../figures/fig1_res256_convergence.png)
![图 3 res=256 Pareto 效率前沿](../figures/fig2_res256_pareto_efficiency.png)
![图 4 res=512 Pareto 效率前沿](../figures/fig6_res512_pareto_efficiency.png)

### 4.3 零样本 OOD 压力测试（8 项退化，$n=100$/项）

8 项 OOD（外推强离焦 `OOD-1`、装配失准 `OOD-2`、错核干扰 `OOD-3a`、无先验脉冲核 `OOD-3b`、极强噪 `OOD-4`、苛刻渐晕倾斜 `OOD-5`、零样本微血管 `OOD-6` 与超广角 `OOD-7`）实测结果（图 5–6，完整数值见 `latex_public/main_public.tex` 表 3/4 及 [tables_res512.md](../tables/tables_res512.md)）：
- **黑盒先验依赖塌缩对比**：在 `OOD-3b` ($H_0=\delta$) 上，`DGUNet-Calib` 在 $256$ 暴跌至 `30.23 dB`（Edge-MSE `17.53`），在 $512$ 暴跌至 `30.72 dB`（Edge-MSE `16.42`）；`PhysDGUNet` 在两分辨率稳居 **`33.55 dB`** 与 **`33.90 dB`**，高出 **`+3.32 dB` / `+3.18 dB`**。
- **跨领域零样本血管与超广角优势**：训练期未见任何合成血管（`phys_vessel_prob=0.0`），但在 `OOD-6` 上 `PhysDGUNet` 于 $256$ 横扫全四项第一（`27.30 dB / 0.7268 / 70.84 / 0.2616`），在 $512$ 同样在公开基线中拿下第一（`28.91 dB / 0.8041 / 43.90 / LPIPS 0.2410`）；在 $512$ 全 8 项 OOD 中 **`PhysDGUNet` 斩获 7 项 LPIPS 第一**（8-OOD 平均 **0.1861** vs `MoCE-IR-S` 0.1976、`DGUNet` 0.2086）。

![图 5 res=256 8 项 OOD 对比](../figures/fig3_res256_ood_comparison.png)
![图 6 res=512 8 项 OOD PSNR 与 LPIPS 对比](../figures/fig7_res512_ood_comparison.png)

### 4.4 跨分辨率迁移、消融实验与临床视觉定性对比

表 5 与图 7 验证跨分辨率迁移与显存优势：零样本 $256\to 512$（Step-0）`PhysDGUNet` 达到 **33.50 dB**（SSIM **0.9055**），超过同参 `DGUNet-Shared` **`+2.11 dB`**、`MoCE-IR-S` **`+1.83 dB`** 与 `DGUNet (CVPR'22)` **`+1.26 dB`**。相比 `DGUNet-Shared`，移除物理三模块使 $512$ 原生显存激增 $+68.5\%$（`13.35 GB` vs `7.93 GB`）、LPIPS 恶化至 `0.1613`（vs `0.1317`）、RTX 4060 帧率减半。图 8 展示了 $512$ 径向环带复原与双分辨率单调 4 阶段展开轨迹（$25.29 \to 32.15 \to 32.92 \to 33.25 \to 33.35 \to 33.32$ dB）；离线完整版图 9 与图 10 给出的 $512\times 512$ 局部放大与 $5\times$ 误差热力图直观验证了强离焦（Case #39, `35.80 vs 31.41 dB`）与微血管（`OOD-6`, `27.70 vs 27.40 dB`）下的结构清晰度优势。

![图 7 256→512 跨分辨率迁移与原生 512 显存瓶颈](../figures/fig4_zero_shot_256_to_512_and_vram.png)
![图 8 径向环带性能与 4 阶段展开单调轨迹](../figures/fig5_radial_and_stage_trace.png)

> **图 9（临床 ID 512×512 局部放大与 5× 误差热力图，公开脱敏占位 — IRB `2023-S-454`）**：  
> 为严格遵守北京朝阳医院医学伦理隐私规定，包含患者宫腔镜原始临床影像的 `fig8_visual_id_512.png`（`ID_Standard` Case #14 $\tau=0.70$ 与 Case #39 $\tau=0.90$）不在公开仓库展示，随线下完整审阅包单独提供给导师。定性对比显示在重度离焦 Case #39 上 `PhysDGUNet` 取得 **35.80 dB**（`edge=2.9`），较 `DGUNet`（31.41 dB）与 `MoCE-IR-S`（31.42 dB）高出 **+4.3 dB**。

> **图 10（Zero-Shot OOD 512×512 局部放大与 5× 误差热力图，公开脱敏占位 — IRB `2023-S-454`）**：  
> 同上伦理隐私条款，`fig9_visual_ood_512.png`（覆盖 `OOD-3b` Blind $H_0$、`OOD-6` 微血管压力测试与 `OOD-7` 超广角）不进入公开仓库，随线下完整审阅包交付。定量结果证实训练期零合成血管暴露下，在 `OOD-6` 仍取得 **27.70 dB / edge=57.5** 的更锐利细微分支重建。

---

## 5 讨论与局限性

1. **`DGUNet-Calib` 与物理结构耦合的权衡**：`DGUNet-Calib` 借助 2.36× 参数与显式先验拼接验证了本文标定几何特征的价值，但以 `20.51 GB` 显存、慢 4.1×–5.4× 速度与盲先验崩盘为代价；`PhysDGUNet` 则通过单纯形回退与潜域共享实现感知质量、硬件部署与盲测鲁棒性的全面平衡（并已封装为本地 ComfyUI `PhysDGUNet_512` 临床离线辅助插件）。
2. **极端强噪声场景（`OOD-4`）的局限性**：在极低信噪比脉冲噪场景下，`PhysDGUNet` 比 `MoCE-IR-S` 低约 `0.74`–`0.98 dB` PSNR，归因于 Wiener 反演对高频能量保留更激进；而切换为 `PhysDGUNet (Blind)` 即可在双分辨率自动回升 $+0.32 / +0.42$ dB（并大幅领先原版 `DGUNet`），指明了未来结合更保守强噪自适应正则阻尼 $\rho_t(\sigma)$ 的改进方向。

---

## 6 结论与伦理声明

本文围绕广角变焦液态透镜内窥镜的光学-几何耦合退化，提出了集闭式光度场 $M_0$、坐标隔离分诊、单纯形盲回退 Multi-Wiener HQS、零直流 `ReparamGH-CSFF` 与雅可比感知 2DGS 直流锁于一体的 **PhysDGUNet**。双分辨率大样本盲测（`test=591` + 8 OOD）证实其在 **7.34M 参数 / 7.93 GB 原生 512 显存**约束下实现了全榜最优 LPIPS 感知画质、端侧高帧率与盲先验零塌缩鲁棒性。本研究全部临床宫腔镜影像遵循首都医科大学附属北京朝阳医院伦理规范（`2023-S-454`），严格保护患者隐私与原始数据不公开。

---

## 参考文献（核心已核验列表）

[1] C. Mou, Q. Wang, J. Zhang. Deep Generalized Unfolding Networks for Image Restoration. *CVPR*, 2022.  
[2] E. Zamfir et al. Complexity Experts are Task-Discriminative Learners for Any Image Restoration. *CVPR*, 2025.  
[3] K. Zhang, L. Van Gool, R. Timofte. Deep Unfolding Network for Image Super-Resolution. *CVPR*, 2020.  
[4] X. Li, J. Suo, W. Zhang, X. Yuan, Q. Dai. Universal and Flexible Optical Aberration Correction Using Deep-Prior Based Deconvolution. *ICCV*, 2021.  
[5] J. Dong, S. Roth, B. Schiele. Deep Wiener Deconvolution: Wiener Meets Deep Learning for Image Deblurring. *NeurIPS*, 2020.  
[6] Y. Quan, Z. Wu, H. Ji. Gaussian Kernel Mixture Network for Single Image Defocus Deblurring. *NeurIPS*, 2021.  
[7] K. Yanny, K. Monakhova, R. W. Shuai, L. Waller. Deep learning for fast spatially varying deconvolution. *Optica*, 2022.  
[8] Q. Jiang et al. A Flexible Framework for Universal Computational Aberration Correction via Automatic Lens Library Generation and Domain Adaptation. *arXiv:2409.05809*, 2024.  
[9] L. Peng et al. Pixel to Gaussian: Ultra-Fast Continuous Super-Resolution with 2D Gaussian Modeling. *arXiv:2503.06617*, 2025.  
[10] J. Hu, B. Xia, B. Chen, W. Yang, L. Zhang. GaussianSR: High Fidelity 2D Gaussian Splatting for Arbitrary-Scale Image Super-Resolution. *AAAI*, 2025.  
[11] D. Chen, L. Chen, Z. Zhang, L. Zhang. Generalized and Efficient 2D Gaussian Splatting for Arbitrary-scale Super-Resolution. *ICCV*, 2025.  
[12] B. Lee, H. Lee, X. Sun, U. Ali, E. Park. Deblurring 3D Gaussian Splatting. *ECCV*, 2024.  
[13] Z. Liao et al. Fisheye-GS: Lightweight and Extensible Gaussian Splatting Module for Fisheye Cameras. *arXiv:2409.04751*, 2024.  
[14] M. Zwicker, H. Pfister, J. van Baar, M. Gross. EWA Splatting. *IEEE TVCG*, 8(3):223–238, 2002.  
[15] Z. Wang, A. C. Bovik, H. R. Sheikh, E. P. Simoncelli. Image Quality Assessment: From Error Visibility to Structural Similarity. *IEEE TIP*, 2004.  
[16] R. Zhang, P. Isola, A. A. Efros, E. Shechtman, O. Wang. The Unreasonable Effectiveness of Deep Features as a Perceptual Metric. *CVPR*, 2018.  
[17] I. Loshchilov, F. Hutter. Decoupled Weight Decay Regularization. *ICLR*, 2019.  
[18] P. Charbonnier et al. Two Deterministic Half-Quadratic Regularization Algorithms for Computed Imaging. *IEEE ICIP*, 1994.
