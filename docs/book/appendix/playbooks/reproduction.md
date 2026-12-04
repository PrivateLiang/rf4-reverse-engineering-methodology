# Playbook · 复现

> 适用：别人读完方法论/逆向仓库后，想按流程复现结论。  
> 先问：要复现的是**方法、账本、单函数、单路线，还是全量/训练**？这四个门槛完全不同。

## 0. 结论先行

- **方法论仓库本身不能复现结果。** 它定义判据、证据等级和流程，不携带原始二进制、工具链、数据、模型权重。
- **逆向仓库具备“同机 + 同证据”的复现文档**：`HANDOFF.md`、`STATUS.md`、`design.md`、`runbook.md`、`tool-index.md`、`env/manifest.json`、`read_pipeline_state.py`、`check_handoff.py`。
- **但它不是一键复现包。** 官方客户端、Unity、MSVC、模型权重、生成源码、OBJ/日志、累计树留在本机；仓库只带源码、规则和摘要。
- 因此正确的说法是：**可以分级复现，不是“拉下来就能跑出同样 DLL/同样覆盖”。**

## 1. 复现分级

| 级别 | 复现什么 | 需要什么 | 成功证据 | 不能证明 |
|---|---|---|---|---|
| **R0** 方法复现 | 判断过程、证据规则、停止条件 | 只读本仓库 | 能独立复述判据并指出反例 | 任何代码/数字 |
| **R1** 账本核验 | 当前/历史数字是否对得上 | 逆向仓库 + 本机检查点（若缺则读状态页基线） | `read_pipeline_state.py`、`check_handoff.py` 通过；账本数字一致 | 原生执行/字节一致 |
| **R2** 环境核验 | 版本、工具链、输入是否同一 | 自持的锁定客户端 4.0.25034；`env/manifest.json` 的哈希；工具链 | 客户端/元数据/DLL 哈希匹配 | 结果正确 |
| **R3** 单元复现 | 一个 RVA/一个实验 | R2 + `runbook.md` 对应配方 + 输入回执 | 冷编产物、首差/严格分、引用/重定位符合预期 | 整路线/全量 |
| **R4** 路线复现 | 路线 3 或 U02 的一批 | R3 + 固定开发/留出面板 + 本机证据 | 同预算指标、分流原因、独立复核可复现 | 正式全量 |
| **R5** 全量/训练 | 全量覆盖、模型训练 | R4 + 全部本机产物 + GPU/Unity/存储 + 验收端 | 完整账本/整树/训练回执 | 外部可复现（当前不具备） |

**本仓库能做到的上限是 R0/R1（R1 依赖本机检查点）；R2–R5 需要自持正版客户端和本机证据。**

## 2. 最小复现流程

### 第一步：选级别

不要从“跑全量”开始。先写一句：

```text
我要复现的是：R__ 级别，目标是：<一个可判定的结果>
```

### 第二步：读接手入口，不读聊天记录

在逆向仓库依次读：

1. `docs/pipeline/HANDOFF.md`；
2. `docs/pipeline/STATUS.md`；
3. `docs/pipeline/design.md`（裁判边界/发布事务）；
4. 与目标相关的 `docs/pipeline/explorations/` 回执。

### 第三步：先跑只读校验

```powershell
git status --short
python -B src/tools/read_pipeline_state.py
python -B src/tools/check_handoff.py
```

- 本机检查点缺失：只能引用状态页最后登记的基线，**不能假装本机已验证**；
- 摘要不同：先查版本/工具/输入差异，不要重置进度；
- 状态页与校验器冲突：以能复算的校验器为准。

### 第四步：核验环境

对 `env/manifest.json`：

- 客户端版本、`GameAssembly.dll` SHA-256、`global-metadata.dat` SHA-256；
- Unity / .NET / ILSpy / Ghidra / Cpp2IL 版本；
- 工具链版本与路径。

任何一项不同，**停止**；否则后面的差异无法归因。

### 第五步：选一个最小配方

从 `docs/pipeline/tool-index.md` 找到工具入口，再到 `docs/pipeline/runbook.md` 找对应小节。一个可复现配方至少要有：

- 输入路径 + 哈希；
- 命令/参数；
- 预期输出（分数、首差、引用数、产物哈希）；
- 失败分类（环境/版本/输入/工具/oracle）；
- 成本（时间/内存/存储）；
- 已知限制。

### 第六步：冷跑并记录

- 空目录、固定工具链、固定参数；
- 保存命令、日志、输出摘要；
- 与预期对比；不一致时先分类，不先改代码/账本；
- 写回执：复现级别、输入哈希、命令、结果、差异、结论。

### 第七步：只声明你复现到的层级

```text
R1 通过 ≠ 复现了函数
单函数精确 ≠ 整路线
整路线通过 ≠ 全量交付
```

## 3. 当前仓库的复现缺口

| 缺口 | 影响 | 建议 |
|---|---|---|
| 没有“干净机器 → 基线”的一键 bootstrap | 新机器需要手工装工具/恢复检查点 | 写 `REPRODUCE.md`：最小依赖、输入获取、校验命令 |
| `runbook.md` 是数百 KB 的任务配方，不是教程 | 新人不知道从哪一节开始 | 用本 playbook 的 R0–R5 入口做索引；每节补“前置/预期/失败分类” |
| 官方二进制/权重/日志不入库 | 外部无法完整复现 R2+ | 明确“需自持正版副本”；这里只给哈希/步骤/结论 |
| `check_handoff.py` 需要本机证据 | 无检查点时只能核验状态页数字 | 区分“账本基线”和“本机验证”；在回执里写清 |
| 模型/数据依赖 GPU/Unity/存储 | 外部无法复现训练曲线 | 只承诺方法论/数据卡/回执级复现；不承诺环境级 |
| 没有统一的“预期产物清单” | 配方之间预期格式不一致 | 建立 repro manifest：recipe → inputs → expected hashes |
| 没有自动复现测试 | 文档会漂移 | 每次大改后跑一个 R1 + 一个 R3 冒烟；失败即文档回归 |

## 4. 给读者的最短路径

### 只想理解方法

读 `README.md` + `docs/method/00/01/02`。不需要仓库数据。

### 想核对数字

R1：克隆逆向仓库，跑 `read_pipeline_state.py` / `check_handoff.py`；对照 `STATUS.md` 的基线，注明“本机/非本机”。

### 想复现一个函数

R2 → R3：

1. 核验版本/哈希；
2. 从 `tool-index`/`runbook` 选一个单函数配方；
3. 冷编、比较、写回执；
4. 只声明单函数层级。

### 想复现一条路线/训练

R4/R5：需要固定面板、留出哈希、本机证据、GPU/Unity；按 `gpu-model-handoff.md` 和对应路线回执走。当前项目暂停，恢复后先重跑 R1/R2，再谈 R3+。

## 5. 复现回执模板

```text
级别：R0/R1/R2/R3/R4/R5
目标：
版本/哈希：
输入：
命令：
预期：
实际：
差异分类：environment | version | input | tool | oracle | unknown
结论：通过 / 部分 / 失败
限制：
回执路径：
```

## 6. 检查表

- [ ] 写清楚要复现的级别了吗？
- [ ] 先读 HANDOFF/STATUS/design，而不是聊天记录？
- [ ] 先跑只读校验器了吗？
- [ ] 版本/哈希全部匹配吗？
- [ ] 配方有输入/命令/预期/失败分类吗？
- [ ] 冷跑、空目录、固定工具链吗？
- [ ] 只声明实际达到的层级吗？
- [ ] 失败被分类，而不是被“修到通过”吗？

## 7. 相关路径（在受控研究工作区中）

本本仓库不包含原始二进制、运行手册全文和本机检查点。实际复现时，在受控研究工作区中查找：

- 接手入口：`<research-workspace>/docs/pipeline/HANDOFF.md`
- 当前状态：`<research-workspace>/docs/pipeline/STATUS.md`
- 设计/裁判边界：`<research-workspace>/docs/pipeline/design.md`
- 运行手册：`<research-workspace>/docs/pipeline/runbook.md`
- 工具索引：`<research-workspace>/docs/pipeline/tool-index.md`
- 环境清单：`<research-workspace>/env/manifest.json`
- 账本/交接校验：`<research-workspace>/src/tools/read_pipeline_state.py`、`check_handoff.py`

本仓库的复现只承诺 R0/R1 的方法与流程；R2+ 需要自持客户端、锁定工具链和本机证据。


