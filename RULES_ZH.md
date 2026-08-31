# 规则说明（中文）

这个文档仅用于帮助中文使用者快速理解仓库中的规则文件分别在约束什么。

它不是 skill 的执行入口，也不会作为规则源文件被优先加载。实际规则仍以 `SKILL.md` 和 `references/` 下的文件为准。

## 整体结构

当前这套规则主要分成 20 份，分别覆盖：

- 改动边界
- API 集成
- 后端与业务逻辑
- 测试
- 文档与注释
- 前端实现
- 前端全局约束
- 命名与文件组织
- 类型收敛
- 状态管理边界
- 副作用与订阅
- UI 样式与 Variant 收敛
- 常量与魔法值
- 工程配置收敛
- 依赖管理
- 错误处理与日志
- Git 与工作区安全
- Code Review
- 最终回复
- 抽象与收敛边界

## 1. `references/code-change-boundary.md`

这一份规则的核心是：**最小改动原则优先级最高**。

它主要约束的是：

- 只改任务真正需要改的代码
- 不要顺手重构、清理、改命名、改格式
- 不要为了“更优雅”“更通用”“更一致”就扩大改动范围
- 修改前要先确认行为、上下文、类型和接口定义
- 如果不得不重构，也只能做局部、必要、可解释的重构

这份规则适合大多数日常任务，是最基础的一层边界控制。
此外，这份规则还约束最终产物的收敛：

- 不要将探索中的临时实现、失败方案、已撤销改动或无关清理保留在最终代码、注释、提交说明或 PR 描述中
- 提交前应清理中间产物，使最终 diff 只保留当前任务所需的改动
- PR 描述和最终回复只说明最终实现的行为、当前仍然有效且必要的设计原因，以及实际完成的验证结果


## 2. `references/api-integration.md`

这一份规则的核心是：**不要猜 API**。

它主要约束的是：

- API 字段名必须以真实定义为准
- 不能猜响应结构
- 不能私自加别名字段
- 不能随意写兼容逻辑或兜底逻辑
- 涉及接口时要先看 API 定义、类型声明和现有用法
- 不要绕开项目里已有的请求层、service 或 repository

这份规则主要防止前后端联调时因为“想当然”而写出错误字段或错误兼容逻辑。

## 3. `references/testing.md`

这一份规则的核心是：**测试要有价值，而且范围要收敛**。

它主要约束的是：

- 不要为了覆盖率数字硬写测试
- 不要给薄封装写没有意义的测试
- 不要测 mock 本身而不是实际逻辑
- 不要过度依赖实现细节断言
- 应该优先覆盖正常路径、边界值、空值、非法值、状态变化、异常处理、业务规则和回归场景
- 测试改动范围应与实际需求保持一致

这份规则帮助我们把测试写在真正有信息量的地方。

## 4. `references/docs-and-comments.md`

这一份规则的核心是：**注释解释“为什么”，而不是重复“代码在做什么”**。

它主要约束的是：

- 复杂业务逻辑在需要时可以补充中文注释
- 注释应解释业务目的、分支原因、边界处理、状态变化、兼容原因或性能取舍
- 不要写废话注释
- 不要留下没有 owner 或没有移除条件的 TODO/FIXME
- 不要让注释和实际行为不一致
- 不要在多个地方重复写同样的说明

这份规则重点在于提升代码可读性，同时避免注释变成噪音。

## 5. `references/frontend-implementation.md`

这一份规则的核心是：**前端实现优先保证可读性，不要过度抽取**。

它主要约束的是：

- 不要为了“看起来更高级”引入复杂实现
- 组件应尽量小而清晰
- 只有在确实存在复杂度或复用压力时，才抽成 hook、composable 或 util
- 普通纯函数不应该命名成 `useXxx`
- 不要无故重写 UI 结构
- 不要无故改视觉风格、样式体系或 class 命名

这份规则主要控制前端代码层面的实现方式，避免过度工程化。

## 6. `references/global-frontend.md`

这一份规则的核心是：**前端改动要稳、准、可控，同时注意编码问题**。

它主要约束的是：

- 中文内容应直接写中文，不要写成 Unicode 转义
- 修改文件前要注意编码，尤其是可能被 Windows 编辑过的文件
- 有乱码、混合编码或不明确编码时要先确认再改
- 不要改无关文件或无关代码
- 不要只做格式化改动
- 不要重排 imports、props、字段、对象键等，除非任务明确需要
- 不要随意改公共 API、导出名、路由、缓存键、事件名
- 不要轻易引入新依赖、修改 lockfile 或更新生成文件

这份规则比 `frontend-implementation.md` 更偏“全局工程约束”。

## 7. `references/naming-and-files.md`

这一份规则的核心是：**命名和文件组织要降低歧义，让入口清晰**。

它主要约束的是：

- 一个概念应尽量只有一个稳定名称
- 不同名字应代表不同含义
- 避免使用含义模糊的名字，如 `helper`、`manager`、`common`
- 文件应尽量贴近所属功能或模块
- 不要为了“看起来整齐”就大范围拆文件或挪文件
- 公共能力应有清晰推荐入口，避免多个竞争性导出路径

这份规则主要解决“命名混乱”和“文件组织漂移”的问题。

## 8. `references/type-convergence.md`

这一份规则的核心是：**类型应该表达真实业务差异，而不是同一结构换多个名字**。

它主要约束的是：

- 不要在多个模块里重复定义同一个业务实体类型
- 不要维护语义完全一致的 interface、type、union、enum 或 const map
- 当运行时常量和类型值域需要一致时，优先从运行时常量推导类型
- 只有生命周期、校验、持久化、传输结构、表单结构等确实不同时，才保留独立类型

这份规则主要防止类型定义漂移和重复维护。

## 9. `references/state-management-boundary.md`

这一份规则的核心是：**状态应该放在能正确支撑它的最小边界里**。

它主要约束的是：

- 组件状态、composable 状态、store 状态、URL query 状态、server state 要有清晰分工
- 不要在本地状态、store、URL query 中重复维护同一份状态
- 不要把可派生状态冗余存储
- 不要把临时 UI 状态提升到全局 store
- 多处重复分页、筛选、排序、异步状态、缓存刷新逻辑时，可以考虑收敛

这份规则主要解决状态重复和状态所有权不清的问题。

## 10. `references/side-effects-and-subscriptions.md`

这一份规则的核心是：**副作用要有明确创建点、所有权和清理边界**。

它主要约束的是：

- 事件监听、订阅、定时器、watcher 等副作用要容易追踪
- setup 和 cleanup 尽量靠近
- 订阅和定时器必须有清晰清理逻辑
- 不要让同一副作用被 watch、event、store subscription 多路重复触发
- 多处重复 keyboard、resize、scroll、visibility 等逻辑时，可以考虑收敛

这份规则主要防止副作用泄漏和生命周期混乱。

## 11. `references/ui-style-convergence.md`

这一份规则的核心是：**重复 UI 样式只有在表达同一视觉语义时才应该收敛**。

它主要约束的是：

- 多处重复 button、input、card、badge 等基础样式时，可以考虑基础组件或 variant 配置
- 多处重复 size、variant、color、disabled、error、success 规则时，可以考虑收敛
- 重复的大段 class、暗黑模式逻辑、响应式布局片段可以考虑沉淀
- 不要为了单次样式抽成全局抽象
- 不要在无关任务里重写 UI 结构或引入 variant 系统

这份规则主要防止 UI 样式重复和过早设计系统化。

## 12. `references/constants-and-magic-values.md`

这一份规则的核心是：**重要重复值应该有一个清晰来源**。

它主要约束的是：

- 业务状态、事件名、缓存 key、storage key、路由、API path、正则、默认值等重复出现时要考虑集中管理
- 小范围、一次性、纯展示、局部实现细节的字面量可以保留
- 不要把所有字面量都过度抽成全局常量
- 运行时值和类型值域必须一致时，尽量避免手写维护两份

这份规则主要解决魔法值散落和常量重复维护的问题。

## 13. `references/engineering-config-convergence.md`

这一份规则的核心是：**多包或多模块中本应一致的工程配置应避免复制漂移**。

它主要约束的是：

- tsconfig、lint、test、build、formatter、scripts、依赖版本、环境变量 schema 等配置重复时，可以考虑收敛
- 不要在无关任务里改构建或测试行为
- 不要在确认对齐需求前就强行抽 shared config
- 不要把确实有包级差异的配置硬塞进共享 preset

这份规则主要适合 monorepo 或多 package 工程配置治理。

## 14. `references/dependency-management.md`

这一份规则的核心是：**新增依赖要谨慎，因为依赖会带来长期维护成本**。

它主要约束的是：

- 引入依赖前先检查项目里是否已有等价能力
- 小功能不要为了省几行代码就加新包
- 不要无故引入同类的第二个库
- 不要在狭窄任务里顺手升级无关依赖
- 修改依赖时要遵循项目已有的包管理和约定

这份规则主要用来防止依赖膨胀和维护成本上升。

## 15. `references/error-handling-and-logging.md`

这一份规则的核心是：**错误要在正确边界被处理，日志要有诊断价值**。

它主要约束的是：

- 不要静默吞掉错误
- 能明确失败时，优先显式失败而不是制造隐蔽错误状态
- 出错时应保留足够上下文
- 不要把用户可见错误和内部诊断错误混在一起
- 不要留下大量无意义日志
- 不要把临时调试日志留在正式代码里
- 不要记录敏感信息

这份规则主要解决“错误处理含糊”和“日志噪音过多”的问题。

## 16. `references/git-workspace-safety.md`

这一份规则的核心是：**默认保护用户已有工作，谨慎处理脏工作区**。

它主要约束的是：

- 默认假设工作区里已有用户修改或未完成工作
- 不要回滚无关改动
- 不要随意删除文件或覆盖现有修改
- 不要执行危险的 reset 类命令，除非用户明确要求
- 提交时尽量只 stage 任务相关文件
- 有冲突时优先理解并兼容已有修改，而不是直接覆盖

这份规则主要是为了降低误伤用户工作区的风险。

## 17. `references/code-review.md`

这一份规则的核心是：**Code Review 要聚焦真实风险，而不是风格偏好**。

它主要约束的是：

- review 应优先关注 bug、回归、契约风险、副作用风险和测试缺口
- 输出应先给 findings，而不是先给总结或表扬
- 结论要尽量具体、可执行，并最好能定位到文件位置
- 不要把个人偏好伪装成严重问题
- 如果没有明显问题，应明确说明，同时可以补充剩余风险或测试盲区

这份规则主要帮助 review 输出更专业、更稳定。

## 18. `references/final-response.md`

这一份规则的核心是：**最终回复要让用户快速知道改了什么、验证了什么、还有什么不确定**。

它主要约束的是：

- 回复应先说结果，再说过程
- 要清楚说明实际改动内容
- 要说明已经验证了什么
- 没验证的部分也要直接说明
- 小任务回复要简洁，不要堆过程和命令输出
- 不要把未验证内容说成已确认

这份规则主要约束交付时的用户沟通质量。

## 19. `references/convergence-and-abstraction.md`

这一份规则的核心是：**抽象和收敛必须带来真实收益，而不是为了减少重复而减少重复**。

它主要约束的是：

- 并不是所有重复代码都必须抽象
- 只有当多个地方共享同一业务语义、同一变化点、同一类型结构时，才值得收敛
- 抽象至少要带来统一语义、统一行为、降低维护成本、降低测试成本等实际收益
- 不要引入没有责任边界的 helper / manager / service / wrapper
- 不要做只有一个调用方的空心抽象
- 不要为了“架构感”增加无意义层级
- 一个业务概念最好只有一个稳定名字和一个推荐入口

这份规则不适合在普通小改动里频繁加载，它更适合真正的重构、重复代码治理和抽象设计讨论。

## 20. `references/backend-business-logic.md`

这一份规则的核心是：**后端和业务逻辑要放在正确边界里，状态变化要清晰可追踪**。

它主要约束的是：

- 业务规则应放在真正拥有该规则的边界内
- 不要把同一规则散落在 controller、service、job、serializer 多处
- 控制层应尽量保持轻薄，前提是项目本来就是这种分层
- 不要把重要业务判断藏进 mapper、helper 或数据转换代码
- 输入校验、持久化、副作用、状态变化应尽量保持清晰边界
- 不要把权限、持久化、格式化、业务判断胡乱搅在一起

这份规则主要是给后端和业务逻辑改动提供边界感。

## 怎么理解这 20 份规则之间的关系

可以把它们理解成三层：

### 第一层：默认总规则

- `code-change-boundary.md`
- `git-workspace-safety.md`

这两份规则最通用，几乎所有改动都应该先受它们约束。

### 第二层：按任务类型附加

- `api-integration.md`
- `backend-business-logic.md`
- `testing.md`
- `docs-and-comments.md`
- `frontend-implementation.md`
- `global-frontend.md`
- `naming-and-files.md`
- `type-convergence.md`
- `state-management-boundary.md`
- `side-effects-and-subscriptions.md`
- `ui-style-convergence.md`
- `constants-and-magic-values.md`
- `engineering-config-convergence.md`
- `dependency-management.md`
- `error-handling-and-logging.md`
- `code-review.md`
- `final-response.md`

这些规则根据任务类型按需叠加。

### 第三层：特殊场景再加载

- `convergence-and-abstraction.md`

只有在涉及重构、抽象设计、重复代码收敛时才需要重点参考。

## 使用建议

如果你只是想快速判断某次改动应该遵守什么规则，可以用下面这个简单方法：

1. 先看 `code-change-boundary.md`
2. 再看 `git-workspace-safety.md`
3. 如果任务涉及接口，再看 `api-integration.md`
4. 如果任务涉及后端或业务规则，再看 `backend-business-logic.md`
5. 如果任务涉及测试，再看 `testing.md`
6. 如果任务涉及注释或文档，再看 `docs-and-comments.md`
7. 如果任务是前端改动，再看 `frontend-implementation.md` 和 `global-frontend.md`
8. 如果任务涉及命名、导出或文件组织，再看 `naming-and-files.md`
9. 如果任务涉及类型重复或运行时值与类型漂移，再看 `type-convergence.md`
10. 如果任务涉及状态所有权或重复异步状态逻辑，再看 `state-management-boundary.md`
11. 如果任务涉及事件、订阅、定时器或生命周期副作用，再看 `side-effects-and-subscriptions.md`
12. 如果任务涉及重复 UI 样式或 variant，再看 `ui-style-convergence.md`
13. 如果任务涉及魔法值、缓存 key、storage key、路由或默认值，再看 `constants-and-magic-values.md`
14. 如果任务涉及多包配置、脚本、构建、测试或依赖版本策略，再看 `engineering-config-convergence.md`
15. 如果任务涉及加包或换库，再看 `dependency-management.md`
16. 如果任务涉及错误处理或日志，再看 `error-handling-and-logging.md`
17. 如果任务是 code review，再看 `code-review.md`
18. 如果任务要准备最终回复，再看 `final-response.md`
19. 如果任务明确是重构或抽象治理，再看 `convergence-and-abstraction.md`

## 最后说明

这个文档只是中文导读，方便理解规则分工。

如果中文总结与原始规则出现冲突，应始终以 `references/` 中的原始规则文件为准。
