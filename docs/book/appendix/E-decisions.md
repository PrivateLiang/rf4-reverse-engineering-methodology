# 附录 E 决策记录索引

正文只在口径发生变化的地方引用 ADR。完整记录在 [decisions/](decisions/)。

| 决策 | 内容 | 影响 |
|---|---|---|
| [ADR-0001](decisions/ADR-0001-two-products.md) | 字节重建与机制事实是两个产品，两套验收 | 不再合成一个“完成度” |
| [ADR-0002](decisions/ADR-0002-route-portfolio.md) | 采用路线组合，不押单一路线 | 路线按 oracle 和成本选择 |
| [ADR-0003](decisions/ADR-0003-rva-identity.md) | 数据身份采用 RVA，shape 只作重复信号 | 避免 shape 去重造成假平台期，同时要求 shape 频次控制 |
| [ADR-0004](decisions/ADR-0004-ledger-separation.md) | 研究账本和正式账本分离 | 语义闭合不自动进入正式覆盖 |

## 新增 ADR 的条件

- 验收层级或分母改变；
- 两个产品的边界改变；
- 新增或放弃一条主路线；
- 数据身份改变；
- 正式账本与研究账本的口径改变。

ADR 记录背景、备选方案、决策和后果。正文引用 ADR 时只写结论，不重复论证。
