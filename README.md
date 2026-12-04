# 证据驱动逆向工程：一个客户端重建项目的方法与案例

这个仓库整理一套长期客户端重建项目中使用的方法。对象是一个 Unity IL2CPP 客户端，目标是同时回答两类问题：能否重编出与零售版本一致的机器码，以及能否把客户端机制整理成可复验的事实。

仓库只讨论方法和判断，不包含客户端源码、二进制、反编译结果或模型权重。它适合想了解大规模逆向工程如何组织证据、如何选择路线、如何和多个 Agent 协作的读者。

## 为什么需要方法

这类项目的难点通常不在“写不出一段代码”，而在以下几个地方：

- 方法数量在四万级，单点修复很难自然积累成体系；
- 编译器后端不公开，逐字节一致会遇到天花板；
- 语义等价需要先约定前置条件、调用边界和可观察行为；
- 模型可以生成候选，但不能替代独立 oracle；
- 多 Agent 并行后，状态、账本和结论容易互相污染；
- 研究进展很容易被误读成生产可用。

这套方法的核心是先把“什么算对”说清楚，再决定走哪条路线、做什么实验、什么时候停。

## 正文

新版正文在 [docs/book/](docs/book/README.md)，十九章加八个附录，按“问题、字节路线、语义路线、支撑设施、工程化”组织。

### 第一部分：问题与判据

- [第 1 章 客户端重建问题](docs/book/01-problem.md)
- [第 2 章 两种正确性](docs/book/02-two-correctness.md)
- [第 3 章 证据与 oracle](docs/book/03-evidence.md)

### 第二部分：字节一致路线

- [第 4 章 固定目标与工具链](docs/book/04-target-and-toolchain.md)
- [第 5 章 全量 IL 与方法目录](docs/book/05-il.md)
- [第 6 章 Unity、IL2CPP 与官方源码](docs/book/06-unity-source.md)
- [第 7 章 候选生成、冷编与差分](docs/book/07-compare-loop.md)
- [第 8 章 规则、修复目录与停止条件](docs/book/08-rules-and-stopping.md)

### 第三部分：语义一致路线

- [第 9 章 行为契约](docs/book/09-semantic-contracts.md)
- [第 10 章 调用边界与共享义务](docs/book/10-call-boundaries.md)
- [第 11 章 研究记录与正式覆盖](docs/book/11-research-vs-formal.md)

### 第四部分：共享资产与基础设施

- [第 12 章 数据、标签与模型](docs/book/12-data-and-models.md)
- [第 13 章 Agent、状态与交接](docs/book/13-agents-and-handoff.md)
- [第 14 章 账本、发布与归档](docs/book/14-ledgers-and-release.md)

### 第五部分：工程化专题

- [第 15 章 运行时证据与快照](docs/book/15-runtime-evidence.md)
- [第 16 章 批量生产与正式发布](docs/book/16-production-pipeline.md)
- [第 17 章 编译器后端：c2 与 NColor](docs/book/17-compiler-backend.md)
- [第 18 章 模型实验协议](docs/book/18-model-experiments.md)
- [第 19 章 工具链与运行手册](docs/book/19-toolchain-and-runbook.md)

### 附录

- [A 版本矩阵](docs/book/appendix/A-version-matrix.md)
- [B 产物地图](docs/book/appendix/B-artifact-map.md)
- [C 证据记录模板](docs/book/appendix/C-evidence-template.md)
- [D 术语表](docs/book/appendix/D-glossary.md)
- [E 决策记录索引](docs/book/appendix/E-decisions.md)
- [F 案例索引](docs/book/appendix/F-cases.md)
- [G 操作手册](docs/book/appendix/G-playbooks.md)
- [H 发布边界](docs/book/appendix/H-publication.md)

## 两条主线

字节一致路线关心候选能否生成与零售版本相同的机器码。它依赖固定客户端、Unity/IL2CPP、MSVC/c2、全量 IL、冷编和重定位差分。单方法精确、链接后精确和文件级一致是不同层级，不能混用。

语义一致路线关心候选在约定前置条件和调用边界内是否与零售行为等价。它依赖契约、求解器、第二实现、运行时观察和调用者分析。语义闭合只进入研究记录，不自动进入正式覆盖。

IL、Unity 工具链、官方运行时源码、客户端文件、数据、模型、Agent 和账本，都是服务这两条主线的支撑层。

## 复现范围

| 级别 | 内容 | 条件 |
|---|---|---|
| R0 | 方法与判断 | 只读本仓库 |
| R1 | 账本/数字核对 | 研究仓库和本机检查点 |
| R2 | 版本、工具链、输入核验 | 自持同版本客户端和工具链 |
| R3 | 单函数/单实验 | R2 加运行手册配方 |
| R4 | 单路线一批 | 固定面板、留出和本机证据 |
| R5 | 全量/训练 | 本机二进制、权重、GPU、Unity、累计树 |

本仓库不承诺 R2–R5 的一键复现。客户端、权重、日志和累计树不在仓库内；公开材料只提供方法、判据、流程和脱敏后的结果。

完整说明见 [复现操作手册](docs/book/appendix/playbooks/reproduction.md)。

## 环境

项目使用的版本矩阵包括 RF4 Windows 4.0.25034、Unity 2022.3.62f3c1、IL2CPP metadata v31、MSVC/c2 19.44 系列、.NET SDK 10.0.400、ILSpyCmd 11.2.0.10050、Python 3.13.14。完整说明见 [附录 A 版本矩阵](docs/book/appendix/A-version-matrix.md)。

版本号用于核验；原始客户端、工具链二进制、哈希清单和本机路径不在仓库中。

## 边界

本项目研究自持副本上的兼容性行为，不分发客户端二进制、反编译全文、资源或生成代码。公开材料只保留方法、脱敏后的观察和复验方法。涉及法律或使用条款的判断，按 [第 14 章](docs/book/14-ledgers-and-release.md) 的发布边界处理。

材料发布边界见 [附录 H](docs/book/appendix/H-publication.md)。

## 维护

正文只写可迁移的判断，过程日志留在研究仓库。会变化的数字要标注快照和日期。验收口径、路线组合、数据身份或账本边界发生变化时，写 ADR。旧的分篇草稿已经合并进正文，不再单独保留。

## License

本仓库的文字内容采用 [Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/) 许可。转载、引用或改编时请注明来源。

完整许可文本见 [LICENSE](LICENSE)。仓库中的第三方工具名称、商标和引用材料仍归其各自权利人所有。
