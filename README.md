# wechat-apple-layout

> 从 Apple 官方公众号文章逆向工程，提炼出的完整 HTML + SVG 交互排版体系。
> 适用于所有 Agent Skills 兼容的运行时（Claude Code、Codex、Cursor、OpenClaw 等）。

## 这是什么

一个 Agent Skill，让 AI 自动生成 Apple 公众号级别的 HTML 文章——包含点击放大、自动轮播、SVG 动效等交互效果。

## 核心能力

- **3 种图片模式**：全宽静态图、点击放大图、横向滑动轮播
- **8 种 SVG 动效**：点击放大、点击切换、自动轮播、脉动强调、淡入出场、滑动展开、点击消失、链式动画
- **2 个种子模板**：图文混排模板、纯 SVG 文字排版模板
- **15 条铁律**：基于微信 SVG 过滤规则的硬约束
- **完整质量检查清单**：结构、视觉、交互、兼容性 4 维度

## 安装

```bash
# 复制到你的 skills 目录
cp -r wechat-apple-layout ~/.claude/skills/
# 或
cp -r wechat-apple-layout ~/.agents/skills/
```

## 文件结构

```
wechat-apple-layout/
├── SKILL.md                              # 主文件（170行）
├── references/
│   ├── wechat-svg-rules.md              # 微信SVG过滤规则
│   ├── apple-article-anatomy.md         # Apple文章结构解剖
│   ├── svg-animation-snippets.md        # 8种动效代码片段
│   ├── color-system.md                  # 配色系统（3套风格）
│   └── qa-checklist.md                  # 质量检查清单
└── templates/
    ├── seed-apple-style.html            # 图文混排种子模板
    └── seed-svg-text-layout.html        # 纯SVG文字排版模板
```

## 使用

对你的 AI agent 说：

- "帮我做一篇公众号排版"
- "生成一篇 apple 风格的微信文章"
- "微信 SVG 交互文章"

Agent 会自动加载 skill，按照 Apple 文章的结构模板生成 HTML。

## 技术栈

- 纯 HTML + inline CSS（微信禁止 `<style>` 标签）
- SVG SMIL 动画（`<animate>` / `<set>` / `<animateTransform>`）
- CSS `scroll-snap` 横向轮播（无 JS）
- 所有图片通过 SVG `background-image` 引用

## 微信兼容性

- ✅ `<animate>` / `<set>` / `<animateTransform>`
- ✅ `begin="click"`（移动端触摸自动触发）
- ✅ CSS `scroll-snap`
- ❌ JavaScript（微信完全禁止）
- ❌ `<style>` 标签（会被吞掉）
- ❌ `foreignObject`（内部HTML被过滤）

## Darwin 评分

```
81.5 / 100（达尔文 Skill 2.0 评估）
```

## 数据来源

- Apple 官方公众号文章 HTML 逆向工程
- MDN Web Docs SVG 规范
- i排版 / 135编辑器 / E2黑科技编辑器技术分析
- 花书系列 skill 设计模式

## License

MIT
