---
name: redberry-design
description: Use when a Red Berry change needs frontend component or hook selection, architecture, module responsibilities, public interfaces, state transitions, dependencies, or abstraction decisions.
---

# 红莓设计

决定职责归属、公开接口、状态与装配方式，产出可实施的方案。需求缺口交 `redberry-requirements`，事实缺口交 `redberry-research`。

## 任务顺序

1. 核对需求与已查证事实，按[依赖现有能力优先](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#依赖现有能力优先)确认已有依赖对当前场景的推荐接入模式，再决定职责与状态方案；已有且仍适用的决定直接复用。
2. 按[设计与架构](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/design.md)划分职责、公开接口、依赖方向和装配边界。公开接口与配置按[命名判据](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#命名判据)检查业务意图、上下文与术语一致性，用实际调用或配置示例验证可理解性。
3. 按[行为过程与生命周期](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/conventions.md#行为过程与生命周期)沿操作与数据流设计关键行为：状态归属、关键过渡中的可观察状态与不变量、资源生命周期，以及必要的失败、取消、恢复、事务和并发边界。
4. 把方案行为对应到验收条件，写明关键取舍、受影响模块、兼容或迁移影响和待验假设。

## 关键判断

- **抽象取舍：** 默认选简单直接的方案；新增抽象须对应实际变化点，并说明它避免了什么重复或耦合。可观察结果：能指出去掉该抽象后需要重复实现的具体位置，否则不引入。
- **共享状态：** 列出所有受影响的读写入口，说明状态迁移和清理顺序；只改报错入口或只覆盖一条路径，判失败。
- **可复用模块：** 按其交付契约设计默认装配，列清必要配置与可选扩展；示例手工接线不能代替默认能力。可观察结果：干净应用只填必要配置就能使用核心能力。
- **参考实现：** 用户指定参考时核对实际参考与需求，记录采用方式和有依据的差异，不以口头描述代替实际参考。
- **用户可见内容：** 涉及界面、用户可见 API 消息或语言格式时，按[国际化契约](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/i18n.md)明确前后端翻译分工、语言状态、资源归属和默认装配。
- **多应用交付：** 涉及多个应用的资源、路由或交付时，按[独立应用边界](https://raw.githubusercontent.com/red-berry-kit/skills/main/standards/design.md#独立应用边界)核对声明驱动装配、应用命名、路径冲突与跨应用隔离。
- **可行性：** 必须实测才能定的部分，明确候选与通过判据，交 `redberry-proof-of-concept`，结果返回本阶段定案。

## 完成条件与自审

同时满足才算设计完成：

- **核对行为（交付前）：** 每条范围内行为都有归属、接口、关键状态与不变量；缺归属或状态迁移无法判断，判失败。
- **核对接口（交付前）：** 调用方必须知道的输入、输出、错误和不变量已写明；只能从实现代码推断，判失败。
- **核对验收对应（交付前）：** 每条验收条件都能找到方案中的落点与验证去向；缺项判失败。
- **核对边界（交付前）：** 受影响模块、兼容或迁移影响、待验假设已列出；把未验证假设写成定案，判失败。

## 交接

交付职责与接口、关键行为与不变量、验收对应、取舍及限制，更新同一任务记录。关键决定有依据、范围内行为有验证去向时交 `redberry-planning`；有阻断项则标记初步方案并说明所需证据。局部修改沿用既有方案时，直接说明改法及影响，不额外写设计文档。只要求设计时在方案交付后停止。
