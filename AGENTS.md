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

## 目录结构索引（Brain Map）

### 记忆与档案正文
- `me.md`：我是谁、阶段目标、核心决策原则与 Agent 协作边界
- `voice.md`：写作与沟通风格、高频体裁、排版规范与表达禁忌
- `facts.md`：经核实、带日期标注的真实业务事实、工具链与交付红线
- `decisions.md`：历史重要决策台账（日期、决策内容与原因）
- `taste.md`：我的审美与质量判断标准（5 正例 + 5 反例及日常迭代记录）
- `inbox.md`：日常临时想法与待归档碎片速记入口
- `people/`：常见合作对象档案（每人一页，新建参照 `people/_TEMPLATE.md`）
- `projects/`：进行中与历史项目档案（每项目一页，新建参照 `projects/_TEMPLATE.md`）

### 技能与评测
- `skills/`：经过真实任务验证的标准作业流程（`SKILL.md`）
- `evals/`：各 Skill 对应的评测集与二分法裁判标准（`evals/_TEMPLATE/` 为通用模板）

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
| 收工前整理 `inbox.md` 归档，经敏感信息检查与二次确认后推送 | `sync-brain-push` | `skills/sync-brain-push/SKILL.md` |
