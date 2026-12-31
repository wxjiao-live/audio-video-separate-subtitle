---
name: audio-video-separate-subtitle
slug: audio-video-separate-subtitle
displayName: 音视频人声分离与字幕处理
version: 1.0.0
agent_created: true
description: 基于 ffmpeg + demucs，完成视频人声/伴奏分离、软硬字幕增删改、流检查与批量处理；不覆盖原文件，输出新文件。
summary: 视频消人声做伴奏，加/提/删/改软硬字幕，ffprobe 流检查与批量处理，全部输出新文件不覆盖原片。
license: MIT
homepage: https://github.com/wxjiao-live/audio-video-separate-subtitle
tags:
  - ffmpeg
  - demucs
  - audio
  - vocal
  - subtitle
  - 视频
  - 伴奏
inputs:
  - input_mp4
  - video
  - srt_file
outputs:
  - "*_no_vocals.mp4"
  - "*_vocals.mp4"
  - "*_softsub.mp4"
  - "*_hardsub.mp4"
  - "*.srt"
  - "*_no_sub.mp4"
tools:
  - ffmpeg
  - ffprobe
  - demucs
guardrails:
  - 不原地覆盖原始文件
  - 默认输出已存在时不覆盖
  - 硬字幕已烧入画面，ffmpeg 无法直接擦除；重新烧录新版字幕不会清除旧硬字幕，可能叠加
  - 仅软字幕轨道支持提取、删除、替换；硬字幕提取需要 OCR，本 Skill 不包含 OCR
  - 不处理 .miora 工程文件
  - 输入文件名建议不带空格和特殊字符；脚本已加引号保护，但 subtitles 滤镜路径含冒号、单引号时仍需额外转义
  - 中文 SRT 需为 UTF-8（可带 BOM）；GBK/UTF-16 会乱码，需先用 iconv 转 UTF-8 或用 -sub_charenc
  - Windows 路径反斜杠在 subtitles 滤镜中会被当作转义符，必须先转正斜杠（见 to_filter_path）
success_criteria:
  - 输出文件存在且非空
  - ffprobe 能识别预期视频/音频/字幕流（媒体视频文件）
  - 原始文件未被修改
---

# Skill: 音视频人声分离与字幕处理

## 1. 前置依赖与检查

执行任何任务前先检查依赖是否可用。

```bash
set -euo pipefail

need() {
  command -v "$1" >/dev/null 2>&1 || {
    echo "缺少依赖：$1，请先安装并加入 PATH" >&2
    exit 1
  }
}

need ffmpeg
need ffprobe
need demucs
```

补充说明：

- **demucs 不在 PATH 时**：若已 `pip install demucs` 但 `command -v demucs` 找不到（常见于 Windows 的 `%APPDATA%\Python\Scripts` 未加入 PATH），改用 `python -m demucs` 探测：
  ```bash
  python -m demucs --version >/dev/null 2>&1 || {
    echo "缺少依赖：demucs（可 pip install demucs，或确认 python 环境）" >&2
    exit 1
  }
  ```
  后续命令中的 `demucs` 相应替换为 `python -m demucs`。
- **首次运行慢**：htdemucs 首次会下载约 300MB 模型到缓存目录，属正常现象，非卡死。
- **Windows 无 CUDA**：默认自动回退 CPU，`-d cpu` 重试分支很少触发，属正常。

约束：

- 硬字幕已烧入画面，ffmpeg 无法直接擦除。重新烧录新版不会去掉旧字幕，可能造成叠加。若必须无旧字幕，只能从无硬字幕源重做，或用裁剪 / 遮挡 / 修复，不能保证效果。
- 仅软字幕轨道支持提取、删除、替换。硬字幕提取需要 OCR，本 Skill 不包含。
- 不原地覆盖原始文件，所有输出生成新文件。
- 输出文件已存在时默认不覆盖，使用 ffmpeg `-n` 配合显式检查。
- `.miora` 工程文件不属于本 Skill 处理范围。
- 输入文件名建议不带空格和特殊字符；脚本仍会加引号，但字幕滤镜路径含冒号、单引号时需额外转义。
- 软字幕 mov_text 适合 MP4/MOV；其他容器建议输出 MKV，字幕编码使用 srt。
- 中文 SRT 建议统一为 UTF-8；来源为 GBK 时可 `iconv -f GBK -t UTF-8 in.srt -o out.srt` 转换。

## 2. 通用函数与错误码约定

以下函数需在同一个 bash 会话中预先定义（source 或拼入同一脚本），再执行第 4 节指令。

```bash
# 判断视频是否存在有效的软字幕流（0=有，1=无）
has_soft_sub() {
  ffprobe -v error -select_streams s -show_entries stream=index -of csv=p=0 "$1" 2>/dev/null \
    | grep -m1 -E '^[0-9]+$' >/dev/null
}

# 判断视频是否存在音频流（0=有，1=无）
has_audio() {
  ffprobe -v error -select_streams a -show_entries stream=index -of csv=p=0 "$1" 2>/dev/null \
    | grep -m1 -E '^[0-9]+$' >/dev/null
}

# 输出存在则返回非 0，阻止覆盖
ensure_output_absent() {
  [ -e "$1" ] && {
    echo "输出已存在，默认不覆盖：$1" >&2
    return 1
  }
}

# 媒体文件校验：视频/音频容器
check_media() {
  local f="$1"
  [ -s "$f" ] || {
    echo "媒体文件为空或不存在：$f" >&2
    return 1
  }
  ffprobe -v error "$f" >/dev/null 2>&1 || {
    echo "媒体文件无法被 ffprobe 识别：$f" >&2
    return 1
  }
}

# 字幕文件校验：非空为硬性条件；格式检测仅提示不阻断（GBK/UTF-16 下 grep 可能失配）
check_srt() {
  local f="$1"
  [ -s "$f" ] || {
    echo "字幕文件为空或不存在：$f" >&2
    return 1
  }
  if ! grep -aq -- '-->' "$f"; then
    echo "提示：未在 $f 中检测到时间轴 '-->'，可能是编码（GBK/UTF-16）或非 SRT 格式，请确认" >&2
  fi
}

# 把路径转为 ffmpeg filter 安全形式：反斜杠 -> 正斜杠
# Windows 原生 ffmpeg 在 subtitles 滤镜中会把 '\' 当转义符，路径被拆坏；
# 盘符冒号在单引号包裹下是安全的，无需处理。
to_filter_path() {
  printf '%s' "$1" | tr '\\' '/'
}
```

错误码约定（统一 return 语义）：

- `0`：成功
- `1`：通用错误（文件不存在 / 为空、依赖缺失、输出已存在、ffmpeg 失败）
- `2`：前提不满足（无软字幕流、无音频流）

## 3. 能力清单

- 人声分离：视频 → 提取音频 → demucs 分离人声 / 伴奏 → 回灌原画面。
- 字幕操作：
  - 添加软字幕：MP4/MOV 使用 `mov_text`；MKV 自动使用 srt
  - 添加硬字幕：烧录到画面，支持自定义样式
  - 提取软字幕到 SRT（显式指定 srt 编码器，不依赖扩展名推断）
  - 删除软字幕轨道（保留视频/音频/附件/数据等其余全部流）
  - 修改字幕：提取 → 人工修改 SRT → 重新压制
- 流检查：ffprobe 查看音轨、字幕流、编码、分辨率、时长等完整信息。
- 批量处理：目录内 MP4/MP4(大写) 批量人声分离（需先加载通用函数 + separate_one）。

## 4. 指令集

### 4.1 单视频人声分离

任务：人声分离 输入：{{input_mp4}} 输出：{{name}}_no_vocals.mp4，{{name}}_vocals.mp4 动作：

1. 校验 ffmpeg/ffprobe/demucs
2. 校验输入存在且含音频流（无声视频提前失败）
3. ffmpeg 提取音频为 wav（保留原始采样率，下混立体声）
4. demucs `--two-stems=vocals -n htdemucs` 分离
5. 默认设备失败时切换 `-d cpu` 重试
6. 原视频画面 copy，分别回灌伴奏、人声音频
7. 输出已存在则跳过，默认不覆盖

Shell 参考：

```bash
separate_one() {
  local input="$1"
  local base tmp="" out_no out_voc

  [ -f "$input" ] || { echo "输入不存在：$input" >&2; return 1; }
  has_audio "$input" || { echo "输入没有音频流，无法人声分离：$input" >&2; return 2; }

  base="${input%.*}"
  out_no="${base}_no_vocals.mp4"
  out_voc="${base}_vocals.mp4"

  ensure_output_absent "$out_no" || return 1
  ensure_output_absent "$out_voc" || return 1

  tmp="$(mktemp -d)"
  trap '[ -n "$tmp" ] && rm -rf "$tmp"' RETURN

  # 保留原始采样率（demucs 内部按 44.1kHz 处理，输出回到输入采样率）；-ac 2 下混立体声
  ffmpeg -n -i "$input" -vn -ac 2 -c:a pcm_s16le "$tmp/audio.wav"

  if ! demucs --two-stems=vocals -n htdemucs -o "$tmp/stems" "$tmp/audio.wav"; then
    echo "默认设备分离失败，切换 CPU 重试" >&2
    rm -rf "$tmp/stems"
    demucs --two-stems=vocals -n htdemucs -d cpu -o "$tmp/stems" "$tmp/audio.wav"
  fi

  # 依赖 htdemucs 输出结构；更换模型时需要同步修改路径
  ffmpeg -n -i "$input" -i "$tmp/stems/htdemucs/audio/no_vocals.wav" \
    -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -shortest \
    -movflags +faststart "$out_no"

  ffmpeg -n -i "$input" -i "$tmp/stems/htdemucs/audio/vocals.wav" \
    -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -shortest \
    -movflags +faststart "$out_voc"

  check_media "$out_no"
  check_media "$out_voc"
}
```

### 4.2 批量人声分离

任务：批量人声分离 范围：当前目录 `*.mp4`（含大写扩展名） 说明：需与 2 节通用函数、4.1 separate_one 在同一个脚本环境中预先定义，再执行循环；跳过 `*_no_vocals.mp4` 和 `*_vocals.mp4` 动作：循环每个 mp4，执行单视频人声分离

Shell 参考：

```bash
for f in *.mp4 *.MP4; do
  [ -e "$f" ] || continue
  case "$f" in
    *_no_vocals.mp4|*_vocals.mp4) continue ;;
  esac
  separate_one "$f" || echo "跳过或失败：$f" >&2
done
```

### 4.3 添加软字幕

任务：添加软字幕 输入视频：{{video}} 字幕文件：{{srt_file}} 输出：{{out_softsub.mp4}} 要求：MP4/MOV 使用 `mov_text`，MKV/WebM 自动使用 srt；SRT 存在；输出不覆盖；GBK 字幕可传第 4 参 `GBK`

Shell 参考：

```bash
add_softsub() {
  local video="$1" srt="$2" out="$3" charset="${4:-}"
  local sub_enc
  local -a charenc_opt=()

  case "${out##*.}" in
    mkv|webm) sub_enc="srt" ;;
    *)        sub_enc="mov_text" ;;
  esac

  [ -n "$charset" ] && charenc_opt=(-sub_charenc "$charset")

  [ -f "$video" ] || { echo "视频不存在：$video" >&2; return 1; }
  [ -f "$srt" ] || { echo "字幕不存在：$srt" >&2; return 1; }
  ensure_output_absent "$out" || return 1

  ffmpeg -n -i "$video" "${charenc_opt[@]}" -i "$srt" \
    -map 0:v:0 -map 0:a? -map 1:s:0 \
    -c:v copy -c:a copy -c:s "$sub_enc" \
    -metadata:s:s:0 language=chi \
    -movflags +faststart "$out"

  check_media "$out"
}
```

注：`-sub_charenc` 是输入选项，作用于其后的 `-i "$srt"`；SRT 已是 UTF-8 时不传第 4 参即可。

### 4.4 添加硬字幕

任务：添加硬字幕 输入视频：{{video}} 字幕文件：{{srt_file}} 输出：{{out_hardsub.mp4}} 样式：黑体、28 号字、白色填充、黑色描边 说明：硬字幕会烧入画面；不会去除原有硬字幕；路径经 to_filter_path 转义，规避 Windows 反斜杠问题

Shell 参考：

```bash
add_hardsub() {
  local video="$1" srt="$2" out="$3"
  local sp
  # 颜色顺序（ASS）：&H + AA(alpha) + BB + GG + RR，00 为不透明
  local style="FontName=SimHei,FontSize=28,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2,Shadow=0"

  [ -f "$video" ] || { echo "视频不存在：$video" >&2; return 1; }
  [ -f "$srt" ] || { echo "字幕不存在：$srt" >&2; return 1; }
  ensure_output_absent "$out" || return 1

  # 反斜杠转正斜杠，否则 filter 解析器会把 \U \s 当转义序列
  sp="$(to_filter_path "$srt")"

  ffmpeg -n -i "$video" \
    -vf "subtitles='${sp}':force_style='${style}'" \
    -map 0:v:0 -map 0:a? \
    -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
    -c:a copy -movflags +faststart "$out"

  check_media "$out"
}
```

字体缺失排查：

```bash
fc-list :lang=zh family | head
```

可将 `FontName=SimHei` 改为 `Noto Sans CJK SC` 等本机可用字体。

乱码处理：subtitles 滤镜按 UTF-8 读取字幕，GBK 字幕需先转码再烧录：

```bash
iconv -f GBK -t UTF-8 old.srt -o utf8.srt
```

若路径含单引号，建议先把字幕改名或复制到无特殊字符路径，再调用本函数。

### 4.5 提取已有软字幕

任务：提取软字幕 输入视频：{{video}} 输出：{{extract.srt}} 要求：先用 ffprobe 判断是否存在软字幕流；显式指定 `-c:s srt`，不依赖扩展名推断

Shell 参考：

```bash
extract_softsub() {
  local video="$1" out="$2"

  [ -f "$video" ] || { echo "视频不存在：$video" >&2; return 1; }

  if ! has_soft_sub "$video"; then
    echo "该视频没有软字幕轨道；若画面有字幕，可能是硬字幕，无法用本命令提取" >&2
    return 2
  fi

  ensure_output_absent "$out" || return 1
  # 仅提取第一条字幕流；多字幕（中英）时可改 -map 0:s 提取全部，或按语言选择
  ffmpeg -n -i "$video" -map 0:s:0 -c:s srt "$out"
  check_srt "$out"
}
```

### 4.6 删除软字幕轨道

任务：移除全部软字幕流 输入视频：{{video}} 输出：{{no_sub.mp4}} 要求：先探测软字幕；无软字幕时提示可能是硬字幕；保留视频/音频/封面/数据等其余流

Shell 参考：

```bash
remove_softsub() {
  local video="$1" out="$2"

  [ -f "$video" ] || { echo "视频不存在：$video" >&2; return 1; }

  if ! has_soft_sub "$video"; then
    echo "没有软字幕轨道可删除；若画面有字幕，可能是硬字幕，ffmpeg 无法擦除" >&2
    return 2
  fi

  ensure_output_absent "$out" || return 1
  # -map 0 取全部流，-map -0:s 仅排除字幕流，避免丢失 attached_pic / data 流
  ffmpeg -n -i "$video" -map 0 -map -0:s -c copy -movflags +faststart "$out"

  check_media "$out"
}
```

### 4.7 检查视频流信息

任务：检查视频流 输入视频：{{video}} 输出：打印音轨、字幕流、编码、分辨率、采样率、时长等信息

Shell 参考：

```bash
inspect_streams() {
  local video="$1"
  [ -f "$video" ] || { echo "视频不存在：$video" >&2; return 1; }
  ffprobe -v error \
    -show_entries stream=index,codec_type,codec_name,width,height,sample_rate,channels:stream_tags=language:stream_disposition=attached_pic \
    -show_entries format=duration,size,bit_rate \
    -of json "$video"
}
```

### 4.8 修改字幕完整流程

任务：修改字幕流程 步骤：

1. ffprobe 检查是否存在软字幕
2. 提取字幕到 `{{name}}.extracted.srt`
3. 告知用户：现在修改 SRT 文本、时间轴
4. 等待用户确认修改完成
5. 重新烧录硬字幕（4.4），或嵌入软字幕（4.3），输出新视频
6. 不覆盖原始视频和原始 SRT

## 5. 判定规则

- 用户提问包含：伴奏、消人声、人声分离、demucs → 人声分离分支。
- 用户提问包含：加字幕、烧字幕、字幕嵌入 → 先询问 / 判断软字幕还是硬字幕，同时索要对应文件路径。
- 用户提问包含：提取字幕、导出字幕 → 先 ffprobe 判断软字幕，再提取。
- 用户提问包含：删掉字幕、去除字幕 → 先探测软字幕：
  - 有软字幕：删除字幕流；
  - 无软字幕：提示可能是硬字幕，ffmpeg 无法擦除画面文字，只能重制。
- 用户说 “修改字幕” → 先提取 SRT，等待用户编辑，再重新压制。
- 用户说 “重烧硬字幕去旧字幕” → 明确告知不能去除旧硬字幕，可能叠加。
- 指令缺少文件路径时，主动提示用户提供视频路径、字幕文件路径。

## 6. 报错处理

- 缺少 ffmpeg/ffprobe/demucs：停止执行并提示安装；demucs 找不到时提示 `python -m demucs` 或安装后加入 PATH。
- demucs 默认设备失败：清理半成品后使用 `-d cpu` 重试；模型下载失败需检查网络和模型缓存。
- ffmpeg 找不到字体：提示修改 FontName，或安装中文字体。
- 无软字幕流时提取字幕：返回码 2，提示 “该视频没有软字幕轨道”。
- 无软字幕流时删除字幕：返回码 2，提示 “没有软字幕可删除；若画面有字幕，可能是硬字幕”。
- 无音频流时人声分离：返回码 2，提示输入没有音频流。
- 输出文件已存在：默认不覆盖，提示用户改名或确认覆盖。
- 字幕路径含特殊字符：硬字幕已用 to_filter_path 处理反斜杠；含单引号仍建议改名或使用 ASS 字幕文件。
- 字幕乱码：GBK/UTF-16 需 iconv 转 UTF-8（硬字幕），或传 `-sub_charenc`（软字幕）。
- 批量处理：跳过 `*_no_vocals.mp4`、`*_vocals.mp4`，避免二次处理。

## 7. 验收标准

- 人声分离：`*_no_vocals.mp4` 和 `*_vocals.mp4` 均存在且非空；ffprobe 显示视频流 + 音频流。
- 软字幕：输出视频文件存在；ffprobe 显示 subtitle 流。
- 硬字幕：输出视频文件存在；视频已重编码，字幕可见。
- 提取字幕：SRT 文件存在且非空。
- 删除字幕：输出视频文件存在；ffprobe 不再包含 subtitle 流，但视频/音频/封面等其余流仍在。
- 原始文件未被修改。

## 8. 示例对话触发

- 帮我把视频消人声做成伴奏视频
- 给视频加上歌词字幕 srt
- 提取这个视频里面的字幕
- 去掉这个视频里面的字幕
- 把这个视频的字幕改成软字幕
