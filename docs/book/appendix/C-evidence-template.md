# 附录 C 证据记录模板

一条证据记录要能让另一个人只凭记录重跑。下面的字段可以按任务裁剪，但不应省略版本、观察和反例。

```yaml
id:
date:
owner:
claim: >
  在 <版本/哈希> 下，<入口> 在 <条件> 时表现出 <行为>。
type: fact | inference | hypothesis
level: L0 | L1 | L2 | L3 | L4
scope: unit | call-boundary | linked-module | file | mechanism

version:
module_hash:
toolchain:
inputs:
procedure:
observation:
first_diff:
artifact_paths:
counterexample:
open_questions:
reviewer:
review_result: pass | fail | needs-more
```

## 填写要求

- `claim` 要写条件和范围，不能只写“这个方法正确”。
- `type` 和 `level` 要匹配；L2 及以下不能写成 `fact`。
- `procedure` 要包含空目录、工具版本、参数和输入来源。
- `artifact_paths` 要真实存在，并带哈希或摘要。
- `counterexample` 为空时，结论只能标成 `hypothesis` 或 `inference`。
- 口径变化时先写 ADR，再改记录。

## 示例

```yaml
id: example-0001
date: 2026-01-01
owner: researcher
claim: >
  在客户端 X、Unity Y、MSVC Z 下，候选 A 在空目录冷编后，
  目标函数字节、引用和单段展开与零售产物一致。
type: fact
level: L4
scope: unit
version: "X"
module_hash: "sha256:..."
toolchain: "MSVC Z / c2 ..."
inputs: "candidate source: sha256:..."
procedure: "empty dir; fixed includes; fixed flags; two independent runs"
observation: "strict score 0; N references in order; expansion identical"
first_diff: "none"
artifact_paths: "receipts/..., logs/..."
counterexample: "not tested on other paths of the same family"
open_questions: "does it survive linked build?"
reviewer: "second agent"
review_result: pass
```
