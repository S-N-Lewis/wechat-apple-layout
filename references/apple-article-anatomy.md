# Apple 公众号文章结构解剖

## 7 层骨架

```
第 0 层: 隐藏全文（无障碍 + SEO）
第 1 层: 封面图（全宽 SVG 背景图）
第 2-N 层: 内容段落（交替使用"全宽图"和"点击放大图"）
中间穿插: 横向滑动轮播（scroll-snap）
最后: 尾部装饰
```

## 三种图片模式

### 模式 A：全宽静态图（内容展示）

```html
<section style="display:block;height:0;">
  <svg style="display:block;background-image:url('图片URL');background-size:cover;"
       viewbox="0 0 1080 1912"></svg>
</section>
```

- `height:0` + SVG 自然撑开高度（按 viewbox 比例）
- 用于：产品展示、场景图、信息图

### 模式 B：点击放大图（交互核心）

```html
<svg style="display:block;background-image:url('图片URL');background-size:cover;
     max-width:none !important;transform:rotate(0deg);"
     viewbox="0 0 1080 516">
  <set attributename="visibility" to="hidden" begin="click+1s" fill="freeze" restart="never"/>
  <set attributename="opacity" to="0" begin="click" fill="freeze" restart="never"/>
  <animate attributename="width" values="100%;457.9457%" begin="click" dur="1s"
           fill="freeze" restart="never" calcmode="spline" keysplines="0.5 0 1 1"/>
</svg>
```

- 初始 `width:100%`，点击后放大到 `XXX%`
- 放大后 fade out 消失，露出下面的全宽图
- 放大比例参考：300%-500%

### 模式 C：横向滑动轮播

```html
<section style="display:block;overflow-x:scroll;overflow-y:hiddeen;scroll-snap-type:x mandatory;">
  <section style="display:flex;line-height:0;max-width:none !important;
         white-space:nowrap;width:400% !important;">
    <section style="display:block;scroll-snap-align:center;width:25%;">
      <svg style="display:block;background-image:url('图1');background-size:cover;"
           viewbox="0 0 1080 1510"></svg>
    </section>
    <!-- 更多幻灯片... -->
  </section>
</section>
```

## 标准段落组合模式

Apple 文章的典型"段落单元"：

```
① 全宽大图（展示全景）
② 点击放大图（聚焦细节，点击后消失）
③ 全宽图（展开后的全景内容）
```

**远→近→远→近** 的阅读节奏。

## 隐藏文字技巧

```html
<p style="height:0 !important;margin:0;min-height:0 !important;
   overflow:hidden;padding:0;padding-left:1000px !important;pointer-events:none;">
  <span leaf="">&nbsp;全文纯文字版本&nbsp;</span>
</p>
```

作用：无障碍 + 微信搜索索引。

## viewBox 比例速查

| 场景 | viewBox | 说明 |
|------|---------|------|
| 封面图（竖版） | `0 0 1080 1620` | 2:3 |
| 封面图（横版） | `0 0 1080 810` | 4:3 |
| 内容大图（竖版） | `0 0 1080 1912` | 约 9:16 |
| 内容大图（超长） | `0 0 1080 2363` | 约 9:20 |
| 点击放大图 | `0 0 1080 516` | 约 2:1 |
| 点击放大图（中） | `0 0 1080 232` | 约 5:1 |
| 轮播幻灯片 | `0 0 1080 1510` | 约 3:4 |
| 尾部装饰 | `0 0 1080 80` | 细条 |
| 尾部装饰（中） | `0 0 1080 580` | 约 2:1 |
| 文字信息区 | `0 0 1080 655` | 约 5:3 |
