---
id: MEM-20261215-config-discovery-sync-queue-delay
title: "配置发现采集量大导致同步入库延迟，可调配置说明"
status: verified
type: answer
products: ["配置发现"]
repos: ["cc-automation"]
aliases: ["配置发现 入库慢", "配置发现 同步到模型 延迟", "采集数据多 同步队列 积压", "BKAPP_MAX_CELERY_API_NUM", "同步入库 延迟 几小时"]
scope: "配置发现（cc-automation）同步队列入库延迟，4.4 及以上同步任务架构；环境变量默认值随版本不同（当前 checkout 4.5.8 系列默认 BKAPP_MAX_CELERY_API_NUM=10、BKAPP_MAX_CELERY_QUEUE_NUM=1000），使用前需确认客户版本与现场配置"
not_applicable: "配置管理中心（cc-portal）页面/模型/导出问题；采集阶段本身超时或任务卡住；已知版本低于 4.4（同步模块重构前实现可能不同，需重新查对应版本源码）"
last_confirmed: 2026-12-15
confirmation: "支持人员确认已采用本轮答复（未提供修改版或实际发送正文）"
km_links: ["https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/e5004f85a8454fef941d80b22435bd82"]
source_record: "records/2026-12-15-配置发现同步入库延迟.md"
---

# 配置发现采集量大导致同步入库延迟，可调配置说明

## 典型问法

- 配置发现采集到数据很多，12 点采集的进入队列，同步到模型之后延迟到 5 点才能入库，有什么配置可以调一下吗？
- 配置发现同步到模型入库太慢/队列积压，有没有参数可以调大同步速度？
- 配置发现录入 CMDB 延迟几个小时，是哪里配置问题吗？

## 已确认答复（可复用）

> 配置发现界面上没有直接调同步速度的配置项：同步配置界面只能设创建/更新/创建关联是“自动同步”还是“人工确认”，任务上的“同步优先级”只影响多个同步任务谁先处理，不提高单任务入库速度。
>
> 入库慢是同步队列消费速度受部署参数限制：接口调用每轮默认只取 10 条待调用（环境变量 `BKAPP_MAX_CELERY_API_NUM`，不同版本默认值可能不一样），处理完再自动下一轮，所以采集量一大就会排队几个小时。
>
> 要提速需要运维确认客户版本号和现场这个变量 `BKAPP_MAX_CELERY_API_NUM`（以及 `BKAPP_MAX_CELERY_QUEUE_NUM`）的当前值，评估 CMDB 接口承载能力后再调大并重新部署生效；直接调大可能把 CMDB 接口打满。麻烦先把版本号给一下，我帮你对下这个版本的具体默认值。

## 结论要点 / 但不外发的内部依据

- 同步结果→接口队列：`sync_result` 周期任务每轮最多取 1000 条同步结果转成 `sync_api` 队列记录，0.5s 后自触发下一轮。
- 接口调用侧是主要吞吐瓶颈：`sync_api` 每轮最多取 10 条待调用记录（`BKAPP_MAX_CELERY_API_NUM` 默认 10），并发执行后 0.3s 自触发下一轮；代码注释说明间隔与 API 网关承载能力有关。
- 环境变量需重启/重新部署生效；可同时看 `BKAPP_MAX_CELERY_QUEUE_NUM`（默认 1000）和 `BKAPP_SYNC_TASK_TIMEOUT`（默认 1200 秒，同步 celery 任务硬超时）。
- 默认值随版本变化：`v4.4.0` 为 500，后为 200，提交 `6b905227`（2026-03-23）调整为 10；`v4.4.9`、`v4.5.6` 为 10。客户版本未确认前不可断言现场默认值。
- 默认 10 条/轮下几十万实例出现数小时延迟与批量相符，属推断，未用现场数据核算。
- 界面项：同步配置界面（全局/模型）只控制自动同步/人工确认与异常实例删除审核；任务同步优先级 P0–P5 仅影响多同步任务排队顺序。

## 依据

- KM：`4.4`（更新于 2026-10-21，原文：https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/e5004f85a8454fef941d80b22435bd82 ）——版本日志“同步模块重构”写“增加录入性能到最低 10w 实例/h”，仅作性能基线背景，未涉及环境变量；本地 KM 快照未检索到 `BKAPP_MAX_CELERY_*` 的说明文档。
- 代码：`cc-automation dev/4.5.8/wangwenxu @ 4eba0479d`：
  - `config/default.py:57-60,112-123`（环境变量默认值）
  - `sync_queue/sync_worker.py:39-60,115-124,138-143,194-195`、`sync_queue/service/api_queue_service.py:23-65`、`sync_queue/events/receivers/sync_result.py:15-23`、`sync_queue/events/receivers/sync_api.py:11-16`、`sync_queue/celery_tasks.py:11-30,33-52`（两段队列与批量、自触发、超时）
  - `scripts/app_desc/spec_version_3/app_desc.yaml:63-68`、`support-files/supervisord.conf:24,34`（`-c 1`、单副本）
  - `home_application/app_s/sync_config/services/global_sync_config.py:10-23`、`sync_config.py:30-61`、`home_application/app_s/task_manage/domains/task_priority/models.py:24`、`sync_queue/service/sync_task_service.py:36-41`（界面配置项范围）
  - 客户版本未确认。

## 使用边界

- 适用于：配置发现（cc-automation）采集量大时同步到模型入库慢，现象为进入同步队列后长时间才录入完成，无集中报错。
- 不适用于/需重新查：配置管理中心（cc-portal）相关问题；3.x/4.3 等 4.4 同步模块重构前版本（需查对应版本代码/默认值）；采集阶段超时、任务卡住、同步实例大量失败重试导致的延迟；客户版本默认值可能不是 10。
- 如果本轮新信息与这里冲突：以本轮 KM/源码/人工新确认优先，并更新或替代本卡。

## 确认与变更记录

- 2026-12-15：由支持人员确认“已采用”本轮答复，新建卡片。
