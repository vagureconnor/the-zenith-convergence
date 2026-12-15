<div align="center">

<img src="logo.svg" alt="THE ZENITH CONVERGENCE" width="720">

# THE ZENITH CONVERGENCE

**根据你的经纬度与当前时间，算出此刻离你天顶最近的那颗星。**

[![Single File](https://img.shields.io/badge/Single%20File-index.html-black?style=flat-square)](https://vagureconnor.github.io/the-zenith-convergence/)
[![No Build](https://img.shields.io/badge/No%20Build-zero%20config-black?style=flat-square)](https://github.com/vagureconnor/the-zenith-convergence)
[![Vanilla JS](https://img.shields.io/badge/Vanilla-JavaScript-black?style=flat-square)](https://github.com/vagureconnor/the-zenith-convergence)
[![Canvas](https://img.shields.io/badge/Canvas-2D-black?style=flat-square)](https://vagureconnor.github.io/the-zenith-convergence/)
[![Geolocation](https://img.shields.io/badge/Geolocation-local%20only-black?style=flat-square)](https://vagureconnor.github.io/the-zenith-convergence/)

### ▶ [在线演示](https://vagureconnor.github.io/the-zenith-convergence/)

</div>

---

抬头看。此刻正悬在你头顶正上方的，是哪一颗星？

它发出的光，又是在地球上的哪一年出发的？

这个单文件网页会读取你的经纬度和当前精确时间，从内置星表中实时算出离你天顶最近的那颗星，把它的名字放在屏幕中央——并用打字机缓缓打出那束光出发时，地球上正在发生的故事。

## 功能

| | 功能 | 说明 |
|---|---|---|
| 📍 | **定位** | 通过浏览器 Geolocation 获取经纬度；拒绝授权或定位失败时，自动改用北京坐标（39.9042°N, 116.4074°E）兜底，页面照常运行 |
| ★ | **主星 / 次星双层展示** | 屏幕中央是离天顶最近的主星；其下方略模糊的名字是第二近的次星，预示下一刻可能与你相遇的那一颗 |
| ◎ | **实时遥测** | 每颗星显示英文名、与地球的距离（光年 LY）、此刻偏离天顶的夹角（实时更新到 0.01°）；顶部控制台同步显示经纬度与 UTC 时间 |
| ✎ | **光年叙事** | 主星下方以打字机逐字打出一段文字：抵达你眼中的这束光出发那一刻，地球上正在发生什么 |
| ◐ | **时间穿梭** | 顶部滑块向左拨回过去、向右拨向未来，群星位置与夹角随指尖实时流转；点击重置按钮一键回到现在这一秒 |
| ✦ | **星尘背景** | Canvas 绘制的慢速全向散射粒子，缓缓明灭演化 |
| ? | **说明弹窗** | 右下角 `?` 按钮打开文学化的使用说明 |
| ▣ | **移动端适配** | 窄屏下控制台自动重组、字号与滑块触控区域针对手机优化 |

## 操作

| 操作 | 效果 |
|---|---|
| 打开页面并允许定位 | 按你的真实位置计算天顶星 |
| 拒绝定位 | 按北京坐标计算 |
| 顶部滑块向左 / 向右 | 让虚拟时间向过去 / 未来加速流动（越靠边越快，中心附近有吸附归零） |
| 点击滑块右侧的重置图标 | 虚拟时间清零，回到当前时刻 |
| 点击右下角 `?` | 打开 / 关闭说明弹窗 |

## 星表

内置星表共 **119 颗**恒星，覆盖南北天球的亮星——从织女星、天狼星、天津四，到南十字座的十字架二、半人马座的南门二与比邻星。每条记录包含：

- 中文名（如「织女星」）与英文名（如 `Vega`）
- 与地球的距离（光年）
- 赤经（RA，小时）与赤纬（Dec，度）
- 一段历史叙事：这束光出发那一年地球上的故事

<details>
<summary>星表字段示例</summary>

```js
{ id: "vega", name: "织女星", eng: "Vega", distance: 25, ra: 18.62, dec: 38.78,
  context: "当那束光出发时，维基百科在互联网上正式上线……" }
```

| 字段 | 含义 |
|---|---|
| `id` | 唯一标识，用于 DOM 节点 |
| `name` / `eng` | 中文名 / 英文名 |
| `distance` | 距离，单位光年（LY） |
| `ra` / `dec` | 赤经（小时）/ 赤纬（度） |
| `context` | 光出发那年的地球故事 |

</details>

## 原理

页面每一帧（`requestAnimationFrame`）都对全部 119 颗星重算一次天顶距，排序后取最近的两颗作为主星与次星：

```text
当前 UTC 时间
  → 以 J2000.0 历元为基准算格林尼治平恒星时 GMST
  → 加上经度换算，得到本地恒星时 LST
  → 时角 HA = |LST − 赤经| × 15°
  → 球面余弦公式算天顶距：
      cos Z = sin(纬度)·sin(赤纬) + cos(纬度)·cos(赤纬)·cos(时角)
  → Z 最小者即离天顶最近的星
```

时间滑块不改变真实时钟，而是给虚拟时间一个可正可负的流速（三次曲线映射，越靠边流速越大），再把虚拟时间喂给同一套计算，于是过去与未来的星空都能被「拨」出来。

## 运行方式

单文件、零构建、零依赖安装：

- **直接打开**：下载 `index.html`，用浏览器打开即可；
- **静态托管**：把 `index.html` 放到任意静态服务器 / GitHub Pages 上即可，本仓库的演示就是这样部署的。

字体通过 [fonts.bunny.net](https://fonts.bunny.net) 加载 Inter 与 Noto Serif SC；断网或加载失败时自动降级为系统字体（SF Pro / 苹方 / 宋体等），功能不受影响。

## 隐私

定位只在你的浏览器本地参与计算，**不上传任何服务器**，页面也没有后端。拒绝定位时使用北京兜底坐标。

## 说明与局限

- 星表中的距离为人工整理的约数，历史叙事是与光行时间大致对应的文学化表达，不作为严谨史料；
- 天顶距为近似天文计算（平恒星时公式，未计入章动、大气折射、岁差的精细修正），足够「找到头顶那颗星」，不用于精密观测；
- 星表是精选的 119 颗亮星而非全天星表，所以结果是「这 119 颗里离天顶最近的一颗」。

## 技术栈

原生 HTML / CSS / JavaScript · Canvas 2D · Geolocation API · `requestAnimationFrame` · 玻璃拟态控制台与物理缓动过渡

---

<div align="center">

@CC

*希望在这个孤独的星球上，你能感受到来自遥远宇宙的一点陪伴。*

</div>
