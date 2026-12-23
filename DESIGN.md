---
name: RelayRadar
description: 独立监测大模型 API 中转站的实时年鉴 — 纯白纸面、墨色细线、一个信号红
colors:
  paper: "#ffffff"
  paper-warm: "#f6f5ef"
  paper-sunk: "#f4f2ea"
  ink: "#0b0b0a"
  ink-2: "#3f3d37"
  ink-3: "#625e55"
  rule: "#d9d5c8"
  rule-soft: "#ece9df"
  signal-red: "#d92d18"
  ok-green: "#0a6b47"
  warn-amber: "#9a5600"
  outage-red: "#cf2c1a"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Arial, PingFang SC, Microsoft YaHei, sans-serif"
    fontSize: "clamp(46px, 5.4vw, 84px)"
    fontWeight: 900
    lineHeight: 0.98
    letterSpacing: "-0.06em"
  page-title:
    fontFamily: same
    fontSize: "clamp(36px, 3.4vw, 52px)"
    fontWeight: 900
    letterSpacing: "-0.055em"
  panel-title:
    fontSize: "18px"
    fontWeight: 820
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Archivo, Helvetica Neue, Arial, PingFang SC, Microsoft YaHei, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.55
  numeral:
    fontFamily: "JetBrains Mono, IBM Plex Mono, Cascadia Code, monospace"
    feature: "tnum"
rounded:
  everything: "0px (only dots, rings and spinners are round)"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  section: "44–56px"
components:
  button-primary:
    backgroundColor: "{colors.signal-red}"
    textColor: "#ffffff"
    rounded: "0"
    height: "46px"
  button-default:
    backgroundColor: "{colors.paper}"
    border: "1px solid {colors.ink}"
    textColor: "{colors.ink}"
    rounded: "0"
  panel:
    backgroundColor: "{colors.paper}"
    border: "1px solid {colors.rule}, top 2px solid {colors.ink}"
    rounded: "0"
  table-head:
    color: "{colors.ink-3}"
    borderBottom: "1px solid {colors.ink}"
    textTransform: "uppercase"
    letterSpacing: "0.07em"
  status-ok:
    color: "{colors.ok-green}"
  status-warn:
    color: "{colors.warn-amber}"
  status-bad:
    color: "{colors.outage-red}"
---

# RelayRadar · 视觉世界 v3 — 瑞士年鉴

2026 年把深色「监测仪表台」整个换掉。新世界是**一本瑞士统计年鉴**：纯白纸面、墨色瑞士国际主义无衬线大字、发丝线分栏、表格即内容，唯一的高饱和色是信号红。

## 它是什么

- **纸**：纯白底 `#ffffff`，次级面 `#f6f5ef` / `#f4f2ea`；没有渐变、没有玻璃、没有发光。
- **墨**：文字 `#0b0b0a`，次级 `#3f3d37`，弱墨 `#625e55`；线 `#d9d5c8`，强调线是墨黑。
- **一个红**：`#d92d18`（对白 4.84:1）。它只做品牌强调：主行动、当前态下划线、标题里的关键短语、关键价格、雷达 blip。
- **状态色**：OK 绿 `#0a6b47`、警示琥珀 `#9a5600`、故障红 `#cf2c1a` 只表达状态，不表达品牌。
- **形**：全部直角。只有点、环、spinner 是圆。没有圆角卡片，没有投影（`box-shadow: none`），没有模糊玻璃。
- **字**：Archivo（拉丁与数字，自托管 `/fonts/archivo-latin*.woff2`）+ 系统中文无衬线（PingFang SC / Microsoft YaHei）。大标题 900、行高 0.98–1.02、字距 −0.04 至 −0.06em；数据与数字等宽等宽数字；小标签 10.5px 大写、字距 0.07–0.16em。
- **线**：页面用 1px 发丝线分栏；区块顶部 2–4px 墨线；表头下 1px 墨线；行间 1px 浅线；不再用卡片浮层区分信息。

## 结构

- **报头**：最上一条黑底数据条（DEMO · 日期 · 526 站点 · 1,110 分组 · 探针数 · 方法版本），下接白底 72px 报头：粗体 RelayRadar 字标 + 小号中文副标，主导航文字加粗，当前项 3px 红下划线。搜索/登录/提交站点为方角墨线按钮。
- **首页头版**：左 900 字重两行大标题（第二行「掺了水，看数据。」变红），下接一行说明、红主按钮 + 描边次按钮、公式行、三条信任声明。右侧是墨线矩形「此刻前 5」表：4px 黑顶线，行内细线，站点、分数、价格三列。背景是一张墨线雷达圆图（细环、刻度、红/琥珀/灰 blip），去掉扫描扇面与光晕。
- **所有内页页头**：下缘 1px 墨线；H1 clamp(36–52px)/900；副文案 13.5px；面包屑 10.5px 大写。
- **面板**：无圆角，顶 2px 墨线 + 1px 浅边；表格式信息优先横向发丝线而不是卡片。H2 18–22px，字距 −0.03em。
- **工具栏**：筛选 chip 是方角描边小标签，选中 = 墨黑实底白字；视图切换同样是黑白方块开关。
- **数据表**：表头大写小字，表头下 1px 墨线；行间浅线；悬停 `#f4f2ea`；数字 tabular；可用率条、分数条、价格位置条用墨黑（警示琥珀/故障红除外）；雷达 blip 与价格用红。
- **站点档案**：4px 墨顶线 + 4px 红线强调当前 tab（黑底白字）；五张成绩卡是顶部 2px 墨线的方角面板；构成条墨黑。
- **页脚**：一整块墨黑 colophon，白字、浅灰栏目标题、红色 hover 下划线。
- **指南封面**：保留生成的深色雷达图，作为白纸年鉴里的暗色图版（1px 墨边）。404 仍是透明断线雷达插画。
- **成本估算器**：顶部 4px 墨线表单；最低价摘要块左侧 6px 红条；表格同榜单规则。

## 规则

1. **No Shadow, No Gradient, No Glass.** 任何浮层深度用线与留白，不用阴影/模糊/渐变。类别与状态用颜色、字重、线。
2. **One Red.** 红是品牌与关键数字；OK 状态永远是绿，警示是琥珀，故障是红（仅状态标签本身）。大块红底只用于主按钮与极少的强调块。
3. **Rules Do the Grouping.** 先加一条线再加留白，不加圆角盒子。不要把卡片放进卡片。
4. **Big Type Earns the Page.** H1 900 字重可以压过任何装饰；不要在 H1 上面加 kicker/eyebrow。
5. **Numerals Are Tabular.** 所有分数、价格、百分比用等宽数字并对齐右。
6. **Square Everything.** 除点/环/加载圈之外全部直角。
7. **Quiet Grid.** 雷达是唯一的插图性元素；没有装饰性网格、扫描线或光晕。

## 与旧世界的对照（不要再回去）

| 旧（深色仪表台 v2） | 新（瑞士年鉴 v3） |
|---|---|
| 近黑底 + 信号绿 + 发光/玻璃 | 纯白纸 + 墨黑 + 信号红 |
| 圆角卡片、软阴影、渐变 | 直角、发丝线、平涂 |
| Inter 系统无衬线、小标题 | Archivo 900 大标题、大写标签 |
| 雷达带扫描扇面与光晕 | 墨线雷达、静默 blip |

## 技术

- 新世界由 `web/src/styles/swiss.css` 承载，导入于 `main.tsx` 最后，未分层，压过所有 legacy CSS。
- 旧 CSS 文件整包进 `@layer base { … }`（`styles.css` 与 `styles/*.css`），保证 page-level CSS 懒加载之后也不会盖过主题。
- 令牌在 `swiss.css :root`（`--paper/--ink/--rule/--signal/--ok …`）与 legacy `--bg/--panel/--text/--accent` 两套并存；改颜色时同步两处。
- 字体：`web/public/fonts/archivo-latin.woff2` + `archivo-latin-ext.woff2`；CJK 走系统。
