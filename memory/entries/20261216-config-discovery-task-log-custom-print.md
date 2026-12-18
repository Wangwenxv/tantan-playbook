---
id: MEM-20261216-config-discovery-task-log-custom-print
title: "配置发现任务日志页不显示 print/logger，自定义日志写入方式"
status: verified
type: answer
products: ["配置发现"]
repos: ["cc-automation"]
aliases: ["配置发现 任务日志 不打印", "代码里 print 日志不显示", "任务日志 自定义日志", "self.errors 任务日志", "配置发现执行日志 打印不出来"]
scope: "配置发现（cc-automation）任务详情→任务日志页；按当前检出 4.5.8 系列源码核对（正式任务 is_test=False，protocol/job 插件执行链路，页面查询 task_history_log）"
not_applicable: "配置管理中心（cc-portal）页面/操作日志；要求把主机脚本 stdout 或后台应用诊断日志显示在任务日志页；未确认客户版本时需复核对应版本源码；外部 cc-plugin-fixture 新协议的额外日志约定未核实"
last_confirmed: 2026-12-16
confirmation: "支持人员提供最终群回复并确认‘相当于已采用’（未告知对方反馈或问题是否解决）"
km_links: ["https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/32df091b7f894a08be4f42ee01e692c4"]
source_record: "records/2026-12-16-配置发现任务日志打印.md"
---

# 配置发现任务日志页不显示 print/logger，自定义日志写入方式

## 典型问法

- 配置发现这个界面可不可以代码里面打印出执行日志？我试了几下没打印出来，是不是配置问题？
- 插件/平台代码里 `print()`、logger 加的日志在任务日志页看不到。
- 怎么让自定义日志出现在配置发现任务详情的「任务日志」里？

## 已确认答复（可复用）

> 这个「任务日志」页不显示插件或平台代码里的 `print()`、应用 logger、作业脚本 stdout，当前代码也没有控制这页日志的配置开关。要让自定义内容出现在这里，插件入口类试试把内容加到 `self.errors`（执行结束应该会被收集并写入任务日志）。

补充口径（供继续追问时使用，仍以核对现场版本/插件类型为准）：

- 只有正式任务（`is_test=False`）写「任务日志」；调试任务走调试日志，不出现在该页。
- Clean 阶段的 `create_log` 当前不落任务日志；插件 `self.errors` 由执行结束时批量写入（`TestStage.Collect`）。
- job 插件脚本自身的 stdout 在「作业日志」tab（仅 job 类型显示），不在「任务日志」，且脚本 stdout 要供清洗逻辑解析 JSON。
- 平台后端代码要写任务日志，需通过任务日志管理器 `create_log` / `bulk_create_log`，不能只 `print`/`logger`。

## 结论要点 / 但不外发的内部依据

- 「任务日志」页只读取 `task_history_log` 表；没有 stdout/stderr 抓取，`LOG_LEVEL` 只作用于应用日志。
- 截图中的 `[开始]=>`、`[protocol]开始/结束...` 来自流水线步骤和 `execute_plugin_step` 装饰器写入的结构化任务日志，不是插件 `print`。
- 插件入口类的 `self.errors` 在 protocol 插件执行、job 插件清洗路径被收集，`step_execute_plugin` 调 `record_errors()` 批量写入任务日志；普通字符串原样保存并展示。
- KM《配置发现插件开发说明》中入口类示例也使用 `self.errors`，与当前源码收集链路一致；文档更新于 2022-10-13，较旧，具体调用链以本轮源码为准。

## 依据

- KM：`配置发现插件开发说明`（AIOPS-鲸石 / 鲸石-配置发现FAQ / 配置发现插件开发说明，更新于 2022-10-13，原文：https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/32df091b7f894a08be4f42ee01e692c4 ）——插件入口类示例约定 `self.errors`（`self.errors = logic.errors`）。
- 代码：`cc-automation dev/4.5.8/wangwenxu @ 4eba0479d`（客户版本未确认）：
  - `home_application/app_s/task_manage/domains/task_history/services/view_server.py:232-258`、`home_application/app_s/task_manage/domains/abstract/models/task_history_log.py:10-28`：任务日志查询与渲染只来自 `task_history_log`。
  - `home_application/app_s/task_manage/domains/task_history/api.py:23-31`、`.../task_history/services/log_manager.py:29-47,50-70,101-121`：正式/调试任务日志管理器分流；`is_test=True` 与 `stage=Clean` 在 `create_log` 直接 return；`bulk_create_log` 不做 stage 过滤。
  - `home_application/drivers/decorate/execute_plugin_step.py:26-56`、`plugin/log_codes.py:72-95`、`home_application/app_s/task_manage/log_codes.py:69-96`：步骤前后日志模板。
  - `home_application/drivers/workers/skills/plugin_execute/protocol.py:63-104`、`.../plugin_execute/job.py:161-170`、`plugin/api/importer.py:90-111`、`home_application/drivers/workers/steps/common.py:130-141`、`.../plugin_execute/base.py:28-31`、`src/packages/logs/registry.py:91-93,117-137`：插件 `self.errors` 收集并批量写入任务日志，字符串原样渲染。
  - `home_application/drivers/workers/steps/common.py:190-200`、`home_application/drivers/workers/pipline.py:104-132`：平台执行代码通过 `task_log_manager` / `self.log` 写任务日志。
  - `src/packages/logs/logger.py:1-4`、`config/default.py:416-419`：应用 logger 与 `LOG_LEVEL` 不写任务历史表。
  - `ui/src/views/task/history/_log.vue:32-36,53-58,107-109`、`home_application/app_s/task_manage/domains/abstract/services/view_server.py:106-137`、`home_application/drivers/workers/skills/plugin_execute/job.py:161-169`：作业日志 tab 仅 job 类型显示，数据来自作业平台 `log_content`。

## 使用边界

- 适用于：配置发现（cc-automation）任务详情「任务日志」页为什么看不到自定义 print/logger，以及插件入口类 `self.errors`、平台代码 `task_log_manager` 的写入方式。
- 不适用于/需重新查：配置管理中心（cc-portal）操作日志；不同版本或重构后的任务执行/日志实现；外部 `cc-plugin-fixture` 新协议插件是否另有日志接口；对方未确认插件类型/正式或调试任务/具体改动位置时，不要断言其没打印的唯一原因。
- 若后续出现版本变化、插件日志机制调整或新证据与本文冲突，以新一轮源码/现场证据为准并更新或替代本卡。

## 确认与变更记录

- 2026-12-16：支持人员提供最终回复并确认“相当于已采用”，新建卡片；未确认对方问题是否解决。
