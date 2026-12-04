---
name: cw-video-generate
description: 端到端制作知识讲解类视频（默认横屏 4K 3840x2160，中文旁白 + 字幕 + 低存在感音乐）：选题核实、C1–C6 审批、透明素材、整片 TTS、音频主导时间轴、Vite/React 播放页、录屏、混音与交付。用于制作、继续、返工或评审知识/科普/技术讲解视频，或排查音画不同步、字幕漂移、响度/音乐、素材坐标与画幅安全区问题。不用于纯 NLE 剪辑、无旁白集锦、纯 3D 动画或真人出镜口播。
---

# cw-video-generate：知识讲解视频

## 1. 目标

把「一个知识点 + 一批可溯源素材」做成可发布视频：旁白、画面、字幕、音乐共用一条时钟；事实可回查，素材可授权，工程可重建。

| # | 硬指标 | 判定 |
|---|---|---|
| 1 | 音画同源 | 画面、字幕、音乐只读 `timeline.json`；任意 `?t=` 与同秒音轨一致 |
| 2 | 成片由声音定钟 | C5 前用编稿时钟审画面；最终拍长来自 TTS sentence frame 与静音间隙 |
| 3 | 字幕逐句对齐 | 一条 cue = 一个 sentence frame；不越段，不伸进章节卡 |
| 4 | 事实可溯源 | 每个上屏数字回指 `research/facts.json`；查不到写 N/A 或删除 |
| 5 | 素材可交付 | 真实图有 URL 与许可；示意图自绘；无 AI 伪造历史影像 |
| 6 | 响度与音乐达标 | 旁白 −16 LUFS、TP ≤ −1.5 dBTP；音乐 ducking；无音乐须用户明确同意 |

## 2. 适用 / 不适用

**适用**：技术、器件、架构、原理、历史演进类知识视频；需要中文旁白、字幕、音乐、动态信息图与录屏交付；已有项目继续做、返工、评审或沉淀流程。

**不适用**：纯 NLE 手动剪辑/调色/特效；无旁白素材集锦；真人出镜口播；纯 3D 或游戏引擎过场。

## 3. 核心模型

### 3.1 先审画面，再由声音定钟

用 `make_timeline.py` 的**编稿时钟**出无配音网页版，C5 批准画面、节奏、段边界与版式后，再整片 TTS。最终拍边界落在句间静音，画面结构不再改；配音只替换时钟。

### 3.2 单一事实源，逐层收窄

```text
pre-production.md → timeline_source.json → timeline.json → 播放页
```

- 数字只从 `facts.json` 进脚本；坐标只从 spec JSON 进合成脚本。
- 上游有错回上游改，下游不打补丁；页面禁止第二套时钟与手调偏移。

### 3.3 素材是零件，页面是舞台

真实图、抠图、示意图以透明 PNG 交付；背景、面板、文字、标记、面包屑、关键词、字幕由页面绘制。预览静帧只评审，交付层不含覆盖层。

### 3.4 逐门审批，版本返工

阶段内 C1–C6 逐门停等：默认做完一门即停，用户填 `review.md` 并批准后才进下一门；仅用户明确说「自动审批」才连续执行。返工开新版本目录，已批准版本只读。

## 4. 流程

| 阶段 | 步骤 | 门 | 产物 |
|---|---|---|---|
| P0 立项 | 确认 brief、建目录、审计素材 | — | 任务骨架、风险表 |
| P1 前期 | 1 选题 → 2 大纲 → 3 脚本 → 4 分镜 → 5 视觉 → 6 素材清单 | **Gate 1**（C1–C3） | `pre-production.md`、`research/`、`resource/` |
| P2 制作 | 7 素材生成 → 8 无配音网页版 | C4 | 透明素材包、静音网页版 |
| P3 后期 | 9 配音 → 10 音乐 → 11 混音 → 12 粗剪 → 13 锁画 → 14 调色 → 15 字幕 → 16 母版 → 17 平台版 | **Gate 2**（C5）/**Gate 3**（C6） | 旁白、`timeline.json`、终混、MP4、封面、字幕、元数据 |

**审批门**：

| 门 | 阶段 | 批准内容 | 停等点 |
|---|---|---|---|
| C1 | 前期 | brief & outline：时长、受众、平台、画幅、预算表 | outline 写完 |
| C2 | 前期 | script：事实表核对、字数按实测语速反写 | script 写完；此前 storyboard/style/asset 留空 |
| C3 | 前期 | storyboard / style guide / asset list：型号必须有合规配图 | C3 产物写完 |
| C4 | 制作 | 样张：1 张代表拍静帧 + 10–20 s 短样片 | 通过后才批量做素材 |
| C5 | 后期 | 无配音网页版：画面、段边界、章节卡、转场、版式 | 通过后才发起 TTS（Gate 2） |
| C6 | 后期 | 声画与混音：旁白、时间轴、字幕、音乐、ducking、片尾 | 通过后才出母版 |

`review.md` 由用户填写，agent 只建空白表；agent 的响应记录写入 `review_log.md`。

## 5. 快速开始

```text
0. 确认受众/平台/时长/画幅/风格/凭证；默认横屏 4K 3840x2160 / 30 fps。
1. python <skill>/scripts/new_task.py <task_root> --title "<标题>"
2. C1 → C2 → C3 分轮写 pre-production，每轮停等用户 review.md。
3. 事实逐条进 research；上屏数字、读音层、预算全部对齐。
4. C4 出样张；通过后批量建透明素材包与 elements.json。
5. 用编稿时钟出无配音网页版，C5 批准后才整片 TTS。
6. TTS → 归一化 → 边界 → timeline.json + subtitles.json；页面切真实时钟并核对同步。
7. 音乐 → ducking → 终混；C6 批准后录屏 3840x2160/30 fps。
8. 出 MP4、封面、字幕、publish/metadata.json；跑交付检查表。
```

```bash
python scripts/new_task.py ./my_task --title "My Topic"
python scripts/check_ascii.py ./my_task
python scripts/check_film.py --root ./my_task --audio ./my_task/post-production/audio/film/film_full_scored.mp3
python scripts/check_publish.py --root ./my_task --video ./my_task/post-production/film/master.mp4
node scripts/cdp_capture.mjs --url http://127.0.0.1:5180/ --times 0,26.3,62.2 --out ./my_task/.tmp/shots
```

## 6. 红线

1. **不猜需求**：受众、平台、画幅、时长、风格、音乐、凭证，不清先问。
2. **不编事实**：模型记忆中的数字一律待核实；查不到写 N/A。
3. **不伪造历史**：真实图只来自可溯源图库/厂商/博物馆；示意图自绘。
4. **不泄凭证**：key 只从环境变量/`.env` 读；交付前跑 `check_secrets.py`。
5. **不设第二套时钟**：画面、字幕、音乐只读 `timeline.json`。
6. **不逐拍请求 TTS**：整片一次；超长按叙事单元分段并验证音色一致。
7. **不烘焙覆盖层**：文字、面包屑、关键词、字幕、安全框由页面绘制。
8. **不混淆预览与交付**：contact sheet/review still 只评审；交付层必须透明或无覆盖层。
9. **工程文件纯 ASCII**：`.py/.bat/.sh/.ts/.tsx/.css` 禁中文与全角标点。
10. **不跳过审批门**：C1–C6 未批准不得批量做下游；`review.md` 不代填。
11. **不交付未验证响度**：旁白/终混实测 −16 LUFS、TP ≤ −1.5 dBTP。
12. **不越过画幅安全区**：默认横屏 4K；竖屏另避右栏；禁止横竖直接裁切。
13. **版本号跨阶段对齐**：`pre-production`/`production`/`post-production` 同号。
14. **C5 前不配音**：无配音网页版未批准，不发起整片 TTS。

## 7. 参考索引

| 文件 | 何时读 |
|---|---|
| `references/workflow.md` | 建目录、分轮、过门、返工 |
| `references/authoring.md` | 写 brief/脚本/分镜/视觉/旁白/字幕 |
| `references/pipeline.md` | 写合成/TTS/时间轴/页面/混音脚本，查数据契约 |
| `references/pitfalls.md` | 音画、字幕、素材、混音、页面、编码异常 |
| `references/checklists.md` | Gate 评审与交付前逐项勾选 |
| `scripts/*.py` | 骨架、ASCII、时间轴、凭证、发布校验 |
| `scripts/cdp_capture.mjs` | CDP 定帧截图与量框 |

## 8. 维护约定

- 分层：SKILL.md 放目标、模型、流程、红线；方法进 `references/`；确定性检查进 `scripts/`；模板进 `assets/templates/`。
- 新增环节：先定阶段与门 → `workflow.md` 加步骤 → `checklists.md` 加勾选 → 必要时加脚本/模板。
- 新增踩坑：只收「症状 → 根因 → 修法」可复现条目。
- 脚本升级：CLI 向后兼容，新增参数给默认值，错误信息带文件与字段。
- 改任何文件时更新版本表。

| 版本 | 日期 | 变更 |
|---|---|---|
| 1.0.0 | 2026-10-17 | 初始版本：17 步 / 3 Gate、音频主导时钟、透明素材 + 页面合成、混音与踩坑库 |
| 1.0.1 | 2026-10-23 | 面包屑契约、踩坑扩充、`check_film.py` 校验 crumb |
| 1.0.2 | 2026-10-23 | 发布元数据成为交付物：`publish/metadata.json` + `check_publish.py` |
| 1.0.3 | 2026-10-24 | 版本号跨阶段对齐 |
| 1.1.0 | 2026-12-04 | 默认横屏 4K；C1–C6 重排为时间顺序并逐门停等；C5 无配音网页版先审、后配音；C6 声画与混音；`review.md` 用户填写、`review_log.md` 记录响应 |
| 1.2.0 | 2026-12-04 | 文档浓缩：SKILL 只留目标/模型/流程/红线；references 按「规则 → 契约 → 排错」重组，去冗余示例与重复说明 |
