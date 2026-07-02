# 镜头语言与转场设计

专门处理生视频请求、镜头描述、转场设计、运镜需求。

---

## 1. 运镜术语库

### 基础运镜
| 中文 | 英文 | 适用 |
|---|---|---|
| 手持轻晃 | `handheld subtle sway` | 纪实、indie、cottagecore |
| 沉稳无晃动 | `steady, no shake` | 高定 editorial、史诗 |
| 横移滑轨 | `horizontal dolly track` | 优雅展示 |
| 后拉上摇 | `pull-back with tilt-up` | 巨物揭示、史诗结尾 |
| 推镜 | `push-in` | 情绪聚焦、强调 |
| 拉镜 | `pull-out` | 揭示环境、释放 |
| 360 环绕 | `360-degree slow orbit` | 时装展示、产品 |
| 跟拍 | `follow shot` | 奔跑、行走 |
| 一镜到底 | `oner / single take` | 长镜头、复杂调度 |
| 极慢横移 | `extreme slow horizontal pan` | 高级感、史诗 |
| 焦点扭转 | `rack focus` | 注意力转移、转场 |
| 升降摇 | `crane shot` | 揭示规模 |
| Steadicam 跟拍 | `Steadicam follow` | 流畅长跟拍 |
| 子弹时间 | `bullet time` | 风格化 |
| Dolly Zoom | `dolly zoom / Vertigo effect` | 心理失衡 |

### 角度
| 中文 | 英文 |
|---|---|
| 极低角度仰拍 | `extreme low angle upward shot` |
| 微仰 | `slight low angle` |
| 平视 | `eye level` |
| 微俯 | `slight high angle` |
| 俯拍 | `top-down / overhead` |
| 过肩 | `over-the-shoulder` |
| POV 第一视角 | `POV (point of view)` |
| Dutch / 倾斜 | `Dutch angle / canted` |

---

## 2. 转场设计（关键场景）

### 自然转场类型

| 转场类型 | 英文 | 何时用 |
|---|---|---|
| 物件遮挡 match cut | `silhouette obscuration match cut` | 物体跨尺度（玩具→巨物） |
| 焦点扭转 rack focus | `rack focus transition` | 两个世界共存再切换 |
| 光斑闪切 | `light flash cut` | 节奏切片 |
| 裙摆 / 物体遮挡 | `garment occlusion transition` | 时装片优雅切换 |
| 白闪过曝 | `white flash transition` | 戏剧化跳转（少用） |
| 入画出画衔接 | `entry-exit edge linking` | 蒙太奇灵魂 |
| 柔和溶解 | `soft cross dissolve` | 散文式蒙太奇 |
| 光影闪烁 | `light flicker cut` | 演出现场、KTV |
| 形状匹配 match cut | `shape match cut` | 经典剪辑（库布里克扔骨头） |
| 运动匹配 | `match on action` | 流畅动作衔接 |

### 短转场 prompt 模板（用户要"简短"时）

```
无缝转场镜头。
[A 场景一句话] 镜头自然无缝转场至 [B 场景一句话]。
[关键视觉细节，如尘土、雾气、光束等]
大光圈浅景深，35mm 镜头，[运镜：手持/沉稳]，
ARRI Alexa 电影质感，[色调]，
[1-2 个美学坐标]
负向：CG 合成感，卡通，HDR
```

### 长转场设计（多段一镜到底）

复杂"想象力转场"或"跨世界转场"结构：

```
【第一段 - X 秒】
[现实世界 / 起点场景的完整描述]

【第二段 - X 秒】
[转场触发动作 + 衔接介质]
[光线如何延续 / 色调如何过渡]

【第三段 - X 秒】
[目标世界的完整描述]

光线衔接：[关键句，让两个世界感觉是同一光源]
镜头语言：一镜到底感、运镜方式
电影感美学坐标：[1-2 个导演]
负向：硬切剪辑、闪白转场、CG 合成感
```

**重要**：长转场对当前视频模型难度大，**默认建议拆 A/B/C 段独立生成 + 后期合成**。

---

## 3. 多视图 / 角色板镜头模板

```
角色设定图，四视图角色板布局，[背景描述]
四个视图中是同一位人物，面部与身份保持一致：
(1) 正面特写肖像，肩部以上
(2) 侧面半身像，上半身
(3) 正面半身像，腰部以上
(4) 全身正面站立像

人物：[详细描述]

服装（四视图中必须完全一致）：
[详细描述]

[光线 - 均匀漫射]
[镜头 - 50mm，浅景深]
[美学坐标]

负向：服装不一致，发型不同，面部不同，模糊
```

**关键技巧**：编号 `(1)(2)(3)(4)` 比 "various angles" 稳得多。

---

## 4. 时装广告分镜库（按场景挑选）

### 时装特写组
- 脸部局部特写（眼睛、嘴唇、发丝、锁骨）
- 服装面料近景特写（印花/蕾丝/丝带/纹理）
- 中近景半身像，风吹发丝飘动

### 时装仰拍组（高级感）
- 极低角度仰拍全身，模特俯视镜头，下颌锐利
- 仰拍走向镜头，裙摆从镜头上方掠过遮挡画面
- 草地视角仰拍，阳光从模特身后炸开形成耀斑
- 仰拍半身闭眼，阳光直射脸庞，发丝飘扬过镜头前景

### 时装动态组
- 全身站立中景，微风吹动裙摆飞扬
- 全身侧面转身，裙摆 360 旋转扬起
- 跟拍奔跑，快速晃动失焦再对焦（常速非慢动作）
- 横移跟拍行走，背景虚焦景物快速横向流动
- 模特从镜头前快速走过，裙摆短暂遮挡形成转场

### 时装氛围组
- 全身远景背影行走，逆光剪影与发梢金光
- 前景野花虚焦，模特从焦外走入焦内
- 推镜：从全身缓慢推近至面部特写
- 拉镜：从面部特写快速拉远至全身远景

### 高定克制组（editorial / 高级感）
- 中远景环境人像，模特占画面 1/4，大量留白
- 倚靠扶手俯拍中景，慵懒"借势"姿态
- 楼梯上侧坐沉思全身，赤足
- 镜头缓慢横移掠过模特静立侧影
- 模特从深处缓步走入光中
- 倚靠雕花镜框前侧脸凝视镜头

---

## 5. 视频生成的实操规则

| 问题 | 解决 |
|---|---|
| 大动作会塑料化 | 用 `micro movements` / `breathing softly` |
| 特定场景出现全片慢动作 | 仅在抒情/唯美/氛围片等触发场景中，在 negative 加"全程慢动作" |
| 长镜头难一次成片 | 复杂转场可拆段独立生成 + 后期合成 |
| 写"真实感" | 改写 `16mm film / ARRI Alexa / 50mm prime / f/2.8` |
| 写"复古" | 改写具体年代 + 摄影师坐标 |
| 节奏单一 | 显式写"特写+中景+全景交替"+"节奏有快有慢" |
| 表情僵硬 | 加 `subtle expression change` / `natural breathing` |

---

## 6. 演出现场镜头库（音乐 / Live House）

### 暗调 Live House
- `low-key lighting, dim underground live house`
- `subject lit only by LED screen glow and stage beams`
- `strong rim light, high contrast chiaroscuro`
- `silhouette against bright screen`
- `volumetric light beams through haze`

### 户外日间派对
- `outdoor daytime / sunset party`
- `golden backlight, amber tones`
- `defocused cheering audience`
- `lens flare and bokeh`
- `over-the-shoulder DJ silhouette`

### POV 人群虚焦
- `POV from within the crowd`
- `heavy out-of-focus blur, foreground audience silhouettes defocused`
- `overexposed stage backlight with strong bloom`
- `raised phone screens glowing as small orange light points`
- `film grain, desaturated cinematic tone`

### 观众席仰拍剪影（"god-ray silhouette"）
- `wide shot from back of crowd, low angle toward stage`
- `performer as full silhouette centered on stage`
- `dramatic top and rim backlight forming god rays`
- `dense volumetric haze enveloping stage`
- `foreground silhouettes of crowd with raised arms`
- `cool teal-green color grade, deep crushed blacks`

---

## 7. 关键认知陷阱

### "高级 ≠ 暗"
真正的高定大片光线**很充足**，只是**调色冷峻 + 模特气场凌厉**。画面本身必须看得清主体。如果用户要"高冷"，不要写"low-key lighting / 压暗阴影"，要写"natural window light, balanced exposure, restrained desaturated grade"。

### "手持晃动 ≠ 高级"
- 手持轻晃 = 商业感、纪实感、indie 适用
- 沉稳无晃动 / 极轻滑轨 = 高定感、editorial 适用

### "16mm 浓郁颗粒 ≠ 通用"
- 16mm 浓郁颗粒 = 文艺青年、cottagecore、indie
- 35mm 不强调颗粒 = 高定大片、editorial

### "节奏分层"对视频生成有帮助
在抒情/氛围片场景里，加一句"奔跑/动态段落保持常速，静态特写段落微妙轻缓"可以避免全片走慢。其他常规场景不需要强调。

### 多素材合成（人物 + 服装 + 场景）必须写 unified lighting
否则贴图感、合成感。专门写一段"所有光源来自 X 方向，模特与场景被同方向光照亮"。
