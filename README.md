# 🐉 辰东情节构思法 — WorkBuddy Skill

> 用辰东的方式构思小说情节。不学他的文笔，学他的挖坑、悬念和宏大叙事的逻辑。

**一键安装：**

```bash
npx skill add jianghaohao/chendong-plot-design
```

---

## ✨ 这是什么？

这是一个 [WorkBuddy](https://www.codebuddy.cn) **Skill（技能插件）**，专门帮你用**辰东式思维**来设计小说情节——悬念、伏笔、宏大世界观、开局钩子、高潮设计、故人重逢……辰东擅长的那些东西，这里全有。

**核心定位：不帮你写文，帮你挖坑。**

---

## 🎯 什么时候用它？

| 场景 | 说明 |
|------|------|
| 设计小说开局 | 需要一个炸裂的悬念钩子 |
| 挖坑/设悬念 | 浅坑·中坑·深坑三层并行 |
| 构建宏大世界观 | 世界观是悬念的容器 |
| 设计高潮场景 | 大场面+多方博弈 |
| 强化角色逼格 | 侧面渲染+反复强化 |
| 故人重逢 | 跨越万古的情感型深坑 |
| 填坑自检 | 坑填没填？答案配不配得上？ |

---

## 🔧 核心算法一览

### 8大情节引擎

1. **画面感开局** — 先有画面，再有情节。读者记住的是画面，不是设定。
2. **挖坑术（悬念层叠）** — 浅坑驱动翻页，中坑驱动追读，深坑驱动追书。
3. **侧面渲染+反复强化** — 角色逼格靠渲染建立，每次必须有信息增量。
4. **逆行写情节** — 文似看山不喜平，往反方向推，且反方向更震撼。
5. **宏大世界观为悬念提供空间** — 世界越大，能挖的坑就越深。
6. **高潮设计（大场面+多方博弈）** — 高潮后必有代价。
7. **故人重逢** — "不为成仙，只为在这红尘中等你归来"
8. **前文明叙事** — 远古追忆增加世界厚度

### 精神内核

> **逆天改命**。明知不可为而为之。

---

## ⚠️ 辰东的结构性问题

这个 Skill 不盲目崇拜辰东，它也坦诚地告诉你：

| 问题 | 表现 | 如何避免 |
|------|------|---------|
| 挖坑 > 填坑 | 《圣墟》收尾乏力 | 每挖一个坑就想好填法 |
| 填坑不如不填 | 坑填了读者觉得"就这？" | 答案必须有"原来如此"的冲击力 |
| 后期疲劳 | 叙事引擎单一，读者免疫 | 准备2-3种叙事模式切换 |
| 战力通胀 | 前期奋斗后期变得微不足道 | 靠情感锚点让前期奋斗有意义 |

> **这套叙事引擎用两次就会露出底裤。** 必须准备多种模式切换。

---

## 📁 项目结构

```
chendong-plot-design/
├── SKILL.md                              # 核心 Skill 定义
├── README.md                             # 本文件
├── references/
│   ├── research/
│   │   ├── 01-writings.md                # 著作与情节构思方法
│   │   ├── 02-conversations.md           # 深度对话
│   │   ├── 03-expression-dna.md          # 表达风格DNA
│   │   ├── 04-external-views.md          # 外部评价与批评
│   │   ├── 05-decisions.md               # 创作决策
│   │   └── 06-timeline.md                # 时间线
│   └── sources/
│       ├── articles/
│       ├── books/
│       └── transcripts/
└── scripts/
```

---

## 🚀 安装方式

### 方式一：一键安装（推荐）

```bash
npx skill add jianghaohao/chendong-plot-design
```

### 方式二：手动安装

1. 克隆仓库：
```bash
git clone https://github.com/jianghaohao/chendong-plot-design.git
```

2. 将 `chendong-plot-design` 目录复制到你的 WorkBuddy skills 目录：

```bash
# macOS / Linux
cp -r chendong-plot-design ~/.workbuddy/skills/

# Windows (PowerShell)
Copy-Item -Recurse chendong-plot-design $env:USERPROFILE\.workbuddy\skills\
```

3. 重启 WorkBuddy 即可使用

---

## 💡 使用示例

安装后在 WorkBuddy 中直接对话：

> **你：** 帮我用辰东的方式设计一个玄幻小说的开局

> **AI：** （自动加载辰东情节构思法）好的，按照画面感开局算法：
>
> 1. **画面感极强的场景**：荒原上，一具巨大的神尸从地底缓缓升起，周围万族跪拜
> 2. **自带悬念**：为什么复活？谁在操控？
> 3. **暗示更大的世界**：这具神尸只是远古大战的幸存者之一
> 4. **主角进入**：主角恰好路过，被卷入其中……

> **你：** 帮我挖几个中坑

> **AI：** 按照挖坑术，给你设计三个层级的中坑……

---

## ⚙️ 要求

- [WorkBuddy](https://www.codebuddy.cn) 客户端（桌面版或 VS Code 插件）
- 无需额外依赖

---

## 📄 许可证

MIT License

---

## 致谢

灵感来源于**辰东**及其代表作品《神墓》《遮天》《完美世界》《圣墟》等。本 Skill 是对辰东情节构思方法的提炼与蒸馏，不包含任何原著内容。

---

<div align="center">

⭐ 如果觉得有用，欢迎 Star！

**[安装 Skill → npx skill add jianghaohao/chendong-plot-design]**

</div>
