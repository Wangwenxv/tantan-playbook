# 探探 Playbook · 支持前提工程

这是给配置管理中心 / 配置发现支持人员（探探 Helper）用的**通用前提工程**。它只保存角色与流程约定、领域和版本规则、报告/口吻模板、检索技能、KM 快照、本地处理记录和跨 Agent 统一答复记忆，不是自动化程序，也不绑定 Claude Code、Codex、DSH、WorkBuddy、ZCode 或其他某一个 Agent。

**用法很直接：用你常用的 Agent 在本目录启动或让它读取本目录，然后像平时一样把本轮问题上下文粘贴进去发送。** Agent 从 `AGENTS.md` 知道自己的角色、红线和技能地图；具体规则存在普通 Markdown 中，按需读取，不需要专用启动器、服务或额外安装。

## 目录

```text
tantan-playbook/
├─ AGENTS.md                     # 唯一通用主约定：任何 Agent 先读这里
├─ CLAUDE.md                     # 仅兼容指针：内容只有 @AGENTS.md，不存第二套规则
├─ README.md                     # 本说明：给使用/维护这个工程的人看
├─ playbook/                     # 详细、可人工维护的规则正文
│  ├─ workflow.md                # 分流、源码、复现、人工决策、总结边界
│  ├─ domains.md                 # 术语/产品 → 专用仓库、KM 范围的唯一映射表
│  ├─ version-policy.md          # 版本优先级、整仓切换、memory/stash、证据固定规则
│  ├─ report-template.md         # 使用问题/信息不足/源码问题三类首版报告模板
│  ├─ reply-style.md             # 去 AI 腔、确定性、升级口径、正反例
│  └─ record-template.md         # 每轮默认归档的处理记录与记忆同步模板
├─ skills/                       # 通用纯文本技能，每个子目录一个 SKILL.md
│  ├─ tantan-memory/             # 每轮先召回；默认采用后更新统一记忆
│  ├─ tantan-triage/
│  ├─ tantan-km-lookup/
│  ├─ tantan-code-investigate/
│  ├─ tantan-reply-polish/
│  └─ tantan-summarize/
├─ memory/                       # 跨 Agent 统一长期答复记忆（普通 Markdown）
│  ├─ README.md                  # 召回/确认/写入/失效制度
│  ├─ index.md                   # 每轮先查的索引；初始为空
│  ├─ template.md                # 标准答复卡模板
│  └─ entries/                   # 默认采用后登记、脱敏、可复用的卡片
├─ knowledge/
│  ├─ README.md                  # 资料维护约定
│  ├─ examples/                  # 默认采用/人工确认并脱敏的优秀报告/回复样例
│  └─ km/                        # AIOPS-鲸石 KM 本地快照
├─ records/                      # 每轮默认归档的本地记录（默认不入库）
└─ .gitignore
```

## 为什么这样设计

- **约定与执行者分离**：换 Agent 只相当于换一个能读文件、能搜代码的助手，工作流和知识仍在这个目录里，不需要为每个客户端复制提示词。
- **单一事实来源**：主约定只在 `AGENTS.md`；规则细节只在 `playbook/`；技能正文只在 `skills/`；术语映射只在 `playbook/domains.md`；资料只在 `knowledge/`。改一处，所有能读这个目录的 Agent 同时生效。
- **按需加载，不塞满上下文**：根约定短，技能按场景由 Agent 打开，KM 和源码由它自己检索。不要把整库或整份手册一次性粘进对话。
- **不依赖自动发现**：技能就是带说明的 Markdown 文件。Agent 即使不支持“原生技能自动加载”，只要按 `AGENTS.md` 的触发条件去读对应 `SKILL.md` 就会遵循；支持自动发现的工具当然也可用，但这里不维护工具专属副本或目录。
- **CLAUDE.md 只是门牌**：有的 Agent 只习惯找 `CLAUDE.md`，所以根目录留一个仅含 `@AGENTS.md` 的薄文件，让这类 Agent 也能进入同一套约定，不表示本工程以它为中心。其他 Agent 无论是否自动读 `AGENTS.md`，你只要让它“按本目录 AGENTS.md 工作”即可。

## 你实际怎么用

1. 用常用 Agent 打开本目录（或在本目录启动），让它阅读 `AGENTS.md`。只需要读取本目录和两个代码库的正常权限；切版本需要能在专用仓库执行规定的 Git 命令。
   领域归属是硬约定：**配置发现（采集、队列、同步模型、入库延迟等）查 `cc-automation`；配置管理中心查 `cc-portal`**。消息只提配置发现时不应因为“配置/任务/同步”这些词去看 `cc-portal`；映射与样例在 `playbook/domains.md`。
2. 把一线/二线消息、报错原文或截图、日志、页面信息直接粘贴发送。建议顺带写清你知道的版本、页面/路由、操作步骤和是否已在测试环境复现；不知道的不用硬凑，报告会列缺口。
3. 每轮开始它会先用统一记忆 `memory/index.md` 找相似且按默认采用规则登记过的答复，适用就沿用并在内部报告注明记忆编号；不适用就正常排查。
4. 先看它给的初版报告：
   - 若它判断是纯使用问题，会直接给一版回复草稿（默认采用，不需要你回“采用”）；你发现问题直接说，或说“不是使用问题，继续查源码”。
   - 若需要源码，它会按规则选 `cc-portal` / `cc-automation`、需要时切整仓版本、只读查源码并结合 KM，报告带证据和未知项。
   - **凡是结论在 KM 文档里查得到的，报告和给一线的草稿都会带标题和可点击原文链接**（如 `https://km.cwoa.net/doc/lib/015444e6e7244332b28059d780eede2f/wiki/list/<文档ID>`）；能靠文档自助解决时直接把链接给对方看，减少来回，但不会只丢链接不给结论。
5. **默认采用**：报告和回复草稿交付后默认视为采用，你不需要每次回“采用了”。需要补上下文或指出问题就直接说，它会按反馈修正。每轮有明确可复用结论时会自动归档本地 `records/`，并按脱敏规则写入/更新 `memory/` 标准卡与索引；如果后续发现口径有问题，直接说明，它会修订对应记录和卡片（被推翻的旧卡标 `superseded`）。信息不足/无结论的轮次不写记忆，也不会自动发客户、提 ITR 或写成已解决。

不需要记特殊命令。是否使用图片输入、能否直接读工作区外路径由你选的 Agent 自己决定；它若没有权限，会按约定向你申请或说明，而不是假装查过代码。

## 资料与安全边界

- **专用仓库可切版本、源码只读**：`D:\aiops_wwx\cc-portal`、`D:\aiops_wwx\cc-automation` 是专门用于切版本的仓库，允许按规则切换并保留/暂存 memory 文件；严禁修改源码内容、提交、推送、强推、清理或执行仓库内代码。详细算法见 `playbook/version-policy.md`。
- **KM 是补充，不是版本保证**：`knowledge/km/` 是 AIOPS-鲸石 子树的本地快照（135 个节点、84 篇有正文、120 张内嵌图片、36 个附件；`cc.txt` 因源站 500 未取得，详见 `knowledge/km/README.md`）。初始快照来自公司知识管理平台，不含 Cookie/令牌；以后更新时只读获取并替换资料区即可，不把登录凭据写进工程。
- **人工决策不被替代**：Agent 不自动发消息、不自动提交 ITR、不自动确认缺陷或解决；报告/回复草稿默认采用，支持人员指出问题时修正记录与记忆；归档不代表问题已解决。
- **统一记忆不是工具私有笔记**：权威记忆只在 `memory/`，不写进 `cc-automation/.workbuddy/memory` 等工具目录或产品仓库。`records/` 是每轮默认归档的本地私有原始记录（Git 忽略）；`memory/` 只放默认采用后登记、脱敏、可复用的标准答复卡（未验证猜测/无结论补问不进记忆），由你审核后再决定提交。其他 Agent 的私有记忆/代码改动笔记不会自动成为对客标准答案。
- **内部资料注意模型边界**：使用外部模型/托管 Agent 时，确认其数据政策允许处理内部 KM 与客户日志；不要把密钥、凭据、无关聊天或整库资料粘进去。`records/` 可能含客户信息，默认 Git 忽略，按公司保留策略清理。
- **Git**：本工程是独立的本地 Git 仓库，目前未配置任何 remote，不会自动推送到 GitHub 或其他地方；后续你指定内部私有仓库地址后再添加/推送。`helper` 的旧 remote 与本工程无关。

## 日常维护

| 要改什么 | 改哪里 |
| --- | --- |
| 角色、总红线、技能触发条件 | `AGENTS.md` |
| 分流步骤、复现/升级口径、总结时机 | `playbook/workflow.md`、`version-policy.md` |
| 新产品/仓库/术语叫法、版本别名 | `playbook/domains.md`（唯一映射表） |
| 报告结构、不要某种句式 | `playbook/report-template.md`、`reply-style.md` |
| 某个流程具体做法 | 对应 `skills/tantan-*/SKILL.md`，不要复制进 AGENTS 或各工具目录 |
| 有代表性的好回复、脱敏经验 | 默认采用后被指出问题前/人工确认后脱敏放 `knowledge/examples/`，或更新 playbook/KM |
| 统一答复记忆怎么查/写/失效 | `memory/README.md`、`memory/template.md`、`skills/tantan-memory/SKILL.md` |
| 已确认可复用的答复 | 由 Agent 写入 `memory/entries/` 并登记 `memory/index.md`，你审阅后再决定 Git 提交 |

改完不需要重启服务或重新打包；Agent 下次读取时自然生效。当前会话若已读过旧规则，让它重读修改过的文件即可。不要把客户敏感原文直接提交进 Git；`records/` 默认忽略。

## 与旧 `helper` 自动化试验工程的关系

`D:\aiops_wwx\test\helper` 保留作为以后做自动收消息、自动归档等自动化优化的试验工程；它不是本手册规则的来源。KM 快照已迁移至本工程 `knowledge/km/`，`helper` 的配置和默认路径已改为引用这里。若本工程移动位置，更新 `playbook/domains.md`、`version-policy.md` 中的绝对路径及 helper 的 `runtime_data/companion.json`/默认配置即可。
