# NI-700 中后端经验（产物约定与扩展点）

- 适用范围：NI-700 r2p3 渲染工程
- 最后验证日期：2026-12-20（仅盘点生成产物约定，**尚未实测任何综合/后端流程**）
- 状态：占位与导航，后续按主题拆分文件（如 `synthesis.md`、`upf-power.md`、
  `sdc-sta.md`、`formal.md`）并在 `../../SKILL.md` 文档地图登记。

## 1. 已有产物约定（相对 `<cfg_dir>` = `CONFIG/../..`）

|路径|内容|
|---|---|
|`Synth/`|综合相关目录|
|`logical/<top>/upf/`|`<top>.upf`、`*.configuration.upf`、`*.constraints.upf`、`*.implementation.upf`（Sticho 渲染输出；`sticho_render.log` 会显示 `UPF/SDC/IP-Xact` 是否启用）|
|`logical/<top>/sdc/`|`<top>.sdc`|
|`logical/<top>/placement/`|`placement.tcl`|
|`logical/<top>/ipxact/`|`<top>.xml`、`busdefs/`（IP-XACT 描述）|
|`build_reports/`|Socrates 构建阶段报告：`summary.txt`、`junit.xml`、`drc_report.txt`、`error_report.txt`、`build_report.sqlite`、`sticho_debug.log`、`sticho_render.log`、`syml_schema_report.txt`|
|`mparams.json`、`slmodel.connections_map`、`noc_param_engine_datasets/`|供综合/建模/调试流程使用的中间数据|

## 2. 常见工具类别（按实际环境选用，不记录站点路径）

- 逻辑综合：Synopsys Design Compiler（dc_shell）
- 静态时序分析：PrimeTime
- 形式验证/等价性检查：Formality
- 仿真/波形：VCS、Verdi
- 低功耗：UPF 流程

## 3. 待验证/待补充

- 综合脚本/流程入口、库文件与约束加载方式、UPF 功耗域与
  `configuration_local_params.svh`（`NUM_PD`/`NUM_CD`/电压域）的对应关系
- SDC 时钟/跨时钟域约束与 `test_configuration.svh` 中 `clock_domain_pair` 的关系
- 形式验证/等价性检查入口
- 后端相关常见报错与修复

> 说明：以上均未实测，不要在未验证前当作可用流程引用；验证后按
> `../../templates/topic-template.md` 新增独立主题文件并更新 `../../SKILL.md` 地图。
