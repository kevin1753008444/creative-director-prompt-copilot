# Installation Guide / 安装指南

## English

### Prerequisites
- A Claude account with skill upload enabled (Claude.ai web or desktop app)

### Steps

1. **Download the `.skill` file** matching your language preference from the Releases page:
   - `creative-director-prompt-copilot-en.skill` — English-internal version
   - `creative-director-prompt-copilot-zh.skill` — Chinese-internal version

2. **Open Claude** and go to Settings → Capabilities → Skills.

3. **Click "Upload skill"** and select the downloaded `.skill` file.

4. **Enable the skill** for the project / conversation context where you want it active.

5. **Start a new conversation.** The skill auto-triggers on relevant requests (image uploads, mentions of Midjourney / Seedance / etc., prompt-writing requests).

### Verifying it works
- Upload any reference image with no instructions. The skill should drop straight into a structured prompt instead of "let me analyze this image first".
- Or just say "帮我写一个 Seedance 提示词" / "help me write a Midjourney prompt".

### Troubleshooting
- **Skill not triggering?** Check that it's enabled in your current project/conversation, and start a fresh conversation (skills don't retroactively apply to ongoing conversations).
- **Onboarding asks every time?** Make sure memory is enabled on your Claude account — the skill saves preferences to userMemories.
- **Output language wrong?** The skill detects from your last message: English in → English out; Chinese in → bilingual.

---

## 中文

### 前置条件
- Claude 账号支持 skill 上传（Claude.ai 网页或桌面 App）

### 步骤

1. **下载 `.skill` 文件**，从 Releases 页面选择你偏好的语言版本：
   - `creative-director-prompt-copilot-en.skill` — 英文内部指令版
   - `creative-director-prompt-copilot-zh.skill` — 中文内部指令版

2. **打开 Claude**，进入 Settings → Capabilities → Skills。

3. **点击 "Upload skill"**，选择下载的 `.skill` 文件。

4. **启用 skill**：在你需要使用的 project 或对话上下文里启用它。

5. **新建对话**。skill 会在相关请求出现时自动触发（上传图片、提到 Midjourney / Seedance 等、提示词写作请求）。

### 验证是否生效
- 上传任意一张参考图，什么也不说。skill 应该直接进入结构化提示词输出，而不是"让我先分析这张图"。
- 或者直接说"帮我写一个 Seedance 提示词" / "help me write a Midjourney prompt"。

### 常见问题
- **Skill 不触发？** 检查它是否在当前 project / 对话中启用了，并新建一个对话（skill 不会回溯到已经进行中的对话）。
- **每次都问 Onboarding？** 确保你的 Claude 账号启用了 memory — skill 会把偏好保存到 userMemories 里。
- **输出语言不对？** skill 根据你最近一条消息判断：英文提问 → 英文输出；中文提问 → 中英对照。
