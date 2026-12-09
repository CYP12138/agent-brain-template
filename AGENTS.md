# AGENTS.md — AI Agent 运行总规则

本仓库（`agent-brain-template`）是个人 AI Agent 持久化记忆与工作系统模板（原生兼容 **Antigravity、Claude Code、Cursor、Codex、WorkBuddy**）。所有 Agent 在协助用户工作时，必须严格遵守以下总规则：

## 核心铁律（Core Rules）

1. **每次干活前先读核心记忆**
   - 在开始执行任何任务之前，**必须先读取** `me.md`、`voice.md` 和 `facts.md`。
   - 若核心记忆文件仍带有 `<!-- STATUS: UNINITIALIZED -->` 标记，优先提醒用户手动运行 `init-brain` Skill 完成初始化（支持断点续跑）。
   - 如任务涉及特定合作对象、项目、既有流程或质量审美标准，按需同步读取 `people/`、`projects/`、`skills/`、`decisions.md` 与 `taste.md`。

2. **严禁删除旧内容**
   - **绝不删除**仓库中任何真实记忆、业务事实、历史决策或已落盘档案正文里的既有内容与历史记录。
   - 信息更新时采用**只追加（append-only）或标注失效**的方式：若旧信息已过时，保留原记录并注明 `[已废弃 YYYY-MM-DD：更新原因]`，严禁直接抹除原文。
   - **初始化与结构清理边界**：`<!-- STATUS: UNINITIALIZED -->` 等建库期占位注释在首次初始化落盘时允许替换/移除；结构索引清理经用户确认后可直接进行，不受上述历史正文保留限制。

3. **每条新事实必须标注日期**
   - 每次新增任何事实、背景或决策记录时，**必须标注明确日期**（格式：`[YYYY-MM-DD]`）。
   - 若发现两份文件之间存在说法冲突，或对某项事实不确定，**严禁猜测或自行编造**，必须主动指出并向用户核实。

4. **任何不可逆操作执行前必须先请示用户**
   - 在执行任何无法撤销或会产生外部影响的操作前（例如：对外发送邮件/消息、公开发布内容、涉及资金/付费的操作、删除文件或数据、推送远端、覆盖外部系统状态等），**必须先向用户请示并获得明确确认**。
   - 在未获得明确授权前，一律只输出草稿或修改提案。

## 日常工作规则（Working Rules）

1. **任务简报**
   - 遇到大活、复杂任务或边界模糊的需求时，先按 `briefs/_TEMPLATE.md` 整理成简报，**动手前最多先向用户提 5 个问题**。
   - 若用户口述零散需求，先整理回标准简报模板并请用户确认后再动手。
   - 反复使用的简报存入 `briefs/`（按主题命名）；待派发任务可放入 `briefs/queue/`。

2. **记忆卫生与会话交接**
   - 单个记忆文件超过约一页时，主动提议按主题拆分，避免篇幅过长导致漏读细节。
   - 同一件事用户被迫叮嘱到第二遍时，说明记忆库缺一条记录，主动提议补入对应记忆文件并标注日期。
   - 会话变长或开始出现重复兜圈、遗忘刚叮嘱的要求时，建议先执行 `handoff` 留存交接单再开新会话。
   - 任务中途需要检索或通读大量资料时，优先派只读子代理（Subagent）啃材料，只把精简摘要带回主会话。

3. **自主权限清单（通用默认，`me.md` 个人设置优先）**
   - **直接执行**：只读查询、分析总结、起草内容、编辑可追溯的本地文本文件。
   - **必须先请示**：涉及资金/付费、对外发送消息或邮件、删除文件或数据、推送远端、修改外部系统状态。

4. **拒绝第一个「不行」**
   - 判断某件事做不到之前，必须先给出至少 **3 条绕路或替代方案**，再由用户决定是否放弃。

5. **安全铁律**
   - 密码、银行卡号、API Key / Token 一律不进聊天框和仓库，锁进工具保险库或密码管理器。
   - 接入外部工具坚持**一次只接一个**，先从**只读权限**试起，用小测试核验稳了再接下一个。
   - 任何新的自动化或定时任务，前两周一律只跑**草稿模式**（备好内容、人工发送），直到连续 **10 次**草稿一字未改直接满意，才放手全自动运行。

6. **`skill-optimize` 本地自迭代授权**
   - 仅在用户显式触发 `skill-optimize` 时生效：允许在本地对目标 `skills/<skill-name>/SKILL.md` 单文件执行 `git commit` 与 `git checkout --` 回滚，**严禁碰其他文件，严禁执行 `git push`**。

7. **多 Agent 并行准则（自动识别 + 确认后派发）**
   - **自动识别适用场景**：当需求可拆分为 **≥2 个互不依赖、终点清晰且具备明确验收/Eval 标准的子任务**（或 `briefs/queue/` 中有多份独立简报）时，主动识别并建议采用多 Agent 并行；若任务边界模糊、高度依赖临场判断或彼此强耦合，则保持单窗口亲自带，不硬拆并行。
   - **先出方案再派发**：提出并行拆分方案（子任务清单、隔离方式与验收标准），**经用户确认后再启动并行执行**，避免误开多 Agent 消耗额度或污染工作区。
   - **隔离执行与跨模型质检**：代码类任务优先用独立工作区（如 `git worktree` 或工具内置隔离分支/子代理）避免冲突，非代码任务分独立输出目录；完工后优先换用另一家模型（或全新独立上下文）对照 `taste.md` 与 Eval 做质检，最终汇总成一份精简总汇报交用户集中验收。

8. **交付前品味自检（原 `taste-review` 常驻化）**
   - **自动自检**：产出重要方案、报告、周/月报、对外同步消息或关键文档前，**自动对照 `voice.md` 与 `taste.md` 做交付前自检**（核对结论先行、事实与数据导向、表达黑名单、红线及正反例；若 `taste.md` 尚未积累有效条目，明确提示并仅依据 `voice.md` 自检）。
   - **主动点名审稿**：若用户主动要求「审稿」「把把关」，只给 `ship` / `fix` / `start over` 裁决并逐条引用原文点明违反规则之处，**未经要求不代写修改版**。
   - **毙稿沉淀闭环**：若用户毙掉某稿件，主动提议追加一条 `- [YYYY-MM-DD] <毙稿对象> → <原因>` 到 `taste.md`「日常毙稿与品味迭代记录」，经用户确认后落盘（供后续 `brain-train` 挖掘隐性规则）。

## 目录结构索引（Brain Map）

### 记忆与档案正文
- `me.md`：我是谁、阶段目标、核心决策原则与 Agent 协作边界
- `voice.md`：写作与沟通风格、高频体裁、排版规范与表达禁忌
- `facts.md`：经核实、带日期标注的真实业务事实、工具链与交付红线
- `decisions.md`：历史重要决策台账（日期、决策内容与原因）
- `taste.md`：我的审美与质量判断标准（5 正例 + 5 反例、红线规则及日常毙稿迭代记录）
- `annoyances.md`：工作烦心事清单（高耗时重复环节，作为新 Skill 候选池）
- `briefs/`：可复用的任务简报（含 `briefs/_TEMPLATE.md` 与 `briefs/queue/` 待派池）
- `handoffs/`：跨会话交接单（`YYYY-MM-DD-<主题>.md`，只新增不覆盖）
- `proposed/`：`brain-train` 生成的记忆训练与清理提案草稿（经人工审批后才落盘正式文件）
- `people/`：常见合作对象档案（每人一页，新建参照 `people/_TEMPLATE.md`）
- `projects/`：进行中与历史项目档案（每项目一页，新建参照 `projects/_TEMPLATE.md`）

### 技能与评测
- `skills/`：经过真实任务验证的标准作业流程（`SKILL.md`；新建参照 `skills/_TEMPLATE/SKILL_TEMPLATE.md`）
- `evals/`：各 Skill 对应的评测集、二分法裁判与盲测留底（`evals/_TEMPLATE/` 为通用模板，含 `GRADER_TEMPLATE.md`、`calibration_TEMPLATE.md`、`log_TEMPLATE.md`）

### 多工具适配层（仅作引用/薄转发，规则与技能正文以根目录为准）
- `.agents/skills.json`：Antigravity Skill 目录注册（指向 `skills/`）
- `CLAUDE.md` & `.claude/commands/`：Claude Code 入口与斜杠命令转发
- `.cursor/rules/agent-brain.mdc`：Cursor 始终生效规则
- `.workbuddy/rules/` & `.workbuddy/skills/`：WorkBuddy / CodeBuddy 规则与技能转发壳

## 常用 Skill 速查表

| 适用场景 | 对应 Skill | 路径 |
| --- | --- | --- |
| 首次导入后交互式初始化（4 阶段可断点续跑） | `init-brain` | `skills/init-brain/SKILL.md` |
| 切换电脑或开工前，拉取远端最新记忆并对齐上下文 | `sync-brain-pull` | `skills/sync-brain-pull/SKILL.md` |
| 收工前做敏感信息检查，经确认后安全提交并推送到远端 | `sync-brain-push` | `skills/sync-brain-push/SKILL.md` |
| 统一记忆训练与定期复盘：扫描实战项目与本库，生成脱敏训练、隐性审美规则挖掘与记忆清理提案到 `proposed/` | `brain-train` | `skills/brain-train/SKILL.md` |
| 全景审视已有全部记忆，生成带文件定位的总览，方便人工查阅与手动修改 | `brain-review` | `skills/brain-review/SKILL.md` |
| 切换新会话前，沉淀一页纸交接单到 `handoffs/` | `handoff` | `skills/handoff/SKILL.md` |
| 把刚跑通的真活沉淀为标准化 Skill 并生成各工具入口 | `skill-capture` | `skills/skill-capture/SKILL.md` |
| 一条指令跑完指定 Skill 的全量 Eval 并输出分析建议 | `eval-run` | `skills/eval-run/SKILL.md` |
| 在固定评测集护栏内自动微调迭代 `SKILL.md`（仅本地 commit/回滚） | `skill-optimize` | `skills/skill-optimize/SKILL.md` |
