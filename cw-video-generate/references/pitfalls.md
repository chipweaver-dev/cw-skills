# 踩坑库：症状 → 根因 → 修法

先定位大类，再逐条核对。数值是起点，改参数后重新实测。

## 0. 分诊

| 症状 | 先查 |
|---|---|
| 画面比声音早/晚 | `timeline.json` 是否由 `make_film_narration.py` 生成；页面有无第二套时钟 |
| 字幕整体漂移 | 是否按字符位对齐；是否用 sentence frame；读音层是否改变字符数 |
| 字幕个别句晚 | 该拍是否以数字/拉丁词开头；frame 起点 vs 音频 RMS 起点 |
| 面包屑是章节标题/无高亮 | `crumb_nodes` 是否从标题批量填；页面是否读 `beat.crumb` |
| 元素偏移/出屏/抖动 | 原图像素 vs 舞台坐标；包围盒是否算进 SVG/整帧图层/NaN |
| 旁白被音乐盖住 | 音乐 LUFS、ducking 深度、release、是否按旁白包络 |
| 终混响度不对 | 看 `measured_after`；是否两遍归一化；真峰是否超标 |
| 片尾音乐断 | 和弦循环是否提前停；尾和弦是否提前 release |
| 页面无声/白屏/素材 404 | 自动播放手势；静态服务器文档根；端口是否别的项目 |
| 改了数据成片仍旧 | 是否有旧渲染任务在跑 |
| 简介时长/章节对不上 | 是否从 `timeline.json` 派生 |
| 时长差几十毫秒 | MP3 padding；ffprobe 容器时长 vs 浏览器解码 |

## 1. TTS 与旁白

| 症状 | 根因 | 修法 |
|---|---|---|
| 后面音色/语速漂移 | 逐拍/逐段独立请求 | 整片一次；超长按叙事单元分段并听测拼接；禁止按拍 |
| 每段都短一截 | 沿用旧语速假设 | 20–30 s 样本实测；预算 4.2 字/秒，留 5–8% 停顿 |
| 读音层静默失效 | 只替换，不校验次数 | 每条 `expect_occurrences`；合成前校验，不符直接退出 |
| 含替读词的句子字幕偏移 | 按字符位映射，替读改变字符数 | 按 sentence frame 对齐；反向还原 canonical |
| 数字/拉丁词开头字幕偏晚 | frame 起点偏保守 | 与 RMS 起点抽样对比；只单侧推迟，修正量小且可复现 |
| TTS 报 `check_hostname` | 系统代理为 https | TTS 域名加入 `NO_PROXY` 走直连 |
| 无 sentence/word 时间 | 接口/参数不对 | 换带 `words[].startTime/endTime` 的接口；不用估算硬切 |
| MP3 容器/解码时长差 | 编码器 padding | 页面以 `decodeAudioData` 为准；ffprobe 只看容器；容差 0.05–0.1 s |

## 2. 时间轴与字幕

| 症状 | 根因 | 修法 |
|---|---|---|
| 页面 330 s，音轨 280 s | 只跑 `make_timeline.py` | 改 `timeline_source.json` 后重跑 `make_film_narration.py` |
| 章节卡盖住人声 | 静音拼接落在语音里 | 卡片插在段首首拍实际起点前；`card.t0==seg.t0`、`card.t1==首拍.t0` |
| 片尾卡还有旁白 | 片尾卡从末句 `end` 开始 | `end_card.t0 = 末拍.t1`；音轨在卡前结束 |
| 字幕伸进章节卡 | hold 只夹下一 cue | `hold_end = min(t1+0.35, next.t0, seg.t1)`；卡片不渲染字幕 |
| 字幕 cue 重叠 | frame 结束晚于下一句 | 按 `t0` 排序，`t1 = min(t1, next.t0)` |
| 段边界不在首拍 | 用预算或末拍当边界 | `seg.t0 = first_beat.t0 - card_lead`；转场用 `seg.t0 + card_lead` |
| 切点落在字中间 | 固定预算切；gap 重叠当正 | `gap<0.2` 取中点；否则 `max(prev_end+MIN_GAP, next_start-ONSET)`；边界递增 |
| frame 分组失败 | 引擎改写文本 | 精确字符位置优先，失败按字符质量比例分配；记录映射方式 |
| 上屏出现替读文本 | 未反向替换 | 生成 cue 前 `reverse_reading`，只用 canonical |
| 旁白数字与画面不一致 | 三处各自维护 | 只从 `facts.json` 引用；改数字先改表 |
| 多次重算后漂 1–2 帧 | 每步四舍五入累积 | 内部浮点，写 JSON 时 `round(x,3)`；比较用 0.02 s 容差 |
| 面包屑没关键词/无高亮 | `crumb_nodes` 从标题批量填 | 单独维护短词表；0-based；`assert 0<=crumb<len`；页面点亮当前节 |

## 3. 素材与坐标

| 症状 | 根因 | 修法 |
|---|---|---|
| 中文路径 `imread` 返回 None | OpenCV Windows 非 ASCII 支持差 | 统一 Pillow；或 `np.fromfile` + `cv2.imdecode` |
| 抠图白边/灰边 | alpha 边缘保留浅背景 | 边缘 erode 1–2 px；深底合成检查；不靠变暗掩盖 |
| 暗图提亮噪点爆炸 | gain 放大噪声 | 用 gamma 1.2–1.6；先轻降噪；黑位少抬 |
| 裁切切掉型号丝印 | 固定比例中心裁 | 按内容包围盒裁，留 3–5% 边距；目标尺寸下检查可读 |
| 居中计算 NaN/整拍消失 | SVG 无 `offsetTop`，`Math.min` 吃 NaN | `instanceof HTMLElement` 再量；跳过 SVG；数值先 `Number.isFinite` |
| 包围盒永远全屏 | 整帧背景撑满 | 跳过宽/高接近画布的图层；底板固定偏移 |
| 分步出现时抖动 | 每帧重测可见集合 | 整拍一次测量所有元素（含未出现）；共享偏移 |
| 标签整体偏移 | 局部坐标未加舞台原点 | `elements.json` 写明坐标空间；消费端加原点 |
| `labels.map is not a function` | 同字段类型不一致 | 统一 schema；页面防御 `Array.isArray`；生成端类型校验 |
| 预览与页面不一致 | 两套字号/坐标 | 共用 spec/`elements.json`；以页面为准修素材 |
| 矢量边缘毛糙 | 按目标尺寸直接画 | 3× 绘制再 LANCZOS 缩小；或页面渲染 SVG |
| 交付机换行/溢出 | 系统字体度量不同 | 自托管 WOFF2；`font-display: swap`；目标机实测 |
| 真实图是 AI 伪造 | 为省事补位 | 只用可溯源图库/厂商/博物馆；示意图自绘；找不到换条目 |
| 水印/隐私未确认 | 默认裁掉就行 | 先确认授权与作者要求；个人信息打码/删除 |

## 4. 播放页与浏览器

| 症状 | 根因 | 修法 |
|---|---|---|
| `?autoplay=1` 无声 | 自动播放需手势 | 录屏前点一次页面或按 Space；或加「点击开始」遮罩 |
| 音频反复顿/金属声 | 双向校正、阈值太小 | 单侧校正，漂移 >0.25 s 才 seek；只追落后；seek 后留 100–200 ms |
| 片尾 seek 越界 | `now` 超音轨仍写 `currentTime` | 超时长暂停音频，不再同步 |
| Vite 素材 404/403 | glob 根错；素材在 Vite 根外 | `fs.allow` 到任务根；别名指向版本目录；打印 glob key |
| `?t=` 两次不同 | 字体/图片未就绪；CSS 动画自由跑 | 暂停主时钟；等 `fonts.ready` + 图片 `decode`；动画由 `t` 计算 |
| 录屏黑边/比例错 | 视口比例不符；`object-fit: cover` | 窗口=舞台尺寸；等比缩放留边由背景填充；不裁切 |
| 后台标签页停住 | rAF 节流 | 录制时前台全屏，不最小化，关省电 |
| 段切换白屏/闪烁 | 舞台重挂载；每拍新建 DOM | 舞台常驻，只换图层；260 ms crossfade；覆盖层独立 |
| `npm run build` 报 TS 错 | dev 不做完整类型检查 | 交付前必跑 build；不绕过类型错误 |
| 改了没生效 | 浏览器/Vite 缓存 | 硬刷新；删 `node_modules/.vite`；资源加版本查询 |
| 端口上是别的项目 | dev server 复用端口 | 每任务独立端口；`netstat -ano` 查 PID；curl 本任务独有文件验内容 |
| 静态服务器白屏 | 文档根不是任务根 | `http.server --directory <task_root>`；逐项 curl 页面/脚本/数据/音频 |

## 5. 音乐与混音

| 症状 | 根因 | 修法 |
|---|---|---|
| 素材站 403/无 key | 无授权渠道 | 不反复试；本地合成铺底；或先确认 key 与许可 |
| 片尾前音乐静音 | 循环停止早于片尾卡 | 循环到片尾前；终止和弦保持到结束；最后 2 s 淡出 |
| 终止和弦刺耳 | 循环停在冲突和弦 | 片尾前强制终止/属和弦，再进终止和弦 |
| 和弦交界 click/空隙 | 浮点秒反算缓冲长度 | DSP 全用采样数，共用同一 `n_len` |
| `--duck-db` 不生效 | 参数没传进包络 | 显式传 `depth_db`；用测试信号验证增益曲线 |
| 终混「目标对、实测不对」 | 引用目标值；单遍归一化 | 读 `measured_after`；两遍 loudnorm；真峰 `--dynamic` |
| 音乐抽气式起伏 | attack/release 太短；阈值太窄 | 40 ms/700 ms；阈值 −48…−30 dBFS；必要时降 duck 深度 |
| 段间音量跳 | 每段单独 loudnorm | 整片旁白只归一化一次；分段只剪辑 |
| 没音乐也没问 | 默认省略 | 每个视频必须有方案；无音乐须用户明确同意 |
| MP3 达标 MP4 偏 | AAC 封装改变响度/真峰 | 再测交付 MP4；±0.5 LU 可接受，超出回混音 |

## 6. 环境

| 症状 | 根因 | 修法 |
|---|---|---|
| `ffmpeg not found` | 子进程 PATH 不同 | `shutil.which` → 已知目录/`FFMPEG_DIR`；绝对路径不进交付 JSON |
| Python 3.8 语法错 | 用了 3.10+ 语法 | `from __future__ import annotations`；用 `typing.List/Dict`；避免 `match` 与 `X` 竖线 `Y` 语法 |
| 子进程中文乱码 | Windows 默认代码页 | `encoding="utf-8", errors="replace"`；`pathlib`；必要时 `PYTHONUTF8=1` |
| Bash/cmd 语法混用 | 两 shell 语法不同 | Windows 用 `.bat`，Linux 用 Makefile；不互抄命令 |
| 中文路径工具失败 | 工具非 ASCII 支持不一 | 改路径；不能改用 PIL/pathlib；子进程传 `str(path)` |
| skill 脚本相对路径错 | 按离 `.claude` 层级估算 | 先绝对路径跑通；文档写 `<skill>/scripts/...` |
| 脚本 print 中文报错 | 控制台非 UTF-8；违反 ASCII 红线 | 工程脚本只 print ASCII；中文只进 `.md` |

## 7. 流程与评审

| 症状 | 根因 | 修法 |
|---|---|---|
| Brief 没定死就开工 | 缺字段或先做再说 | 开工前确认八项；模糊项先问 |
| 素材 ID 漂移 | 脚本/spec/清单各自命名 | 一份总表；ID 全局唯一；脚本只引 ID；缺 ID 失败 |
| 删段后编号全错 | 只改脚本未重排 | 删段后重排 ID、重算预算、重绑面包屑/舞台/关键词 |
| 未过门就跑全流程 | 想一次跑完 | C1–C6 逐门停等；C2 前不写分镜；C5 前不 TTS；C6 前不出母版 |
| 版本混用 | 版本号按阶段各编 | 三阶段同号；后段可缺 v0.1；路径显式 `--root`/版本 |
| `.tmp` 混入交付 | 临时文件没边界 | `.tmp` 不交付；正式产物只进 production/post-production |
| 评审意见太虚 | 没指时间点/元素/标准 | 带 `?t=`、截图、期望值；分阻塞/非阻塞 |
| 已裁定问题反复讨论 | 无决策记录 | `decision_log` 记 `id/date/decision/reason/scope`；引用 ID |
| 预算和不等于总时长 | 手写预算没回写 | 脚本校验 `sum==total`；改段预算重算；余量计入总数 |
| 字数超了加速旁白 | 用 `speech-rate` 硬压 | 删内容/拆段/延长时长；旁白速率保持 0 |
| 型号没配图 | 素材清单没硬约束 | research/script 阶段确认合规图；找不到换型号/删拍 |
| 参考资料塞满 | 全上屏 | 竖屏 3–5 条核心；其余放描述区/research |
| 画幅切换直接裁 | 16:9 与 9:16 当同一构图 | 重新排版；`?safe=1` 检查 |
| 按猜的字段读写报 KeyError | 没先看生成端与契约 | 先读生成端代码与 `pipeline.md` §4；打印结构再写 |
| 先配音后审画面 | 没先审无配音网页版 | C5 先审静音网页版；批准后再 TTS；只复核同步不改构图 |
| agent 代填 `review.md` | 把评审表当自检表 | 用户填写；agent 建空白表后停；响应写 `review_log.md` |
| 首尾黑帧/静音 | 录屏起止未对齐 | 从 `t=0` 开始，等页面稳定；尾部多录 1 s 再裁；抽帧检查 |
| 平台压缩后字幕糊 | 码率低/字细/对比低 | 4K 45–60 Mbps；4K 字幕 ≥48 px；避免细体；深底浅字 |
| 封面缩略图不可读 | 字小、信息多、主体偏 | 一个主体 + 一行短标题；横屏 320 px / 竖屏 200 px 下检查 |
| SRT 乱码/一行到底 | 非 UTF-8；换行错 | UTF-8；按平台 CRLF/LF；每条 ≤2 行；播放器导入验证 |
| 编码不兼容 | profile/pix_fmt/CRF 错 | H.264 High、yuv420p、AAC 48 kHz、`+faststart`；先传小样 |
| 交付了旧画面 | 旧渲染任务最后写回 | 改数据前停渲染；同时只允许一个任务；出片抽帧核对 |
| 发布文案与成片不符 | 平台后台手写，多处副本 | `publish/metadata.json` 唯一来源；时长/章节派生；`check_publish.py` |
