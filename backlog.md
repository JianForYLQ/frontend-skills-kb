# Frontend Skills Backlog

把候选前端 Skill 和组合先放这里。先收集，不急着实现。

## 候选单个 Skill

| 名称 | 场景 | 优先级 | 状态 |
| --- | --- | --- | --- |
| frontend-design | 创建或重做页面、组件、应用界面，强调视觉质量、交互和响应式体验 | 高 | 已整理，待真实项目复验 |
| baseline-ui | 检查 Tailwind/UI 基础规范、字体层级、动画时长和布局反模式 | 高 | 已整理，待真实项目复验 |
| css-layout-helper | 解释并修复 CSS 布局、对齐、间距和响应式问题 | 高 | 已整理，待真实项目复验 |
| fixing-accessibility | 修复 ARIA、键盘导航、焦点管理、表单错误和对比度问题 | 高 | 已整理，待真实项目复验 |
| fixing-motion-performance | 排查 transition、scroll、blur、layout thrashing 等动画性能问题 | 中 | 已整理，待真实项目复验 |
| fixing-metadata | 补齐 title、description、OG、Twitter card、canonical 和 JSON-LD | 中 | 已整理，待真实项目复验 |
| imagegen | 生成前端页面需要的位图视觉资产、贴图、mockup 或 cutout | 中 | 待验证 |
| browser | 用 Codex 内置浏览器打开本地页面、点击、截图和检查状态 | 高 | 已整理，待真实项目复验 |
| playwright | 用真实浏览器自动化验证前端流程、截图和交互 | 高 | 已整理，待真实项目复验 |

## 候选 Skill 组合

| 名称 | 组合顺序 | 场景 | 优先级 | 状态 |
| --- | --- | --- | --- | --- |
| frontend-quality-flow | `frontend-design` -> `baseline-ui` -> `fixing-accessibility` -> `fixing-motion-performance` -> `browser` | 打磨一个页面、组件或应用到可交付质量 | 高 | 已整理，待真实项目复验 |
| frontend-launch-check | `fixing-accessibility` -> `fixing-motion-performance` -> `fixing-metadata` -> `playwright` | 页面上线前检查 | 高 | 已整理，待真实项目复验 |
| frontend-layout-debug | `css-layout-helper` -> `browser` -> `playwright` | 定位并验证布局、响应式或交互问题 | 中 | 待验证 |
| frontend-visual-asset-flow | `imagegen` -> `frontend-design` -> `browser` | 需要生成视觉资产并落到页面中的前端任务 | 中 | 待验证 |
