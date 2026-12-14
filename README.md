# flow-image

让 Codex 在 [Google Flow](https://flow.google.com/) 中优先使用 **Nano Banana 3** 生图，逐张检查结果，并在上一版图片上修正问题。适用于单张图片、批量配图和演示文稿等需要多张图片的任务。

## 安装

将本仓库下载并解压为 `flow-image` 目录，放入 Codex 的用户技能目录。默认路径为 `~/.codex/skills/flow-image`。如果已设置 `CODEX_HOME`，则使用 `$CODEX_HOME/skills/flow-image`。确认 `SKILL.md` 直接位于 `flow-image` 下，并保留 `agents/openai.yaml`。

打开新的 Codex 会话，输入 `$flow-image` 选择技能。

## 首次使用

```text
$flow-image 初始化 Google Flow 登录和授权，暂不生成图片。
```

在 Codex 内置浏览器中自行登录 Google 账号并完成授权，随后回到会话告诉 Codex 已完成。不要在对话中发送密码或验证码。

## 示例

```text
$flow-image 给产品册生成一张 16:9 封面和两张内页配图。
三张图保持相同的深蓝色背景和产品视角，封面只写“新品图册”，内页不要文字。
```

每张图独立计算检查次数。初稿算第一次，合格就停止。若有偏差，Codex 会根据实际问题写修改提示词，以刚检查的图片为底图，最多再修改两次。第三次检查后仍未达标时，选出最符合要求的已有版本，并说明剩余问题。

## 使用条件

需要支持可见内置浏览器和图片查看的 Codex 环境，以及可使用对应模型的 Google Flow 账号。提示词和选定的参考图会发送到 Google Flow，请仅使用可以提供给该服务的素材。模型可用性和额度以账号界面及 [Google Flow 官方说明](https://support.google.com/flow/answer/16729550?hl=en) 为准。

本仓库提供 Codex 技能指令和界面配置，不包含账号凭据。已完成技能格式校验和离线流程演练，尚未完成真实账号的端到端生图测试。
