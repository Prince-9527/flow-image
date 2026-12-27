# flow-image · V202612271

在 [Google Flow](https://flow.google.com/) 生成和编辑图片、视频，逐版审核后采用。适用于单张配图、批量素材、演示文稿配图和多镜头视频。

## 安装与启动

将仓库根目录放到 Codex 的用户技能目录，命名为 flow-image。默认路径为 ~/.codex/skills/flow-image，设置了 CODEX_HOME 时使用其 skills 目录。保留 SKILL.md 和 agents/openai.yaml，然后在 Codex 会话中输入 $flow-image。

首次使用可输入以下内容，在 Codex 内置浏览器中自行登录 Google 账号并完成授权。

    $flow-image 初始化 Google Flow 登录和授权，暂不生成素材。

## 示例

    $flow-image 生成一张 16:9 的新品封面，再用通过审核的封面作参考，生成一段 8 秒的静音展示视频。画面缓慢环绕产品，产品外观和标志保持一致。

    $flow-image 修改这段产品视频。只修复 00:03–00:05 的文字闪烁，保留产品外形、镜头运动、音轨和总时长。

## 模型与审核

每次执行时根据 [Flow 官方模型与功能表](https://support.google.com/flow/answer/16352836?hl=en) 和实时菜单选择当前可用、兼容本次任务的最新模型。发布时核对到图片模型为 Nano Banana 3，视频模型为 Omni Flash 1.2。

Codex 逐张查看图片、从头到尾播放视频并按验收条件检查。每次不通过就基于刚审核的版本交给 Flow 修改，再复查全部要求。只采用和交付通过审核的版本。受模型、账号权限、额度或审核能力限制时保留进度，报告待解决项。

## 使用条件

需要可见的 Codex 内置浏览器、可使用对应 Flow 模型的 Google 账号，以及实际查看图片和播放视频的能力。提示词和选定的参考素材会发给 Google Flow，请使用可提供给该服务的内容。
