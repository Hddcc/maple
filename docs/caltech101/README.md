# Caltech101 实验记录

本次复现对应 Khattak 等人的 [MaPLe 论文](https://arxiv.org/abs/2210.03117)表 3(c)，范围是 Caltech101 的 Base-to-Novel 实验。使用 [原版代码](https://github.com/Hddcc/maple/tree/fee6f285496cceb8e1667464ba6afd8a952dc521)和 [ViT-B/16 配置](../../configs/trainers/MaPLe/vit_b16_c2_ep5_batch4_2ctx.yaml)。

## 三个随机种子得到的结果

| 数据来源 | 基础类准确率 | 新类准确率 | 调和平均 HM |
| --- | ---: | ---: | ---: |
| Seed 1 | 98.06% | 94.54% | 96.27% |
| Seed 2 | 97.42% | 96.29% | 96.85% |
| Seed 3 | 97.74% | 95.09% | 96.40% |
| **复现汇总** | **97.74%** | **95.31%** | **96.51%** |
| 论文表 3(c) | 97.74% | 94.36% | 96.02% |

每次训练只使用基础类的标注。评估时，基础类测试集的 1,549 张图在 50 个基础类中分类，新类测试集的 916 张图在 50 个新类中分类。以 Seed 3 为例，两次分别答对 1,514 张和 871 张。

准确率按正确数除以测试集大小计算。汇总时分别对三个种子的基础类准确率和新类准确率取均值，再计算 `HM = 2 × Base × Novel / (Base + Novel)`。计算使用未取整的比例，展示保留两位小数。训练日志中的百分比只显示一位小数。

新类准确率比论文表中高 0.95 个百分点。三次新类结果本身相差 1.75 个百分点，且划分文件来自镜像。这里记录的是原版复现的波动，不能据此推断[门控改动](https://github.com/Hddcc/maple/commit/270cdecf98675341d02f53e5743887f715b3473e)带来了提升。

## 可以下载哪些数据

| 文件 | 内容 |
| --- | --- |
| [结果表](results/MaPLe-Caltech101-results.csv) | 三个种子的 Base、Novel、HM，另列论文参考值与差值。最后一行以百分点为单位。 |
| [结果图](results/MaPLe-Caltech101-results.png) | 左侧为 Seed 3 的每轮平均训练损失，右侧为三个种子的测试结果。 |
| [Seed 3 训练记录](results/seed3-loss.csv) | 从训练日志提取，每 20 个 batch 记录一次，共 50 行。`batch_loss` 是当前批次损失，`epoch_mean_loss_so_far` 是本轮截至该批次的平均值。`logged_lr` 取自打印时刻，轮末已执行学习率调度。 |
| [类别统计](data/class-counts.csv) | 每个原始标签的类别名、分组、抽样前训练池与验证池大小、测试集张数。 |
| [固定划分](data/split_zhou_Caltech101.json) | 每条记录依次为相对于 `101_ObjectCategories/` 的文件名、原始标签和类别名。 |
| [环境版本清单](requirements-linux-py38.txt) | 离线安装包中 73 个 Python 包的版本和对应 Linux wheel 的 SHA-256。 |

## 如何理解数据划分

[数据读取代码](../../datasets/caltech101.py)先读取划分，再按随机种子抽样。[类别划分代码](../../datasets/oxford_pets.py)把排序后的标签平分为两组，组内重新编号。划分文件排除了 `BACKGROUND_Google` 与 `Faces_easy`。

| 标签分组 | 类别数 | 训练池 | 验证池 | 测试集 |
| --- | ---: | ---: | ---: | ---: |
| 基础类 0–49 | 50 | 2,594 | 1,036 | 1,549 |
| 新类 50–99 | 50 | 1,534 | 613 | 916 |
| 合计 | 100 | 4,128 | 1,649 | 2,465 |

基础类每类抽 16 张训练图，共 800 张。每轮 200 个 batch，5 轮共 1,000 次更新。新类阶段只加载第 5 轮权重执行评估，数据加载器打印的 `train_x` 不会进入优化器。

图片来源为 [CaltechDATA 的 Caltech-101 归档](https://data.caltech.edu/records/mzrjq-6wc02)。划分文件来自 [choisw0823/datasets 镜像](https://huggingface.co/datasets/choisw0823/datasets/blob/main/caltech-101/split_zhou_Caltech101.json)。已核对 8,242 条路径无重复，训练、验证、测试三组互不重叠。尚未与[作者提供的文件](https://drive.google.com/file/d/1hyarUivQE36mY6jSomru6Fjd-JzwcCzN/view)逐字节核对。图片、模型权重与机器相关的缓存另行保存。

[Linux 复现步骤](linux.md) · [复试指南与源码阅读顺序](MaPLe复试项目指南.md)
