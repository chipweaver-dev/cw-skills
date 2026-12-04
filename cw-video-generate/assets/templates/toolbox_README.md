# Toolbox - {{TITLE}} ({{VERSION}})

只放可重复执行的单功能脚本与 JSON spec；复杂流程由 `../run.bat` 组合。

## 约定

- 一脚本一事：抠图、合成、导出、时间轴、混音。
- 参数统一：`--root <task_root>`、`--spec <spec.json>`、`--id <item>`。
- 坐标、字号、文案进 spec JSON；脚本不散落业务常量。
- 幂等；缓存用 `--force` 显式重跑。
- 工程脚本纯 ASCII；中文只进 Markdown/JSON 数据。
- 预览只评审；交付图层必须透明 PNG 或 `_plate.png` 底板。

## 脚本

| 脚本 | 用途 | 输出 |
|---|---|---|
| `make_<seg>_layers.py` | 该段透明图层 | `<seg>/assets/layers/*.png` |
| `compose_<seg>.py` | 预览静帧 | `<seg>/preview/stills/*.png` |
| `make_cutout.py` | 真实图抠图 | 透明 PNG |
| `make_contact_sheet.py` | 拼评审图 | `preview/contact_sheet.png` |
| `make_timeline.py` | 编稿时钟（C5） | 审稿 timeline |
| `make_film_narration.py` | TTS + 时间轴 + 字幕（C5 后） | `timeline.json`、`subtitles.json` |
| `make_music_bed.py` | 音乐铺底 | `music_bed.wav` |
| `mix_film_music.py` | ducking + 终混 | `film_full_scored.mp3` |

## 常用命令

```bat
python make_timeline.py --root ..\..\..        REM C5 静音网页版，不发起 TTS
python make_film_narration.py --root ..\..\..  REM C5 批准后
python make_music_bed.py --root ..\..\.. --force
python mix_film_music.py --root ..\..\..       REM C6
```

## 数据契约

见 `references/pipeline.md` §4：`timeline_source.json`、spec JSON、`elements.json`、`timeline.json`、`subtitles.json`、`reading_text.json`。

## 交付前

```bat
python <skill>\scripts\check_ascii.py <task_root>
python <skill>\scripts\check_film.py --root <task_root> --audio <master.mp3>
python <skill>\scripts\check_secrets.py <task_root>
```
