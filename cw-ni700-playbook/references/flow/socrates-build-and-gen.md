# Socrates/NoC 构建产物与 testbench 配置生成（make tb）

- 适用范围：NI-700 r2p3（Socrates + Sticho/noc_param_engine）生成的工程
- 最后验证日期：2026-12-20

## 1. 生成目录结构（NI-700 逻辑侧约定）

记 `<cfg_dir>` 为某个配置的生成目录（即 `CONFIG/../..`；`CONFIG` 指向
`<cfg_dir>/logical/<top>`）：

```text
<cfg_dir>/
├── configuration_local_params.svh   # DUT/TB 共享本地参数、域/接口数组
├── test_configuration.svh           # UVM test_configuration 类、路由参数
├── wrapper_connect.svh              # <top> u_dut 端口连接
├── nci_register_top.svh             # NCI 寄存器顶层模型
├── interface_mapping / .json        # 电压/功耗/时钟/接口编号映射
├── mparams.json / slmodel.connections_map
├── noc_param_engine_datasets/       # 生成脚本输入数据集
│   ├── config.json / config_rtl.json / config_rtl_connected.json
│   ├── config_rtl_instance.json / config_synth_instance.json
│   └── hlk_dataset.json / sticho_data.json / modified_config.json
├── build_reports/                   # Socrates 构建阶段报告（sqlite/junit/summary...）
├── Synth/  upf/  sdc/  placement/   # 综合/低功耗/时序/布局产物
└── logical/
    ├── <top>/                       # 渲染出的 RTL 顶层与配置目录（CONFIG 指向这里）
    │   ├── <top>.sv  <top>.vc
    │   ├── amni_*.sv  asni_*.sv  u_merged_pcdc0_*.sv  u_R*_lid*.sv ...
    │   └── ipxact/  upf/  sdc/  placement/
    ├── shared/verilog/              # arachne_* 通用 RTL 库
    ├── {amni,asni,cfgni,crb,crp,hmni,hsni,idm,models,pcdc,pmni,pmu,router,serdes}/verilog/
    └── testbench/
        ├── execution_tb/verilog/shared/nci_register_banks/  # 寄存器 bank 模板
        └── oob_testbench/verilog/                           # OOB TB（Makefile、oob_components/）
```

**路径依赖**：`oob_testbench.vc` 用 `+incdir+${BOOKER_NCI_LOGICAL}`（`CONFIG/../..`）
查找上述生成文件，用 `-f ${BOOKER_NCI}/${BOOKER_NCI_NAME}.vc` 加载 DUT 文件列表；
`CONFIG` 变了或层级不对会直接找不到文件。

## 2. 生成文件来源（Socrates 构建阶段）

`build_reports/summary.txt` 中的阶段顺序：
`NOC_SCHEMA → NOC_PREPROCESS → NOC_HLK → NOC_DESIGN_RULES → INST_EXPANSION →
PARAM_CONVERSION → PARAM_DERIVATION → NOC_CONNECTIVITY → NOC_HIERARCHY →
NOC_INSTRUCTIONS → NOC_REGISTERS → NOC_IPXACT → EXTERNAL_BINDINGS →
STICHO_BUILD → STICHO_RENDER`。

非构建阶段 `EXTERNAL_BINDINGS` 由 `noc_external_build.py` 调用
`noc_external_bindings` 生成 testbench 相关文件（脚本位于 NI-700 交付包
`logical/shared/scripts/noc_param_engine/noc_external_bindings/`，以及
`sticho/`、`noc_param_engine_internal/`）：

|生成函数|输入数据集|输出|
|---|---|---|
|`noc_interface_mapping.generate_binding(rtl_file, out)`|`config_rtl.json`|`interface_mapping`、`interface_mapping.json`|
|`noc_config_localparams.generate_binding(rtl_file, out)`|`config_rtl.json`|`configuration_local_params.svh`|
|`noc_test_configuration.generate_oob_binding(conn_file, out)`|`config_rtl_connected.json`|`test_configuration.svh`|
|`noc_testbench_wrapper.generate_oob_binding(conn_file, build_name, out)`|`config_rtl_connected.json`|`wrapper_connect.svh`|
|`noc_register_model.build_register_configuration(conn_file, out)`|`config_rtl_connected.json`|`nci_register_top.svh`|

`build_name` 取配置顶层名（`basename(CONFIG)`，`<top>`）。

## 3. 重新生成 tb 配置：`make tb`

交付版 Makefile 的 README 中提到了 `tb` target，但实际交付的 Makefile 里需要
补上实现。经验实现方式：`oob_testbench/verilog/scripts/gen_tb_config.py`
（纯 ASCII、Python 2）调用上面的 Arm 生成函数，并在 Makefile 中加 `tb` target：

```bash
cd <cfg_dir>/logical/testbench/oob_testbench/verilog
CFG=<cfg_dir>/logical/<top>

# 正式就地生成（输出到 CONFIG/../..）
make tb CONFIG=$CFG

# 输出到临时目录验证，不覆盖现有文件
make tb CONFIG=$CFG TB_OUTPUT_DIR=/tmp/tbgen_test
```

行为要点：
- 输入：`<cfg_dir>/noc_param_engine_datasets/config_rtl.json` 与
  `config_rtl_connected.json`；**只依赖已有数据集**，不会重新执行 NoC 参数引擎/
  Sticho 渲染。
- 输出：`<cfg_dir>/interface_mapping(.json)`、`configuration_local_params.svh`、
  `test_configuration.svh`、`wrapper_connect.svh`、`nci_register_top.svh`，以及
  `<output_dir>/gen_tb_config.log`。
- Socrates 脚本根、Python2 解释器、生成脚本路径用 Makefile 变量
  （如 `SOCRATES_APP_DIR`、`NOC_SCRIPT_DIR`、`TB_PYTHON`、`TB_GEN_SCRIPT`）传入，
  **不要把某台机器的安装绝对路径写死**；默认值缺失时用命令行变量覆盖。
- Python 2 环境未安装 `jsonschema` 时，`import jsonschema` 会失败（仅 schema 校验
  模块 import 链需要）；生成脚本在 import 失败时注入最小空桩并打印 WARNING，
  tb 生成流程不调用 schema 校验。
- `CONFIG` 为空或目录不存在时应报错退出；推荐传绝对路径。
- 已知无害差异：不同生成器版本/构建方式重生成的对比中，header 的 Release
  Information 行可能出现后缀差异（如 `_perf`），`test_configuration.svh` 中
  少量 route 内部编号可能重排（`'h7` ↔ `'h29` 等，route 映射同步更新、ID 集合
  相同），属语义等价差异；`interface_mapping*` 应完全一致。

## 4. 与交付 README 的关系

`oob_testbench/verilog/README` 是旧版本注释残留（`tb/sim/clean`、`BASEDIR`、
`HASH`、`SEED`、`SIMULATOR`、`VSEQ`）。当前 Makefile 可用别名兼容 README 风格
的主要参数（见 `oob-testbench-bringup.md`），但 `BASEDIR/HASH/SEED` 等旧选项
未实现，结果目录固定为 `simulation/...`。

## 5. 坑与注意

- 不要把 `TB_OUTPUT_DIR` 指向错误层级；生成文件必须落在 `CONFIG/../..`，
  否则 `+incdir+${BOOKER_NCI_LOGICAL}` 找不到。
- `make tb` 与 `make compile/run` 的 `CONFIG` 约定一致，共用同一 `CONFIG`。
- 生成脚本硬编码数据集文件名（`config_rtl.json` / `config_rtl_connected.json`）；
  工作区若不是由 Socrates 构建产生，先确认这些数据集存在。

相关文档：`oob-testbench-bringup.md`、`../design/overview.md`。
