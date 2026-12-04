# ADR-0003 · 数据身份采用 RVA，shape 只作重复信号

- 状态：accepted
- 日期：2026-12-04
- 关联：`07-data-and-labels.md`

## 背景

在数据扩容中，按 normalized shape 去重导致连续 40 个批零新增。检查发现单批有 16 个新 RVA、0 个新 shape：不同方法共享同一代码形状，被去重误杀。

## 决策

- 方法身份 = **RVA**（同版本/模块哈希下）；
- shape 只作为 `shape_reuse_pairs` 报告，不再作为排除条件；
- 训练时必须做 shape-aware 采样/加权，避免同 shape 过拟合；
- 若未来需要按 shape 去重，必须重新评估并写新 ADR。

## 备选方案

| 方案 | 结果 |
|---|---|
| 按 shape 去重 | 数据平台期；丢失不同 RVA 的方法 |
| 全部不去重 | 重复/近似样本过多，训练偏差 |
| RVA + shape 信号 | 容量与可观测性平衡（选中） |

## 后果

- 早期快照：unique shape 1,716，shape reuse 3,142；
- 后续快照：**5,647 对 / 2,079 种 shape / 3,568 个同 shape 额外样本 / 最大 shape 频次 2,592**；
- train/calib **family overlap 0，但 shape overlap 62**；
- 训练数据卡必须同时报 pairs/unique shapes/shape max frequency/shape overlap；
- 训练视图要按 shape 封顶/加权，避免高频 shape 淹没长尾；
- 评测仍需家族隔离，不能按 shape 随机切；shape overlap 不能当“泄漏已排除”的证明。

## 重新评估条件

若同 shape 样本被证明对训练无增益、shape 频次/overlap 导致校准失真，或出现更好的相似性距离，重新评估。




