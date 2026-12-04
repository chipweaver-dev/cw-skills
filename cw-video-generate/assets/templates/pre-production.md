# {{TITLE}} - Pre-production

- 版本：{{VERSION}}
- 日期：{{DATE}}
- 状态：draft
- 播出时钟：由 `production/{{VERSION}}/toolbox/make_film_narration.py` 生成，本文只写编稿时长
- 事实表：`pre-production/{{VERSION}}/research/facts.json`

## 审批与填写顺序

默认逐门停等；只有用户明确说"自动审批"才连续填写。每到一个门，agent 新建空白 `review.md` 交给用户，不代填、不预勾 `Approved`。

| 门 | 填写内容 | 状态 |
|---|---|---|
| C1 | 立项摘要、Proposal、受众、平台/画幅、时间预算、Segment Brief、Outline | Pending |
| C2 | research 事实表、每段 Script | Pending |
| C3 | Storyboard、Style Guide、Asset List、全局视觉规范 | Pending |

- **C2 批准前**：Storyboard、Style Guide、Asset List 以及全局视觉规范保持空占位，不写内容。
- **C1/C2/C3 批准记录**在用户填写的 `review.md`；agent 的响应记录在 `review_log.md`。

## 0. 立项摘要

| 字段 | 内容 |
|---|---|
| 一句话承诺 | 观众看完能回答： |
| 目标受众 |  |
| 先修知识 |  |
| 平台 / 画幅 |  |
| 分辨率 / 帧率 | 3840x2160 / 30 fps（默认横屏 4K） |
| 总时长 / 区间 |  |
| 风格 playbook | minimalist-diagram |
| 是否有音乐 |  |
| TTS 音色 / 参数 |  |
| 主要风险 |  |

## 章节 S1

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
| s1b3 |  |  |  |  |  |

字数检查：`字数 / 4.2 = 预算下限`；定稿前用真实 TTS 样本校准。

### Storyboard

> C3 内容：在 C2（script）批准前保持为空。

| 拍 | 画面主体 | 构图 | 进入顺序 | 运动 | 转场 | 停留 s |
|---|---|---|---|---|---|---|
| s1b1 |  |  |  |  |  |  |
| s1b2 |  |  |  |  |  |  |
| s1b3 |  |  |  |  |  |  |

### Style Guide

> C3 内容：在 C2（script）批准前保持为空。

- 本段色板/字号偏离全片的地方：
- 本段卡片母版：
- 本段特殊动效：
- 本段安全区注意：

### Asset List

> C3 内容：在 C2（script）批准前保持为空。

| ID | 类型 | 描述 | 用于拍 | 来源/作者 | 许可 | 处理方式 | 状态 |
|---|---|---|---|---|---|---|---|
| A01 |  |  |  |  |  |  | planned |

## 章节 S2a

（复制上一段的结构；每段都要有 Brief / Outline / Script / Storyboard / Style Guide / Asset List。）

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
- 画幅 / 分辨率 / 帧率：默认 3840x2160 / 30 fps（横屏 16:9）
- 安全区：默认横屏（顶部 UI / 内容区 / 字幕带 1830–2020 / 底部 UI / 横向 192）；竖屏另写右栏互动区
- 时长限制：

### 4. 技术栈与工作流

- 素材：Pillow / numpy / scipy / FFmpeg
- 旁白：TTS（整片一次渲染）
- 页面：Vite + React + TypeScript
- 评审：`?t=` 定帧 + CDP 截图
- 交付：录屏 + H.264/AAC MP4

### 5. 时间预算

| 段 | 标题 | 预算 s | 叙事任务 | 关键画面 |
|---|---|---|---|---|
| S1 |  |  |  |  |
| S2a |  |  |  |  |
| 合计 |  |  |  |  |

合计必须等于总时长；章节卡/片尾卡从预算内扣除。

### 6. 风格 playbook

- 选型：minimalist-diagram
- 参考：
- 禁止：

### 7. 视觉规范

> C3 内容：在 C2（script）批准前保持为空。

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

| 角色 | 字体 | 字号 |
|---|---|---|
| 章节标题 |  |  |
| 卡片标题 |  |  |
| 正文 |  |  |
| 数据 |  |  |
| 角标 |  |  |

#### 7.3 卡片母版

字段顺序：身份 / 问题 / 机制 / 规格 / 结论。

#### 7.4 深度/年代指示器

- 形式：
- 位置：
- 高亮规则：

#### 7.5 顶部覆盖层

| 元素 | y（横屏 4K） | 说明 |
|---|---|---|
| 面包屑 | 150 |  |
| 关键词徽标 | 205 |  |
| 品牌标 | 180 |  |

#### 7.6 图像处理

- 裁切：
- 去背：
- 调色：
- 圆角/描边：
- 超采样：

#### 7.7 动效

- 元素进入/退出：
- 整拍交叉：
- 转场：
- 章节卡：
- 片尾卡：

#### 7.8 字幕

- 位置 / 最大行数：
- 对齐方式：行级（整句）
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
- 音色：zh_female_vv_uranus_bigtts（示例，按项目改）
- 采样率：24000
- 格式：mp3
- speech-rate：0
- loudness-rate：0
- emotion：neutral
- emotion-scale：4
- 语速预算：4.2 字/秒（用真实样本校准）
- 归一化：-16 LUFS / -1.5 dBTP / LRA 11
- 凭证来源：环境变量或项目 `.env`，不写入任何产物

### 10. 读音层

| ID | canonical | reading | expect_occurrences | 原因 |
|---|---|---|---|---|
| p-01 |  |  | 1 |  |

### 11. 素材总表与来源分级

来源分级：指定教材/主素材 > 标准组织与厂商官方 > 论文/机构档案。

| ID | 类型 | 描述 | 来源 | 许可 | 状态 |
|---|---|---|---|---|---|
| A01 |  |  |  |  | planned |

### 12. 转场表

| Gate | at | from | to | 目标 | 音效 | 时长 |
|---|---|---|---|---|---|---|
| G1 |  | S1 | S2a |  | whoosh |  |

### 13. 开放问题

- [ ] 
- [ ] 

### 14. Gate 映射

> 状态由用户填写的 `review.md` 决定；agent 不预勾 `Approved`。

| Gate | 审核对象 | 状态 | 日期 |
|---|---|---|---|
| C1 | Brief & Outline | Pending |  |
| C2 | Script + 事实表 | Pending |  |
| C3 | Storyboard / Style Guide / Asset List | Pending |  |
| G1 | Pre-production | Pending |  |
| C4 | 样张风格预览 | Pending |  |
| C5 | 无配音网页版 | Pending |  |
| C6 | 声画与混音 | Pending |  |
| G2 | Production | Pending |  |
| G3 | Post-production | Pending |  |
