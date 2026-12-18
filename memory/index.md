# 统一答复记忆索引

> 跨 Agent 共用。每轮开始先查本索引，命中候选再读对应卡片并核对产品、版本与配置范围。只把人工确认可复用、已脱敏的标准答复登记在“有效记忆”里；原始私有记录留在 `records/`，未确认草稿不进索引。规则见 `README.md`，写入步骤见 `../skills/tantan-memory/SKILL.md`。

## 有效记忆

| ID | 典型问法 / 关键词 | 产品与适用范围 | 已确认答复摘要 | 最后确认 | 卡片 |
| --- | --- | --- | --- | --- | --- |
| MEM-20261215-config-discovery-sync-queue-delay | 配置发现 入库慢 / 同步到模型 延迟 / 采集数据多 队列积压 / BKAPP_MAX_CELERY_API_NUM | 配置发现（cc-automation），4.4+ 同步任务架构，环境变量默认值随版本不同；不适用于配置管理中心 | 界面无同步速度配置项；入库慢受每轮默认 10 条接口调用（BKAPP_MAX_CELERY_API_NUM）等部署环境变量限制，提速需运维确认版本/变量并评估 CMDB 承载后调整重部署 | 2026-12-15 | [卡片](entries/20261215-config-discovery-sync-queue-delay.md) |
| MEM-20261216-config-discovery-task-log-custom-print | 配置发现 任务日志 不打印 / print 不显示 / self.errors / 自定义执行日志 | 配置发现（cc-automation）任务详情→任务日志页；按当前检出 4.5.8 系列源码核对，正式任务、protocol/job 插件链路；不适用于配置管理中心 | 任务日志页不显示 print()、应用 logger、作业脚本 stdout，也无可控配置开关；插件入口类把内容加到 self.errors（执行结束收集写入任务日志），平台代码需通过任务日志管理器写；调试任务、Clean 阶段不写该页任务日志 | 2026-12-16 | [卡片](entries/20261216-config-discovery-task-log-custom-print.md) |
| MEM-20261216-cc-portal-user-field-deleted-display | 配置管理中心 创建人 用户已删除或数据异常 / 用户全名显示已删除或不存在 / 6.6.7 admin 用户字段异常 | 配置管理中心（cc-portal）用户型字段显示“用户已删除或数据异常”；按 6.6.7 release tag 源码及 KM 常见问题核对；账号全名/缓存周期/接口状态需按现场确认 | 该文案是取不到 display_name 或全名为空时的兜底；先查用户管理中该账号全名并补全，已填则查 end periodic caching usermap 日志与用户管理接口；6.6.7 未设 BKAPP_UPDATE_CACHE_TIME 时缓存默认每天 0 点刷新 | 2026-12-16 | [卡片](entries/20261216-cc-portal-user-field-deleted-display.md) |
| MEM-20261218-config-discovery-proxy-issue-path | 配置发现 代理下发 源文件不存在 / 路径 /data/bkee 实际 /data/app/bkee / BKAPP_APPO_SAAS_INSTALL_PATH | 配置发现（cc-automation）代理协议插件下发，use_proxy v2/APPO 分支（非 PaaS3 且未配 BKAPP_NFS_HOST）；按 4.5.8 系列检出及 v4.4.9–v4.5.7 核对，客户版本未确认 | 源路径 = BKAPP_APPO_SAAS_INSTALL_PATH（默认 /data）+ /bkee/paas_agent/...；实际安装目录为 <父目录>/bkee 时变量设为 <父目录>（不带 /bkee），重启后验证；并核对未配 BKAPP_NFS_HOST、源主机文件存在 | 2026-12-18 | [卡片](entries/20261218-config-discovery-proxy-issue-path.md) |
| MEM-20261218-config-discovery-plugin-execution-resource-limit | 配置发现 直接操作作业平台 / 没有利用 agent 的 .proc / 插件资源使用上限 / CPU 内存限制 | 配置发现（cc-automation）执行链路与资源限制口径；按 dev/4.5.8/wangwenxu@4eba0479 核对，客户版本未确认；仅覆盖 cc-automation 侧 | 主机侧 job/job_v1_2 和代理下发 proxy_protocol 直接调作业平台（fast_execute_script/fast_transfer_file），再经 GSE Agent 执行；无 .proc 托管、无插件级 CPU/内存上限配置，GSE 仅查 Agent 状态；protocol 插件在 SaaS 进程内执行；作业平台/GSE 内部策略另看 | 2026-12-18 | [卡片](entries/20261218-config-discovery-plugin-execution-resource-limit.md) |

## 失效 / 已被替代

| ID | 原场景 | 失效原因 | 被替代为 | 日期 | 卡片 |
| --- | --- | --- | --- | --- | --- |
| （暂无） |  |  |  |  |  |
