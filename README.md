# AnS-font

基于 [`inputs/FOT-ModeMinALargePro-B.OTF`](./inputs/FOT-ModeMinALargePro-B.OTF) 既有 **7,912 个原版汉字**，面向 **《通用规范汉字表》8,105 全集** 进行现代明朝体（Modern Mincho Bold）简体补全、大陆规范异体字重绘与原厂字形保护。

- **当前版本**：`1.0.0`（纯原生字体真值从头训练，**零自蒸馏 / 零伪标签**）
- **参考体域**：`NotoSerifCJK-VF.ttc` 显式 `--noto_weight 500`
- **主干架构**：`GlobalGlyphTransformerV46`（`256×256` 画布，`5` 通道含 `radical_mask`，`32×32` 局部窗注意力，`use_skip_warp=True` 粗到细光流跳连 + `warp_align_weight=0.25`，单程 SDF→CFF 矢量化器）

---

## 1. 终产物（`1.0.0`）

| 产物 | 相对路径 | 说明 |
| :--- | :--- | :--- |
| 完整合并字库 | [`dist/AnS-ModeMinALargePro-B-1.0.0-Full.otf`](./dist/AnS-ModeMinALargePro-B-1.0.0-Full.otf) | `6.19 MB`（`6,490,148 B`），原厂基底 + `4,091` 缺字 + `1,048` 异体字，通规覆盖 **`8,095 / 8,105`**（L1 `3,499` / L2 `2,996` / L3 `1,600`），门禁通过率 **`93.64%`**，`HARD_KEEP_12` 逐点校验通过 |
| 独立缺字分卷 | [`dist/AnS-ModeMinALargePro-B-1.0.0-Missing.otf`](./dist/AnS-ModeMinALargePro-B-1.0.0-Missing.otf) | `2.17 MB`（`2,276,812 B`），`4,091` 个原字体缺失字形（`cmap ∩ FOT-ModeMinALargePro-B == ∅`） |
| 独立异体分卷 | [`dist/AnS-ModeMinALargePro-B-1.0.0-SCVariants.otf`](./dist/AnS-ModeMinALargePro-B-1.0.0-SCVariants.otf) | `600 KB`（`614,108 B`），`1,048` 个非豁免陆标异体字形（`cmap ⊆ FOT-ModeMinALargePro-B`） |

对应模型权重、指标与视觉对比：

- **训练模型权重（GitHub Release `v1.0.0-ckpt`）**：`zh-sdf-global-1.0.0.pt`（`146,331,588 B`，SHA-256 `76a6803e7dd3ead043706ccffaaef82a48c0c3c4e9c5a244988510633a66ecbb`），Stage-1 `5 epochs` + Stage-2 `40 epochs`，`val_iou = 0.85220`、`val_sdf_l1 = 0.05772`。
- **评测指标、训练日志与逐字清单**：[`artifacts/metrics/metrics-1.0.0.json`](./artifacts/metrics/metrics-1.0.0.json)、[`artifacts/metrics/train-log-1.0.0.json`](./artifacts/metrics/train-log-1.0.0.json)、[`artifacts/metrics/glyph-manifest-1.0.0.json`](./artifacts/metrics/glyph-manifest-1.0.0.json)
- **门控拦截待审字形（349 字）**：[`artifacts/review/needs-review-1.0.0.otf`](./artifacts/review/needs-review-1.0.0.otf)、[`artifacts/review/needs-review-1.0.0.json`](./artifacts/review/needs-review-1.0.0.json)
- **视觉对比图**：[`artifacts/analysis/ans_1.0.0_showcase.png`](./artifacts/analysis/ans_1.0.0_showcase.png)

---

## 2. 目录结构

```text
AnS-font/
├── README.md
├── pyproject.toml                  # 包配置（ans-font 1.0.0）
├── requirements.txt
├── configs/
│   ├── default.yaml                # ModeMinALargePro-B + NotoSerifCJK w=500 默认配置
│   ├── ans-1.0.yaml                # 1.0.0 训练与构建配置（5+40 epochs，无自蒸馏）
│   └── bmp-sampling.yaml
├── inputs/
│   ├── FOT-ModeMinALargePro-B.OTF  # 基底原厂字体（1000 UPEM, CFF, 7,912 CJK）
│   ├── data_v2/tg8105/             # 《通用规范汉字表》一/二/三级字表
│   └── data_v3/variant_policy.tsv  # HARD_KEEP_12 原厂强锁定策略表
├── src/cns/                        # 领域分层与切片推理/构建核心包
├── artifacts/
│   ├── metrics/                    # 训练日志、构建指标、逐字清单 (.json)
│   ├── review/                     # 门控拦截待审字形 (.otf / .json)
│   └── analysis/                   # 视觉对比验收图 (.png)
└── dist/                           # 1.0.0 成品字体 (.otf)
```

---

## 3. 复现命令

需自行在 `inputs/` 放入 `NotoSerifCJK-VF.ttc` 与 `inputs/data_v2/ids.txt`：

```bash
pip install -r requirements.txt
pip install --no-build-isolation --no-deps -e .

# 1. 纯真值训练（Stage 1 = 5 epochs, Stage 2 = 40 epochs，不使用 --extra_npz）
python3 -m cns train \
  --config configs/ans-1.0.yaml \
  --skip_otf inputs/FOT-ModeMinALargePro-B.OTF \
  --noto_sans inputs/NotoSerifCJK-VF.ttc \
  --noto_weight 500 \
  --use_radical_mask --local_attn_32 --use_skip_warp \
  --ckpt_out artifacts/checkpoints/zh-sdf-global-1.0.0.pt \
  --out_json artifacts/metrics/train-log-1.0.0.json

# 2. 全量构建通规 8,105 字体（dist/、artifacts/metrics/、artifacts/review/）
python3 -m cns build \
  --config configs/ans-1.0.yaml \
  --skip_otf inputs/FOT-ModeMinALargePro-B.OTF \
  --noto_sans inputs/NotoSerifCJK-VF.ttc \
  --noto_weight 500 \
  --max_shift_px 24.0 \
  --ckpt_path artifacts/checkpoints/zh-sdf-global-1.0.0.pt \
  --version_tag 1.0.0 \
  --no_detail_qa --emit_full
```
