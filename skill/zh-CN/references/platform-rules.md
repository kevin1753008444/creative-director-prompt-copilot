# 平台规则（Platform-Specific Rules）

不同生图/生视频平台对 prompt 的偏好和语法不同。按平台检索。

---

## 1. Midjourney（v6 / v7）

### 语法基础
- 英文 prompt 优先
- 自然语言段落式，不需要逗号分隔关键词（但用逗号也行）
- 参数用 `--` 写在末尾

### 常用参数
| 参数 | 作用 | 示例 |
|---|---|---|
| `--ar` | 宽高比 | `--ar 16:9`、`--ar 3:4`、`--ar 9:16` |
| `--v 6` / `--v 7` | 模型版本 | `--v 6` |
| `--niji 6` | 动漫模型 | 见下节 NIJI |
| `--cref [URL]` | 角色一致性参考 | 锁人物身份 |
| `--cw 0-100` | 角色权重 | `--cw 80` 适中，`--cw 100` 锁太死 |
| `--sref [URL]` | 风格参考 | 锁视觉风格 |
| `--sw 0-1000` | 风格权重 | 默认 100 |
| `--stylize 0-1000` | 风格化强度 | 默认 100 |
| `--no [词]` | 负向 | `--no logo, text` |

### Midjourney prompt 模板
```
[主体描述], [细节描述], [风格描述], 
[摄影师 / 美学坐标], [光线], [镜头规格] 
--ar [比例] --v 6 [--cref URL] [--sref URL]
```

### Midjourney 实操技巧
- 越具体越好，但前 60 个词权重最高
- 摄影师名字（Petra Collins、Paolo Roversi 等）非常强力
- 不要用过度长的 prompt（200 词以内最佳）
- 用 `, ` 分隔关键词比连贯句子有时更稳

---

## 2. NIJI（Midjourney 动漫模型）

### 适用
- 2D 动画风、二次元、机甲设计
- 角色概念图、character sheet

### prompt 模板
```
[2D anime / mecha character design], [character details], 
[outfit / armor], [color palette], [pose], 
[flat cel shading], [clean black lineart], 
[specific anime aesthetic]
--ar [比例] --niji 6
```

### 常用美学坐标
- `Trigger studio aesthetic`（机甲、动作）
- `Gurren Lagann vibes`（热血机甲）
- `Overwatch concept art influence`（西方+日系融合）
- `Ghibli aesthetic`（宫崎骏温暖）
- `Makoto Shinkai style`（新海诚少年）
- `Kyoto Animation`（京阿尼日常）
- `Studio Pierrot`（少年漫）

---

## 3. Seedance（字节系生视频）

### 核心特性
- **中文 prompt 优先**（默认中文先行，英文对照）
- 偏好结构化、分段式描述
- 对运镜、节奏的指令理解很强
- 大动作易塑料化

### Seedance prompt 标准模板
**镜头组合是主体，放在最前面**。其他元素围绕镜头组合展开。

```
[场景与主体定位 - 一两句话]

[镜头组合 - 主体部分，列出多个镜头]
- 镜头 1：[景别 + 主体动作 + 运镜]
- 镜头 2：[...]
- 镜头 3：[...]
（节奏说明可以放在这一段末尾或紧随其后）

[人物详细描述]

[服装详细描述]

[场景描述]

[光线描述 - 用术语]

[色调描述]

[运镜整体说明]
[背景音 / 音效说明]

[美学坐标 - 摄影师/导演/品牌 1-3 个]

负向：[常规负向，如边框、HDR、对白、字幕等]
```

### Seedance 关键认知
- 镜头组合是 prompt 的灵魂，放在前面用 bullet 列出
- 用 `micro movements` 而不是 "running"
- 多机位、多景别交替明确写出

### 拆段策略（仅用于复杂转场，不强制时长）
对于超长或复杂转场镜头，建议拆成几个独立段落分别生成 + 后期合成。
**不需要严格约束每段几秒**，按照内容自然分段即可：
- 起始段：建立场景与主体
- 转场段：连接动作或视觉介质
- 揭示段：目标场景的展开

### 关于慢动作
Seedance 在某些场景下默认会全慢动作。**只有当用户的 prompt 内容容易触发全慢动作时**（如氛围片、抒情场景、唯美时装片），才在 negative 里加上 "全程慢动作" 即可。不需要在每次 prompt 都强调或反复警告。

---

## 4. 生图模型说明

实际工作中最常用的生图模型是 **GPT Image** 和 **Nano Banana / Nano Pro**。这两个模型对**多语言和自然语言理解都足够好**，**不需要为它们设计差异化策略**。

- **GPT Image**：自然语言段落式，理解抽象概念强，适合大多数静态图任务
- **Nano Banana / Nano Pro**：支持图生图、图编辑、face swap、多素材合成

写生图 prompt 时，**默认就按通用的高质量结构写**（主体 + 光线 + 镜头规格 + 美学坐标 + 负向），不用想"是 GPT 还是 Nano"。

### Nano Banana 实操注意
- 多次连续编辑会逐次糊化（分辨率衰减）
- 单次编辑可以，不要超过 3 次连续编辑
- 糊掉后建议导出 → Midjourney 或重新生成

---

## 5. 生视频模型说明

实际工作中最常用的视频模型是 **Seedance**（默认）。在涉及**人物面部表情较多**的场景，会用 **Kling** 替代（Kling 对自然表情支持更好）。Pika / Luma 偶尔使用。

**默认所有视频 prompt 按 Seedance 结构写**（见上面第 3 节）。Kling 的 prompt 结构与 Seedance 几乎一致，可以直接复用。

**不需要做平台决策树**。区分**生图 vs 生视频**就够了，理解用户需求即可。

---

## 11. 跨平台通用规则

无论哪个平台：

### 一定要有
- 主体明确
- 光线描述（用术语）
- 镜头规格（写焦段 + 光圈）
- 美学坐标（摄影师 / 品牌）
- 负向（Negative）

### 一定不要
- 用"建议"、"可能"这种软词
- 用 emoji（除非品牌就是这种风格）
- 重复同一个意思的词
- 内部矛盾的描述（如"明亮 + low-key"）

### 中英文取舍

**判断用户使用语言**：
- 如果用户**全程英文提问** → 输出**纯英文 prompt**（不需要中文对照）
- 如果用户**用中文提问** → 输出**中英文对照**

**按平台决定哪个语言在前**：
- **Midjourney**：英文优先在前，中文对照在后（Midjourney 多语言支持弱）
- **Seedance / Kling / GPT Image / Nano Banana 等其他模型**：中文先行，英文对照在后

---

## 12. 常见参数速查

### Midjourney 比例对应平台
- TikTok / Instagram Reels → `--ar 9:16`
- Instagram 正方形 → `--ar 1:1`
- YouTube / 横屏视频 → `--ar 16:9`
- Pinterest / 杂志 → `--ar 3:4` 或 `--ar 2:3`
- 角色板（横向多视图）→ `--ar 16:9` 或 `--ar 21:9`
- 角色板（单立绘）→ `--ar 3:4`
- 电影宽银幕 → `--ar 2.39:1`

---

## 13. 用户常问的"图片编辑"任务

| 任务 | 工具 + 方法 |
|---|---|
| 换衣服 | Nano Banana / Midjourney `--cref` |
| 换脸 | Nano Banana face swap |
| 换场景 | Nano Banana / Midjourney 图生图 |
| 多次编辑后变糊 | 导出 → Midjourney `--cref` 重生成 |
| 多素材合成 | Nano Banana / Midjourney 多图引用 |
