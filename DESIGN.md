---
name: RelayRadar
description: 独立监测大模型 API 中转站的实时仪表 — 极夜石墨，一点薄荷信号
colors:
  night: "#07080a"
  night-2: "#0a0c0f"
  surface: "#0d1014"
  surface-raised: "#13161c"
  line: "rgba(255,255,255,0.07)"
  line-strong: "rgba(255,255,255,0.13)"
  ink: "#edf0f4"
  ink-muted: "#a2abba"
  ink-faint: "#74808f"
  mint: "#6fe6bd"
  warn: "#e8b56b"
  outage: "#ff7272"
  info: "#86a8ff"
typography:
  display:
    fontFamily: "Geist, Inter, SF Pro Display, PingFang SC, Microsoft YaHei, sans-serif"
    fontSize: "clamp(40px, 4.8vw, 66px)"
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: "-0.04em"
  page-title:
    fontSize: "clamp(34px, 3vw, 46px)"
    fontWeight: 600
    letterSpacing: "-0.045em"
  panel-title:
    fontSize: "17px"
    fontWeight: 600
    letterSpacing: "-0.025em"
  body:
    fontFamily: "Geist, Inter, SF Pro Text, PingFang SC, Microsoft YaHei, sans-serif"
    fontSize: "13.8px"
    fontWeight: 400
    lineHeight: 1.62
  numeral:
    fontFamily: "JetBrains Mono, Cascadia Code, Consolas, monospace"
    feature: "tnum"
rounded:
  sm: "9px"
  md: "14px"
  lg: "20px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  section: "48–84px"
components:
  button-primary:
    backgroundColor: "linear-gradient(180deg, #8cf0d0, #55d7ad)"
    textColor: "#04241a"
    rounded: "{rounded.sm}"
    height: "44px"
  button-default:
    backgroundColor: "rgba(255,255,255,0.04)"
    border: "1px solid rgba(255,255,255,0.11)"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  panel:
    backgroundColor: "linear-gradient(180deg, rgba(20,24,30,.78), rgba(11,13,17,.92))"
    border: "1px solid rgba(255,255,255,.07)"
    rounded: "{rounded.lg}"
    shadow: "0 30px 70px rgba(0,0,0,.32), inset 0 1px 0 rgba(255,255,255,.045)"
  hero-board:
    backgroundColor: "linear-gradient(180deg, rgba(22,26,33,.86), rgba(12,14,18,.92))"
    border: "1px solid rgba(255,255,255,.085)"
    rounded: "{rounded.lg}"
    shadow: "0 34px 90px rgba(0,0,0,.55), inset 0 1px 0 rgba(255,255,255,.07)"
  chip-active:
    backgroundColor: "rgba(111,230,189,.10)"
    border: "1px solid rgba(111,230,189,.30)"
    textColor: "{colors.mint}"
---

# RelayRadar · 视觉世界 v4 — Graphite（极夜石墨）

> v3「瑞士年鉴」是一次失败的方向（白纸+粗黑+大红显得像海报、不高级），已撤回。
> 现在是回到深色仪表台，但把它做得更安静、更松、更有层次。

## 它是什么

- **地**：`#07080a` 近黑，上面两池极淡的极光：右上薄荷 7.5% 透明、左下冷蓝 4.5% 透明；原来的网格线压到 50% 透明。
- **面**：面板不是纯色块，而是 `linear-gradient(180deg, rgba(20,24,30,.78), rgba(11,13,17,.92))` 的玻璃片，1px 白 7% 描边、20px 圆角、内顶高光 1px、外面深阴影。层级来自光而不是线。
- **字**：Latn 与数字是自托管 **Geist**（400–900 variable，`/fonts/geist-latin*.woff2`），中文系统 PingFang / 微软雅黑。H1 是 **500 字重**的大字（不是 900），`clamp(40–66px)`，字距 −0.04em；中文大字在轻字重时立刻显得贵。
- **色**：只一个信号色——薄荷 `#6fe6bd`（比原来的霓虹绿更灰、更柔）。用在：hero 的关键短语「掺了水」、主 CTA、雷达 blip、价格、score 条、激活态。琥珀只做警告、红只做故障。
- **形**：圆角回来了但更克制：按钮 10、卡片 14–16、面板 20、chip 999。阴影都带 blur 与偏移，没有 0 偏移彩光晕。

## 结构

- **报头**：透明顶栏 + 毛玻璃吸顶（`rgba(7,8,10,.72)` + `blur(18px) saturate(150%)`），底线 1px 白 6%。Wordmark 15px/650；导航小胶囊，激活是薄荷 10% 底 + 1px 薄荷边。搜索框/按钮玻璃描边。
- **Hero**：`padding 78/54`，左右两栏。左侧：大标题（500 字重）、16.5px 正文、44px 高的主按钮（薄荷渐变、深绿字、柔光投影）与玻璃次按钮、公式行、信任条。右侧：「此刻前 5」玻璃板，34px 深阴影 + 内顶高光 + 20px 圆角，行 hover 透明 4.5%。
- **背景雷达**：薄荷细环（20%/12%/6% 透明），薄荷锥形扫描（18%），blip 用薄荷/琥珀/灰，带 12px 光晕。
- **面板**：`panel-head` 20/24px padding、17px 600 标题、底部 1px 白 6%；`panel-foot` 12/24。
- **表格**：表头大写 10.5px 字距 0.08em、白 2% 底、底部 1px 白 7%；行底白 4.5%；hover 白 2.8%；数字等宽 tabular。
- **数据条**：薄荷渐变（`#3fbf99 → #8df0d0`），背景白 7%。警告/故障保留琥珀/红。
- **目录 / 卡片**：白 2.5% 玻璃卡，14px 圆角，hover 边框转薄荷 25%。指南封面保留生成的深色图版，12px 圆角、白 8% 边。
- **页脚**：`#040507` 底 + 白 6% 顶线，安静 colophon。
- **成本估算器**：20px 圆角玻璃表单；摘要块左 6px 薄荷边、薄荷 8% 渐变底。
- **空状态**：保留透明 404 雷达插画、仪表缩略图。

## 规则

1. **Light, Not Lines.** 深度靠顶高光 + 大范围软阴影 + 渐变面；1px 线只做边界提示，不做主要分隔。
2. **One Mint.** 薄荷只出现在关键短语、主按钮、live/正常信号、关键数字与激活态；别拿它铺大面积背景。
3. **Weight 500 for Display.** 中文大标题最大 500 字重；靠字号与留白压场，而不是 900 字重。
4. **No Pure White Surfaces.** 面板永远是带一点点透明的石墨渐变；白只用文字。
5. **Radii Are Quiet.** 9–20px；chip 全圆。不要 0px 直角世界，也不要 30px 软糖。
6. **Motion Is Slow.** 150–400ms、缓出；不出现弹跳或连串入场。
7. **Status Only Rule.** 琥珀/红只表状态；ok 用薄荷或柔绿。

## 与 v3（失败）对照

| v3 瑞士年鉴（已撤回） | v4 Graphite |
|---|---|
| 纯白底 + 大红大黑 | 近黑石墨 + 单薄荷 |
| 全直角、发丝线 | 9–20px 圆角、玻璃与柔光 |
| 900 字重大黑体 | Geist + 500 字重大字 |
| 无阴影无渐变 | 渐变面、内高光、深软阴影 |

## 技术

- `web/src/styles/graphite.css` 是未分层主题，导入于 `main.tsx` 最后；旧 CSS 全部包在 `@layer base`，保证不分先后。
- 令牌在 graphite.css `:root` 覆盖；旧的 `--bg/--panel/--accent/--surface-card…` 同名接管。
- 字体 `/fonts/geist-latin.woff2` `geist-latin-ext.woff2`（`font-weight: 100 900`）。
- 已删：`swiss.css`、`/fonts/archivo-*`、`/fonts/noto-sans-sc-*`。
