# CSS Grid 栅格布局使用文档

> **核心属性：`grid-template-columns: repeat(3, 1fr)` + `gap`**
> 本文档以「小卡片」场景为例，讲解如何用 CSS Grid 快速构建整齐的栅格布局。

---

## 1. 什么是 CSS Grid

CSS Grid（网格布局）是浏览器原生支持的二维布局方案。只需给容器设置 `display: grid`，即可通过行/列定义精确控制子元素的排列方式，无需借助 float、inline-block 或 JavaScript 计算。

```
┌─────────────────────────────────────────────┐
│            Grid Container (父容器)            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │  item 1 │  │  item 2 │  │  item 3 │     │
│  └─────────┘  └─────────┘  └─────────┘     │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │  item 4 │  │  item 5 │  │  item 6 │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘
```

---

## 2. 核心属性详解

### 2.1 `grid-template-columns: repeat(3, 1fr)`

| 组成部分 | 含义 |
|---------|------|
| `repeat()` | CSS 重复函数，避免手写多列 |
| `3` | 重复次数 → 生成 **3 列** |
| `1fr` | `fr`（fraction）单位，表示**剩余空间的 1 等份** |

效果：容器宽度被均分为 3 份，每列自动获得 `可用宽度 ÷ 3`。

```css
/* 以下两种写法等价 */
grid-template-columns: repeat(3, 1fr);
grid-template-columns: 1fr 1fr 1fr;
```

> **常见列数速查**
>
> ```
> repeat(2, 1fr)  →  ██ ██          2 列
> repeat(3, 1fr)  →  ██ ██ ██       3 列
> repeat(4, 1fr)  →  ██ ██ ██ ██    4 列
> repeat(6, 1fr)  →  ██ ██ ██ ██ ██ ██   6 列
> repeat(12, 1fr) →  Bootstrap 风格 12 栅格
> ```

### 2.2 `gap`（间距）

`gap` 控制**网格轨道之间的间距**，同时作用于行和列。

```css
/* 行列间距统一 */
gap: 1.5rem;

/* 分别设置：行间距 2rem，列间距 1rem */
gap: 2rem 1rem;
```

**间距对比：**

```
  gap: 0                    gap: 1rem
 ┌───┬───┬───┐            ┌───┐ ┌───┐ ┌───┐
 │ 1 │ 2 │ 3 │            │ 1 │ │ 2 │ │ 3 │
 ├───┼───┼───┤            └───┘ └───┘ └───┘
 │ 4 │ 5 │ 6 │            ┌───┐ ┌───┐ ┌───┐
 └───┴───┴───┘            │ 4 │ │ 5 │ │ 6 │
  紧贴在一起               └───┘ └───┘ └───┘
                           呼吸感更好
```

> **`gap` vs `margin`**
> - `gap` 不会产生外边距折叠（margin collapse）问题
> - `gap` 只在网格项**之间**生效，不会在容器边缘产生多余间距
> - 推荐使用 `gap` 代替手动 margin 来控制卡片间距

---

## 3. 最小可用示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Grid 卡片示例</title>
  <style>
    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.5rem;
    }

    .card {
      background: #fff;
      border-radius: 12px;
      padding: 1.5rem;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    }

    .card h3 {
      margin: 0 0 0.5rem;
      font-size: 1.1rem;
    }

    .card p {
      margin: 0;
      color: #666;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <div class="grid">
    <div class="card">
      <h3>卡片 A</h3>
      <p>Grid 让三列等宽排列。</p>
    </div>
    <div class="card">
      <h3>卡片 B</h3>
      <p>gap 自动控制卡片间距。</p>
    </div>
    <div class="card">
      <h3>卡片 C</h3>
      <p>无需计算宽度百分比。</p>
    </div>
  </div>
</body>
</html>
```

**渲染效果：**

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   卡片 A     │  │   卡片 B     │  │   卡片 C     │
│              │  │              │  │              │
│ Grid 让三列  │  │ gap 自动控制 │  │ 无需计算宽度 │
│ 等宽排列。   │  │ 卡片间距。   │  │ 百分比。     │
└──────────────┘  └──────────────┘  └──────────────┘
```

> 完整可运行示例见同目录 `grid-demo.html`，包含 6 张卡片、gap 对比和不同列数演示。

---

## 4. 响应式适配

配合 `@media` 媒体查询，可以在不同屏幕宽度下自动调整列数：

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* 桌面：3 列 */
  gap: 1.5rem;
}

/* 平板：≤ 900px → 2 列 */
@media (max-width: 900px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* 手机：≤ 560px → 1 列 */
@media (max-width: 560px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```

```
  桌面 (≥901px)           平板 (561-900px)         手机 (≤560px)
 ┌────┐┌────┐┌────┐      ┌──────┐ ┌──────┐       ┌────────────┐
 │ 1  ││ 2  ││ 3  │      │  1   │ │  2   │       │     1      │
 ├────┤├────┤├────┤      ├──────┤ ├──────┤       ├────────────┤
 │ 4  ││ 5  ││ 6  │      │  3   │ │  4   │       │     2      │
 └────┘└────┘└────┘      ├──────┤ ├──────┤       ├────────────┤
                         │  5   │ │  6   │       │     3      │
                         └──────┘ └──────┘       └────────────┘
```

> **进阶方案**：如果不想写媒体查询，可以使用 `auto-fill` 或 `auto-fit`：
> ```css
> grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
> ```
> 浏览器会根据容器宽度自动计算能放下多少列，每列最小 250px。

---

## 5. 常用 Grid 属性速查表

| 属性 | 作用 | 示例 |
|------|------|------|
| `display: grid` | 启用网格布局 | 必须设置在父容器上 |
| `grid-template-columns` | 定义列数和每列宽度 | `repeat(3, 1fr)` |
| `grid-template-rows` | 定义行高 | `auto`、`200px` |
| `gap` | 行列间距 | `1.5rem`、`20px 10px` |
| `row-gap` | 仅行间距 | `1rem` |
| `column-gap` | 仅列间距 | `1.5rem` |
| `grid-column` | 子项跨列 | `span 2`（跨 2 列） |
| `grid-row` | 子项跨行 | `span 2`（跨 2 行） |
| `justify-items` | 水平对齐 | `center`、`stretch` |
| `align-items` | 垂直对齐 | `center`、`start` |
| `place-items` | 水平+垂直对齐缩写 | `center` |

---

## 6. 实用技巧

### 6.1 让某张卡片跨 2 列

```css
.card--wide {
  grid-column: span 2;  /* 占 2 列宽度 */
}
```

```
┌──────────────────────┐  ┌──────────┐
│     宽卡片 (跨2列)    │  │  普通卡片 │
└──────────────────────┘  └──────────┘
```

### 6.2 混合固定列和弹性列

```css
grid-template-columns: 200px 1fr 1fr;
/*  第一列固定 200px，后两列平分剩余空间  */
```

### 6.3 等高卡片

Grid 默认让同一行的所有子项等高（`align-items: stretch`），所以无需额外设置即可实现等高卡片。

---

## 7. 浏览器兼容性

CSS Grid 已获得所有现代浏览器支持：

| 浏览器 | 最低支持版本 |
|--------|-------------|
| Chrome | 57+（2017-03） |
| Firefox | 52+（2017-03） |
| Safari | 10.1+（2017-03） |
| Edge | 16+（2017-10） |
| iOS Safari | 10.3+ |
| Android Chrome | 120+ |

> **注意**：`gap` 属性在 Flexbox 中的支持从 Chrome 84 / Firefox 63 / Safari 14.1 开始。在 Grid 中，`gap`（原 `grid-gap`）从 Grid Level 1 起就已支持，兼容性更好。

---

## 8. 文件清单

| 文件 | 说明 |
|------|------|
| `grid-demo.html` | 可直接在浏览器打开的完整演示页面，包含 6 张卡片、gap 对比、不同列数对比 |
| `grid-usage.md` | 本文档（使用说明） |

---

*文档最后更新：2026-06-12*
