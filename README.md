# Frontend Skills Knowledge Base

这个仓库用来整理前端相关的 Codex Skills 和 Skill 组合，重点记录：

1. 哪些前端任务适合触发某个 Skill。
2. 多个 Skill 如何按顺序协作，完成页面设计、实现、验证和发布前检查。
3. 每个 Skill 或组合如何用真实前端任务验证，而不是只停留在想法。

## 使用节奏

按 `one by one` 的方式推进：

1. 先记录一个真实前端任务。
2. 判断它需要单个 Skill，还是 Skill 组合。
3. 用模板写成卡片。
4. 用本地页面、组件或应用试跑一次。
5. 记录触发词、适用边界、验证方式和失败模式。
6. 好用再进入 catalog，不好用就删、合并或放回 backlog。

## 目录

- `workflow.md`：从真实前端任务沉淀 Skill 的步骤。
- `backlog.md`：候选前端 Skill 和组合，先放想法，不急着定稿。
- `catalog/skills.md`：已经整理成卡片的单个前端 Skill。
- `catalog/combos.md`：已经整理成卡片的前端 Skill 组合。
- `templates/skill-card.md`：单个 Skill 的记录模板。
- `templates/combo-card.md`：Skill 组合的记录模板。

## 当前重点

优先沉淀这条前端质量链路：

```text
frontend-design -> baseline-ui -> fixing-accessibility -> fixing-motion-performance -> browser/playwright
```

当任务涉及上线页面，还应加入：

```text
fixing-metadata
```

## 收录标准

一个前端 Skill 值得进入正式目录，需要满足：

- 有清晰触发场景，例如页面设计、布局修复、可访问性审查、动画性能优化、元信息补全。
- 能减少重复解释或重复操作。
- 有可复用流程、检查清单、脚本、参考资料或视觉资产。
- 至少通过一次真实前端任务验证。
- 边界清楚，知道什么时候不该用它。

一个前端 Skill 组合值得进入正式目录，需要满足：

- 每个 Skill 的先后顺序有意义。
- 中间产物清楚，例如设计改动说明、浏览器截图、可访问性检查记录、性能风险记录。
- 能稳定解决一类完整前端任务，而不是只适合一次临时需求。
