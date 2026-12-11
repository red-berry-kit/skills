---
name: redberry-coding
description: Use when implementing or refactoring an agreed Red Berry change, integrating generated clients, or applying an authorized bug fix.
---

# 红莓编码

按已明确需求、方案和实施安排实现，产出可验收的改动。缺少关键行为、任务映射或设计决定时分别交 `redberry-requirements`、`redberry-design`、`redberry-planning` 补齐；局部变更可直接引用已有约定。

## 任务顺序

1. 以目标项目规则为准：按[设计与架构](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/design.md)核对源码归属、公开入口、装配与校验边界；实现方法按[开发约定](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md)执行。
2. 按[依赖现有能力优先](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#依赖现有能力优先)查当前版本推荐用法、完整示例与已有机制，确认接入模式后再安排实现；依赖提供的方案缺口明确后才自行补充。
3. 按[行为过程与生命周期](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#行为过程与生命周期)推演触发到收尾的行为链，再安排状态与更新顺序；小步实现完整行为，保留验收对应。
4. 按模块契约实现默认装配：模块专属接线留在模块内，由生成装配提供；生成产物的问题改在源码、生成输入或官方配置，再从项目现有生成入口重跑并核对差异；同步验证副本按项目机制处理，只作查阅。
5. 从目标项目的依赖声明、锁文件、实际脚本及工具帮助核对工具、版本和命令，执行必需检查：格式、静态、编译与独立类型检查，以及本次行为与边界的相关测试；已有有效证据可复用。
6. 接口、迁移、配置与版本变化同步所属模块说明、调用方及相关测试。
7. 记录改动、实际检查结果、失败与未执行项，核对需求未被实现细节缩小。

## 关键判断

- **命名：** 所有受影响名称按全局[命名判据](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#命名判据)逐个核对定义与实际使用位置，再确定命名与复用；名称变更同步引用、生成来源、文档、语言资源及相关测试，并遵循兼容契约。已有实现或测试中的名称不作为合规依据。可观察结果：每个改名位置能说出上下文和保留或精简的理由。
- **接入与决定一致：** 实现后核对实际接入与已确认设计、选型一致；超出既定接口或状态方案时返回设计。
- **故障修复：** 先确认失败判据再改根因；新行为按风险建立可观察的回归验证。
- **共享逻辑：** 改动追踪所有调用方，不只覆盖报错入口。
- **失败处理：** 用户操作、失败处理或后端执行按[错误反馈与诊断](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/diagnostics.md)分别落实纠错反馈与开发诊断，按对应完成条件自查。
- **多应用：** 多个应用的路由、资源或交付按[独立应用边界](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/design.md#独立应用边界)装配。
- **国际化：** 用户界面、用户可见 API 消息及语言格式按[国际化契约](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/i18n.md)落实前后端规范。
- **模块能力：** 使用或调整模块能力时读实际安装版本的 `README.LLMS.md`，执行全部适用使用契约。
- **插槽：** 声明或使用跨模块插槽时按[插槽声明](references/slot-declarations.md)核对名称、写法和目标选择；字段形状以实际安装版本的清单声明与代码注释为准，不凭记忆填写。
- **风格：** 满足适用规范后沿用邻近风格与语言惯例，跨模块只通过公开入口协作。

## 完成条件与自审

同时满足才算编码完成；验收与复查完成前只标记编码完成。

- **核对实现（交付前）：** 改动覆盖计划中的验收对应，实现与生成产物一致；手改生成产物或缩小需求，判失败。
- **核对检查（交付前）：** 格式、静态、编译、独立类型检查与本次相关测试已执行，结果来自本轮或写明复用理由；用构建通过替代独立类型检查，判失败。
- **核对记录（交付前）：** 改动、实际结果、失败与未执行项已记录；受影响文档写最终规则，实验与过程证据留在已有过程资料区。
- **核对边界（交付前）：** 超出既定接口或状态方案时已回设计，没有夹带无关重构。

## 交接

实现与生成产物一致、局部检查有证据后，更新任务记录，按 `redberry-verification` 选择验收方式。小改动由当前 agent 针对性验证和复查；需要独立验收时交接源码与原始证据，再交审查，不替验收者预填结论。遇到失败进入 `redberry-debugging`，修复后按原验收条件验证；验收或审查问题按 `using-redberry` 处理。必需检查受阻时明确阻断并继续独立工作。低风险文案或等价局部修改核对实际差异及适当现有检查，无需新增镜像实现的测试。只交付计划、代码草案或未执行的验证安排时，按实际状态说明交付范围。
