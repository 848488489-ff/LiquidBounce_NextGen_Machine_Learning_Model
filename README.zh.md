# LiquidBounce NextGen 机器学习瞄准模型（AI 角度平滑）

> **这是最好的 LiquidBounce NextGen 机器学习模型。**
> 基于 16.7 MB 真实对战数据集训练，可在实战中直接驱动 AI 角度平滑（`AiAngleSmooth`）。

[**English**](README.md) · 简体中文

---

## 这是什么

这是 LiquidBounce NextGen 用于 **AI 角度平滑**（`AiAngleSmooth`，旋转处理器之一）的
两维回归模型。它根据当前瞄准状态，预测下一帧需要的鼠标旋转增量（偏航、俯仰），
从而让瞄准移动更自然、更贴近人类手感。

模型文件：`model/tf-0003.params`（DJL `NDList` 参数格式，PyTorch 引擎）。

## 架构

多层感知机（MLP），输入 6 维，输出 2 维，共 **11,746** 个可训练参数：

```
输入(6) → Linear(6→128) → BatchNorm → ReLU
        → Linear(128→64) → BatchNorm → ReLU
        → Linear(64→32)  → BatchNorm → ReLU
        → Linear(32→2)  → 输出 (yaw增量, pitch增量)
```

输入特征（与 `CombatSample.fillAsInput` 一致）：

| # | 特征 | 含义 |
|---|------|------|
| 0 | `totalDeltaYaw` | 当前 → 目标 的偏航差（回绕归一） |
| 1 | `totalDeltaPitch` | 当前 → 目标 的俯仰差 |
| 2 | `prevVelYaw` | 上一帧偏航速度 |
| 3 | `prevVelPitch` | 上一帧俯仰速度 |
| 4 | `speed` | 目标 + 玩家 的水平速度 |
| 5 | `dist` | 到目标的（平方）距离 |

输出：预测的 `(yaw增量, pitch增量)`，加到当前旋转上，再由修正层（`InterpolationAngleSmooth`）
拉回真实目标。

## 训练

| 项 | 值 |
|----|----|
| 数据集 | 14 个 `CombatSample` 记录，约 **16.7 MB**（`dataset/`） |
| 训练器 | DJL `EasyTrain` + `ArrayDataset` |
| 优化器 | Adam，学习率 0.001（固定） |
| 损失 | L2（均方误差） |
| 初始化 | Xavier |
| Epochs | 100 |
| Batch | 32（shuffle） |
| 用时 | ≈ 20.3 分钟 |

## 性能（在完整真实数据集上评测，46,979 个样本）

| 区间 | yaw MAE | pitch MAE | yaw R² | pitch R² |
|------|---------|-----------|--------|----------|
| 全样本 | 2.99° | 0.91° | 0.462 | 0.297 |
| \|yaw\|≤30°（常规作战） | 2.12° | 0.81° | 0.606 | 0.332 |
| \|yaw\|≤15° | 1.66° | 0.73° | 0.459 | 0.351 |

- 全样本下比「直接预测 0」好 **+35%**（yaw）。
- 常规区间（\|yaw\|≤30°）yaw 中位误差约 **0.8°**。
- 残差由后续修正层吸收，实战手感顺滑、跟手。

## 文件

```
LiquidBounce瞄准模型/
├── dataset/          训练数据集（CombatSample JSON，14 个文件，约 16.7 MB）
├── model/
│   └── tf-0003.params  最佳模型（15 MB 数据集训练产物）
├── README.zh.md      本文件（简体中文）
├── README.md      英文版
└── LICENSE           The Unlicense（公有领域）
```

## 使用方法

把 `model/tf-0003.params` 放入：

```
<game>/.minecraft/versions/LiquidBounce NextGen/LiquidBounce/deeplearning/models/1/
```

DJL 会自动加载该目录下 epoch 最高（`tf-0003`）的模型。
然后在瞄准处理器中选择 **AI** 模式（`AiAngleSmooth`），模型选择 **1** 即可。

## 许可

本项目以 **The Unlicense** 授权，即完全置于公有领域，可自由使用、修改、商用、再分发。
详见 [LICENSE](LICENSE)。

---

[**English**](README.md) · 简体中文
