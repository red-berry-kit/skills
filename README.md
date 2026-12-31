# Red Berry Skills

- 使用模块、装配插槽、编写模块或组织模块代码时，加载 [using-redberry](using-redberry/SKILL.md)。
- 编写、更新或审查模块 `README.LLMS.md` 时，加载 [redberry-readme-llms](redberry-readme-llms/SKILL.md)。

本仓库只收录**红莓框架特有**的约定。需求分析、任务排期、排障方法、界面设计等通用软件工程内容不属于这里：它们换任何项目都成立，写进 Skill 只会稀释框架契约的触发信号。

## 在项目中使用

将所需 Skill 的完整目录安装到客户端支持的位置。`using-redberry` 的正文按任务分节，涉及跨模块规范时按链接查阅随附文件，离线也可查阅。安装、更新后核对实际路径与发现结果，必要时让客户端重新扫描。由开发者安装和更新，Red Berry CLI 不管理 Skills。

项目 `AGENTS.md` 引用以下入口，并保留项目特有规则：

> 使用或编写红莓模块、装配插槽或核对生成结果时，读取已安装的 `using-redberry`。编写、更新或审查模块 `README.LLMS.md` 时，直接加载 `redberry-readme-llms`。

## 与 Trellis 配合

维护红莓框架时，从工作区根的 `.trellis/spec/project/index.md` 查现行需求和包级规范。Trellis 负责任务、验收记录与归档。红莓 Skill 提供模块接入、装配和手册维护的判断依据。行为发生变化时，在同一任务中核对需求、技术规范、相关 Skill 与版本化手册，只更新受影响的内容。

独立消费项目无需安装 Trellis。两个 Skill 可分别安装，按锁定版本和目标工程约束使用。Skill 的包内链接不得依赖开发工作区。

## 内容归属

| 材料 | 唯一负责的内容 |
| --- | --- |
| `using-redberry/SKILL.md` | 共用工作顺序，以及模块使用、插槽、模块编写、代码组织和装配验证的判据 |
| `redberry-readme-llms/SKILL.md` | 面向 Agent 的模块手册组织、写法与消费验收 |
| `using-redberry/references/standards/` | 下表划分的跨模块技术规则，不复制阶段流程或模块 API |
| 模块 `README.md` | 模块介绍 |
| 模块 `README.LLMS.md` | 当前版本的使用手册，含推荐接法、必要调用细节以及随模块交付的专题和示例链接 |
| 模块配套示例 | 可运行的使用代码、运行前提、命令和预期结果 |
| 项目或模块 `AGENTS.md` | 源码维护与验证要求，保留项目特有约束和 Skill 入口 |

模块 API、CLI 参数、生成目录和运行库细节由实现方随代码维护；读取实际安装版本，本仓库不另设转述或逐项跳转文件。

## 规范分工

每条技术规则只在所属文件完整定义；跨主题任务读取多个文件，不在各文件重复展开同一规则。技术选型、具体工具版本与项目任务配置不属于本规范集，由目标项目独立维护，不在 Skill 中维护或引用固定选型清单。

| 文件 | 回答的问题 | 内容边界 |
| --- | --- | --- |
| [开发约定](using-redberry/references/standards/conventions.md) | 实现时如何判断？ | 命名、依赖现有能力复用、行为过程与生命周期 |
| [设计与架构](using-redberry/references/standards/design.md) | 谁拥有、谁装配、谁校验？ | 模块／应用边界、扩展槽位、前端状态、接口与配置分层 |
| [错误反馈与诊断](using-redberry/references/standards/diagnostics.md) | 失败如何返回、展示和排查？ | 错误分类与聚合、用户反馈、故障及耗时日志 |
| [国际化](using-redberry/references/standards/i18n.md) | 语言和时间如何表达？ | 翻译分工、语言状态、消息资源、日期时间语义及验收 |

跨主题要求按各自责任分别定义，通过条件引用关联，不在某一专题包办其他专题的规则。

## 实践依据

| 社区实践 | 红莓中的判据和事实来源 |
| --- | --- |
| 将配置和依赖使用分开。[Fowler：依赖注入](https://martinfowler.com/articles/injection.html#SeparatingConfigurationFromUse) | 应用提供环境并选择装配，模块维护自身接线。实际入口和生成责任查对应版本 CLI 的模块编写协议。 |
| 用稳定标识和匹配的接口接入扩展，由集成者选装。[Backstage：Frontend Extensions](https://backstage.io/docs/frontend-system/architecture/extensions/) | 按[插槽声明](using-redberry/SKILL.md#插槽声明)区分定义、贡献、消费和目标绑定。字段、容量和目标范围来自红莓 CLI 的插槽协议。 |
| 公开接入点，保留私有实现的重构自由。[Go：模块布局](https://go.dev/doc/modules/layout)、[Node.js：包入口](https://nodejs.org/api/packages.html#package-entry-points) | 按[编写模块](using-redberry/SKILL.md#编写模块)和[组织模块代码](using-redberry/SKILL.md#组织模块代码)判断采用私有边界还是独立交付。实际公开面由红莓约定入口及模块声明确认。 |

### 框架与项目维护的 Skill

| 原文 | 红莓采用的写法 |
| --- | --- |
| [Expo Overview](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-overview/SKILL.md) | 用用户原话映射任务和资料入口，例如“装上了但用不了”。 |
| [TanStack Router Core](https://github.com/TanStack/router/blob/main/packages/router-core/skills/router-core/SKILL.md) | 按任务定位相关主题，涉及专题规范时再补读。生成类变更沿源头、产物和真实使用路径验收。 |
| [Better Auth Integration Guide](https://github.com/better-auth/skills/blob/main/better-auth/best-practices/SKILL.md) | 优先从锁文件定位实际版本。升级时分别核对当前版本和目标版本。 |
| [TanStack AI Agent Skills](https://tanstack.com/ai/latest/docs/getting-started/agent-skills) | 框架入口负责导航，版本化细节随能力维护。红莓通过模块随附的 `README.LLMS.md`、清单和声明取得实际接法。 |
| [Vercel React Best Practices](https://github.com/vercel/vercel-plugin/blob/main/skills/react-best-practices/SKILL.md) | 用同一场景的正反例说明取舍。参考文件结构遵循 [Agent Skills 规范](https://agentskills.io/specification)。 |

## 维护

- **Skill 组织**。源码在独立仓库根的 `<skill-name>/SKILL.md`，名称与目录一致。专业 Skill 使用 `redberry-` 前缀。同一流程的简短判据放在正文相应章节。需要按场景补读或供其他文档引用的技术规范可单独维护，由正文链接说明何时查阅。
- **收录边界**：收录红莓框架特有的契约，包括模块系统、插槽装配、CLI 命令、生成产物、模块文档约定与跨模块技术规则。需求分析、任务排期、通用排障方法、界面设计等换任何项目都成立的工程方法不入库。
- **加载边界**：本目录不实现自动加载，按客户端机制读取。缺少某项 Skill 时说明缺失并继续有依据的工作，不伪称使用；Red Berry CLI 不覆盖 Skills，`.redberry/` 不保存 Skills。
- **语言与引用**：英文 `description` 写触发条件，正文与说明用中文。Skill 包内通过相对链接引用规范。
- **规则表达**：每条聚焦一个可判断的要求，明确对象、条件、动作或边界；删除背景、原理、效果宣称和重复释义。相关条件与例外就近组织，以职责和行为差异区分条目，不只拆段或减字。
- **抽象层级**：按职责、契约、条件与判据编写，不以特定业务案例作为规则主体。涉及具体模块时按其使用契约执行，不写死模块名称或复制其接入流程。保留必要的技术事实与边界，不把框架规则泛化成换任何项目都成立的口号。
- **规则迁移**：按上表归并重叠内容，同步有效引用，核对条件、授权、失败处理和交付要求均有去向。
- **规则验证**：实现变化时同步规范；可自动检查的要求接入 `redberry check` 或 `task check`，其余明确由评审核对。规范变更至少抽查一条断言与实际行为一致；流程变更核对阶段选择、产出与交接，不只匹配标题。

规范变更后执行：

```bash
python3 scripts/check-skills.py
```

流程变更先核对实际失败或对照行为，再按风险选择静态检查、场景推演或独立执行；局部调整不默认展开多 agent 对照实验。

静态检查覆盖元数据、Skill 名称引用、包内链接与锚点，以及本仓库规范远程地址对应的文件与锚点。分别报告静态检查、推演、真实执行与未验证项，不以静态通过推断行为效果。
