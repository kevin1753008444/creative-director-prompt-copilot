# 提示词工程通用原则

适用于所有专业视觉创作者的提示词工程基础原则。这是 skill 的"工程底座"。

---

## 1. 提示词的结构模板

任何复杂 prompt 都应该有模块化分层：

```
[主体 / 主题]
[人物（如有）：身份 + 外观 + 神态]
[服装 / 装扮（如有）：版型 + 面料 + 颜色 + 细节]
[环境 / 场景]
[光线：方向 + 质地 + 色温 + 术语]
[色调：用具体术语，不写"复古"]
[镜头：焦段 + 光圈 + 角度 + 机型]
[运动 / 节奏（视频）]
[美学坐标：摄影师 / 导演 / 品牌名]
[负向 negative]
```

**每层独立可替换**。这是 prompt 工程的核心原则：当用户要"换光线但保留人物服装"时，只动光线层。

---

## 2. 术语 vs 形容词

**专业 prompt 用术语，业余 prompt 用形容词**。这是判断 prompt 质量最快的标准。

| 业余写法 | 专业写法 |
|---|---|
| 复古感 | `70s faded grade` / `vintage film stock` |
| 朦胧感 | `halation` / `Pro-Mist filter` / `diffusion glow` |
| 真实感 | `shot on ARRI Alexa, 50mm prime, f/2.8` |
| 高级感 | `editorial composition` + 具体品牌坐标 |
| 电影感 | `cinematic dynamic range, soft highlight roll-off` |
| 暗调 | `low-key lighting, chiaroscuro` |
| 光线很美 | `dappled sunlight through leaves, god rays through haze` |
| 浅景深 | `f/2.0` / `f/1.4, creamy bokeh` |
| 复古胶片 | `16mm film grain, faded muted grade` 或 `35mm cinematic, fine grain` |

**为什么术语更好**：
- 模型在专业摄影 / 电影数据上训练时见过这些术语，会直接调用对应训练分布
- 形容词模糊，每个模型理解都不同
- 术语自带"专业身份"信号，模型输出会向专业方向漂移

---

## 3. 锚点理论：名字 > 形容词

**不写"复古少女胶片感"，写 `Petra Collins`**。一个摄影师 / 导演 / 品牌的名字，等于一整套训练数据被激活。

**锚点的层级**：
- **个人锚点**（最强）：摄影师、导演的名字
- **品牌锚点**：DÔEN、The Row、Bottega Veneta 等品牌
- **媒体锚点**：Vogue Italia、Kinfolk、AnOther Magazine 等杂志
- **时代锚点**：`70s soft-focus`、`90s grunge`、`Y2K`

**用法**：1-3 个锚点最好，多了会互相干扰。

**反面例子**：
```
负面：dreamy, soft, vintage, retro, nostalgic, cinematic, beautiful, artistic
```
这是堆砌形容词。

**正面例子**：
```
正面：Petra Collins photography, 16mm film, Pro-Mist filter, Christy Dawn campaign aesthetic
```
四个具体锚点，每个都有明确含义。

---

## 4. 负向 Negative 的重要性

**永远要写 negative**。它不只是禁止某些元素，更是**纠正模型默认行为**。

### 默认必加的 negative（按场景）

#### 通用
```
logo, watermark, text overlay, signature, 过度锐化, HDR, oversaturated
```

#### 商业广告 / 时装片
```
摆拍感, 商业广告感, 棚拍均匀灯光, 对白, 字幕,
模特表情僵硬, 廉价感
```

#### 真人实拍 / photorealistic
```
CG 渲染感, 塑料感, 3D render, cartoon, illustration,
合成感, 贴图感
```

#### 视频生成（Seedance / Kling 等）
```
动作僵硬, 边框, 闪烁
```
（"全程慢动作" 仅在抒情/唯美/氛围片等容易触发慢动作的场景中加入，不需要默认放入）

#### 设计 / Logo
```
medical icons, generic symbols, clipart, 3D bevel, gradient rainbow
```

---

## 5. 视频生成的关键认知

### 大动作必塑料化
所有当前视频生成模型对大幅度运动的处理都不够好。解决方案：用 `micro movements`、`breathing softly`、`subtle gesture`、`breeze lifting hair` 这类微动作描述。

### 慢动作问题
在抒情、唯美、氛围片场景里，模型有时会自动走全片慢动作。**只在这类场景中**在 negative 里加"全程慢动作"。常规叙事 / 动作场景不需要在每次都强调。

### 节奏分层（可选）
如果场景需要快慢节奏混合，可以在 prompt 里写：
```
镜头组合（节奏有快有慢）：
- 静态特写段落：微妙轻缓
- 动态镜头：常速运动
- 转场点：快速光斑闪切或柔和溶解
```
但这是可选项，不是每次都需要。

### 长镜头难一次成片
对于复杂的长镜头或跨场景转场，建议拆成几段独立生成 + 后期合成。**不需要严格规定每段几秒**，按内容自然分段即可。

---

## 6. 中文 vs 英文

**第一步：判断用户提问语言**
- 用户**全程英文** → 输出**纯英文 prompt**（不需要中文对照）
- 用户**用中文** → 输出**中英文对照**

**第二步：决定哪个语言在前**
- **Midjourney**：英文先行，中文对照在后（Midjourney 多语言支持弱）
- **Seedance / Kling / GPT Image / Nano Banana 等其他模型**：中文先行，英文对照在后

---

## 7. 平台无关的"永远保留"元素

无论给哪个平台、什么场景写 prompt，**这些元素几乎永远要有**：

1. **主体明确**：一句话说清楚是什么/是谁
2. **光线描述**：至少一句话，用术语
3. **镜头规格**：焦段 + 光圈 + 角度
4. **美学坐标**：1-3 个具体锚点
5. **负向 negative**：至少 3-5 项

少了任何一项，prompt 质量都会明显下降。

---

## 8. 反推图片风格的检查清单

收到参考图，按这个顺序提取（不用全部，挑相关的）：

1. **主体** — 人物 / 产品 / 物件 / 抽象
2. **场景** — 室内 / 户外 / 抽象
3. **光向** — 顺光 / 侧光 / 逆光 / 顶光
4. **光质** — 硬光 / 柔光 / 朦胧 / 戏剧
5. **色温** — 暖 / 冷 / 双色撞色
6. **色调倾向** — 饱和 / 低饱和 / 褪色
7. **镜头角度** — 平视 / 仰拍 / 俯拍 / 过肩 / POV
8. **景别** — 特写 / 中景 / 全景 / 环境人像
9. **景深** — 深焦 / 浅景深 / 失焦
10. **质感** — 数码锐 / 胶片柔 / 朦胧光晕 / 油画感
11. **姿态** — 摆拍 / 慵懒 / 动态 / 借势
12. **整体气质** — 一句话定调（如"高冷克制"、"夏日慵懒"、"超现实仪式感"）

然后映射到对应的摄影师 / 导演 / 品牌坐标，1-3 个即可。

---

## 9. 常见认知陷阱

### "高级感 ≠ 画面暗"
真正的高定大片 / editorial 光线**很充足**，只是**调色冷峻 + 模特气场凌厉**。如果用户要"高冷"，不要写 "low-key lighting, 压暗阴影"，要写 "natural window light, balanced exposure, restrained desaturated grade"。

### "手持晃动 ≠ 高级"
- 手持轻晃 = 商业感、纪实感、cottagecore 适用
- 沉稳无晃动 / 极轻滑轨 = 高定感、editorial 适用

### "复古 ≠ 通用"
- 16mm 浓郁颗粒 = 文艺青年、cottagecore、indie
- 35mm 不强调颗粒 = 高定大片、editorial
- 70s soft focus + halation = 暖夏 dreamy
- 90s grunge film = 冷峻青春
- VHS 质感 = 真复古怀旧

不同"复古"是不同语言，必须区分。

### "真实感 ≠ 写'realistic'"
直接写 "photorealistic" 反而会让模型出 uncanny valley 的 CG 感。正确做法是写**真实拍摄器材**：`shot on ARRI Alexa`、`50mm prime`、`f/2.8`、`natural window light`。

---

## 10. 写作风格速查

| 用户说 | 真实意思 |
|---|---|
| "微改动" | 只改 1-2 处，保留 90% 原样 |
| "格式相近就行" | 用原 prompt 模板，换内容 |
| "更 XX 一点" | 加强这个方向，不要中庸 |
| "太普通了" | 加摄影师 / 导演坐标，加专业术语 |
| "我要..."（不解释） | 不要追问，直接给 |
| "不用全都" | 之前版本"用力过猛"，要克制 |
| "再来一个" | 给完全不同方向，不要换汤不换药 |
| "一句话就行" | 真的就一句话 |
