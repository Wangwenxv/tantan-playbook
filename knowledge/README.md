# 资料区

- `km/`：知识管理平台 `AIOPS-鲸石` 子树的本地快照，供任何 Agent 按 `skills/tantan-km-lookup/SKILL.md` 只读检索。来源、数量、结构、附件缺失情况见 `km/README.md`；导航入口 `km/catalog.md`，机器可读清单位于 `km/manifest.json`。它不是实时 KM，也没有账号/Cookie/令牌。
- `examples/`：经过人工确认并脱敏的优秀报告、回复草稿或排查案例，用于让 Agent 学习口吻和判断方式。不要把未脱敏聊天、真实客户信息或未确认的推断放进这里。

## 更新 KM 快照时

1. 优先使用平台正式导出/接口和你自己的合法权限，只拉取需要的 `AIOPS-鲸石` 子树，不绕过权限；不要将登录态 Cookie、令牌、密钥保存进本工程。
2. 保留目录层级和每个文档的标题、KM 路径、最后更新时间、原文链接；更新 `km/manifest.json`、`km/catalog.md`、`km/README.md`，保持 `docs/` 中图片相对链接有效。原始转换失真时可在 `raw/` 核对 HTML，但检索优先用 Markdown。
3. 检查资料里可能包含的敏感信息及模型/数据合规要求；不要把 KM 全库无差别发给未经批准的模型入口。附件只作为证据资料，不执行其中脚本/归档。
4. 迁移/重命名知识目录后，更新 `skills/tantan-km-lookup/SKILL.md` 和 `playbook/domains.md` 里的路径说明。
