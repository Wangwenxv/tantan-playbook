---
id: MEM-20261218-config-discovery-plugin-execution-resource-limit
title: "配置发现插件走作业平台执行，不使用 GSE Agent .proc 托管，也无插件资源上限配置"
status: verified
type: answer
products: ["配置发现"]
repos: ["cc-automation"]
aliases: ["配置发现 直接操作作业平台", "配置发现 没有利用 agent 的 .proc", "插件资源使用上限", "插件 CPU 内存 限制", "fast_execute_script fast_transfer_file", "protocol 插件 SaaS 进程执行", "GSE 进程托管"]
scope: "配置发现（cc-automation）插件执行链路与资源限制口径；按 dev/4.5.8/wangwenxu @ 4eba0479 检出核对（客户版本未确认）；主机侧 job/job_v1_2、代理下发 proxy_protocol 走作业平台，protocol 系列在 SaaS 进程内执行；仅说明 cc-automation 侧行为"
not_applicable: "作业平台 / GSE 侧内部脚本执行策略与资源限制；配置管理中心（cc-portal）；具体客户版本或分支差异未确认；把 protocol 服务端协议插件也算作走作业平台/下发主机"
last_confirmed: 2026-12-18
confirmation: "支持人员回复‘可以，采用了’（明确确认采用本轮回复草稿；未告知实际发送或对方反馈）"
km_links:
  - "https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/c995550585bf41ccb798b711c896ad05"
source_record: "records/2026-12-18-配置发现插件执行与资源上限.md"
---

# 配置发现插件走作业平台执行，不使用 GSE Agent .proc 托管，也无插件资源上限配置

## 典型问法

- 咱们配置发现是直接操作的作业平台对吧，没有利用 Agent 的 `.proc` 文件托管管理插件资源使用上限？
- 配置发现插件执行会不会受 GSE Agent 进程托管/cgroup 资源限制？有没有 CPU/内存上限配置？
- 配置发现是怎么在主机上跑采集脚本的，走作业平台还是直接下发 Agent？

## 已确认答复（可复用）

> 主机侧是这样：配置发现的 job / job_v1_2 插件和代理下发（proxy_protocol）都是直接调作业平台接口，脚本走 `fast_execute_script`，文件下发走 `fast_transfer_file`，然后由作业平台经 GSE Agent 在主机上执行。
>
> 配置发现这边没有用 GSE Agent 的 `.proc` / 进程托管，也没有给插件配置 CPU、内存这类资源上限的参数，只有脚本超时、并发数、批量主机数这些；GSE 接口在配置发现里只用来查 Agent 在线状态。
>
> 补充一点：protocol（服务端 API/协议）类插件是在配置发现 SaaS 进程里直接跑的，不走作业平台也不下发主机。至于作业平台 / GSE 执行脚本时自身有没有资源限制，要看作业平台和 GSE 侧。

## 结论要点 / 但不外发的内部依据

- 插件执行按 `execute_type` 分派：`job` / `job_v1_2` 调作业平台脚本执行，`proxy_protocol` 先作业平台文件分发再执行脚本，`protocol` / `protocol_v1_2` / `protocol_v1_3` 在 cc-automation 进程内导入并执行插件类。
- cc-automation 对 GSE 的实际调用只有查 Agent 状态（`get_agent_status` / `list_agent_info`）；未发现对 GSE 进程托管类接口或 `.proc` 文件的读取/写入。
- 可调限制为任务/脚本超时、主机数、worker 数、作业平台 API 并发等；任务模型与插件模型无 CPU/内存/进程资源上限字段。
- 作业平台与 GSE 内部是否另有限制不在本仓库，未核对，不能据此断言“绝对没有资源限制”。

## 依据

- 代码：`cc-automation dev/4.5.8/wangwenxu @ 4eba0479d`（客户版本未确认）：
  - `src/shared/vocabulary.py:35-43`、`home_application/drivers/workers/skills/plugin_execute/__init__.py:41-48`：执行类型与执行器映射。
  - `home_application/drivers/workers/skills/plugin_execute/job.py:72-76,231-281`：构造 `JobScriptExecuteParam`（超时、执行账号）并按 `MAX_JOB_API_NUM` 批量提交。
  - `home_application/drivers/workers/skills/plugin_execute/proxy_protocol.py:92-118,130-163`：作业平台文件分发 + 解压/执行脚本。
  - `home_application/drivers/adaptors/job_run.py:52-78`、`src/cc_auto/adapters/job.py:98-135`：调用作业平台 `fast_execute_script` / `fast_transfer_file`。
  - `home_application/drivers/workers/skills/plugin_execute/protocol.py:16-32,63-104`：protocol 插件在 SaaS 进程内直接执行。
  - `core/infra/comp/third_party/gse/client.py:22-37`、`core/base/domains/host/daos.py:30-34`、`apps/plugins/observability/health/checker/bk_gse.py:11-19`、`plugin_execute/job.py:187-197`：GSE 仅查询 Agent 状态/过滤失联主机。
  - `config/default.py:51-78,119-129`、`home_application/app_s/task_manage/domains/task/models.py:43`、`plugin/domains/plugin_stuff/model.py:13-61`：仅超时/并发/主机数等限制，无资源上限字段。
- KM：`插件执行时显示job平台脚本执行失败或超时，问题点定位方法`（更新于 2022-08-11，[原文链接](https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/c995550585bf41ccb798b711c896ad05)）说明插件任务会调作业平台、可在作业平台快速执行脚本复现；文档较旧（4.3.x 时期），仅作辅助口径。

## 使用边界

- 适用于：解释配置发现（cc-automation）插件执行链路、是否使用 GSE `.proc` 托管、是否有插件 CPU/内存资源上限配置等架构口径。
- 不适用于/需重新查：作业平台或 GSE 自身的脚本执行策略/资源限制；配置管理中心；不同版本重构后的执行类型映射；需要确认客户现场作业平台/GSE 具体配置时另行核对。
- 若后续版本改变执行方式或新证据与本文冲突，以新一轮源码/现场证据为准并更新或替代本卡。

## 确认与变更记录

- 2026-12-18：支持人员回复“可以，采用了”，新建卡片（未确认对方实际发送或反馈）。
