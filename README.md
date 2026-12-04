# 抖音 CLI 创作助手

安十一制作的 Codex Skill，通过抖音开放平台的官方 CLI 操作你自己授权的账号。你可以让它总结视频、找回收藏、分析观众的问题，或在确认后提交作品和回复。

## 复制给 AI，一句话安装

复制下面这句话，发给你电脑上的 Codex。

```text
请帮我安装这个抖音 CLI 创作助手：https://github.com/anshuyi/asy-douyin-cli-assistant ，按仓库说明安装 Skill 和抖音官方 CLI，完成后把官方登录二维码展示给我，等我用自己的抖音 App 扫码并确认授权后，再帮我核对登录是否成功。
```

## 手动安装

1. 根据[抖音开放平台安装指南](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md)安装官方客户端 `douyin-open-cli`。
2. 在 [Releases 下载 Skill 安装包](https://github.com/anshuyi/asy-douyin-cli-assistant/releases/latest)，解压后将整个 `douyin-cli-assistant` 文件夹放入 Codex 的 skills 目录。Windows 默认位置为 `%USERPROFILE%\.codex\skills\`，macOS 和 Linux 默认为 `~/.codex/skills/`。也可以直接复制本仓库的同名文件夹。
3. 新开一个 Codex 聊天，输入「用抖音 CLI 创作助手，总结我最近发布的三条视频」。首次使用账号数据时，用自己的抖音 App 扫描官方二维码，在手机上核对权限并确认。官方客户端会申请该版本的默认权限。[抖音 CLI 开放接口使用说明](https://lf3-cdn-tos.draftstatic.com/obj/ies-hotsoon-draft/microapp/86028a46-aa98-44d8-96eb-7b6add11cbe9.html)

## 可以直接这样问

| 想做什么 | 试试这句 |
| --- | --- |
| 复盘作品 | “总结我最近三个视频，每条提炼一个观众能学会的做法，附上原视频。” |
| 找回和整理内容 | “我收藏过一条用 AI 剪口播的视频，帮我找找。” |
| 分析评论 | “这期教程里大家最容易卡在哪一步？用观众原话举例。” |
| 投稿和回复 | “用这条成片和封面准备投稿，先给我看文案和可见范围。” |

## 版本与验证

Windows 与官方 CLI 1.0.3 已实测扫码登录、读取本人作品和收藏、获取作品文本。作品总结会注明依据；平台只提供标题或简介时，也会说明。投稿、自定义封面和评论写入已做本地预览。真实投稿前会核对账号和内容并确认，作品能否公开以平台审核结果为准。该版本普通账号私信支持拟稿，发送需在抖音内完成。此 Skill 的范围不含 AI 分身。

查看 [Skill 源码](douyin-cli-assistant/SKILL.md)和[命令参考](douyin-cli-assistant/references/official-cli.md)。本仓库的 Skill 按 [MIT 许可证](LICENSE)开放使用；抖音官方客户端通过其官方渠道单独安装和授权。
