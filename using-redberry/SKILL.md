---
name: using-redberry
description: Use when working in a Red Berry project, especially when declaring modules, wiring slots, running CLI generation, or keeping generated artifacts consistent.
---

# 红莓框架入口

红莓框架的模块系统、插槽装配、CLI 与生成产物各有固定契约。本 Skill 决定什么时候该读哪份约定，并给出框架特有的判断依据。业务需求分析、排期、UI 设计等通用工程方法不在本 Skill 范围。

开始任务时先读适用的 `AGENTS.md`，使用模块前读其 `README.LLMS.md`。

## 参考文件

| 要做的事 | 读取 |
| --- | --- |
| 声明或使用跨模块插槽，核对槽位 ID、贡献 ID、目标绑定 | [插槽声明](references/slot-declarations.md) |
| 组织模块内部代码，判断是否拆成独立模块，设计公开入口或装配 | [设计](references/design.md) |
| 实现模块、处理生成产物、按模块契约接线 | [实现](references/implementation.md) |
| 写模块 `README.LLMS.md` | [模块文档](references/readme-llms.md) |
| 验收模块默认装配、生成一致性与插槽装配计划 | [验收](references/verification.md) |
| 生成产物出错、插槽装配失败、模块装配异常 | [排障](references/debugging.md) |
| 核对命名、已有能力和生命周期 | [开发约定](references/standards/conventions.md) |
| 核对模块边界、装配和校验职责 | [设计与架构](references/standards/design.md) |
| 处理失败反馈或记录诊断 | [错误反馈与诊断](references/standards/diagnostics.md) |
| 处理翻译、语言或时间语义 | [国际化](references/standards/i18n.md) |

## 关键判断

- **默认路径：** 改动明确时直接「实现 → 针对性验证 → 差异复查 → 交付」。涉及上表事项时，按需读取对应参考。
- **框架能力优先：** 红莓 CLI 已提供 `create`／`add`／`gen`／`install`／`inspect`／`check` 等命令，模块已提供的能力优先复用。命令以目标项目实际任务定义为准，不凭记忆填写参数。
- **生成产物只读：** 产物由生成得到，问题改在源码、生成输入或官方配置，再从项目入口重跑。手改产物会被下次生成覆盖。
- **契约来源：** 模块的使用约定在 `README.LLMS.md`，字段形状在清单声明与代码注释，技术规则随 Skill 分发在 `references/standards/`。读实际安装版本，不凭记忆。

## 完成条件与自审

同时满足才能声称完成：

- **核对契约：** 改动涉及的模块、插槽、生成产物各自有对应契约依据，能指出来源。凭记忆填写字段或槽位名称，判失败。
- **核对生成一致：** 生成产物与源码、生成输入一致，从项目入口重跑后无差异。手改产物，判失败。
- **核对验证证据：** 证据来自本轮实际执行，或写明复用理由且基准未变。只有自述，判失败。
- **核对缺项：** 未验证项、阻断原因和补验条件已列出。缺项被省略，判失败。
