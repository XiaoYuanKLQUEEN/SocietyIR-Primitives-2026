# ssinfra · SocietyIR v1.3 社会模拟原语数据集（2026 版）

本压缩包完整收录 `ssinfra` 社会模拟原语标准（`SocietyIR v1.3`）的 Schema 规范、AGIL 四域策略包、10 个跨学科基准/范例世界、真实 GPU 实测轨迹、科研人员逐步填写手册（含 5 步好/坏例子对照），以及完整的 K1–K14 纯整数原语内核与编译器源码。

## 目录说明

- `01_schema/`
  - `societyir_v1.schema.json`：SocietyIR v1.3 正式 JSON Schema 定义
  - `schema_catalog.json`：7 层 / 5 步完整原语字段目录（196 字段、必填/选填、缺省值、中英自然语言释义）
  - `SocietyIR_Hierarchical_Schema_Guide.md`：分层原语字段详细说明文档
- `02_agil_packs/`
  - `domain_A.json`（经济/资源分配）、`domain_G.json`（政策/集体治理）、`domain_I.json`（社交/舆论传播）、`domain_L.json`（文化/规范信任）四大社会学域开箱即用原语与行为策略包
- `03_benchmarks/`
  - 7 个经典跨学科基准世界（含 WonderEcon 5 市场 156 智能体宏观经济 `6/6` 规律通过、医保报销改革、小红书信息流、舆论复杂传染、TwinMarket 股票撮合、劳动住房匹配、奥斯特罗姆公共治理）+ `examples/` 3 个社会现象范例 + `run_all_benchmarks.py`
- `04_traces_and_real_gpu_runs/`
  - `demo_traces.json`：完整可回放模拟轨迹（含真实 GPU 轨迹与 3 大 AGIL 世界）
  - `custom_schema_real_gpu_e2e_2026.json`：Google Colab Tesla T4 + `Qwen/Qwen2.5-3B-Instruct` 端到端实测记录（325 次真实推理，错峰充电 ATE +54.73pp，双式账本零漂移）
- `05_handbook/`
  - `SocietyIR_社会原语设计与逐步填写手册_2026.docx`（Word 精排分享版）
  - `SocietyIR_Primitive_Design_Guide_2026.html`（离线图文网页版，含 5 步「好例子 vs 坏例子」红黑对照，浏览器打开可直接打印 PDF）
  - `SocietyIR_Primitive_Design_and_StepByStep_Guide_2026.md`（Markdown 原文）
  - `YuLan_OneSim_and_WonderEcon_Integration_Report.md`（WonderEcon 集成验证报告）
- `06_reference_engine/societyir/`
  - 完整的 `SocietyIR v1.3` 原语内核（K1–K14）、行为算子、自然语言编译器与 7 阶段确定性仿真引擎源码（不含 80MB 人口库大文件，人口库请见独立压缩包 `SSInfra-CN-Personas-2026_v5.0_人口数据集.zip`）

- 开源仓库：https://github.com/XiaoYuanKLQUEEN/ssinfra
- 在线演示：https://ssinfra.pages.dev
