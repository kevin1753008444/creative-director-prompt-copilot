# Creative Director Prompt Copilot

**简体中文** | [English](./README.md)

一个把 Claude 变成 **专业视觉创作者提示词副驾驶** 的 Claude Skill — 面向电影导演、广告创作者、设计师、概念艺术家。

不要再用模糊的形容词跟模型较劲。让 Claude 用专业人士的语言写提示词：摄影师名字、镜头规格、光影术语、导演坐标、平台特定结构。

---

## 它能做什么

- **从参考图反推提示词** — 上传一张图，直接拿到可用的 prompt
- **生成当前主流工具的提示词** — Midjourney、Seedance、GPT Image、Nano Banana、Kling、NIJI
- **处理镜头语言** — 运镜、转场、分镜组合、跨镜头一致性
- **支持设计工作流** — Logo、品牌、角色 / IP、包装、海报、UI
- **跨会话学习偏好** — 美学锚点、常用平台、术语习惯都会保存到 Claude 的长期记忆里
- **轻量 Onboarding** — 首次使用 2-3 轮对话锁定背景、项目类型、视觉风格

---

## 适合谁用

| 角色 | 你能得到什么 |
|---|---|
| **电影 / MV 导演** | 分镜提示词、转场设计、镜头语言术语、导演坐标库 |
| **广告创作者** | 时装 / 产品 / CG 广告提示词、品牌坐标库、镜头组合模板 |
| **品牌 / 平面设计师** | Logo / 包装 / 海报模板，两阶段策略（详细 → 极简，跟随迭代） |
| **角色 / IP 设计师** | 四视图角色板、一致性规则、2D / 3D / 机甲分支 |
| **概念艺术家** | 场景 / 氛围 / 光影术语，艺术流派坐标 |

---

## 快速开始

### 1. 选择版本

两个版本功能等价，选你工作时主用的语言：

- **英文优先** → [`creative-director-prompt-copilot-en.skill`](https://github.com/kevin1753008444/creative-director-prompt-copilot/releases/download/v1.0.0/creative-director-prompt-copilot-en.skill)（从 Releases 下载）
- **中文优先** → [`creative-director-prompt-copilot-zh.skill`](https://github.com/kevin1753008444/creative-director-prompt-copilot/releases/download/v1.0.0/creative-director-prompt-copilot-zh.skill)（从 Releases 下载）

两个版本都会根据你的提问语言自动调整输出（英文提问 → 英文输出；中文提问 → 中英对照）。选哪个版本主要是看你希望 Claude 的**内部指令**用哪种语言写。

### 2. 安装到 Claude

参考 [`INSTALL.md`](./INSTALL.md) 一步步装好。

### 3. 直接聊

- 第一次：2-3 个 onboarding 问题，然后开干
- 后续会话：skill 会从记忆识别你的上下文，直接进入工作模式
- 直接上传参考图什么都不说 — 默认就是反推提示词

---

## 为什么会有这个 skill

大多数提示词教程是教新手的。这个 skill 是为已经知道自己要什么的人写的 — 他们只需要 Claude 用**正确的术语**、**正确的结构**、面向**正确的平台**把它写出来，不要每次都重新解释基础概念。

它内置了：
- 约 250 条术语库，覆盖光影、镜头、调色、姿态、转场
- 约 80 条坐标库，覆盖摄影师、导演、品牌、艺术流派
- 平台特化规则（Midjourney 参数、Seedance 镜头组合在前的结构、Kling、GPT Image、Nano Banana）
- 设计提示词两阶段策略（详细 → 极简，根据用户反馈切换）
- 多视图 / 多素材 / 多分镜的一致性规则
- 跨会话持久化的记忆层，长期学习你的美学偏好

---

## 仓库结构

```
creative-director-prompt-copilot/
├── skill/
│   ├── en/                # 英文版本
│   │   ├── SKILL.md
│   │   └── references/
│   └── zh-CN/             # 中文版本
│       ├── SKILL.md
│       └── references/
├── docs/                  # 补充文档
├── README.md              # 英文 README
├── README.zh-CN.md        # 中文 README（本文件）
├── INSTALL.md             # 安装指南
├── CHANGELOG.md
└── LICENSE
```

---

## 贡献

欢迎 issue 和 PR。特别欢迎：
- 新的摄影师 / 导演 / 品牌坐标
- 平台更新（新模型、新参数）
- 没覆盖到的题材的术语补充（游戏 CG、运动、婚礼等）
- Bug 反馈 — 输出错误、模型版本漂移

---

## License

[MIT](./LICENSE)

---

## 致谢

由 [Ash He](https://github.com/kevin1753008444) 制作。

借助 Claude 构建。
