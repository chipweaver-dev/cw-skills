# Post-production - {{TITLE}} ({{VERSION}})

本目录是**播出时钟与成片渲染**，不是剪辑工程。

## 文件

| 文件 | 说明 |
|---|---|
| `timeline.json` | 唯一播出时钟，`make_film_narration.py` 生成 |
| `timeline.lock.json` | 锁画快照 |
| `subtitles.json` | sentence-frame 级字幕 |
| `audio/film/` | TTS、归一化旁白、标题静音、音乐、终混 |
| `web/` | Vite + React + TS 播放页 |
| `publish/metadata.json` | 发布元数据唯一来源 |

## 播放页

```bat
cd web
npm install
npm run dev
```

打开 `http://127.0.0.1:5180/`。默认 3840x2160（横屏 4K）、30 fps；录屏用 `?record=1`。

配音前先用编稿时钟出**无配音网页版**（C5），批准后再跑 TTS 并切到真实 `timeline.json`。

## 评审参数

| 参数 | 作用 |
|---|---|
| `?record=1` | 隐藏控制条与时间码 |
| `?autoplay=1` | 自动播放（可能需一次手势） |
| `?t=SEC` | 冻结在指定秒 |
| `?badge=KEY` | 强制显示关键词徽标 |
| `?safe=1` | 显示安全区参考框 |

键盘：Space 播放/暂停，←/→ ±1 s，Home 回段首。

## 生成顺序

```text
make_timeline.py        -> 编稿时钟（C5 静音网页版，不发起 TTS）
make_film_narration.py  -> timeline.json + subtitles.json + 旁白（C5 批准后）
make_music_bed.py       -> music_bed.wav
mix_film_music.py       -> film_full_scored.mp3（C6 审批）
```

C5 前只跑 `make_timeline.py`；之后改文稿必须重跑 `make_film_narration.py`。

## 交付前

- `npm run build` 通过
- `check_film.py --root .. --audio audio/film/film_full_scored.mp3`
- 全片过一遍：段边界、章节卡、片尾卡、字幕、安全区、响度
- 录屏 → H.264/AAC MP4 → 封面 → 字幕 → 元数据
