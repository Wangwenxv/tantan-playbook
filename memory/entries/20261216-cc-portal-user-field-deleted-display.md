---
id: MEM-20261216-cc-portal-user-field-deleted-display
title: "配置管理中心用户字段显示“用户已删除或数据异常”的排查口径"
status: verified
type: answer
products: ["配置管理中心"]
repos: ["cc-portal"]
aliases: ["配置管理中心 创建人 用户已删除或数据异常", "cc-portal admin 用户字段 异常", "配置管理中心 用户名显示 用户已删除", "用户全名 显示已删除或不存在", "用户已删除或数据异常 6.6.7"]
scope: "配置管理中心（cc-portal）用户型字段（如创建人）显示“用户已删除或数据异常”；按 6.6.7 发布 tag 源码及 KM 常见问题核对；现场账号全名、缓存刷新周期与用户管理接口状态需按环境确认"
not_applicable: "配置发现（cc-automation）用户字段或任务问题；其他产品/页面的“数据异常”提示；已确认的代码缺陷判断（本口径不证明版本 bug）；未按现场版本和环境变量确认前不要断言具体刷新周期或根因"
last_confirmed: 2026-12-16
confirmation: "支持人员确认采用本轮建议回复草稿（‘可以，采用了’，未提供修改版；未告知对方反馈或问题是否解决）"
km_links: ["https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/f18896e97a834f28afbdb1f82ea14105"]
source_record: "records/2026-12-16-配置管理中心用户字段显示异常.md"
---

# 配置管理中心用户字段显示“用户已删除或数据异常”的排查口径

## 典型问法

- 配置管理中心某个版本的“创建人”等用户字段都显示 `admin(用户已删除或数据异常)`，是什么原因？
- 页面里用户字段显示“用户已删除或数据异常”，是用户被删了吗？
- 配置管理中心 6.6.7 所有资源的创建人/用户字段异常怎么排查？

## 已确认答复（可复用）

> 这个提示是配置管理中心映射“创建人”等用户字段时的兜底文案：当用户管理里该账号的全名（`display_name`）为空，或缓存/接口没有取到时会这样显示。请先在蓝鲸用户管理确认 `<用户名>`（如 admin）的全名是否为空，为空的话补上；如果已经填写，请检查配置管理中心的 `end periodic caching usermap` 日志，以及用户管理接口是否正常（6.6.7 在未配置 `BKAPP_UPDATE_CACHE_TIME` 时缓存默认每天 0 点刷新，补全名后需要等缓存刷新或按运维流程清理缓存后再看）。可参考 KM《配置管理中心常见问题》第 9 节：https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/f18896e97a834f28afbdb1f82ea14105 。如果补全后仍显示，请把用户管理中该账号的全名和配置管理中心相关日志发来，我们继续核对。

复用说明：`<用户名>`、具体版本号按现场替换；“6.6.7 默认每天 0 点刷新”来自该版本源码实际默认值（未设置环境变量时），若现场已设置 `BKAPP_UPDATE_CACHE_TIME` 或版本不同，以现场配置/对应版本源码为准。

## 结论要点 / 但不外发的内部依据

- 该文案并非表示账号一定被删除，而是用户字段映射取不到 `display_name` 时的兜底值。
- 代码还会先读 Redis `UserMap` 缓存，缓存未命中再查用户管理 `list_users`；两者都取不到或 `display_name` 为空都会触发文案。
- 6.6.7 默认缓存周期存在配置覆盖：`config/default.py:474` 的 `0,*,*,*,*` 被 `core/settings_core.py:116` 的 `0,0,*,*,*` 覆盖（来自 `config/default.py:541` 的 import *），未设置 `BKAPP_UPDATE_CACHE_TIME` 时实际默认每天 0 点刷新；这与 KM 的每小时整点口径不一致，现场环境变量待确认。
- 尚未确认现场 `admin` 全名、缓存状态、接口返回、日志与复现；不能据此认定为 6.6.7 版本缺陷。

## 依据

- KM：`配置管理中心常见问题`（AIOPS-鲸石 / 鲸石-配置管理中心FAQ / 配置管理中心常见问题，更新于 2026-02-06 14:08:16，原文：https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/f18896e97a834f28afbdb1f82ea14105 ）第 9 节“用户全名显示已删除或者不存在”：用户管理里是否有全名、为空默认显示“用户已删除或数据异常”；全名从缓存读取、查 `end periodic caching usermap`；`BKAPP_UPDATE_CACHE_TIME=0,*,*,*,*`。文档早于 6.6.7，缓存周期与当前源码存在差异。
- 代码：`cc-portal 【R】6.6.7（detached）@ 06bf71eb6cee0f363422395cec452156256fadc7`（客户版本由聊天明确为 6.6.7）：
  - `core/base/domains/obj/services/field_mapping.py:227-266`：`UserMappingProcessor` 兜底文案及 `mapping_dict.get(...) or self.null_value`。
  - `core/base/domains/obj/services/field_mapping.py:268-291`：先读 `UserMap`，未命中调用用户管理 `list_users` 查 `username,display_name`。
  - `core/infra/app/cases/cache/usr.py:14-37`：`UserMap` 缓存拉取 `username,display_name`（状态 `NORMAL`）。
  - `core/infra/app/tasks.py:14-26`、`core/infra/app/services/cache.py:15-37`：周期刷新 `UserMap` 与日志关键字。
  - `config/default.py:474,541`、`core/settings_core.py:116`：默认刷新周期被 settings_core 覆盖为 `0,0,*,*,*`。

## 使用边界

- 适用于：配置管理中心（cc-portal）用户型字段（创建人等）显示“用户已删除或数据异常”的初步排查；6.6.7 口径已按发布 tag 核对，其他版本需复核源码与默认配置。
- 不适用于/需重新查：配置发现（cc-automation）的同类显示；其他“数据异常”报错或权限/组织字段（组织字段对应文案为“组织已删除或数据异常”，需另查）；未确认现场账号数据、环境变量、日志前不要断言根因或缓存刷新周期；不能据此确认修复或版本缺陷。
- 如果本轮新信息与这里冲突：以新一轮 KM/对应版本源码/现场确认优先，并更新或替代本卡。

## 确认与变更记录

- 2026-12-16：支持人员确认采用回复草稿（“可以，采用了”），新建卡片；未确认对方反馈或问题是否解决。
