# Grid 栅格布局使用文档

本文档说明如何用 CSS Grid 快速搭建一个**三列等宽**的卡片栅格，重点讲解
`grid-template-columns: repeat(3, 1fr)` 与 `gap` 两个属性，并附上可直接运行的卡片示例。

> 运行方式：用浏览器直接打开 `index.html` 即可看到效果，无需任何构建步骤或依赖安装。

---

## 1. 整体效果图示

下图为三列栅格的结构示意（图示以内联 SVG 直接嵌入本文档，渲染时即可看到，无需另外打开图片文件）：

<svg viewBox="0 0 600 170" role="img" xmlns="http://www.w3.org/2000/svg"
     aria-label="三列等宽栅格示意图：每列宽度为 1fr，列与列之间由 gap 分隔">
  <rect x="1" y="30" width="598" height="120" rx="6" fill="none" stroke="#cbd2d9" stroke-dasharray="5 4" />
  <text x="300" y="18" text-anchor="middle" font-size="13" fill="#616e7c">.grid 容器（display: grid）</text>
  <rect x="20" y="50" width="160" height="80" rx="6" fill="#e3edff" stroke="#3e7bfa" />
  <text x="100" y="95" text-anchor="middle" font-size="14" fill="#1f4fd1">1fr</text>
  <rect x="220" y="50" width="160" height="80" rx="6" fill="#e3edff" stroke="#3e7bfa" />
  <text x="300" y="95" text-anchor="middle" font-size="14" fill="#1f4fd1">1fr</text>
  <rect x="420" y="50" width="160" height="80" rx="6" fill="#e3edff" stroke="#3e7bfa" />
  <text x="500" y="95" text-anchor="middle" font-size="14" fill="#1f4fd1">1fr</text>
  <text x="200" y="150" text-anchor="middle" font-size="11" fill="#9aa5b1">gap</text>
  <text x="400" y="150" text-anchor="middle" font-size="11" fill="#9aa5b1">gap</text>
  <path d="M180 140 H220" stroke="#9aa5b1" />
  <path d="M380 140 H420" stroke="#9aa5b1" />
</svg>

> 说明：三列宽度按 `1fr : 1fr : 1fr` 平分容器的可用空间；列与列之间的空隙由 `gap` 决定。
> （若你的 Markdown 阅读器不渲染内联 SVG，同样的图示也已内联在 `index.html` 中，浏览器打开即可看到。）

---

## 2. 核心属性详解

### 2.1 `grid-template-columns: repeat(3, 1fr)`

```css
.grid {
  display: grid;                          /* 第一步：开启网格布局 */
  grid-template-columns: repeat(3, 1fr);  /* 第二步：定义三列等宽 */
}
```

| 片段          | 含义                                                                 |
| ------------- | -------------------------------------------------------------------- |
| `display: grid` | 把容器变为网格容器，其直接子元素自动成为网格项（grid item）。       |
| `repeat(3, …)`  | `repeat()` 函数：重复轨道定义，避免手写 `1fr 1fr 1fr`。`3` 是列数。 |
| `1fr`           | `fr` 是 fraction（剩余空间份额）单位，`1fr` 表示「占 1 份」。       |

**为什么用 `1fr` 而不是百分比？**
`1fr` 表示「剩余可用空间的等份」，它会自动把 `gap` 占掉的空间先扣除，再均分剩下的宽度。
而 `33.33%` 是相对容器总宽度计算的，叠加 `gap` 后总和会超过 100%，导致换行或溢出。
因此 **`repeat(3, 1fr)` + `gap` 是最省心的等宽方案**。

> 等价写法对照：
> - `repeat(3, 1fr)` ≡ `1fr 1fr 1fr`
> - 想要「两列固定 + 一列自适应」：`grid-template-columns: 200px 200px 1fr;`

### 2.2 `gap`

```css
.grid {
  gap: 1rem;          /* 行、列间距都是 1rem */
  /* gap: 24px 16px;  行间距 24px，列间距 16px（第一个值=行，第二个值=列）*/
}
```

- `gap` 是 `row-gap` 和 `column-gap` 的简写。
- 它**只在轨道之间生成间距**，容器四周的边缘不会多出空白——这正是它优于传统 `margin` 方案的地方（不必再写 `:last-child { margin: 0 }` 这类 hack）。
- 取一个值：行列间距相同；取两个值：`gap: <行间距> <列间距>`。

---

## 3. 小卡片示例（可直接复制运行）

### 3.1 HTML

```html
<div class="grid">
  <article class="card">
    <span class="badge">设计</span>
    <h2>等宽列</h2>
    <p>repeat(3, 1fr) 让三列平均分配容器可用宽度。</p>
  </article>

  <article class="card">
    <span class="badge">间距</span>
    <h2>gap 控距</h2>
    <p>gap 取代传统 margin，间距只出现在轨道之间。</p>
  </article>

  <article class="card">
    <span class="badge">响应式</span>
    <h2>自动换行</h2>
    <p>窄屏时降为 2 列或 1 列，卡片自然重排。</p>
  </article>
  <!-- 继续往里加 <article class="card"> 即可，无需改动布局样式 -->
</div>
```

### 3.2 CSS（最小可用版）

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.card {
  background: #fff;
  border: 1px solid #e4e7eb;
  border-radius: 10px;
  padding: 1.25rem;
}
```

完整带悬停效果与样式的版本见同目录下的 [`styles.css`](./styles.css)。

---

## 4. 响应式降列（推荐）

固定三列在手机上会把卡片压得过窄，建议配合媒体查询降列：

```css
/* 平板：两列 */
@media (max-width: 720px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* 手机：单列 */
@media (max-width: 460px) {
  .grid { grid-template-columns: 1fr; }
}
```

> 进阶：若希望「卡片够宽就多排、不够宽就自动换行」而不写媒体查询，可用
> `grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));`。

---

## 5. 文件清单

| 文件          | 说明                                       |
| ------------- | ------------------------------------------ |
| `index.html`  | 可运行的完整示例（含内联 SVG 图示与卡片）。 |
| `styles.css`  | 栅格与卡片样式，含响应式降列。             |
| `README.md`   | 本使用文档。                               |

---

## 6. 常见问题

**Q：三列总宽超出容器导致换行？**
A：多半是用了百分比宽度又叠加了 `gap`。改用 `1fr`，让浏览器自动扣除 `gap` 后再均分即可。

**Q：`gap` 不生效？**
A：确认容器确实是 `display: grid`（或 `flex`）。`gap` 只在 grid / flex 容器上有效，普通块级元素无效。

**Q：想让某张卡片横跨两列？**
A：在该卡片上加 `grid-column: span 2;` 即可。
