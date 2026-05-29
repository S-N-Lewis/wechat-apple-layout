# 质量检查清单

交付前必须逐项检查。任何 ❌ = 不合格，必须修复。

## 结构检查

- [ ] 所有样式都是 inline？（无 `<style>` 标签）
- [ ] 所有容器用 `<section>`？（无 `<div>`）
- [ ] 所有 SVG 都有 viewBox？
- [ ] 所有 animate 都有 `restart="never"`？
- [ ] 点击动画都有 `fill="freeze"`？
- [ ] 隐藏全文段落在最顶部？
- [ ] `<mp-style-type>` 标记在最末尾？
- [ ] 无 `foreignObject`？
- [ ] 无 JavaScript？
- [ ] 无百分比宽度/高度？

## 视觉检查

- [ ] 图片比例和 Apple 原文一致？（参考 viewBox 速查表）
- [ ] 点击放大效果流畅？（dur=1s, spline 缓动）
- [ ] 轮播可滑动？（scroll-snap 配置正确）
- [ ] 封面图视觉冲击力足够？
- [ ] 阅读节奏有"远→近→远"变化？

## 交互检查

- [ ] 点击放大图能正常放大？
- [ ] 放大后能正常消失？
- [ ] 消失后下面的内容正常显示？
- [ ] 轮播可以左右滑动？
- [ ] 所有交互在移动端触摸能触发？

## 微信兼容性检查

- [ ] 图片 URL 可访问？（mmbiz CDN 或测试用 Unsplash）
- [ ] 单张图片 < 500KB？
- [ ] 总页面图片 < 5MB？
- [ ] inline style 中无 CSS 变量？
- [ ] inline style 中无 calc()？

## 常见错误对照

| 错误 | 正确 |
|------|------|
| `<div>` | `<section>` |
| `<style>` | inline style |
| CSS animation | SVG `<animate>` |
| JavaScript | SVG `begin="click"` |
| `<img>` 标签 | SVG `background-image` |
| `viewbox`（小写） | `viewBox`（规范写法） |
| 忘记 `restart="never"` | 必须加 |
| 轮播用 JS | CSS `scroll-snap` |
| `foreignObject` | 纯 SVG `<text>` |
