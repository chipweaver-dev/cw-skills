# 工程管线与数据契约

## 1. 工具链

| 类别 | 推荐 | 用途 |
|---|---|---|
| 图像 | Python 3.8+、Pillow、numpy、scipy、OpenCV 可选 | 裁切、抠图、合成、预览、音乐合成 |
| 音视频 | FFmpeg 7.x + ffprobe | 解码、拼接、响度、编码、探针 |
| TTS | 豆包 Speech 2.0 或同类 HTTP | 整片旁白 + sentence frame |
| 页面 | Node 20+、Vite 7、React 19、TS 5.8 | 3840×2160 横屏舞台、时钟、录屏 |
| 评审 | Chrome + CDP 9222 | 定帧截图、量框、资源检查 |

约定：Windows 用 Git Bash + `run.bat`，Linux 用 `Makefile`；FFmpeg/venv 绝对路径只进本机配置；Python 3.8 避免 `list[str]`、`X | Y`、`match`；中文路径用 Pillow，不用 `cv2.imread`。

## 2. Toolbox

```text
toolbox/
├── README.md
├── <seg>_spec.json          # 坐标/文案唯一来源
├── timeline_source.json     # 段/拍/旁白/关键词/舞台绑定
├── reading_text.json        # 读音层
├── make_*_layers.py         # 透明图层
├── compose_*.py             # 预览静帧 / --plate 底板
├── make_timeline.py         # 编稿时钟（C5 用）
├── make_film_narration.py   # 整片 TTS + 播出时钟 + 字幕
├── make_music_bed.py
└── mix_film_music.py
```

规则：一脚本一事；读 spec、写固定路径；`--root`/`--spec`/`--id`；幂等；缓存显式 `--force` 才重跑；失败信息带文件与字段；`run.bat` 任一失败 `goto :err`。

## 3. 脚本职责

| 脚本 | 职责 | 关键点 |
|---|---|---|
| `upscale_capture.py` | 截图/录屏放大 | 保持比例，放大后锐化，不拉伸 |
| `make_cutout.py` | 抠图去背 | 透明 PNG，保留原始边缘，记录 URL |
| `compose_still.py` | 合成静帧 | `--plate` 去覆盖层 |
| `compose_video.py` | 录屏裁切/叠加/编码 | 保持帧率，必要时 30 fps |
| `make_*_diagram.py` | 章节主示意 | 3× 超采样，文字分层 |
| `export_*_layers.py` | 示意图导出透明层 | 坐标写回 spec |
| `make_contact_sheet.py` | 多图拼一张 | 固定列数/缩略宽，带文件名 |
| `make_timeline.py` | 编稿时钟 | 只审稿，不播出 |
| `make_film_narration.py` | TTS → 归一化 → 卡片静音 → 拍边界 → timeline/subtitles | 播出时钟唯一来源；C5 后跑 |
| `make_music_bed.py` | 音乐铺底 | 长度精确到采样，片尾终止和弦 |
| `mix_film_music.py` | EQ/ducking/终混 | 输出 `film_full_scored.mp3` |

**顺序**：C5 前只跑 `make_timeline.py`；C5 后跑 `make_film_narration.py`；改旁白/段结构必须重跑后者，不能只跑前者。

## 4. 数据契约

### 4.1 `timeline_source.json`（编稿）

```json
{
  "meta": {
    "title": "标题", "version": "v0.2", "built": "2026-12-04",
    "source": "pre-production/v0.2/pre-production.md",
    "canvas": [3840, 2160], "fps": 30, "safe_x": 192,
    "duration": 330.0, "output": "post-production/timeline.json",
    "crumb_nodes": ["整机", "Channel", "DIMM", "Rank", "Chip", "Bank", "MAT", "Cell"]
  },
  "keywords": {"Channel": {"term": "Channel", "gloss": "一条独立内存通道"}},
  "segments": [{
    "id": "S2a", "title": "从整机到内存条", "pack": "S2a",
    "pack_status": "built", "budget": 36.0,
    "beats": [{
      "id": "s2ab1", "authored": [0.0, 8.0], "vo": "旁白原文。",
      "crumb": 1,
      "keywords": [{"key": "Channel", "at": 2.0}],
      "stage": [{"pack": "S2a", "beat": "b1_laptop", "at": 0.0}]
    }]
  }],
  "gates": [{"id": "G1", "type": "drill", "at": 30.0, "from": "S1", "to": "S2a", "target": "laptop screen", "sfx": "whoosh"}]
}
```

- `authored` 是审稿秒，不是播出秒；`budget` 与 `authored` 可不一致。
- `vo` 是 canonical；读音层不写这里。
- `crumb_nodes` 是精炼关键词，不是章节标题；`crumb` 为 0-based 下标。
- `keywords[].at` / `stage[].at` 相对拍首。

### 4.2 spec JSON

每段一份：画布、安全边距、字号、颜色集中定义；元素有 `id/src/x/y/w/h/z`；写明坐标单位（原图像素/舞台坐标）；文案与样式进 spec，不进脚本；预览与图层共用同一 spec。

### 4.3 `elements.json`

```json
{
  "chapter": "S2c", "canvas": [3840, 2160],
  "notes": "coordinates are stage pixels unless marked",
  "beats": [{
    "id": "b3_divide", "stage": "bank",
    "images": [{"id": "chip", "src": "assets/layers/chip.png", "x": 180, "y": 700, "w": 720, "h": 420, "z": 10}],
    "text": [{"id": "t1", "text": "Bank", "x": 540, "y": 1180, "size": 44, "color": "#E7E9EC", "anchor": "middle"}],
    "vector": [{"id": "mark", "kind": "ring", "x": 300, "y": 760, "w": 120, "h": 120, "color": "#E14A2B"}]
  }]
}
```

- `src` 相对素材包；页面用 `import.meta.glob` 建索引。
- 只放透明 PNG；文字/矢量由页面画；字段类型全段一致。
- 局部坐标在消费端加舞台原点。

### 4.4 `timeline.json`（唯一播出时钟）

```json
{
  "meta": {
    "title": "标题", "version": "v0.2", "source": "pre-production/v0.2/pre-production.md",
    "canvas": [3840, 2160], "fps": 30, "safe_x": 192,
    "duration": 284.75, "end_card": {"t0": 281.35, "t1": 284.75},
    "crumb_nodes": ["..."], "keywords": {"Channel": {"term": "Channel", "gloss": "..."}},
    "clock": {"mode": "audio", "title_lead": 1.6, "track": "film_full_titled.mp3"},
    "counts": {"segments": 8, "beats": 68}, "unbuilt_packs": []
  },
  "segments": [{
    "id": "S1", "title": "从任务管理器开始", "t0": 0.0, "t1": 25.48,
    "card": null, "budget": 25.48, "authored_span": 30.0, "scale": 0.849, "align": "audio",
    "beats": [{
      "id": "s1b1", "segment": "S1", "t0": 0.0, "t1": 6.2, "dur": 6.2,
      "authored": [0.0, 7.0], "vo": "旁白原文。", "crumb": 0,
      "keywords": [{"key": "CPU-Z", "term": "CPU-Z", "gloss": "...", "at": 2.1, "t": 2.1}],
      "stage": [{"pack": "S1", "beat": "S1-03", "at": 0.0, "t": 0.0}]
    }]
  }],
  "gates": [{"id": "G1", "type": "drill", "from": "S1", "to": "S2a", "target": "...", "sfx": "whoosh", "at": 25.48}]
}
```

不变量（`check_film.py`）：

- 段连续 `seg[i].t1 == seg[i+1].t0`（±0.02）。
- 拍在段内、递增、不重叠；`beat.id` 全局唯一。
- `card` 在段内且 `t0 == segment.t0`、`t1 == 首拍.t0`。
- `end_card` 在 `duration` 内，且在最后拍之后。
- `keywords[].t == beat.t0 + at`；`stage[].t` 同理。
- `beat.crumb` 在 `[0, len(crumb_nodes))`，越界 ERROR。
- 末拍 `t1` 可超音轨（片尾卡），但 `end_card.t0` 不早于音轨末。

### 4.5 `subtitles.json`

```json
{"version": 1, "clock": "absolute seconds", "cues": [
  {"segment": "S1", "beat": "s1b1", "t0": 0.42, "t1": 2.10, "text": "字幕原文。"}
]}
```

一 cue = 一个 sentence frame；`text` 用 canonical；排序不重叠；`t1` 不越段；断行交给 CSS，不插换行。

### 4.6 `reading_text.json`

```json
{"version": "1.0", "substitutions": [{
  "id": "p-01", "canonical": "DRAM", "reading": "D ram",
  "expect_occurrences": 3, "issue": "引擎逐字母读大写缩写",
  "why_this_reading": "小写 ram 作英文实词", "note": "上屏仍是 DRAM"
}]}
```

合成前校验出现次数；不符直接退出且不发起请求；字幕反向替换，顺序与正向相反。

## 5. 旁白与时间轴

`make_film_narration.py` 顺序（逐步缓存，显式 `--force-*` 才重跑）：

```text
1. text       校验读音层；写 canonical/reading 文本
2. synth      整片一次 TTS → film_full.mp3 + sentence frames
3. normalize  两遍 EBU R128 → film_full_norm.mp3 + 响度报告
4. cards      段界拼 TITLE_LEAD 静音 → film_full_titled.mp3
5. timing     sentence frame → 拍边界 → timeline.json
6. report     每段 narration.json + subtitles.json
```

- TTS 参数起点：`voice-id zh_female_vv_uranus_bigtts`、24 kHz、mp3、speech-rate 0、loudness-rate 0、neutral、emotion-scale 4、zh-cn。
- 一次请求有长度上限；超长按叙事单元分段，验证音色/语速一致；禁止按拍请求。
- sentence frame 必须带 `words[].startTime/endTime`。
- 代理环境把 TTS 域名加入 `NO_PROXY`。
- 两遍 loudnorm：`I=-16`、`TP=-1.5`、`LRA=11`；第一遍后读 `measured_after.true_peak_dbtp`，超标 `--dynamic` 重跑；只信实测，不信目标值。
- 章节卡静音插在每段首拍前；卡片窗口 `{t0: seg_t0, t1: seg_t0 + TITLE_LEAD}`。

拍边界算法：

```text
beat[0].start = 0
for i > 0:
    gap = span[i].start - span[i-1].end
    if gap < 0.2: beat[i].start = prev.end + gap/2
    else:         beat[i].start = max(prev.end + MIN_GAP, span[i].start - ONSET)
beat[last].end = span[last].end + TAIL
beat[i].end   = beat[i+1].start
```

| 常量 | 值 | 含义 |
|---|---|---|
| ONSET | 0.33 s | 画面提前切换 |
| MIN_GAP | 0.12 s | 切点离上句结尾最小距离 |
| TAIL | 1.2 s | 末拍停留 |
| TITLE_LEAD | 1.6 s | 章节卡静音 |
| END_CARD | 3.4 s | 片尾卡 |
| CHAR_RATE | 4.2 字/s | 预算/统计 |

`gap < 0` 按 0 处理并告警；边界不递增直接退出；段边界 = 该段首拍 `t0`。

关键词/舞台重映射：

```text
new_at = clamp(at / authored_dur * new_dur, 0, new_dur - 0.05)
absolute_t = beat.t0 + new_at
```

同拍多舞台按 `at` 排序取最后一个已到点；关键词取 `t <= now` 的最后一个；页面不写死 `at`。

字幕：

- `t0 = firstWord.start + card_shift`，`t1 = lastWord.end + card_shift`。
- `hold_end = min(t1 + 0.35, next.t0, segment.t1)`。
- 按 `t0` 排序；不越段；卡片期间不渲染。

只改面包屑/关键词/版式/素材时，不重录：

```bash
python make_film_narration.py --root <task_root>   # 不加 --force-synth，复用缓存
python build_scenes.py --root <task_root>
```

重跑后 `duration` 与 cue 数应不变；变了说明文本被动过，先查读音层。

## 6. 播放页

```text
post-production/web/
├── src/App.tsx                 # 时钟、段切换、覆盖层、字幕
├── src/data/film.ts            # timeline 类型 + segmentAt/beatAt/activeKeyword
├── src/data/packs.ts           # elements.json 汇总 + import.meta.glob
├── src/data/subtitles.ts
├── src/data/audioTracks.ts
├── src/lib/usePlayback.ts      # rAF 主时钟、键盘、?t
├── src/lib/useAudioSync.ts     # 单侧 250 ms 校正
├── src/scenes/
└── src/components/
```

- 两阶段时钟：C5 前读编稿时钟、不接旁白；C5 后只读 `timeline.json`。
- rAF 主时钟；Space 播放/暂停，←/→ ±1 s，Home 回段首。
- `?t=SEC` 定帧并暂停；`?autoplay=1` 可能需要一次手势；`?record=1` 隐藏控制条；`?badge=KEY`、`?safe=1` 仅评审。
- 音频单侧校正：`|audio.currentTime - now| > 0.25` 才 seek；只追落后；`now` 超音轨时长暂停音频，不 seek 越界。
- 页面加载后 `decodeAudioData` 校验实际时长；MP3 容器时长可能含 padding。
- 固定舞台（默认 3840×2160，竖屏 1080×1920），CSS transform 等比缩放，不做响应式重排。
- `PackScene` 每拍量可见元素包围盒，平移到内容中心（默认 y≈1050）并夹在 `[300, 1800]`；跳过 SVG/非 HTMLElement/整帧图层；同拍元素一次算偏移，防抖。
- 覆盖层常驻，卡片期间隐藏；章节卡清屏；片尾卡 logo 0.58→1.0 后停住。
- 字幕默认 1830–2020（竖屏 1434–1542），两行，英文高亮。
- Vite `server.fs.allow` 到任务根；别名 `@film/@pack/@brand`；`assetsInlineLimit: 0`；`npm run build` = `tsc --noEmit && vite build`。

## 7. 音乐与终混

方案优先级：本地合成铺底 > 免版权素材（确认商用许可）> 无音乐（须用户同意并记录）。

- 铺底长度 = `timeline.meta.duration`，48 kHz 立体声；和弦随段推进；章节卡前 riser；片尾终止和弦并淡出。
- 所有包络/延迟按采样数计算，避免浮点取整爆音。
- 混音起点：音乐 −29 LUFS；ducking 8 dB（6–10 可调）；attack 40 ms；release 700 ms；旁白/终混 −16 LUFS；TP ≤ −1.5 dBTP；EQ HP 32 Hz、LP 6500 Hz、3 kHz −3 dB。
- 旁白 20 ms RMS / 10 ms hop 包络，阈值 −48…−30 dBFS；平滑后乘音乐再与旁白相加。
- 终混两遍归一化；真峰超标先修动态，不硬限幅。
- 分轨保留：`film_full.mp3`、`film_full_norm.mp3`、`film_full_titled.mp3`、`music_bed.wav`、`film_full_scored.mp3`。

## 8. 验证

```bash
python <skill>/scripts/check_film.py --root <task_root> --audio <master.mp3>
ffmpeg -hide_banner -nostats -i <master.mp3> \
  -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -
node <skill>/scripts/cdp_capture.mjs --url <url> --times 0,25.48,26.3 --out .tmp/shots --selectors ".stage,.sub-band,.crumb"
```

- `check_film.py`：段/拍连续、卡片窗口、cue 越段、crumb 越界、音频与 `meta.duration` 偏差；`--strict` 警告当错误。
- 响度看 stderr JSON 的 `input_i/input_tp/input_lra`，不看编码器标签；MP3 达标后再测交付 MP4。
- MP3/ffprobe 容器时长与浏览器解码差几十毫秒；以 `decodeAudioData` 为准。
- CDP：`Emulation.setDeviceMetricsOverride` 固定目标舞台；每点 `?t=SEC&record=1` 导航，等字体/图片就绪后截图；同时输出 `captures.json` 量框。
- 页面自检：`npm run build` 通过；`?t=` 两次一致；段边界前后 0.2 s 音画同点；卡片无字幕/覆盖层；片尾不循环；`?record=1` 无控制条。

## 9. 交付编码

```bash
ffmpeg -y -i recording.mkv \
  -vf "scale=3840:2160:flags=lanczos,fps=30" \
  -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 17 -maxrate 60M -bufsize 120M \
  -c:a aac -b:a 256k -ar 48000 \
  -movflags +faststart master.mp4
```

- 默认横屏 4K 3840×2160 / 30 fps；4K 约 45–60 Mbps；1080p 竖屏 10–12 Mbps。
- 录屏源分辨率必须等于目标；缩放只兜底。
- 检查首帧、尾帧、黑帧、静音、章节卡、片尾卡。
- 封面：横屏 3840×2160 或竖屏 1080×1920；主体中部，缩略图可读。

### 9.1 发布元数据

`post-production/publish/metadata.json` 是标题、简介、标签、章节、封面的唯一来源。

| 字段 | 来源 |
|---|---|
| `title` / `title_alternatives` | brief / 片名卡 / 编辑 |
| `short_description` / `long_description` | 正文摘要 + 事实表 |
| `hashtags` / `tags` | 选题关键词 |
| `cover` | `covers/` |
| `media` | `timeline.json` / ffprobe |
| `chapters` | `timeline.json` 各段 `t0` |
| `credits` | research / resource |

- 时长与章节起点派生，不手抄；返工后重算。
- 简介数字回指事实表；口径边界写长简介。
- 校验 `check_publish.py --root <task_root>`，可加 `--video`。

## 10. 凭证

- key 只从环境变量/项目 `.env` 读，如 `DOUBAO_SPEECH_API_KEY`；值不入仓。
- 共享客户端加载 `.env`；业务脚本不打印 key；异常只打印状态与错误码。
- `run.bat`、timeline、subtitles、review、截图中不得出现 key。
- 交付前跑 `check_secrets.py` 与 `check_ascii.py`。
- 水印/隐私按授权处理，不默认「裁掉就行」。
