# 前端AI Coding

## Codex

## Skills

### OpenSpce

### product-ui

## 案例1

`openspec/config.yaml`

```markdown
schema: spec-driven
context: |
  技术栈：React + TypeScript + Vite + Tailwind + Zustand + shadcn/ui
  UI 规范见项目根目录 DESIGN.md；页面还原以本次设计稿为准，禁止自行设计。

operations:
  apply:
    guidance:
      - 涉及 UI 的 tasks，先读取 DESIGN.md 并严格遵守其中全部规则；AI 不执行 shadcn add/update。
```
`DESIGN.md`
```markdown
# UI 规范索引

## 唯一真相源
- 设计师规范：<文档链接 / 仓库路径>
- Figma 设计系统：<链接>
- 代码基线：`src/index.css` 的 `@theme` CSS 变量 + `src/components/ui/*`（人工维护）

## 间距规则（Tailwind 默认 4px 刻度）
- 换算：`px ÷ 4`。能整除或余 2（即 `.5`）用刻度，其余用任意值。
  - `16px` → `p-4`
  - `14px` → `p-3.5`
  - `13px` → `p-[13px]`
  - `35px` → `p-[35px]`
- 禁止近似：13px 不许圆成 `p-3` 或 `p-4`。
- 禁止可命中刻度却写任意值：16px 写 `p-[16px]` 是错的，应写 `p-4`。
- 间距不做 token 收敛；重复的 `p-[13px]` 继续用任意值，不定义 `--spacing-13`。

## 颜色 / 圆角 / 字号 / 阴影
- 第一次出现可用任意值：`text-[#1A1A1A]`、`rounded-[15px]`、`text-[15px]`。
- 同一值出现第二次，必须收敛为 `@theme` Token：
  - `--color-*`、`--radius-*`、`--text-*`、`--shadow-*`
- 收敛不改像素：token 输出必须与任意值完全一致。
- 阴影按语义命名（`--shadow-card`），不按数字映射。

## shadcn/ui 使用规则
- 基础组件只用 `@/components/ui/*`；禁止自建与 `@/components/ui/*` 功能重复的基础组件（如自写 Button/Input）。
- 允许业务层 wrapper：必须内部使用 `@/components/ui/*` 对应组件，只做样式/布局扩展，不重新实现或改变基础交互行为；行为变更停下来问。
- AI 禁止直接修改 `src/components/ui/` 下的任何文件；人工修改按提议审核流程合入。
- 设计稿与 shadcn 默认样式不一致时，用 `className` 覆盖，依赖 `cn()` 的 `tailwind-merge` 合并冲突类。
- 禁止用 `!` 强制覆盖。
- `className` 只覆盖设计稿明确不同的视觉属性（尺寸、颜色、圆角、字号、间距）；不覆盖 shadcn 自带的可访问性、focus、disabled、transition 行为类。设计稿确实要改这些行为时，停下来问。
- 内部子元素覆盖不到时，才用任意变体穿透（如 `[&_[data-slot=wrapper]]:h-9`），并说明原因。
- `components/ui/` 内的任何修改（新增 variant、调整默认样式、改结构或行为等）均由人工完成；AI 不直接修改。
- AI 判断确实需要修改 `components/ui/` 时，必须在回复中给出：
  1. 具体修改建议和代码片段；
  2. 修改理由；
  3. 影响评估：涉及哪些组件、是否影响已有业务引用、是否改变默认 props/行为/可访问性、是否可能破坏现有调用；
  4. 建议的验证点。
  由人工审核后合入；能用 `className` 覆盖或业务层 wrapper 解决的，不走修改源码这条路。
- `components/ui/` 由人工维护，已合入项目 variant；执行 `shadcn add/update` 由人工进行，禁止 `--overwrite`，必须先 `--diff` 预览，再人工合并。

## 使用规则
- 页面还原以本次设计稿为准；设计稿未覆盖的细节不处理、不猜、不补，停下来问。
- 像素优先，禁止自行近似、美化、优化。
- Figma 标注以原始 px 为准，按 `px ÷ 4` 换算；不要直接照搬工具输出的类名。
- 完成 UI 改动后，在回复中列出本次使用的非刻度任意值（如 `p-[13px]`、`rounded-[15px]`）及其对应的设计稿 px，便于人工核对。

## 禁止项
- 禁止擅自近似设计稿像素值。
- 禁止可命中刻度却写任意值。
- 禁止同一任意值/颜色散落多处不收敛。
- AI 禁止直接修改 `src/components/ui/`；人工修改按提议审核流程合入。
- 禁止自建与 `@/components/ui/*` 功能重复的基础组件；业务层 wrapper 除外（须内部使用对应 ui 组件，仅做样式/布局扩展）。
- 禁止用 `!` 强制覆盖。
- 禁止添加设计稿中不存在的组件、文案、状态。
- 禁止“美化”或“优化”设计稿。
```

`AGENTS.md`

```markdown
## 技术栈
React + TypeScript + Vite + Tailwind + Zustand + shadcn/ui

## 架构边界
- 在现有 src/ 内开发，不新建平行目录，不重构目录。
- 状态管理统一用 Zustand，不引入替代库。
- 不擅自修改 vite.config.ts、tsconfig、package.json 依赖版本。
- 不顺手重构与当前任务无关的代码。
- AI 不执行 `shadcn add/update`；`components/ui/` 由人工维护，人工执行时禁止 `--overwrite`，必须先 `--diff` 预览再合并。

## UI 与设计稿还原
- 涉及任何 UI 改动前，必须先读取项目根目录 `DESIGN.md`，并严格遵守其中全部规则（间距换算、颜色/圆角/字号/阴影收敛、shadcn/ui 使用规则、禁止项）。

## 性能红线
- Zustand selector 返回对象/数组时必须用 useShallow。
- 禁止桶导入，必须从具体文件路径导入。
- 非首屏路由/重型组件用 React.lazy 按需加载。
- 超过 10 项的列表行组件用 React.memo，回调保持稳定引用。
- 并行异步用 Promise.all，不串行 await 造成瀑布。

## 开发流程
- 新功能或行为变更：先 `$openspec-propose`，审阅通过后 `$openspec-apply-change`，完成后 `$openspec-archive-change`。
- 规划阶段由 OpenSpec 独占；实现按 tasks.md 范围执行。
- 不把多个 Skill 塞进同一句提示词；每步一个主导者。
```
