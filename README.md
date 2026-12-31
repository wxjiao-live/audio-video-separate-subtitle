# audio-video-separate-subtitle

基于 `ffmpeg` + `demucs` 的音视频处理 Skill：视频人声/伴奏分离、软硬字幕增删改、流检查与批量处理。所有操作只输出新文件，不覆盖原文件。

## 功能

| 能力 | 说明 | 产出 |
| --- | --- | --- |
| 人声分离 | 提取音频 → demucs（htdemucs）分离 → 回灌原画面 | `*_no_vocals.mp4` / `*_vocals.mp4` |
| 批量人声分离 | 当前目录 `*.mp4` / `*.MP4` 逐个处理，自动跳过已分离产物 | 同上 |
| 添加软字幕 | MP4/MOV 用 `mov_text`，MKV/WebM 用 `srt` | `*_softsub.mp4` |
| 添加硬字幕 | 烧录进画面，默认黑体 28 号、白字黑描边 | `*_hardsub.mp4` |
| 提取软字幕 | 从字幕流导出 SRT | `*.srt` |
| 删除软字幕 | 仅移除字幕流，保留视频/音频/封面/数据等其余流 | `*_no_sub.mp4` |
| 检查流信息 | ffprobe 输出音轨、字幕流、编码、分辨率、时长 | 终端 JSON |
| 修改字幕 | 提取 SRT → 人工编辑 → 重新压制（软/硬均可） | 新视频 |

## 依赖

- `ffmpeg`、`ffprobe`（需在 PATH 中，硬字幕需要带 libx264 与 libass）
- `demucs`（`pip install demucs`；若不在 PATH，可改用 `python -m demucs`）

首次运行 demucs 会下载约 300MB 的 htdemucs 模型；Windows 无 CUDA 时会自动回退 CPU。

## 安装

WorkBuddy 用户：把本仓库克隆到 skills 目录即可。

```bash
git clone https://github.com/wxjiao-live/audio-video-separate-subtitle.git \
  ~/.workbuddy/skills/audio-video-separate-subtitle
```

## 使用

直接用自然语言描述需求即可触发，例如：

- 帮我把视频消人声做成伴奏视频
- 给视频加上歌词字幕 srt
- 提取这个视频里面的字幕
- 去掉这个视频里面的字幕
- 把这个视频的字幕改成软字幕

详细指令、Shell 函数与错误码约定见 [SKILL.md](./SKILL.md)。

## 注意事项

- **硬字幕无法去除**：已烧入画面的字幕 ffmpeg 不能擦除；重新烧录新版字幕可能造成叠加，只能从无硬字幕源重做。
- **软字幕才有轨道**：提取/删除只对字幕流有效；硬字幕提取需要 OCR，本 Skill 不包含。
- **中文编码**：SRT 建议 UTF-8；GBK 可用 `iconv -f GBK -t UTF-8 in.srt -o out.srt` 转码，或在嵌入软字幕时传入 `GBK` 参数。
- **输出不覆盖**：目标文件已存在时默认跳过，需改名或自行清理后重试。
- **路径**：Windows 下硬字幕路径已自动把反斜杠转正斜杠；含单引号的路径建议先改名。

## 许可证

[MIT](./LICENSE)
