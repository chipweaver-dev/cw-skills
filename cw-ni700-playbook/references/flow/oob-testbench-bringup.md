# OOB Testbench 调通（tb / sim、VCS 编译仿真、FSDB 波形）

- 适用范围：NI-700 OOB testbench（`oob_testbench/verilog`）
- 最后验证日期：2026-12-20
- 已验证范围：64 位 VCS 编译/仿真 + Verdi FSDB 波形；`oob_connectivity_vseq` 通过；
  其余 vseq、32 位模式、MTI/IUS 未验证

## 1. Testbench 结构速览

testbench 位于 `<cfg_dir>/logical/testbench/oob_testbench/verilog/`
（`<cfg_dir> = CONFIG/../..`，见 `../flow/socrates-build-and-gen.md`）：

- `Makefile`：构建/仿真入口（见 §3 目标与变量）
- `oob_testbench.sv`：TB 顶层 module；按配置参数生成 power/clock/sideband/interface
  实例并 `include "wrapper_connect.svh"` 连接 DUT，等待所有 vif ready 后 `run_test`
- `oob_interface_block.sv` / `oob_clock_domain_block.sv` /
  `oob_power_domain_block.sv` / `oob_sideband_block.sv` / `oob_sideband_if.sv`
- `oob_components/`：UVM env/agent/sequence/test/register 等共享组件
- `oob_testbench.vc`：VCS/vlog 文件列表；DUT 文件列表由
  `${BOOKER_NCI}/${BOOKER_NCI_NAME}.vc` 引入；VIP 来自同级
  `testbench/shared/vip/`
- `oob_sourceme`：**csh** 环境脚本（VIP_* 变量）
- `scripts/gen_tb_config.py`：tb 配置重新生成脚本（见 `socrates-build-and-gen.md`）
- 运行产物目录：`<verilog>/simulation/<配置名>/<TEST>/vcs/<CMODE>/`

生成的配置中常见的 TB 组件关系：`wrapper_connect.svh` 将 DUT 端口连到
`oob_testbench` 内生成的层次（如 `g_interface[i].master/slave.u_if.<protocol>.u_if.*`、
`g_p_domain`、`g_q_domain`、`g_sideband`）；接口编号/协议/宽度来自生成参数文件。

## 2. 标准命令（README 风格与原生风格）

环境变量可由调用环境或 Makefile 自行导出（所需变量清单见 §6）：

```bash
cd <cfg_dir>/logical/testbench/oob_testbench/verilog
CFG=<cfg_dir>/logical/<top>

# 1) 生成/刷新 testbench 配置（可选，数据集已存在时可直接仿真）
make tb CONFIG=$CFG

# 2) 编译 + 仿真 + FSDB 波形（README 风格参数，推荐）
make sim CONFIG=$CFG VSEQ=oob_connectivity_vseq SIMULATOR=VCS

# 等价的原生写法；不需要波形时加 WAVE=0
make run CONFIG=$CFG TEST=oob_connectivity_vseq SIM=vcs
```

常用可选参数：

|变量/别名|含义|
|---|---|
|`CONFIG`（必须）|配置目录，推荐绝对路径：`<cfg_dir>/logical/<top>`|
|`VSEQ`（README）/ `TEST`（原生）|虚拟序列名，默认可用值：`oob_connectivity_vseq`、`oob_lpi_cycle_vseq`、`oob_reg_reset_vseq`、`oob_software_discovery_vseq`、`oob_power_vseq`；不指定会遍历全部 5 个（每个都重编，调试时务必指定单个）|
|`SIMULATOR`（README，M/I/V 大小写均可映射）/ `SIM`（原生）|`vcs`（默认）/`mti`/`ius`；仅 `vcs` 已实现验证|
|`CMODE`|`64`（默认）/ `32`|
|`POWER` / `POWER_MODE`|`low`/`typical`/`high`，仅 `oob_power_vseq` 使用，经 `+POWER_MODE=` 传给 vseq；不传为空值（vseq 走默认，等效 high）|
|`WAVE` / `WAVE_FILE`|`WAVE=1`（默认）出波形，`WAVE=0` 关闭；文件名默认 `waves.fsdb`|
|`BATCH`|`1`（默认批处理）/ `0`（GUI）|
|`COPT` / `ROPT`|追加到编译/运行命令的参数（如 `COPT="-debug_access+r"`）|

## 3. Makefile 目标与关键实现

|目标|说明|
|---|---|
|`help`|打印帮助|
|`tb`|重新生成 testbench 配置（详见 `socrates-build-and-gen.md`）|
|`compile` / `run` / `all` / `sim`|编译 / 仿真 / 编译+仿真（`sim : all`，兼容 README 名称）|
|`clean` / `distclean` / `results`|清理 / 全清 / 结果汇总（`result_summary.py` 为 Python 2 语法）|

流程要点：
- `oob_testbench.vc` 通过 `${BOOKER_NCI}`、`${BOOKER_NCI_NAME}`、
  `${BOOKER_NCI_RTLPATH}`、`${BOOKER_NCI_LOGICAL}`、`${OOB_DIR}`、`${OOB_SHARED}`
  及 `${VIP_*}` 展开路径；`OOB_DIR` 需指向 `oob_testbench/verilog`，
  `CONFIG` 传递的路径必须是 vcs/vlog 在运行目录下能解析的（推荐绝对路径）。
- `vcs_compile` 遍历 `TEST_TARGET`：在
  `simulation/<配置名>/<test>/vcs/<CMODE>/` 下执行 `vcs -sverilog ... -full64 ...
  -f <verilog_dir>/oob_testbench.vc -l compile.log`。
- `vcs_simulate` 在同一目录执行：
  `./simv -l sim.log +VSEQ=<test> +POWER_MODE=<mode> -assert hier=<vcs_disabled_asserts>
  -assert finish_maxfail=1 +UVM_VERBOSITY=UVM_NONE`。
- `WAVE=1` 时：
  - 编译追加 `-debug_access+r`，需要设置 `VERDI_HOME` 以便 VCS 链接 Verdi PLI；
  - 运行前在运行目录生成 `dump.tcl` 并以 `simv -ucli -i dump.tcl` 启动：
    ```tcl
    dump -file waves.fsdb -type FSDB
    dump -add /oob_testbench -depth 0
    run
    quit
    ```
  - UCLI 中 `-depth 0` 表示不限深度，会 dump 整个 `oob_testbench` 层次（含 VIP）；
    只关注 DUT 时可把 scope 改为 `/oob_testbench/u_dut`。
- 循环内应累积失败状态并在结束时返回非 0；旧版循环**会丢失**前面测试或命令的
  错误码，修改/排查时注意。

## 4. 产物与成功判据

运行目录：`simulation/<配置名>/<test>/vcs/<CMODE>/`

|文件|说明|
|---|---|
|`compile.log`|VCS 编译日志|
|`simv` / `simv.daidir`|可执行仿真模型|
|`sim.log`|仿真日志|
|`dump.tcl`|UCLI dump 脚本（`WAVE=1`）|
|`waves.fsdb`|FSDB 波形（`WAVE=1`）|

判断通过（当前需人工看 `sim.log`，Makefile 尚未自动 grep 判失败）：
- `UVM_INFO @ ... [OOB_BASE_TEST] ==== <vseq> : TEST COMPLETED ====`
- UVM Report Summary：`UVM_ERROR : 0`、`UVM_FATAL : 0`

示例参考值（`oob_connectivity_vseq`，64 位 VCS）：编译约 150 s CPU；仿真约 4 s CPU，
结束时间约 1977.5 ns；全层次波形约 1.9 MB（493362 个值变化、77072 个 scope）。

## 5. 波形查看

```bash
# 图形环境
verdi -ssf <run_dir>/waves.fsdb -dbdir <run_dir>/simv.daidir &

# 无图形环境/脚本检查
fsdb2vcd <run_dir>/waves.fsdb -o waves.vcd
fsdbreport <run_dir>/waves.fsdb -s /oob_testbench/ACLK -o rpt.txt
fsdbdebug -top_n_var 5 <run_dir>/waves.fsdb
```

要点：
- 切换 `WAVE` 后若 `simv` 是未开 debug 编译的，需重新编译（VCS 自动增量重编）。
- 波形文件路径规则：`simulation/<配置名>/<TEST>/vcs/<CMODE>/<WAVE_FILE>`。

## 6. 工具链前提与常见问题（通用，与具体站点无关）

**工具链前提**：
- 64 位 VCS（`-full64`），且 `VCS_HOME` 指向完整安装、PATH 中 `vcs` 与之一致；
- 需要 `-debug_access(+r)` 才能 dump FSDB/VPD；FSDB 需要 `VERDI_HOME` 指向含
  `share/PLI/VCS/LINUX64/pli.a` 的 Verdi 安装；
- `oob_sourceme` 导出 VIP 变量，sh 环境下需转换为 `export` 形式；变量包括
  `VIP_BASE_DIR`、`VIP_LIB_SV_HOME`、`VIP_CLK_RESET_SV_HOME`、
  `VIP_AXI_ACE5_SV_HOME`、`VIP_LPIP_DIR`、`VIP_LPIQ_DIR`、`UVC_DIR`、
  `LPI_Q_SV_HOME`、`AHB5_UVC_DIR`、`AHB5_PC_DIR`、`VIP_AHB5_SV_HOME`、
  `APB4_UVC_DIR`、`APB4_PC_DIR`、`APB_UVC_DIR`（`VIP_AHB5_SV_HOME` 容易遗漏）；
- `scripts/gen_tb_config.py` 依赖 python2（Arm 生成脚本为 Python 2 语法）。

|现象|原因/处理|
|---|---|
|`Source file "${VIP_AHB5_SV_HOME}/vip_ahb5_pkg.sv" cannot be opened`|recipe 未继承 VIP 环境；按上面清单导出全部 `VIP_*`，或 source 等价脚本|
|`vcs1: error while loading shared libraries: libelf.so.1`|用了 32 位 `linux/bin/vcs1`；Z 检查/清除 `VCS_ARCH_OVERRIDE=linux`，用 `-full64` 调用 64 位 VCS|
|`Error-[VCS_COM_UNE] Cannot find VCS compiler ... VCS_HOME`|`VCS_HOME` 指向缺 `linux`/`linux64/bin` 的安装或与 PATH 里 `vcs` 不一致；统一 `VCS_HOME` 与 PATH|
|找不到 `BOOKER_NCI/.../*.vc` 或生成头文件|`CONFIG` 为相对路径：Makefile 导出 `BOOKER_NCI` 后在 `cd simulation/...` 目录被 vcs 解析；传绝对路径或确认相对基准|
|`make clean` 删错/删不干净|旧 Makefile `CLEAN_DIR` 按 `origin` 拼路径，与实际仿真目录 `simulation/<cfgname>/<test>/vcs/<cmode>` 不完全一致；直接删对应测试目录或 `rm -rf simulation/`|
|多个测试串行重编、很慢|未指定 `VSEQ/TEST` 时遍历全部 5 个测试，每个都完整编译；显式指定单个 vseq|
|`UVM_FATAL` 但 make 返回 0|`uvm_fatal` 走 `UVM_EXIT`，未必让 simv 返回非 0；以 `sim.log` 判据为准，可增加日志 grep 判失败|
|`make results` 报 `SyntaxError: Missing parentheses in call to 'print'`|`scripts/result_summary.py` 是 Python 2 语法，需 py2 或迁移到 py3|
|交付 `README` 中的 `BASEDIR/HASH/SEED` 等选项不可用|旧 README 残留；结果目录固定为 `simulation/...`|

## 7. 参考

- 平台与 tb 配置生成：`socrates-build-and-gen.md`
- NI-700 架构与 RTL 入口：`../design/overview.md`
