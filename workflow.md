# Frontend One By One Workflow

## 第 1 步：从真实前端任务开始

不要先问“我要收集哪些前端 Skill”，先问：

- 我最近反复让 Codex 做哪些前端事情？
- 哪些任务每次都要重新解释设计标准、交互要求或验证方式？
- 哪些任务需要固定检查流程，例如截图、可访问性、性能或 metadata？

典型前端任务：

- 设计或重做一个页面。
- 打磨一个 React/Vue/HTML 组件。
- 修复移动端布局错位。
- 修复前端可访问性问题。
- 检查动画、滚动和过渡性能。
- 为页面补齐 SEO 和社交分享 metadata。
- 用浏览器打开本地页面并截图验证。

## 第 2 步：判断是 Skill 还是组合

适合做成单个 Skill：

- 任务边界清楚。
- 输入和输出稳定。
- 可以用一套流程反复执行。

例子：

- “修一个 flex/grid 对齐问题”通常适合 `css-layout-helper`。
- “给表单补键盘可访问性”通常适合 `fixing-accessibility`。
- “检查动画是否卡顿”通常适合 `fixing-motion-performance`。

适合做成 Skill 组合：

- 任务跨多个阶段。
- 需要先设计，再实现，再验证。
- 需要同时覆盖视觉、可访问性、性能和浏览器截图。

例子：

- “打磨一个前端页面到可交付状态”通常是组合：`frontend-design` -> `baseline-ui` -> `fixing-accessibility` -> `fixing-motion-performance` -> `browser`。
- “做一个上线前页面检查”通常是组合：`fixing-accessibility` -> `fixing-motion-performance` -> `fixing-metadata` -> `playwright`。

## 第 3 步：先写卡片

先用 `templates/skill-card.md` 或 `templates/combo-card.md` 记录想法。卡片通过真实任务验证后，再考虑把它沉淀成正式 Skill 或长期组合。

好的前端卡片要回答：

- 什么时候触发？
- 输入是什么，例如文件路径、截图、设计要求、失败现象？
- 输出是什么，例如代码改动、检查报告、截图、测试记录？
- 关键步骤是什么？
- 需要哪些参考资料、脚本、模板或视觉资产？
- 怎么验证它真的有用？

## 第 4 步：试跑一次

拿一个真实前端任务测试它。

记录：

- Codex 是否会在正确时机使用它？
- 是否减少了你解释设计和验证要求的成本？
- 输出是否稳定？
- 是否真实打开页面、截图或跑测试？
- 有没有多余、过度、跑偏的步骤？

## 第 5 步：沉淀成正式记录

通过验证后，再放入 `catalog/skills.md` 或 `catalog/combos.md`。

正式记录至少要包含：

- 触发场景。
- 输入和输出。
- 工作流。
- 可复用资源。
- 验证方式。
- 状态。

不是每个 Skill 都需要 `references/`、`scripts/` 或 `assets/`。只保留真的会被复用的内容。

## 第 6 步：定期修剪

每隔一段时间检查：

- 重复的前端 Skill 是否可以合并。
- 太泛的 Skill 是否应该拆小。
- 很久不用的 Skill 是否可以归档。
- 组合里是否有顺序错误或多余步骤。
- 视觉质量、可访问性和浏览器验证是否仍然符合当前项目标准。
