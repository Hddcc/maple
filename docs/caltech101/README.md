# MaPLe Caltech101 复现与复试项目

本目录保留原版 MaPLe 复现基线和最终双分支 Prompt 加权结果，适合作为配套代码仓库的实验文档。

## 最终结果

| 方法 | Base (%) | Novel (%) | HM (%) |
| --- | ---: | ---: | ---: |
| 原版 MaPLe | 97.74 | 95.31 | 96.51 |
| 视觉分支加权 | 98.02 | 94.43 | 96.19 |
| 双分支加权 | 97.91 | 95.63 | 96.76 |

双分支加权相较原版 HM 提高 0.252 个百分点，三个随机种子均高于对应原版。范围为 Caltech101、16-shot、5 轮训练和三个随机种子，应视作本设置下的初步实验结果。

## 结果文件

- `results/MaPLe-Caltech101-results.csv`：原版和改动版本的逐种子与均值结果。
- `results/MaPLe-Caltech101-results.png`：结果图。
- `results/MaPLe-final.csv`：V4 完整汇总，包含原图和双图预测对照。
- `results/MaPLe-V4-最终结果.docx`：排版后的最终结果与分析。
- `results/MaPLe-final.csv`：最终汇总数据。
- `data/split_zhou_Caltech101.json`：复现实验用的固定类别划分。

更完整的源码学习路线、实验步骤和答辩问答见 `MaPLe复试项目指南.md`。
