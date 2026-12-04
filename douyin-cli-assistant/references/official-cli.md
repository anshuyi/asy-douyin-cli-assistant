# 官方 CLI 命令与授权

核对基线为 Windows 官方版本 1.0.3。安装器同时分发与版本对应的命令参考。文中的命令省略可执行文件前缀，尖括号为待替换值。调用当前版本前检查帮助，实际准入以服务端业务响应为准。[发布公告](https://developer.open-douyin.com/forum/synthesize/post/6b11b48ad8bbe09fad62690b) · [官方安装指南](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md) · [接口使用说明](https://lf3-cdn-tos.draftstatic.com/obj/ies-hotsoon-draft/microapp/86028a46-aa98-44d8-96eb-7b6add11cbe9.html)

## 找到客户端，完成授权

Windows 默认程序在 `%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`。安装时可不改 PATH。在 PowerShell 用 `& $cli` 调用已核实的完整路径。在沙箱中如果环境变量指向隔离目录，以实际安装位置为准。macOS/Linux 默认程序在 `~/.local/bin/douyin-open-cli`。缺失时从上方安装指南获取并校验；勿使用包管理器里的同名项目。配套资料默认位于 `~/.agents/skills/douyin-open-cli/references/`，自定义安装则使用对应目录。

1. 用 `--version` 和 `auth status` 查看版本、登录情况。需要核对投稿账号时用 `user profile` 获取昵称等实际返回值。版本、权限或身份不明确时不执行账号写入。
2. 需要登录时运行 `auth login --begin`。先告知用户官方 CLI 会申请该版全部默认权限，并提供接口使用说明。按配套 `references/auth.md` 向该用户直接展示本次返回的 `data.qr_image_path` 图片，请用户用抖音扫一扫并在手机上确认。已有有效授权时直接继续。不要将二维码传给他人。
3. 用户确认后在同一用户及凭据环境执行 `auth login --complete`；pending 时按 `retry_after_seconds` 等待。授权过期由 CLI 尝试续期，确实需要重新授权时再扫码。未获得账号授权时只做本地预览或分析用户提供的材料。不要读出密钥或 token，不使用不安全的调试输出。

## 只读操作

| 任务 | 命令 | 结果处理 |
| --- | --- | --- |
| 本人作品 | `video list --count 10`，`video get --video-id <作品ID>` | 列表时间为毫秒；用返回的 Cursor 接续，保持下界；区分作品不存在和不可访问。 |
| 作品正文 | `video text --video-id <作品ID>` | 读取实际返回的 high_quality_text；空文本可转用用户原片或字幕。`video parse` 调用同一接口。 |
| 看过的内容 | `history video --count 20` | 按观看行为时间筛选，使用毫秒。 |
| 收藏、喜欢 | `user favorites --count 10`，`user likes --count 10` | 收藏为微秒、喜欢为毫秒。列表与时间数组依官方实际响应对应。取独立游标，游标重复时停止。公告曾列为规划中，本版本有命令，线上结果需账号验证。 |
| 评论、楼中楼 | `comment list --video-id <作品ID> --page-size 20`，`comment reply-list --video-id <作品ID> --comment-id <父评论ID> --page-size 20` | 用返回的游标作为 --page-token；仅在有下一页时继续。作品和评论 ID 全程保留精度。 |

详细字段按任务查配套的 `video/read.md`、`user.md`、`history.md`、`comment.md`。报告前核对返回中的业务状态；HTTP 成功、空数组或请求条数均不能单独证明取得了多少内容。

## 投稿与回复

本地演练一律使用 `--dry-run`。不要在演练中传 `--yes`。稿件、评论里的特殊字符应作为独立参数传递；复杂投稿正文用 UTF-8 无 BOM JSON 文件和 `--data @文件`，多行评论用 `--text-file`，避免拼接 shell 命令。

| 任务 | 调用方式 |
| --- | --- |
| 上传本地成片 | `video upload --file <视频路径>`，保存实际返回的加密 video_id。 |
| 上传本地封面 | `video upload-image --file <图片路径>`，保存实际返回的 image_id。 |
| 带封面投稿 | `video publish --data @<投稿文件>`。JSON 中 video_id 为上一步的媒体 ID，text 为确认后的文案，custom_cover_image_url 必须填返回的 image_id。private_status 中 0 为所有人，1 为自己，2 为好友，按确认选择。 |
| 一级评论 | `comment create --video-id <作品ID> --text-file <正文文件>`。 |
| 回复留言 | `comment reply --video-id <作品ID> --comment-id <父评论ID> --text-file <正文文件>`；回复楼中楼按配套 comment.md 填入准确的 ReplyId 和 ReplyToReplyId。 |

正式执行时仅给已确认的操作加 `--yes`。投稿详细字段查配套 `video/publish.md`。账号消息在 1.0.3 仅拟稿。核实升级版可用能力时查根帮助及对应子命令，不从政策文案推断命令。遇到限流按平台提示停止或等待，拒绝轮换账号、设备或凭据继续请求。AI 标识遵照[抖音内容标识公告](https://trust.douyin.com/article/69831756697378034)。
