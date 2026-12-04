# 第 4 章 固定目标与工具链

字节一致和语义一致都建立在同一组输入上：一份锁定客户端、一个 Unity/IL2CPP 版本、一套编译器和一个恢复工具链。这些东西的位置和用途如果不固定，后面的地址、类型和比较结果都不可比。

这一章按“文件在哪里、能回答什么问题、不能回答什么问题”来说明研究对象。路径以安装目录的相对位置表示，不写本机绝对路径。

## 4.1 客户端文件

客户端安装目录里与逆向直接相关的文件通常有五类。

`GameAssembly.dll` 是 IL2CPP 生成的原生模块，包含方法实现、导入表和大量运行时调用。它是字节比较的 oracle，也是地址和机器码的来源。

`<Game>_Data/global-metadata.dat` 是 IL2CPP 元数据，记录类型、方法、字段、字符串和部分布局信息。它告诉你“有哪些方法”，但不包含方法体。

`UnityPlayer.dll` 是 Unity 播放器运行时，负责引擎对象、场景、资源和引擎 API 的边界。它帮助理解客户端与引擎之间的调用关系，但不是游戏逻辑本身。

`baselib.dll` 是 Unity 的基础库，导出很多底层函数。客户端的导入表会引用这些导出；检查导入槽和导出名，可以判断某个调用到底落在哪个运行时函数上。

`lib_burst_generated.dll` 是 Burst 编译产物，常见于 `Plugins/x86_64/` 或游戏根目录。它的导出名通常是哈希，不能从名字直接看出用途；需要从调用者或运行时注册关系反推。

这些文件都属于客户端副本，不进入公开仓库。公开材料只能写版本、哈希、目录相对位置和用途。

## 4.2 Unity 安装目录

Unity 编辑器安装目录里有两类材料：IL2CPP 工具链和官方 C++ 运行时源码。

IL2CPP 的部署工具通常在：

```text
<UnityEditor>/Editor/Data/il2cpp/build/deploy/il2cpp.exe
<UnityEditor>/Editor/Data/il2cpp/build/deploy/il2cpp.dll
<UnityEditor>/Editor/Data/il2cpp/build/deploy/Unity.IL2CPP.dll
<UnityEditor>/Editor/Data/il2cpp/build/deploy/Unity.IL2CPP.DataModel.dll
```

`il2cpp.exe` 和 `il2cpp.dll` 是构建驱动，负责读取程序集、生成 C++ 和调用本机编译器。`Unity.IL2CPP.dll` 是核心生成器，真正决定 IL 如何逐条翻译成 C++，其中的 `MethodBodyWriter` 和 `CodeWriterExtensions` 是理解字段写入、结构体赋值、调用和分支生成形态的关键。`Unity.IL2CPP.DataModel.dll` 提供类型和字段的解析模型。

这些文件是官方工具，不是游戏源码。需要知道生成规则时，可以用 ILSpy 反编译 `Unity.IL2CPP.dll`，直接看 `MethodBodyWriter` 的处理逻辑，而不是靠猜测同一段 C# 会生成什么 C++。生成器版本必须与客户端使用的 Unity patch 一致。

IL2CPP 的官方 C++ 运行时源码通常在：

```text
<UnityEditor>/Editor/Data/il2cpp/libil2cpp/
```

这个目录通常有四十多个子目录，包含 `vm/`、`gc/`、`metadata/`、`codegen/`、`icalls/` 和平台抽象层。它不是游戏源码，但可以回答很多底层问题：

- 某个 `il2cpp_codegen_*` 辅助方法实际做什么；
- 对象头、数组、字符串、委托、异常在原生层怎么表示；
- 类型初始化、静态构造、接口分派、虚调用走哪条路径；
- 导入函数和运行时 API 的签名、参数和返回值；
- 某些内联辅助在什么条件下被调用。

这些答案对两条路线都有用。字节路线用它解释候选 C++ 里的辅助调用为什么出现；语义路线用它确认运行时边界和异常行为。

Unity 的托管程序集和引擎 API 通常在：

```text
<UnityEditor>/Editor/Data/Managed/UnityEngine/
```

它们提供类型签名、引擎 API、属性信息和部分托管实现。它们能帮助确认方法签名和调用契约，但不能替代游戏程序集的方法体恢复。

## 4.3 编译器

逐字节路线需要固定 MSVC 和它的后端。典型位置是：

```text
<VisualStudio>/VC/Tools/MSVC/<version>/bin/Hostx64/x64/cl.exe
<VisualStudio>/VC/Tools/MSVC/<version>/bin/Hostx64/x64/c2.dll
```

`cl.exe` 是驱动，`c2.dll` 是后端。官方客户端 DLL 的工具链标记指向 MSVC 19.44 系列；具体 build、c2 参数和运行时库版本要按锁定清单确认。仅拿到同版本 `c2.dll` 不代表能还原官方编译时的内部状态，因为寄存器分配和调度依赖前端生成的中间表示和编译选项。

编译器的用途不是“把源码编出来”这么简单。它决定了：

- 结构体赋值、浮点比较、整数提升生成什么指令；
- 内联函数在什么阈值下展开；
- 虚调用、接口调用、委托调用走直接调用还是辅助函数；
- 寄存器压力和栈帧布局如何变化。

这些行为会直接出现在首差里。第 7 章会比较候选和原版时反复用到这些观察。

## 4.4 恢复与分析工具

IL2CPP 恢复工具负责把元数据和原生模块恢复成 IL/托管程序集。常见工具包括 Cpp2IL 及其兼容分支。工具版本必须与 Unity/IL2CPP 版本匹配；不匹配时会出现方法体缺失、类型错位、泛型共享方法丢失等问题。

反编译/反汇编工具用于查看机器码和调用关系，例如 Ghidra、objdump、ILSpy。资产工具用于只读查看 Unity 资源。它们的作用是分析，不是 oracle。

恢复工具和分析工具的版本要记录在环境清单里。工具升级后，旧回执不能直接和新结果混在一起；至少要先重跑一组已知样本，确认差异来自工具还是来自输入。

## 4.5 一张用途表

| 材料 | 典型位置 | 能回答 | 不能回答 |
|---|---|---|---|
| `GameAssembly.dll` | 客户端根目录 | 机器码、地址、导入表、字节 oracle | 原始 C# 结构、运行时意图 |
| `global-metadata.dat` | `<Game>_Data/` | 类型/方法/字段/字符串目录 | 方法体 |
| `il2cpp.exe` | Unity `Editor/Data/il2cpp/build/deploy/` | 由程序集生成 C++ 的构建流程 | 游戏逻辑真值 |
| `Unity.IL2CPP.dll` | Unity `Editor/Data/il2cpp/build/deploy/` | IL 到 C++ 的逐条生成规则 | 运行时行为 |
| `libil2cpp` 源码 | Unity `Editor/Data/il2cpp/libil2cpp/` | 运行时助手、ABI、对象布局 | 游戏方法体 |
| MSVC `cl.exe`/`c2.dll` | VS `VC/Tools/MSVC/<ver>/bin/Hostx64/x64/` | 指令选择、调度、代码生成 | 官方编译内部状态 |
| `baselib.dll` | 客户端根目录 | 导入槽、导出名、底层 API | 游戏逻辑 |
| `UnityPlayer.dll` | 客户端根目录 | 引擎边界、运行时调用 | 游戏方法体 |
| `lib_burst_generated.dll` | `Plugins/x86_64/` 或根目录 | Burst 导出、哈希名入口 | 用途（需调用者反推） |
| Unity 托管程序集 | `Editor/Data/Managed/` | 类型签名、引擎 API、属性 | 游戏方法体 |

## 4.6 版本矩阵

项目使用的版本矩阵包括：

- 客户端：RF4 Windows 4.0.25034；
- 引擎：Unity 2022.3.62f3c1；
- 元数据：IL2CPP metadata v31；
- 字节匹配：MSVC/c2 19.44 系列；
- 发射和工具：.NET SDK 10.0.400，ILSpyCmd 11.2.0.10050；
- 替代 C++ 工具链：llvm-mingw 20261117 / clang 23.1.6；
- 脚本：Python 3.13.14。

版本矩阵用于核验，不包含工具二进制、客户端文件、哈希清单和本机路径。

## 4.7 混用版本的典型后果

客户端版本变了，地址和类型布局会变，旧回执不能直接复用。Unity patch 变了，IL2CPP 生成的 C++ 形态会变，同一段 IL 可能生成不同的辅助调用。MSVC build 或参数变了，首差可能整体移动，旧修复的分数失去可比性。恢复工具版本变了，方法体数量和类型绑定可能变化。

因此，任何比较开始前先核对四件事：客户端哈希、Unity 版本、IL2CPP 版本、工具链版本。四项都匹配，结果才有可比性；任何一项不匹配，先记录差异，不要用旧结论解释新版本。
