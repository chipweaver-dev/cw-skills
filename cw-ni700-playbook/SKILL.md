---
name: cw-ni700-playbook
description: >
  CoreLink NI-700（NI-700 r2p3 / Arachne NoC）产品与工程经验手册：
  NI-700 架构与模块划分、Socrates/Sticho/noc_param_engine 生成流程与平台文件、
  OOB testbench 结构与调通（tb 配置生成、sim 编译仿真、VCS 编译仿真与 FSDB 波形）、
  常见问题排查，以及后续设计中后端经验索引。当用户处理 NI-700 / NI-700 r2p3 /
  Arachne / CoreLink NI-700 相关任务时务必使用本 skill，例如：分析或修改 NI-700 RTL、
  运行或修复 oob_testbench、处理 make tb / make sim、VCS/Verdi 编译仿真与出波形、
  重新生成 testbench 配置、排查 NI-700 构建/仿真问题、查询 NI-700 设计或综合/后端经验。
metadata:
  author: ChipWeaver
  version: "0.2.0"
  tags: NI-700, Arachne, NoC, Testbench, VCS, Verdi, Socrates
---

# cw-ni700-playbook：NI-700 产品与工程实战经验手册

本 skill 是 NI-700 相关的**可复用经验集合**：产品架构与模块划分、NoC 生成流程与
平台文件、OOB testbench 调通方法、常见问题，以及设计与中后端经验。

> 内容边界：本 skill 只记录 NI-700 产品/流程本身的知识与通用工具约束；
> 具体站点的主机地址、账号、安装绝对路径、license、个人工作区路径等环境信息
> 不写入本 skill（这类信息由使用环境或项目内 `.wiki` 另行管理）。

## 1. 适用范围与边界

**适用于**：NI-700 / NI-700 r2p3 / Arachne NoC 工程相关的分析、仿真、生成、
构建、调试经验。

**不适用于**（交给对应 skill / 工具，避免职责耦合）：
- 通用 UVM testbench 架构分析/创建 → `cw-testbench-analyze` / `cw-testbench-create`
- 单模块 RTL 复现级设计文档 → `cw-hdl-module-analyze`
- 项目内一次性的过程记录、验证日志、站点环境信息 → 对应工程 `.wiki/`

## 2. 文档地图（按领域拆分，读相关的一份即可）

|路径|主题|何时读|
|---|---|---|
|`references/design/overview.md`|NI-700 逻辑目录与模块划分（ASNI/AMNI/CFGNI/CRP/CRB/PMU/router/PCDC/serdes 等）、生成文件关系、RTL 入口|需要定位 RTL/配置/接口，或补充设计笔记时|
|`references/flow/socrates-build-and-gen.md`|NI-700 生成目录结构、Socrates/Sticho/noc_param_engine 阶段与产物、tb 配置重新生成（`make tb`）|要重新生成 `*.svh`/`interface_mapping`，或搞清楚生成文件来源时|
|`references/flow/oob-testbench-bringup.md`|OOB testbench 结构、Makefile 目标/变量、VCS 编译仿真、FSDB 波形、常见报错|要跑/修 oob_testbench、跑 `make sim`、出波形时|
|`references/backend/overview.md`|综合/后端已有产物约定（UPF/SDC/placement/IP-XACT/build_reports）与扩展点|涉及时序/综合/功耗/形式验证时|
|`templates/topic-template.md`|新增经验条目的统一模板|在本 skill 中新增/修改知识条目时|

## 3. 快速路由（按任务/症状）

- **跑通 tb / sim，出 FSDB 波形** → `references/flow/oob-testbench-bringup.md`
- **`make tb CONFIG=...` 重新生成 testbench 配置** → `references/flow/socrates-build-and-gen.md`
- **`vcs` 报 `libelf.so.1`、`Cannot find VCS compiler`、找不到 `${VIP_*}`** →
  `references/flow/oob-testbench-bringup.md` §6（通用工具约束）
- **找 RTL 模块、接口、配置生成关系** → `references/design/overview.md`
- **综合/UPF/SDC/后端产物约定** → `references/backend/overview.md`

## 4. NI-700 通用工作原则

- **先确认配置目录约定**：`CONFIG` 指向生成顶层 RTL 的目录
  `<生成根>/logical/<top>`；记 `<cfg_dir> = CONFIG/../..`，则：
  - 平台生成文件（`configuration_local_params.svh`、`test_configuration.svh`、
    `wrapper_connect.svh`、`nci_register_top.svh`、`interface_mapping*`）在 `<cfg_dir>`；
  - 生成输入数据集在 `<cfg_dir>/noc_param_engine_datasets/`；
  - testbench 在 `<cfg_dir>/logical/testbench/oob_testbench/verilog/`；
  - 顶层 RTL 与文件列表为 `CONFIG/<top>.sv`、`CONFIG/<top>.vc`。
  绝大多数路径问题都源于 `CONFIG` 选取或相对/绝对路径混用。
- **以工程内实际 Makefile/脚本为准，不要照搬交付 README 的旧注释**：NI-700
  交付的 `oob_testbench/verilog/README` 描述的是旧版 `tb/sim/clean` 接口，
  与后续 Makefile 存在差异；对应关系见流程文档。
- **一次只跑一个测试**：不指定测试名时 Makefile 会遍历默认多个 vseq 且每个都
  重复全量编译，调试时显式指定单个 vseq。
- **工具环境通过参数注入**：Socrates 脚本根、Python 解释器、VCS/Verdi 等通过
  Makefile 变量或外部环境提供，不要把站点路径固化进流程文档或脚本默认值。

## 5. 维护与扩展规范（保持高内聚、低耦合、可演进）

新增 NI-700 经验时遵守以下约定，确保后续可维护、可扩展：

1. **按领域归档**：`references/<domain>/<topic>.md`，现有领域：
   `design`、`flow`、`backend`；需要时新增领域并在本节登记。一个新文件只讲一个
   主题（single responsibility）；跨主题内容用相对链接引用。
2. **模板化新建**：复制 `templates/topic-template.md` 填写，头部标明适用范围、
   最后验证日期、适用版本/配置、来源；写“结论 + 可复现步骤 + 坑”的形式，
   命令、路径、选项必须具体（使用 `<workspace>`/`<cfg_dir>` 等占位符）。
3. **同步索引**：新增文件后，在本文档 §2 文档地图登记一行；若引入新领域目录，
   先在 §2 注册目录约定，再建目录。不要把正文内容堆进 `SKILL.md`
   （`SKILL.md` 保持为导航 + 通用原则，控制在 200 行内）。
4. **不重复、不拷贝**：同一事实只维护一处；跨文档用相对路径引用。不要复制大段
   RTL/生成产物/日志，只写定位路径与判别规则。
5. **不含站点与个人信息**：禁止写入服务器 IP/主机名、账号、密码/密钥、license
   地址、个人工作区绝对路径；工具安装路径用占位符（如 `<socrates_install>`、
   `<vcs_home>`）描述。项目内实际路径/环境记录放在对应工程 `.wiki`。
6. **路径写法**：skill 内部引用一律用相对路径；外部引用写工作区相对路径或占位符，
   避免写死任何用户目录。
7. **时效标注**：版本相关结论注明“最后验证日期”；过时内容加 `> 已过时：<原因>`
   而不是直接删除；环境变化时优先更新对应文档。
8. **版本与提交**：本 skill 位于独立的 `cw-skills` git 仓库，修改随仓库提交管理；
   `metadata.version` 在内容有实质变化时递增。
