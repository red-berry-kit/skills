---
name: redberry-code-review
description: Use when reviewing Red Berry code for requirement compliance, design issues, project conventions, verification gaps, or regressions after fixes.
---

# 红莓代码审查

对照需求、已定方案、变更范围和验证证据，找出可定位的实际问题；只审查时不改源码。规范按需读[开发约定](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md)。

## 任务顺序

1. 固定审查对象：用可用的 Git 基点和当前工作区变更，包含新增及未跟踪文件；无 Git 或历史基线时，以文件清单和当前内容固定范围，说明无法判定的历史差异，不因此放弃审查。
2. 对照需求和方案检查行为：按[行为过程与生命周期](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#行为过程与生命周期)追踪输入、调用、过渡状态、收尾与结果；检查模块职责、公开接口、依赖、不变量及失败行为；共享机制检查相关调用入口；复查覆盖修复新影响的行为。
3. 按[设计与架构](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/design.md)核对职责与生成边界，从目标项目的依赖声明、锁文件和任务入口核对工具、版本及工程检查，复用工具已有结果。
4. 核对验收条件与证据：从需求约束重新核对能力适配与行为证据，分别报告；可复用模块检查默认装配及干净消费应用的 CLI 安装证据；核对源码、环境与用例是否匹配。
5. 按影响排序报告问题，维护原问题清单，已修、仍存或待验分开记录，避免重复报同一根因。

## 关键判断

- **适配与行为：** 两者分别核对、分别报告；功能通过不能证明适配合格。遗漏适用能力且无充分不适配依据，列为必修；缺少适用候选或排除依据时先补查，不以「没找到」结案。
- **模块能力：** 读实际安装版本的 `README.LLMS.md`，按全部适用使用契约核对设计、选型与接入；用户指定参考时核对差异依据。
- **国际化：** 界面、用户可见 API 消息或语言格式对照[国际化契约](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/i18n.md)核查实现与验收覆盖，定位遗漏的消息、格式或资源装配。
- **命名：** 按全局[命名判据](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#命名判据)核对受影响的「名称＋使用位置」，记录原名、该处上下文、精简表达与保留／修改／待核实依据；相同依据可合并列出。已读取但未判断的标明未检查，并区分规范问题与词形偏好。
- **失败与诊断：** 涉及失败处理或后端执行时按[错误反馈与诊断](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/diagnostics.md)检查用户纠正／恢复、故障定位及耗时查询；错误漏报和正常拒绝产生诊断噪声都列为必修。
- **交付缺陷：** 可复用模块的默认装配只在 examples 中提供、干净应用无法只填必要配置使用时，列为交付缺陷。

## 完成条件与自审

同时满足才算审查完成：

- **核对问题记录（报告前）：** 每项含位置、触发条件、影响、证据、修复或复查方向；缺项或无法定位，判失败。
- **核对覆盖边界（报告前）：** 说明检查了哪些入口与规范、哪些未检查；把未检查写成通过，判失败。
- **核对证据（报告前）：** 结论对应实际源码和原始证据；只依据实现者摘要或测试数量，判失败。
- **核对问题状态（报告前）：** 原问题清单已更新，已修、仍存、待验分开；重复报同一根因，判失败。

## 交接

输出审查范围、问题及处置状态、实际检查和验证限制，更新同一任务记录；没有发现问题时也说明覆盖边界，不给出全面正确性保证。仅审查任务在报告处收尾，不修改源码。已有修复授权时把问题交回 `using-redberry`；修复后按 `redberry-verification` 重核旧证据有效性，选择直接验证或独立验收复验，再回本阶段复查，维护同一问题记录。
