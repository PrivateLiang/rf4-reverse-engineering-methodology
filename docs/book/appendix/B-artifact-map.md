# 附录 B 产物地图

这张表说明不同材料能回答什么问题，避免拿错证据。路径以安装目录或工程的相对位置表示，不写本机绝对路径。

| 材料 | 典型位置 | 能回答 | 不能回答 |
|---|---|---|---|
| `GameAssembly.dll` | 客户端根目录 | 机器码、地址、导入表、字节 oracle | 原始 C# 结构、运行时意图 |
| `global-metadata.dat` | `<Game>_Data/` | 类型/方法/字段/字符串目录 | 方法体 |
| `UnityPlayer.dll` | 客户端根目录 | 引擎边界、运行时调用 | 游戏方法体 |
| `baselib.dll` | 客户端根目录 | 导入槽、导出名、底层 API | 游戏逻辑 |
| `lib_burst_generated.dll` | `Plugins/x86_64/` 或根目录 | Burst 导出、哈希名入口 | 用途，需要调用者反推 |
| `il2cpp.exe` | Unity `Editor/Data/il2cpp/build/deploy/` | 由程序集生成 C++ 的构建流程 | 游戏逻辑真值 |
| `Unity.IL2CPP.dll` | 同上 | IL 到 C++ 的逐条生成规则 | 运行时行为 |
| `libil2cpp/` 源码 | Unity `Editor/Data/il2cpp/libil2cpp/` | 运行时助手、ABI、对象布局 | 游戏方法体 |
| Unity 托管程序集 | Unity `Editor/Data/Managed/UnityEngine/` | 类型签名、引擎 API、属性 | 游戏方法体 |
| MSVC `cl.exe` / `c2.dll` | VS `VC/Tools/MSVC/<ver>/bin/Hostx64/x64/` | 指令选择、调度、代码生成 | 官方编译内部状态 |
| 冷编产物 | 研究工程/输出目录 | 候选机器码、差分输入 | 原版行为 |
| 差分报告 | 研究工程/回执 | 首差、严格分、重定位 | 语义证明 |
| 求解器/契约测试 | 研究工程/实验目录 | 约定范围内的语义 oracle | 契约外行为 |
| 数据 manifest/audit | 数据快照目录 | 来源、计数、标签、split、heldout | 原始方法体 |
| ADR/状态页/回执 | 文档/工程目录 | 口径、下一动作、证据路径 | 结果本身 |

## 使用顺序

先问“要证明什么”，再选能提供独立观察的材料。同一来源的多个产物只算一个证据；找不到对应产物时，记“未定位”，不要用命名或注释补。

公开材料只给结论、版本、入口和复验方法，不提供受版权保护的原文或可执行提取细节。
