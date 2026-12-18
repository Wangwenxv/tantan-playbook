---
id: MEM-20261218-config-discovery-proxy-issue-path
title: "配置发现代理下发报源文件不存在，源路径为 /data/bkee 与实际安装目录不一致"
status: verified
type: answer
products: ["配置发现"]
repos: ["cc-automation"]
aliases: ["配置发现 下发文件 路径 /data/bkee", "代理下发 source file is not exist", "BKAPP_APPO_SAAS_INSTALL_PATH", "实际路径 /data/app/bkee", "paas_agent apps projects USERRES 路径不对", "use_proxy 插件下发路径配置"]
scope: "配置发现（cc-automation）代理协议（proxy_protocol）插件下发；走 use_proxy v2/APPO 分支（IS_OPEN_V3 为假、未配置 BKAPP_NFS_HOST），作业平台报源文件形如 /data/bkee/paas_agent/apps/projects/{APP_ID}/code/{APP_ID}/USERRES/use_proxy_{APP_ID}/...；按 4.5.8 系列检出及 v4.4.9–v4.5.7 标签核对，客户版本未确认"
not_applicable: "配置管理中心（cc-portal）；PaaS3/BK-REPO 分支（IS_OPEN_V3 为真，路径为 bk-repo 项目/桶路径）；已配置 BKAPP_NFS_HOST 时走固定 /data/bkee/public/nfs/saas/{APP_ID} 分支（无可调环境变量）；其他报错（如 fast_transfer_file 内部服务器异常、权限失败）"
last_confirmed: 2026-12-18
confirmation: "支持人员确认上一轮建议回复已采用（未告知实际发送正文或对方反馈）"
km_links: []
source_record: "records/2026-12-18-配置发现代理下发路径.md"
---

# 配置发现代理下发报源文件不存在，源路径为 /data/bkee 与实际安装目录不一致

## 典型问法

- 配置发现下发文件时找的路径是 `/data/bkee/...`，我实际路径是 `<安装父目录>/bkee`，需要配置哪个环境变量？
- 代理下发失败：`the source file [/data/bkee/paas_agent/apps/projects/.../USERRES/use_proxy_.../xxx.tar.gz] is not exist`，是不是要配 `BKAPP_APPO_SAAS_INSTALL_PATH`？
- 蓝鲸安装目录不在 `/data/bkee` 时，代理下发源路径怎么改？

## 已确认答复（可复用）

> 是，需要配 `BKAPP_APPO_SAAS_INSTALL_PATH`。代码里下发源文件的路径是 `BKAPP_APPO_SAAS_INSTALL_PATH`（默认 `/data`）拼 `/bkee/paas_agent/apps/projects/...` 得到的，所以默认会去 `/data/bkee/...` 找。实际蓝鲸安装目录是 `<安装父目录>/bkee`（例如 `/data/app/bkee`）时，把环境变量 `BKAPP_APPO_SAAS_INSTALL_PATH` 改成 `<安装父目录>`（例如 `/data/app`），**不要**写成 `<安装父目录>/bkee`（代码会自动再拼 `/bkee`），改完重新部署/重启 cc-automation 后再触发一次下发。
>
> 另外确认环境里没有配置 `BKAPP_NFS_HOST`：配了的话会走另一条固定 `/data/bkee/public/nfs/saas/...` 的路径，不受该变量控制。同时建议在源主机上确认对应 `USERRES/use_proxy_...` 目录下确实生成了压缩包。

## 结论要点 / 但不外发的内部依据

- 代理下发把插件打包到容器内 `/data/app/code/USERRES/use_proxy_{APP_ID}/{plugin_id}/{task_id}/{tar}`（`NFS_CONTAINER_ROOT` 固定），再把物理路径交给作业平台文件分发。
- 物理路径两种：配了 `BKAPP_NFS_HOST` → 固定 `/data/bkee/public/nfs/saas/{APP_ID}`；未配 → `{BKAPP_APPO_SAAS_INSTALL_PATH}/bkee/paas_agent/apps/projects/{APP_ID}/code/{APP_ID}/USERRES`。
- 报错路径带 `paas_agent/apps/projects`，说明走的是未配 `BKAPP_NFS_HOST` 的 APPO 分支，且默认 `/data` 与实际安装目录不一致。
- 环境和版本需现场确认；若修改变量重启后仍失败，需先在源主机确认 tar 是否真的生成，不能只靠改环境变量判断。

## 依据

- 代码：`cc-automation dev/4.5.8/wangwenxu @ 4eba0479d`（客户版本未确认）：
  - `config/default.py:31-42`：`NFS_CONTAINER_ROOT`、`NFS_HOST`、`APPO_SAAS_INSTALL_PATH`（env `BKAPP_APPO_SAAS_INSTALL_PATH`，默认 `/data`）、`NFS_HOST_ROOT_IN_APPO`、`NFS_HOST_ROOT_IN_NFS`、`JOB_FILE_SOURCE_CODE`。
  - `plugin/core/plugin_use_proxy/manager.py:12-17`、`plugin/core/plugin_use_proxy/paas/v2.py:11-33`：`IS_OPEN_V3` 分流，v2 打包与返回路径逻辑。
  - `plugin/api/use_proxy.py:6-9`、`home_application/drivers/workers/skills/plugin_execute/proxy_protocol.py:92-118`：返回路径交给作业平台 `transfer_file` 的 `source_file_paths`。
  - `src/cc_auto/config/job.py:27-58`：JOB 文件源类型与源主机解析（优先 `NFS_HOST`）。
  - 只读对比 `v4.4.9`、`v4.5.0`、`v4.5.5`、`v4.5.7` 的 `config/default.py`，同段路径配置一致。
- KM：本地快照未检索到直接说明该变量/报错路径的文档；以上为源码事实。

## 使用边界

- 适用于：配置发现代理协议插件下发，作业平台报源文件不存在，路径形态为 `/data/bkee/paas_agent/apps/projects/.../USERRES/use_proxy_...`，且现场蓝鲸安装目录与实际不一致。
- 不适用于/需重新查：配置管理中心；PaaS3 / bk-repo 分支（`IS_OPEN_V3` 为真，无此路径）；已配 `BKAPP_NFS_HOST` 的固定 NFS 路径分支；其他下发报错。客户版本、实际环境变量和文件生成情况需现场复核。
- 若后续版本调整路径拼接逻辑或新证据与本文冲突，以新一轮源码/现场证据为准并更新或替代本卡。

## 确认与变更记录

- 2026-12-18：支持人员确认“上一条已采用”，新建卡片（未确认对方是否已反馈解决）。
