# NI-700 设计概览与 RTL 入口

- 适用范围：CoreLink NI-700 r2p3（Arachne NoC）逻辑交付与渲染工程
- 最后验证日期：2026-12-20（仅目录与生成文件关系核对，未做深度 RTL 分析）
- 扩展方式：后续每个设计主题（模块、协议、时钟/复位、PCDC、寄存器等）拆分为本
  领域独立文件（如 `clock-reset.md`、`pcdc.md`、`pni-architecture.md`），并在
  `../../SKILL.md` 文档地图登记。

## 1. 逻辑目录与模块划分

NI-700 渲染工程 `<cfg_dir>/logical/` 下按组件/库组织（目录名来自生成的 RTL 交付）：

|目录|典型内容|角色（按命名与文件归类）|
|---|---|---|
|`shared/verilog/`|`arachne_*` 通用模块与 package（fifo、arbiter、credit、crb、packetiser、vld_rdy 等）|公共 RTL 库与常量/类型 package|
|`amni/verilog/`|`arachne_amni_*`（如 `arachne_amni_axi_core`、axi4 adaptor/formatter 等）|AMNI：AXI Master Node Interface（发起方接口）|
|`asni/verilog/`|`arachne_asni_*`（如 `arachne_asni_axi_core`、axiw/axir opcode、reg_decode 等）|ASNI：AXI Slave Node Interface（响应方接口）|
|`hmni/verilog/`、`hsni/verilog/`|HSNI/HMNI 相关 RTL|对应高速/高带宽 NI 接口类型；是否生成取决于配置参数|
|`pmni/verilog/`|PMNI 相关 RTL|外设/其他类型 NI 接口；是否生成取决于配置参数|
|`cfgni/verilog/`|`arachne_cfgni_*`（core、reg_decode_peripheral/pointers、xb_master/sink/mux、irq 等）|CFGNI：配置网络接口（软件发现/配置访问）|
|`crb/verilog/`、`crp/verilog/`|CRB 状态机；`arachne_clock_controller`、`arachne_power_controller`、p/q-channel 转换/responder、reset 计数等|时钟/复位/功耗控制器（CRP/CRB）与 LPI P/Q 通道控制|
|`pmu/verilog/`|`noc_pmu_core`、`arachne_pmu_*`、FCU 等|性能监控/事件计数|
|`router/verilog/`|`arachne_router_core`、`arachne_router_input`、输出/仲裁等|路由节点|
|`pcdc/verilog/`|`arachne_pcdc_*`（async/sync、1toN/Mto1、upstream/downstream、p-channel、credit、quiescence）|功耗/时钟域跨越桥|
|`serdes/verilog/`|`arachne_serdes`、aggregator、width converter 等|位宽转换/聚合/串并转换|
|`idm/verilog/`|`arachne_idm_*`（tracker、reg_decode、find1 等）|路由/ID 辅助逻辑|
|`models/`|`cells/generic/*.v`（clkgate、sync、or2 等）、`modules/generic/`|通用单元模型|
|`testbench/`|`execution_tb/verilog/shared/nci_register_banks`、`oob_testbench/`|测试平台与寄存器 bank 模板|
|`<top>/`（`CONFIG`）|渲染顶层 `<top>.sv`、`<top>.vc`、实例 wrapper `*.sv`、`ipxact/`、`upf/`、`sdc/`、`placement/`|当前配置的交付目录|

## 2. 生成配置与接口

- 配置参数集中在 `<cfg_dir>/configuration_local_params.svh`：
  power/clock/voltage 域数量与映射（`NUM_PD`、`NUM_CD`、`POWER_TINIT_CYCLES`、
  `PCB_CLOCK`、`CLOCK_MAP`、`NUM_ASNI_CD`、`NUM_HSNI_CD` 等）、各接口属性数组
  （`IF_PROTOCOL`、`IF_DEVICE_TYPE`、`IF_ADDR_WIDTH`、`IF_DATA_WIDTH`、
  `IF_*_USER_WIDTH` 等）、`NUM_IF` 与 `CACHELINE_SIZE`。
- `<cfg_dir>/interface_mapping(.json)` 给出电压/功耗/时钟/combiner/接口的编号与
  顺序，`wrapper_connect.svh` 按此把 DUT 端口连到 TB 层次：
  - 每个 AXI/AMBA 数据接口：`g_interface[i].master/slave.u_if.<protocol>.u_if.*`
  - 每个功耗域 P-Channel：`g_p_domain[i].u_p_domain.pch_if.{PREQ,PACCEPT,PDENY,PSTATE,PACTIVE}`
  - 每个时钟域 Q-Channel：`g_q_domain[i].u_q_domain.qch_if.{qreqn,qacceptn,qdeny,qactive}`
  - sideband：`g_sideband[i].u_sideband.sb_if_i.*`（PMU snapshot、`SPNIDEN/SPIDEN/NIDEN/DBGEN`、
    `CONFIG_SI_ACCESS_SAR` 等）
- 顶层端口形态（具体名称/宽度由配置生成）：各 AXI Slave/Master 通道（AW/W/B/AR/R
  及 user/qos/lock/cache/prot/id/region 等）、LPI P-Channel（`PD_<n>_*`）、
  LPI Q-Channel（`CLK_<n>_Q*`）、sideband、DFT/`ECOREVNUM` 等。
- 生成配置中的 `test_configuration.svh` 描述路由器参数：接口类型/时钟域、
  xSNI（如地址区域、striping、路由 path、电源/时钟域映射）、时钟频率与
  `clock_domain_pair` 同步关系等，是理解地址映射与跨时钟域行为的重要入口。

## 3. 文件列表与读 RTL 的入口

- 顶层与 DUT 文件列表：`CONFIG/<top>.vc`
  - 公共库/package（`shared/verilog/arachne_*_pkg.sv`、crp、pmu、crb、idm、
    pcdc、models 等）
  - 各实例 wrapper（如 `amni_m_00x_*.sv`、`asni_s_00x_*.sv`、
    `u_merged_pcdc0_0x_upstream/downstream_*.sv`、`u_R*_lid*_*.sv`、
    `u_serdes_*.sv`、`cfgni_*.sv`）
  - 顶层 `<top>.sv`
- 公共 package 提供协议常量与参数：`arachne_*_pkg.sv`、
  `arachne_crb_constants_pkg.sv`、`arachne_*_crb_pkg.sv`
- 寄存器模型：生成 `nci_register_top.svh` 与
  `execution_tb/verilog/shared/nci_register_banks/{global,vd,pd,cd,asni,hsni,amni,hmni,pmni,pmu}_registers.svh`
- TB 与 DUT 的端口对应关系：`<cfg_dir>/wrapper_connect.svh` + `interface_mapping`

## 4. 待积累方向（后续在此扩展）

以下主题尚未系统分析，后续按需新增独立文件，不要堆进本页：
- 各 NI 模块（ASNI/AMNI/PMNI/HSNI/CFGNI）数据通路、握手与 credit 机制
- CRB/CRP 时钟/复位/LPI Q-Channel/P-Channel 状态机与交互
- PCDC 域交叉与低功耗握手
- 寄存器模型与软件发现/配置网络（CFGNI）
- 路由/地址解码（router、xSNI region、striping/hash）
- NoC 参数引擎/Sticho 配置项含义（生成流程见 `../flow/socrates-build-and-gen.md`）
