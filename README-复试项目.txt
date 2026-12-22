MaPLe 复试教学项目

代码基于 MaPLe，加入了文本分支和视觉分支的深层 Prompt 可学习权重。
权重形式：1 + 0.5 * tanh(raw_weight)，raw_weight 初始为 0，因此初始权重为 1。

服务器运行示例：
conda activate maple
python train.py --root /path/to/project --trainer MaPLe \
  --dataset-config-file configs/datasets/caltech101.yaml \
  --config-file configs/trainers/MaPLe/vit_b16_c2_ep5_batch4_2ctx.yaml \
  --seed 1 --output-dir output/dual \
  TRAINER.MAPLE.TEXT_LAYER_GATING True \
  TRAINER.MAPLE.VISUAL_LAYER_GATING True \
  DATASET.NUM_SHOTS 16 DATASET.SUBSAMPLE_CLASSES base

原版对照：两个开关均为 False。
视觉对照：TEXT_LAYER_GATING False，VISUAL_LAYER_GATING True。
双分支版本：两个开关均为 True。
