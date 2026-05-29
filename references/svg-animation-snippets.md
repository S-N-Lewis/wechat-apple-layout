# SVG 动效代码片段库

## 点击放大（Apple 标志性效果）

```html
<svg style="display:block;background-image:url('URL');background-size:cover;
     max-width:none !important;"
     viewbox="0 0 1080 516">
  <set attributename="visibility" to="hidden" begin="click+1s" fill="freeze" restart="never"/>
  <set attributename="opacity" to="0" begin="click" fill="freeze" restart="never"/>
  <animate attributename="width" values="100%;400%" begin="click" dur="1s"
           fill="freeze" restart="never" calcmode="spline" keysplines="0.5 0 1 1"/>
</svg>
```

## 点击切换（A→B）

```html
<svg viewbox="0 0 950 600" style="width:100%;">
  <g>
    <svg style="background-image:url('A.png');background-size:cover;width:100%;height:100%;"></svg>
    <animate attributename="opacity" begin="click" from="1" to="0" dur="0.3s"
             fill="freeze" restart="never"/>
  </g>
  <g opacity="0">
    <svg style="background-image:url('B.png');background-size:cover;width:100%;height:100%;"></svg>
    <animate attributename="opacity" begin="click" from="0" to="1" dur="0.3s"
             fill="freeze" restart="never"/>
  </g>
  <rect width="950" height="600" opacity="0" style="pointer-events:visible;"/>
</svg>
```

## 自动轮播（纯 SVG）

```html
<svg viewbox="0 0 950 600" style="width:100%;">
  <g>
    <svg style="background-image:url('s1.png');background-size:cover;"></svg>
    <animate attributename="opacity" values="1;1;0;0;1"
             keyTimes="0;0.3;0.33;0.97;1" dur="6s" repeatcount="indefinite"/>
  </g>
  <g>
    <svg style="background-image:url('s2.png');background-size:cover;"></svg>
    <animate attributename="opacity" values="0;0;1;1;0"
             keyTimes="0;0.3;0.33;0.63;0.66" dur="6s" repeatcount="indefinite"/>
  </g>
</svg>
```

## 脉动强调

```html
<circle cx="100" cy="100" r="50" fill="#FF6B6B">
  <animateTransform attributename="transform" type="scale"
    values="1;1.15;1" dur="1.5s" repeatcount="indefinite"
    calcmode="spline" keysplines="0.42 0 0.58 1.0;0.42 0 0.58 1.0"/>
</circle>
```

## 淡入出场

```html
<g opacity="0">
  <animate attributename="opacity" from="0" to="1" dur="0.8s"
           begin="0s" fill="freeze" restart="never"/>
</g>
```

## 滑动展开

```html
<g transform="translate(0,1806)">
  <svg style="background-image:url('content.png');background-size:cover;"></svg>
  <animateTransform attributename="transform" type="translate"
    from="0 1806" to="0 0" dur="0.5s" begin="click" fill="freeze" restart="never"
    calcmode="spline" keysplines="0.42 0 0.58 1.0"/>
</g>
```

## 点击消失（整页交互）

```html
<rect width="1080" height="1400" fill="transparent" opacity="0">
  <set attributename="visibility" to="hidden" begin="click+1s" fill="freeze" restart="never"/>
  <animate attributename="opacity" from="1" to="0" begin="click" dur="0.5s"
           fill="freeze" restart="never"/>
</rect>
```

## 链式动画（A 结束后触发 B）

```html
<animate id="animA" attributename="width" from="100%" to="400%"
         begin="click" dur="1s" fill="freeze" restart="never"/>
<g opacity="0">
  <animate attributename="opacity" from="0" to="1"
           begin="animA.end+0.2s" dur="0.5s" fill="freeze" restart="never"/>
</g>
```

## 缓动函数速查

| 效果 | keySplines |
|------|-----------|
| 线性 | `0 0 1 1` |
| 缓入 | `0.42 0 1 1` |
| 缓出 | `0 0 0.58 1` |
| 缓入缓出 | `0.42 0 0.58 1` |
| 弹性 | `0.68 -0.55 0.26 1.55` |
| Apple 风格（快速起步） | `0.5 0 1 1` |
