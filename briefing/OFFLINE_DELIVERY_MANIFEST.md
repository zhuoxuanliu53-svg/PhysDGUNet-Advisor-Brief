# 线下内部交付包清单（严格不上公网 — 伦理 `2023-S-454`）

为严格保护患者隐私并满足医院伦理审查要求，以下包含临床宫腔镜原图或已训练模型权重的资产**未上传至任何 GitHub 公开仓库**，仅通过当面拷贝 / 课题组内部加密盘单独交付给导师：

| 类别 | 本地路径 / 文件名 | 内容说明 |
| :--- | :--- | :--- |
| **1. 完整临床版中英文论文 PDF** | `PhysDGUNet_Paper_Draft_EN.pdf` · `PhysDGUNet_Paper_Draft_ZH.pdf`（桌面及 `paper_draft/`） | 包含第 10–11 页真实临床 512×512 局部放大图与 5× 误差热力图，供导师内审全文排版与视觉效果 |
| **2. 临床局部放大视觉对比原图** | `paper_draft/figures/fig8_visual_id_512.png` · `fig9_visual_ood_512.png` | `ID_Standard`（Case #14 $\tau=0.70$, Case #39 $\tau=0.90$）与 `OOD-3b/6/7` 全图对比拼图（300 DPI） |
| **3. 双分辨率全部训练权重** | `D:\大创实验\deeplook\versions\coupled_unroll_v6\colab_l4\runs_p1_256\` & `runs_p2_512\` | `PhysDGUNet` 及 4 个对照基线的 `*_best.pt` / `*_final.pt` 与 `*_curve.json` |
| **4. 原始评测全量 JSON** | `D:\大创实验\deeplook\versions\coupled_unroll_v6\colab_l4\eval_final\eval_res256.json` & `eval_res512.json` | 含每张样本级统计与全部 8 项 OOD / 环带分项细目，可直接二次绘图 |
| **5. 离线临床演示插件** | `D:\Comfyui\custom_nodes\comfyui_deeplook_dgunet\` | 已注册 `PhysDGUNet_512` 与 `PhysDGUNet_256` 预设节点，支持本地无网临床单帧检验 |
| **6. HS-CMU 原始临床图像库** | `D:\大创实验\当前工作\共享资源\数据\` | 受控原始宫腔镜样本（仅课题组内使用，严禁外传） |

> 公开仓库中仅保留脱敏后的算法架构、仿真复现框架、统计 JSON/CSV/MD 表格、非临床统计图表以及占位脱敏版审阅 PDF。
