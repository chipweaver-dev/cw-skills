# {{TITLE}} - Pre-production

- 版本：{{VERSION}}
- 日期：{{DATE}}
- 状态：draft
- 播出时钟：由 `production/{{VERSION}}/toolbox/make_film_narration.py` 生成；本文只写编稿时长
- 事实表：`pre-production/{{VERSION}}/research/facts.json`

## 审批顺序

默认逐门停等；仅用户明确说「自动审批」才连续填写。

| 门 | 内容 | 状态 |
|---|---|---|
| C1 | 立项摘要、Proposal、受众、平台/画幅、预算、Segment Brief、Outline | Pending |
| C2 | research 事实表、每段 Script | Pending |
| C3 | Storyboard、Style Guide、Asset List、全局视觉规范 | Pending |

- C2 批准前，Storyboard / Style Guide / Asset List / 全局视觉规范只留占位。
- 用户填写 `review.md`；agent 响应写 `review_log.md`；agent 不预勾 `Approved`。

## 0. 立项摘要

| 字段 | 内容 |
|---|---|
| 一句话承诺 | 观众看完能回答： |
| 目标受众 / 先修知识 |  |
| 平台 / 画幅 | 默认横屏 4K 3840x2160 / 30 fps / 16:9 |
| 总时长 / 区间 |  |
| 风格 playbook | minimalist-diagram |
| 是否有音乐 |  |
| TTS 音色 / 参数 |  |
| 主要风险 |  |

## 章节模板（每段复制）

### Segment Brief

- 叙事任务：
- 旧瓶颈（可量化）：
- 新机制：
- 新代价 / 衔接下一段：
- 预算：0 s
- 关键词：
- 必须出现的真实图：

### Outline

| 拍 | 内容 | 作用 |
|---|---|---|
| s1b1 |  | 钩子 |
| s1b2 |  | 展开 |
| s1b3 |  | 收束 / 衔接 |

### Script

| 拍 | 旁白（canonical） | 屏幕信息 | 预算 s | 关键词 | 舞台绑定 |
|---|---|---|---|---|---|
| s1b1 |  |  |  |  |  |
| s1b2 |  |  |  |  |  |

字数检查：`字数 / 4.2 = 预算下限`；定稿前用真实 TTS 样本校准。

### Storyboard

> C3 内容：C2 批准前留空。

| 拍 | 画面主体 | 构图 | 进入顺序 | 运动 | 转场 | 停留 s |
|---|---|---|---|---|---|---|
| s1b1 |  |  |  |  |  |  |

### Style Guide

> C3 内容：C2 批准前留空。

- 本段偏离全片的色板/字号：
- 特殊动效：
- 安全区注意：

### Asset List

> C3 内容：C2 批准前留空。

| ID | 类型 | 描述 | 用于拍 | 来源/作者 | 许可 | 处理 | 状态 |
|---|---|---|---|---|---|---|---|
| A01 |  |  |  |  |  |  | planned |

## 全局信息

### 1. Proposal

- 主题：
- 为什么现在讲：
- 核心因果链（一段话）：
- 不讲什么：

### 2. 受众

- 是谁：
- 已知：
- 不知道：
- 看完应能：

### 3. 平台与画幅

- 平台：
- 画幅 / 分辨率 / 帧率：3840x2160 / 30 fps（横屏 16:9）
- 安全区：内容 300–1800；字幕 1830–2020；横向 192 px；竖屏另写右栏
- 时长限制：

### 4. 技术栈

- 素材：Pillow / numpy / scipy / FFmpeg
- 旁白：TTS，整片一次
- 页面：Vite + React + TypeScript
- 评审：`?t=` 定帧 + CDP 截图
- 交付：录屏 + H.264/AAC MP4

### 5. 时间预算

| 段 | 标题 | 预算 s | 叙事任务 | 关键画面 |
|---|---|---|---|---|
| S1 |  |  |  |  |
| 合计 |  |  |  |  |

合计 = 总时长；章节卡/片尾卡从预算内扣。

### 6. 风格

- 选型：minimalist-diagram
- 参考：
- 禁止：

### 7. 视觉规范（C3 填写）

#### 7.1 色板

| 角色 | 值 |
|---|---|
| void | #0C0F14 |
| panel | #151A21 |
| grid | #1E252E |
| hairline | #333D49 |
| text | #E7E9EC |
| dim | #9AA3AD |
| accent | #E14A2B |
| measured | #4EA0E4 |
| model | #8B95A1 |
| blueprint | #5C7A99 |

#### 7.2 字体与字号

| 角色 | 字体 | 4K 字号 | 竖屏字号 |
|---|---|---|---|
| 章节标题 |  | 120–160 | 72–88 |
| 卡片标题 |  | 80–100 | 48–60 |
| 正文 |  | 48–60 | 30–36 |
| 数据 |  | 68–92 | 40–56 |
| 角标 |  | 34–42 | 22–26 |

#### 7.3 卡片母版

字段顺序：身份 / 问题 / 机制 / 规格 / 结论。

#### 7.4 指示器与覆盖层

- 指示器形式/位置/高亮规则：
- 面包屑 y 150、关键词 y 205、品牌 y 180（横屏 4K）
- 面包屑短词表：

#### 7.5 图像与动效

- 裁切 / 去背 / 调色 / 圆角 / 超采样：
- 元素进入 200–320 ms；整拍交叉 240–280 ms；easeOutCubic
- 章节卡：清屏 → 标题/短线/品牌 → 停留 → 淡出
- 片尾卡：清屏 → logo 0.58→1.0 → 停住

#### 7.6 字幕

- 位置/最大行数：横屏 1830–2020，两行
- 对齐：行级（整句）
- 英文高亮色：
- 章节卡/片尾卡：不显示

### 8. 叙事单元模板

| 字段 | 说明 |
|---|---|
| 年份 |  |
| 公司/型号 |  |
| 制造工艺 |  |
| 解决的问题 |  |
| 关键规格范围 |  |
| 典型应用 |  |

### 9. 旁白与 TTS

- 语言：zh-cn
- 音色：zh_female_vv_uranus_bigtts（示例）
- 采样率 24000；格式 mp3；speech-rate 0；loudness-rate 0；neutral；emotion-scale 4
- 语速预算：4.2 字/秒（真实样本校准）
- 归一化：−16 LUFS / −1.5 dBTP / LRA 11
- 凭证来源：环境变量或 `.env`，不写入产物

### 10. 读音层

| ID | canonical | reading | expect_occurrences | 原因 |
|---|---|---|---|---|
| p-01 |  |  | 1 |  |

### 11. 素材总表

来源分级：教材/主素材 > 标准组织/厂商 > 论文/机构档案。

| ID | 类型 | 描述 | 来源 | 许可 | 状态 |
|---|---|---|---|---|---|
| A01 |  |  |  |  | planned |

### 12. 转场表

| ID | at | from | to | 目标 | 音效 | 时长 |
|---|---|---|---|---|---|---|
| G1 |  | S1 | S2a |  | whoosh |  |

### 13. 开放问题

- [ ]

### 14. Gate 映射

| Gate | 审核对象 | 状态 | 日期 |
|---|---|---|---|
| C1 | Brief & Outline | Pending |  |
| C2 | Script + 事实表 | Pending |  |
| C3 | Storyboard / Style / Asset | Pending |  |
| G1 | Pre-production | Pending |  |
| C4 | 样张 | Pending |  |
| C5 | 无配音网页版 | Pending |  |
| C6 | 声画与混音 | Pending |  |
| G2 | Production | Pending |  |
| G3 | Post-production | Pending |  |
