# 在 Linux 上复现 Caltech101 结果

以下命令适用于原版 MaPLe。归档环境使用单张 RTX 3090、Python 3.8.20、PyTorch 2.4.1+cu121、torchvision 0.19.1+cu121 和 NumPy 1.23.5。已有可用的 `maple` 环境和数据时，直接从第 2 节开始。

## 1. 准备代码和数据

在实验目录下新建代码副本。这里选择 `docs` 分支，它包含原版训练代码和本次复现使用的划分文件。

```bash
git clone --branch docs https://github.com/Hddcc/maple.git maple-docs
```

从 [CaltechDATA](https://data.caltech.edu/records/mzrjq-6wc02) 获取并解压 `101_ObjectCategories.tar.gz`。目录结构如下。

```text
实验目录/
├── maple-docs/                         # train.py 所在目录
├── data/caltech-101/
│   ├── 101_ObjectCategories/           # 图片按类别放置
│   └── split_zhou_Caltech101.json      # 下一步放置
└── output/                             # 训练时创建
```

从实验目录执行以下命令。已有划分会保留，校验失败时应检查数据来源及 `split_fewshot` 缓存是否对应同一份划分。

```bash
split=data/caltech-101/split_zhou_Caltech101.json
cp -n maple-docs/docs/caltech101/data/split_zhou_Caltech101.json "$split"
echo "52ce83205ff8ff8a1a18119aad6376120ae35c36e783a984bc560cbf10e73fa5  $split" | sha256sum -c -
```

仓库自带 `dassl` 和 `clip`。本次使用的 [Linux 依赖清单](requirements-linux-py38.txt) 记录了离线环境中各个 wheel 的版本和哈希。已有匹配的离线 wheel 目录时，可在实验目录创建环境并安装。

```bash
conda create -n maple python=3.8 pip=24.2
conda activate maple
python -m pip install --no-index --find-links maple-kit/wheels --require-hashes \
  -r maple-docs/docs/caltech101/requirements-linux-py38.txt
```

没有离线包时，按清单准备对应的 Python 3.8 / Linux x86_64 依赖，其中两个 PyTorch 包取自 [CUDA 12.1 wheel 索引](https://download.pytorch.org/whl/cu121)。[CLIP 加载器](../../clip/clip.py)会检查 `~/.cache/clip/ViT-B-16.pt`，未命中时会尝试下载。离线服务器可提前放好权重，用以下命令核对。

```bash
echo "5806e77cd80f8b59890b7e101eabd078d9fb84e6937f9e85e4ecb61988df416f  $HOME/.cache/clip/ViT-B-16.pt" | sha256sum -c -
```

## 2. 训练基础类，评估新类

从包含 `data` 的实验目录执行。`CODE` 指向含有 `train.py` 的目录。如果已有原版 `code` 目录，将 `CODE=maple-docs` 改成 `CODE=code`。GPU 编号按可用情况调整。输出使用新目录，避免读入旧模型。

```bash
conda activate maple
export CUDA_VISIBLE_DEVICES=0
(
  set -eu
  CODE=maple-docs
  DATA="$PWD/data"
  OUT="$PWD/output/maple-caltech101-$(date +%Y%m%d-%H%M%S)"
  test -d "$DATA/caltech-101/101_ObjectCategories"
  test -f "$DATA/caltech-101/split_zhou_Caltech101.json"
  cd "$CODE"
  cfg=configs/trainers/MaPLe/vit_b16_c2_ep5_batch4_2ctx.yaml
  for seed in 1 2 3; do
    args=(--root "$DATA" --seed "$seed" --trainer MaPLe
          --dataset-config-file configs/datasets/caltech101.yaml --config-file "$cfg")
    base="$OUT/base/seed$seed"
    python train.py "${args[@]}" --output-dir "$base" \
      DATASET.NUM_SHOTS 16 DATASET.SUBSAMPLE_CLASSES base
    python train.py "${args[@]}" --output-dir "$OUT/new/seed$seed" \
      --model-dir "$base" --load-epoch 5 --eval-only \
      DATASET.NUM_SHOTS 16 DATASET.SUBSAMPLE_CLASSES new
  done
  echo "$OUT"
)
```

每个 `base/seed*/log.txt` 应出现 `epoch [5/5] batch [200/200]`。检查新类日志加载的是同一种子目录下的 `MultiModalPromptLearner/model.pth.tar-5`。两个测试集分别有 1,549 和 916 张图。用日志中的 `correct` 和 `total` 计算[汇总指标](README.md)。

## 3. 已有离线安装包时的快捷方式

本次复现使用的 `MaPLe-Caltech101-linux.tar` 单独保存。以下命令仅适用于已经持有该包的环境。原版源码目录需命名为 `code`，与 `data`、`maple-kit` 同级。已完成安装时跳过解压和 `setup`。

```bash
conda activate maple
export CUDA_VISIBLE_DEVICES=0
echo '2bf5149d9c7fb659576a4b9c94bde93cbd3879e528fd81ecc1cd34310fe6b21d  MaPLe-Caltech101-linux.tar' | sha256sum -c - && \
  tar -xf MaPLe-Caltech101-linux.tar && python maple-kit/run.py setup
```

```bash
python maple-kit/run.py check
python maple-kit/run.py paper
cat output/maple-caltech101/three-seeds.csv
```

`paper` 会复用已完成阶段的 `score.json`。它只汇总这套离线脚本创建的基线结果。第 2 节直接调用 `train.py` 的运行记录保存在独立的输出目录。

## 4. 在另一份代码中运行门控版

如需验证共享门控，单独检出[改进分支](https://github.com/Hddcc/maple/tree/codex/layer-gating)。若已有该目录，在其中确认 `git branch --show-current` 和 `git log -1 --oneline` 即可。

```bash
git clone -b codex/layer-gating https://github.com/Hddcc/maple.git code-maple-gate-github
```

复用第 2 节命令，将以下三个变量替换到对应位置。其余设置和数据保持一致。在输出日志中确认 `LAYER_GATING: True` 和 `prompt_learner.layer_gates`。加载权重时也要使用同一门控配置。

```bash
CODE=code-maple-gate-github
OUT="$PWD/output/maple-caltech101-layergate-$(date +%Y%m%d-%H%M%S)"
cfg=configs/trainers/MaPLe/vit_b16_c2_ep5_batch4_2ctx_layergate.yaml
```
