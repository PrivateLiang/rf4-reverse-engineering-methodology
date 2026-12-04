# 客户端重建：从字节匹配到语义验证

这本书讨论一个 Unity IL2CPP 客户端的重建方法。它围绕两个问题展开：候选实现能否生成与零售版本一致的机器码，以及候选实现能否在约定范围内与零售行为等价。IL、Unity、官方运行时源码、数据、模型和 Agent 都是服务这两个问题的支撑层。

第一部分定义问题和判据，第二部分讲字节路线，第三部分讲语义路线，第四部分讲共享资产和基础设施，第五部分讲运行时取证、批量生产和正式发布这些工程化专题。第一次阅读可以按顺序读；如果只关心一条路线，可以从第 4 章或第 9 章进入，再回看第 1 到 3 章的定义。

字节路线的阅读顺序是第 4、5、6、7、8 章；语义路线是第 9、10、11 章；数据、Agent 和账本分别在第 12、13、14 章。附录用于查版本、产物、模板和决策记录，不承担论证。

## 第一部分：问题与判据

- [第 1 章 客户端重建问题](01-problem.md)
- [第 2 章 两种正确性](02-two-correctness.md)
- [第 3 章 证据与 oracle](03-evidence.md)

## 第二部分：字节一致路线

- [第 4 章 固定目标与工具链](04-target-and-toolchain.md)
- [第 5 章 全量 IL 与方法目录](05-il.md)
- [第 6 章 Unity、IL2CPP 与官方源码](06-unity-source.md)
- [第 7 章 候选生成、冷编与差分](07-compare-loop.md)
- [第 8 章 规则、修复目录与停止条件](08-rules-and-stopping.md)

## 第三部分：语义一致路线

- [第 9 章 行为契约](09-semantic-contracts.md)
- [第 10 章 调用边界与共享义务](10-call-boundaries.md)
- [第 11 章 研究记录与正式覆盖](11-research-vs-formal.md)

## 第四部分：共享资产与基础设施

- [第 12 章 数据、标签与模型](12-data-and-models.md)
- [第 13 章 Agent、状态与交接](13-agents-and-handoff.md)
- [第 14 章 账本、发布与归档](14-ledgers-and-release.md)

## 第五部分：工程化专题

- [第 15 章 运行时证据与快照](15-runtime-evidence.md)
- [第 16 章 批量生产与正式发布](16-production-pipeline.md)
- [第 17 章 编译器后端：c2 与 NColor](17-compiler-backend.md)
- [第 18 章 模型实验协议](18-model-experiments.md)
- [第 19 章 工具链与运行手册](19-toolchain-and-runbook.md)

正文十九章和八个附录已完成初稿，并做过章节顺序、链接、术语和目录一致性检查。

## 附录

- [A 版本矩阵](appendix/A-version-matrix.md)
- [B 产物地图](appendix/B-artifact-map.md)
- [C 证据记录模板](appendix/C-evidence-template.md)
- [D 术语表](appendix/D-glossary.md)
- [E 决策记录索引](appendix/E-decisions.md)
- [F 案例索引](appendix/F-cases.md)
- [G 操作手册](appendix/G-playbooks.md)
- [H 发布边界](appendix/H-publication.md)
