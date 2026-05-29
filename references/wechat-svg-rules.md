# 微信公众号 SVG 过滤规则

## 绝对禁止（会被微信删除或失效）

| 内容 | 原因 |
|------|------|
| `<script>` | 微信完全禁止 JS |
| `<style>` 标签 | 微信吞掉（inline style 保留） |
| `foreignObject` | 内部 HTML 和事件绑定被过滤 |
| 外部 CSS/JS 引用 | 不支持 |
| `<video>` / `<audio>` | 被过滤 |
| `<iframe>` | 被过滤 |
| `touchstart` / `touchend` 作为 begin 值 | SVG SMIL 规范不支持 |
| 百分比单位做宽度/高度 | 微信推文中百分比无效 |

## 安全可用

| 内容 | 说明 |
|------|------|
| `<animate>` | 完全支持 |
| `<animateTransform>` | 完全支持 |
| `<set>` | 完全支持（visibility 切换利器） |
| `begin="click"` | 移动端触摸自动触发 click |
| `begin="0s"` / `begin="1.5s"` | 延迟自动播放 |
| `begin="id.end+0.5s"` | 基于其他动画的同步触发 |
| `fill="freeze"` | 保持最终值 |
| `restart="never"` | 防止重复触发 |
| `calcMode="spline"` + `keySplines` | 缓动曲线 |
| `background-image` on SVG | 微信保留 inline style 中的背景图 |
| CSS `scroll-snap` | 2022 年起基线广泛可用 |
| CSS `overflow-x:scroll` | 微信支持横向滚动 |
| inline style（所有 CSS 属性） | 全部保留 |
| `pointer-events:visible` | 热区透明矩形 |

## begin 属性支持的事件类型

| 事件 | 微信兼容 | 说明 |
|------|---------|------|
| `click` | ✅ | 最可靠，移动端触摸也触发 |
| `mouseover` / `mouseout` | ⚠️ | 移动端不实用 |
| `focusin` / `focusout` | ⚠️ | 有限支持 |
| `touchstart` / `touchend` | ❌ | SVG SMIL 规范不包含 |
| `accessKey()` | ❌ | 移动端无键盘 |

## foreignObject 限制详情

- 微信会过滤 `foreignObject` 内部的 HTML 内容
- 事件绑定在 foreignObject 内部无法生效
- 替代方案：纯 SVG `<text>` 元素 + 背景图方式

## 微信编辑器特殊标记

```html
<p style="display:none;"><mp-style-type data-value="10000"></mp-style-type></p>
```
此标记必须保留在文章最末尾。
