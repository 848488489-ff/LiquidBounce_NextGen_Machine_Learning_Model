# LiquidBounce NextGen Machine Learning Aim Model (AI Angle Smoothing)

> **This is the best LiquidBounce NextGen machine learning model.**
> Trained on a 16.7 MB real combat dataset, it can directly drive the AI angle smoothing (`AiAngleSmooth`) in actual gameplay.

[**中文**](README.zh.md) · English

---

## What This Is

This is the two-dimensional regression model used by LiquidBounce NextGen for **AI angle smoothing** (`AiAngleSmooth`, one of the rotation processors). It takes the current aim state and predicts the next mouse rotation delta (yaw, pitch), producing aim movement that feels natural and human-like.

Model file: `model/tf-0003.params` (DJL `NDList` parameter format, PyTorch engine).

## Architecture

A multi-layer perceptron (MLP), 6 inputs, 2 outputs, **11,746** trainable parameters:

```
input(6) → Linear(6→128) → BatchNorm → ReLU
         → Linear(128→64) → BatchNorm → ReLU
         → Linear(64→32)  → BatchNorm → ReLU
         → Linear(32→2)  → output (yaw delta, pitch delta)
```

Input features (matching `CombatSample.fillAsInput`):

| # | Feature | Meaning |
|---|---------|---------|
| 0 | `totalDeltaYaw` | current → target yaw difference (wrapped) |
| 1 | `totalDeltaPitch` | current → target pitch difference |
| 2 | `prevVelYaw` | previous-frame yaw velocity |
| 3 | `prevVelPitch` | previous-frame pitch velocity |
| 4 | `speed` | target + player horizontal speed |
| 5 | `dist` | (squared) distance to target |

Output: predicted `(yaw delta, pitch delta)`, added to the current rotation and then pulled back toward the real target by the correction layer (`InterpolationAngleSmooth`).

## Training

| Item | Value |
|------|-------|
| Dataset | 14 `CombatSample` recordings, ~ **16.7 MB** (`dataset/`) |
| Trainer | DJL `EasyTrain` + `ArrayDataset` |
| Optimizer | Adam, learning rate 0.001 (fixed) |
| Loss | L2 (mean squared error) |
| Initializer | Xavier |
| Epochs | 100 |
| Batch | 32 (shuffled) |
| Time | ≈ 20.3 minutes |

## Performance (evaluated on the full real dataset, 46,979 samples)

| Range | yaw MAE | pitch MAE | yaw R² | pitch R² |
|-------|---------|-----------|--------|----------|
| All samples | 2.99° | 0.91° | 0.462 | 0.297 |
| \|yaw\|≤30° (typical combat) | 2.12° | 0.81° | 0.606 | 0.332 |
| \|yaw\|≤15° | 1.66° | 0.73° | 0.459 | 0.351 |

- **+35%** better than always predicting 0 (yaw, full set).
- Median yaw error ≈ **0.8°** in the typical range (\|yaw\|≤30°).
- Residual error is absorbed by the downstream correction layer, giving smooth, responsive aim in practice.

## Files

```
LiquidBounce瞄准模型/
├── dataset/          Training dataset (CombatSample JSON, 14 files, ~16.7 MB)
├── model/
│   └── tf-0003.params  Best model (trained on the 15 MB dataset)
├── README.zh.md      Chinese version
├── README.md      This file (English)
└── LICENSE           The Unlicense (public domain)
```

## Usage

Place `model/tf-0003.params` into:

```
<game>/.minecraft/versions/LiquidBounce NextGen/LiquidBounce/deeplearning/models/1/
```

DJL automatically loads the highest-epoch (`tf-0003`) model from that directory.
Then select the **AI** mode (`AiAngleSmooth`) in the angle-smooth processor and choose model **1**.

## License

This project is released under **The Unlicense**, i.e. dedicated to the public domain and free to use, modify, sell and redistribute. See [LICENSE](LICENSE).

---

[**中文**](README.zh.md) · English
