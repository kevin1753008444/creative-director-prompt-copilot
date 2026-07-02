# 设计提示词工程

针对 Logo、品牌视觉、角色 / IP 设计、海报 / 平面、包装等设计场景。

---

## 设计 prompt 的两阶段策略

设计任务和电影 / 广告任务不同：**用户通常会自行在生图模型里上传参考图**，所以提示词的复杂度需要根据用户反馈动态调整。

### 阶段 1：先用详细结构（默认）
按下面各小节的模板写出完整的结构化 prompt，包含图形元素、字体、排版、色调、气质、坐标、负向等所有板块。这是默认起点。

### 阶段 2：转向极简（当用户多次不满意 / 多次要求改动时）
如果用户对详细结构化的 prompt **多次不满意**、**反复要求改动**，或者明确表达"太复杂了"、"我自己有参考图"等信号，**立刻切换策略**：

```
[一句话描述用户的核心需求]
[一两个关键风格/质感词]
```

就够了。用户会用自己的参考图补足视觉细节，prompt 只需要做"语义引导"。

**判断信号**：
- 用户连续 2-3 次说"再简化"、"太长了"
- 用户说"我有参考图"、"我自己上传"
- 用户对详细 prompt 多次说"不对"，但说不清哪里不对（这通常是结构太硬，限制了模型）
- 用户在迭代时只用一句话描述，期望你也只给一句话

切换后**不要回头**——这个用户的设计偏好已经确认是"极简引导"流派。用 `memory_user_edits` 记下来：
```
用户设计 prompt 偏好：极简引导式（一句话需求 + 风格词）
```

---

## 1. Logo / 品牌视觉

### 标准 Logo prompt 结构
```
[品牌定位一句话 - 行业 + 气质]，
[图形元素描述 - 是否有符号 / 单纯字标 / 组合]，
[字体描述 - serif / sans-serif / 手写 / 极简]，
[排版结构 - 左右 / 上下 / 居中]，
[色调]，
[背景质感]，
[气质关键词]，
[美学坐标 - 品牌参考]，

负向：[必须包含禁忌元素]
```

### 按品牌气质的坐标选择

| 气质方向 | 美学坐标 | 关键词 |
|---|---|---|
| **极简优雅 / 高端** | Aesop / Apple / Loewe / Hermès | minimalist, refined, restrained |
| **wellness / 疗愈** | Calm / Headspace / Apple Health | warm, gentle, trusted, dignified |
| **复古 / 印刷** | Saturday Group / 70s magazine | retro, letterpress, vintage |
| **科技 / 现代** | Stripe / Linear / Vercel | modern, geometric, clean |
| **温暖人文 / 手作** | Etsy / 独立咖啡品牌 | handcrafted, organic, warm |
| **大胆张扬 / 街头** | Supreme / Off-White | bold, street, statement |
| **东方 / 中式** | 和茶馆 / 故宫文创 | oriental, traditional, ink |

### 不同行业的禁忌（必加 negative）

| 行业 | 必须禁的元素 |
|---|---|
| **医疗 / 健康** | medical cross, ECG line, brain icon, syringe, pill |
| **科技** | gear, atom, circuit board cliché |
| **金融** | dollar sign, bank pillar, generic upward arrow |
| **食品** | generic leaf, generic apple, oversaturated |
| **教育** | book + apple cliché, graduation cap stock icon |
| **儿童** | overly cute clipart, primary rainbow |

### 通用 Logo Negative
```
clipart, generic stock icon, 3D bevel, gradient rainbow,
drop shadow, glow effect, lens flare, photographic background
```

---

## 2. 角色 / IP 设计

### 角色三视图 / 四视图 模板
见 `references/consistency-rules.md` 的"多视图角色板模板"部分。

### 按风格分支

#### 2D 动漫 / 二次元
- 平台：NIJI 6 或 Midjourney
- 关键词：`clean lineart`、`cel shading`、`flat colors`、`character sheet`
- 坐标：Trigger / Ghibli / Kyoto Animation / Makoto Shinkai

#### 3D 写实 / CG 角色
- 平台：Midjourney v6
- 关键词：`Pixar style`、`Blizzard cinematic`、`Unreal Engine 5`、`subsurface scattering skin`、`strand-based hair`
- 坐标：Pixar / DreamWorks / Riot Games

#### 卡通 / 童趣
- 关键词：`flat illustration`、`children's book style`、`soft pastel`
- 坐标：Hayao Miyazaki / Mary Blair / Beatrix Potter

#### 机甲 / 科幻
- 平台：NIJI 6 / Midjourney
- 关键词：`hard-surface mecha design`、`weathered metal`、`reverse-joint legs`、`armor plating`
- 坐标：Bandai MG / Sentinel / threezero / Armored Core

#### 概念艺术 / 影视级
- 平台：Midjourney v6
- 关键词：`concept art`、`production design`、`film still`
- 坐标：ILM / Weta Workshop / 具体电影名

---

## 3. 海报 / 平面设计

### 标准海报 prompt 结构
```
[海报主题 / 用途]，
[构图描述 - 主要视觉元素位置]，
[字体 / 文字版面]，
[色调 / 配色]，
[质感 - 印刷感 / 数字感]，
[风格年代 - 70s swiss / 80s japanese / 2000s grunge 等]，
[设计师 / 工作室坐标]，

负向：blur, photographic background, 3D, illustration cliche
```

### 平面设计师 / 工作室坐标

| 设计师 / 工作室 | 风格 |
|---|---|
| **Stefan Sagmeister** | 概念实验 |
| **Paula Scher** | 大胆字体、纽约街头 |
| **David Carson** | 解构、不规则版式 |
| **Pentagram** | 极简专业 |
| **Saul Bass** | 中世纪现代海报 |
| **Massimo Vignelli** | 瑞士极简 |
| **Tadanori Yokoo** | 日本迷幻 60s |
| **Shigeo Fukuda** | 日本极简概念 |
| **Yusaku Kamekura** | 日本现代极简 |
| **Wim Crouwel** | 荷兰几何 |

### 风格关键词

| 风格 | 英文 |
|---|---|
| 瑞士国际主义 | `Swiss International Style, Helvetica typography` |
| 日本极简 | `Japanese minimalism, MUJI aesthetic` |
| 包豪斯 | `Bauhaus geometric, primary colors` |
| 解构主义 | `deconstructed typography, layered grid` |
| 90s grunge | `90s grunge collage, distressed type` |
| Y2K | `Y2K chrome, futuristic gradient` |
| Brutalism | `web brutalism, raw typography` |
| Risograph | `risograph print, limited palette, registration offset` |

---

## 4. 包装设计

### 标准包装 prompt 结构
```
[产品类型]包装设计，[容器类型 - 罐 / 盒 / 瓶 / 袋]，
[品牌定位]，
[图形元素]，
[配色]，
[字体]，
[材质质感 - matte / glossy / textured paper / metallic]，
[气质]，
[品牌坐标参考]，

[场景 - 是否需要环境，如 lifestyle product photography]

负向：generic packaging, stock photo style
```

### 包装坐标

| 类型 | 美学坐标 |
|---|---|
| 高端美容 | Aesop / La Mer / Augustinus Bader |
| 自然护肤 | Drunk Elephant / Glossier |
| 食品 | Graza / Fly By Jing / Omsom |
| 饮料 | Liquid Death / Olipop / Recess |
| 茶 / 咖啡 | Counter Culture / Sightglass |

---

## 5. 服装 / 时装设计图

不是穿在身上的成衣摄影，而是**服装设计平面稿 / 单品图**。

### 平面单品稿 prompt
```
服装设计平面图，[款式名]，
干净白色 / 米白色背景，悬挂式或平铺式展示，
[面料 - 材质 + 纹理]，
[版型细节 - 领口 / 袖型 / 下摆 / 装饰]，
[配色]，
高分辨率，锐利对焦，无人物穿着，
fashion lookbook style，

负向：人物穿着，模特身体，褶皱不自然，背景杂乱
```

### 时装效果图 prompt（手绘风）
```
fashion illustration sketch，[款式]，
[绘画媒介 - 水彩 / 马克笔 / 数字]，
flowing lines, fashion croquis pose,
[设计师风格 - Antonio Lopez / David Downton 等]，

负向：photographic, 3D render
```

---

## 6. UI / 数字产品

### 标准 UI mockup prompt
```
[产品类型] UI 界面设计，[设备 - iPhone / 桌面 / iPad]，
[场景 - 用户在做什么]，
[视觉风格 - iOS 系统 / Material / 自定义]，
[配色]，
[字体 - SF Pro / Inter / Pretendard 等]，
mockup style，sharp，high resolution，
[设计师 / 产品坐标 - Linear / Notion / Arc browser]，

负向：outdated, Bootstrap default, generic admin panel
```

---

## 7. 品牌视觉系统（完整 brand identity）

通常需要多张图配合：

### 推荐组合
1. **主 Logo**（中心位置，纯背景）
2. **Logo 应用场景**（mockup：名片 / 产品包装 / 招牌）
3. **色卡 + 字体组合页**
4. **品牌视觉延伸**（图案 / 插画系统）

每张图单独 prompt，但共享一致的：
- 美学坐标
- 色调
- 字体偏好
- 整体气质关键词

---

## 8. 常见设计陷阱

### "极简 ≠ 空"
真正的极简设计有**精确的留白和比例**。如果只是写 "minimalist"，模型会给你空荡的画面。要加："grid composition"、"intentional whitespace"、"golden ratio"、"precise typography"。

### "现代 ≠ 通用"
"modern design" 太模糊，模型会给你 2010-2015 的设计趋势（gradient、flat 2.0）。要写具体年代："2024 contemporary"、"Y2K revival"、"post-internet aesthetic"。

### Logo 一定要有 negative
不写 negative，模型会自动加：渐变彩虹、3D 立体、阴影、光晕、stock icon。这些对 logo 都是灾难。

### 字体描述要具体
"elegant font" 模糊。要写："thin sans-serif"、"display serif"、"hand-lettered script"、"monospace"、"Didone serif"。

### 颜色描述用油漆名 / 品牌色
不要写"红色"，写"oxblood red"、"Pantone 18-1664"、"Hermès orange"。
