# agent-brain-template

个人 AI Agent 持久化记忆与工作系统模板仓库，用于沉淀跨设备同步的个人原则、写作风格、核实事实、历史决策、质量审美、项目/合作对象档案，以及经过评测验证的标准作业 Skill。

原生兼容 **Antigravity、Claude Code、Cursor、Codex、WorkBuddy**。

---

## 核心铁律

详见 [AGENTS.md](AGENTS.md)，所有 Agent 协作时必须遵守四条铁律：
- **干活前先读核心记忆**：优先读取 `me.md`、`voice.md`、`facts.md`。
- **真实记忆只追加不删除**：业务事实、决策与档案正文严禁抹除，过时内容保留原文并标废弃。
- **新事实必标日期**：统一使用 `[YYYY-MM-DD]`，不确定的事实严禁编造。
- **外部/不可逆操作先请示**：推送远端、删除文件、对外发送前必须获明确确认。

---

## 设计理念：7 步实战方法论 × 本项目实现

本仓库的设计参考了 Greg Isenberg 的[《AI Agent 7 步实战手册》](https://x.com/gregisenberg/status/2128546860163879229)。核心思想只有一句话：**所有人手里的底层大模型都一样，真正拉开差距的是模型外围这套纯文本工作底座**——简报、记忆、技能、评测、品味，再叠上并行执行与受控自动化。全部沉淀在本地纯文本与 Git 里，换工具、换最强模型都能拎包迁移。

| 阶段 | 方法论核心思想 | 本项目的具体实现与入口 |
| --- | --- | --- |
| **1. 任务简报（Briefs）** | 好提示词本质是写清目标、背景、完成标准、避坑与自检，并让 Agent 动手前先反问最多 5 个问题挖出盲区。 | [briefs/_TEMPLATE.md](briefs/_TEMPLATE.md)（含示例、实习生测试、交付后唱反调追问）、`briefs/queue/` 待派池，以及 [AGENTS.md](AGENTS.md) 简报规则。 |
| **2. 长期记忆（Memory）** | 用纯文本 Markdown 沉淀我是谁、文风、事实与决策，开工先读、收工更新、定期大扫除；对话变长时勤做交接防止上下文衰减。 | `me.md` / `voice.md` / `facts.md` / `decisions.md` / `inbox.md` / `people/` / `projects/`；冷启动采访 [init-brain](skills/init-brain/SKILL.md)；跨设备同步与收工回顾 [sync-brain-pull](skills/sync-brain-pull/SKILL.md) & [sync-brain-push](skills/sync-brain-push/SKILL.md)；每周清理 [brain-cleanup](skills/brain-cleanup/SKILL.md)；切会话交接 [handoff](skills/handoff/SKILL.md)。 |
| **3. 技能沉淀（Skills）** | 不对着空文档硬写：先陪 Agent 跑通一遍真活、改到满意再沉淀为一页纸 SOP；一个 Skill 只干一件事，规则写清「为什么」，附带满意样本，新开空对话验收。 | [skills/_TEMPLATE/SKILL_TEMPLATE.md](skills/_TEMPLATE/SKILL_TEMPLATE.md)（含 `examples/` 样本目录）+ [skill-capture](skills/skill-capture/SKILL.md) 自动沉淀并同步 5 类工具入口。 |
| **4. 评测与进化（Evals）** | 不凭感觉调教 AI：用真实历史案例 + 严格 PASS/FAIL 二分法裁判（非 1～5 分）做体检，先做人工裁判对账、留底盲测防过拟合，再在锁死护栏内让 Agent 自动微调迭代。 | `evals/_TEMPLATE/`（含 `GRADER_TEMPLATE.md`、`calibration_TEMPLATE.md`、`log_TEMPLATE.md`、`holdout/` 留底盲测）+ [eval-run](skills/eval-run/SKILL.md) + [skill-optimize](skills/skill-optimize/SKILL.md)（仅本地 commit/回滚，禁止 push）。 |
| **5. 品味与能动性（Taste & Agency）** | 用 5 正 5 反和日常毙稿记录把审美写进文件，交给独立主编审稿把关；用烦心事清单、拒绝第一个「不行」、明确自主权限清单释放 Agent 能动性。 | [taste.md](taste.md) + [taste-review](skills/taste-review/SKILL.md)（`ship / fix / start over` 裁决 + `taste-mine` 挖掘隐性规则）+ [annoyances.md](annoyances.md) + [AGENTS.md](AGENTS.md) 自主权限与 3 条绕路规则。 |
| **6. 多 Agent 并行** | 针对互不依赖、终点清晰且有验收标准的任务，隔离工作区并行推进，换另一家模型质检，早晚集中验收。 | 已写入 [AGENTS.md](AGENTS.md)「多 Agent 并行准则」：**Agent 自动识别适用场景 → 先出拆分方案请用户确认 → 隔离并行执行 → 跨模型/独立上下文质检汇总**；搭配下文 `git worktree` 与 `briefs/queue/` 使用。 |
| **7. 定时复盘与安全边界** | 通过定期复盘把纠错与重复活沉淀成提案（只出草稿、人工审批），并严守密钥与自动化安全底线。（本模板刻意不内置晨报，避免强绑定特定邮箱/日历。） | [weekly-review](skills/weekly-review/SKILL.md)（由用户在工具中手动设每周定时，只写提案到 `proposed/`）+ [AGENTS.md](AGENTS.md) 安全铁律（密钥不进仓、工具逐个只读接入、新自动化前两周草稿模式）。 |

---

## 第一步：导入你的 AI Agent 工具并启动初始化

建议将本仓库复制/Fork 为你的**个人私有仓库**，然后用你常用的 Agent 工具打开该项目目录，手动触发初始化 Skill **`init-brain`**：

| Agent 工具 | 打开项目后如何手动启动初始化 |
| --- | --- |
| **Antigravity** | 在输入框中输入 `/init-brain` 并发送 |
| **Claude Code** | 在终端/会话中输入 `/init-brain` 并发送 |
| **WorkBuddy** | 在对话框中输入 `/init-brain`（或发送“运行 `init-brain` 初始化我的记忆系统”） |
| **Cursor** | 打开本项目后，在 Agent 对话框发送：“请读取并执行 `skills/init-brain/SKILL.md` 初始化我的记忆系统” |
| **Codex** | 在本项目目录启动后，发送：“请读取并执行 `skills/init-brain/SKILL.md` 初始化我的记忆系统” |

> **支持断点续跑**：`init-brain` 启动时会自动检测各阶段完成状态。若中途有事暂停，下次重新触发时会自动从断点继续，也可指定重跑某一阶段。

---

## 第二步：四阶段冷启动初始化流程

触发 `init-brain` 后，Agent 会按以下 4 个阶段陪你完成系统冷启动：

```mermaid
flowchart TD
  S0["启动 init-brain（自动检测进度 / 支持断点续跑）"] --> S1["1. 个人档案采访（每次 1 问，最多 25 问）<br/>填满 me.md / voice.md / facts.md"]
  S1 --> S2["2. 每周最讨厌干的事<br/>先陪你完整做一遍 → 沉淀为 skills/&lt;task&gt;/SKILL.md"]
  S2 --> S3["3. 搭建 10 案 Eval 评测集<br/>每案独立文件夹 + 二分法是非题 GRADER.md → 跑一遍看通过率"]
  S3 --> S4["4. 提炼个人审美<br/>提供 5 个爱不释手的正例 + 5 个忍无可忍的反例 → 写出 taste.md"]
  S4 --> Done["绑定私有 Git 远端 → 进入日常持久化工作流"]
```

1. **采访建档（`me.md`、`voice.md`、`facts.md`）**：Agent **每次只问 1 个问题，最多问 25 个**，逐步摸清你的职业身份、目标原则、Agent 自主权边界、写作风格禁忌、工具链与交付红线；汇总草稿经你确认后写入三份核心记忆文件。
2. **沉淀首个痛点 Skill（`skills/<task>/SKILL.md`）**：Agent 会问你**每周最讨厌干哪一件事**，拿到你的输入后**先陪你完整做一遍**并改到满意，再把验证过的步骤、口径与踩坑点沉淀为标准 Skill 放进 `skills/` 目录。
3. **搭建 10 案 Eval 并跑基线（`evals/<task>/`）**：向你索要 **10 个该任务的历史真实案例**，在 `evals/` 下为每个案例建立独立文件夹，并配一份由**「通过（PASS）/ 失败（FAIL）」严格是非题**构成的裁判标准（`GRADER.md`）；随后实际跑一遍全量 Eval，把当前通过率（例如 `X / 10`）与逐案失分点直接展示给你看。
   > 若手头一时凑不齐 10 个真实案例，经你明确同意后可先用标注 `[模拟样本]` 的案例跑通闭环，并在 `decisions.md` 记录待后续替换。
4. **提炼品味标准（`taste.md`）**：向你收集 **5 个爱不释手的好作品**和 **5 个忍无可忍的反例**，据此提炼可执行的审美标准与红线写入 `taste.md`（严禁 Agent 替你编造审美；暂缺时经确认可先基于已有样本整理或暂缓留痕）。

---

## 第三步：日常持久化更新与跨设备同步工作流

完成初始化并绑定你的私有 Git 远端（`git remote add origin <你的仓库地址>`）后，日常只需按以下工作流持续运转，你的长期记忆就会越用越准：

```mermaid
flowchart LR
  A["开工 / 切换电脑"] --> B["执行 sync-brain-pull"]
  B --> C["日常工作 & 碎片记入 inbox.md"]
  C --> D["收工 / 切换前执行 sync-brain-push"]
  D --> E["两段确认：归档落盘 + 安全推送"]
```

1. **开工前**：运行 `sync-brain-pull`，自动暂存本地未提交改动、变基拉取远端更新、恢复暂存，并在核心记忆变动时自动重读对齐。
2. **日常记录**：临时想法、新事实、踩坑经验随手按 `- [YYYY-MM-DD] ...` 追加到 `inbox.md`。
3. **收工前**：运行 `sync-brain-push`，经第 1 次确认将 `inbox.md` 归档写入正式文件（新建项目/人物档案自动套用 `_TEMPLATE.md`），再经敏感信息自检与第 2 次确认后提交推送。

---

## 日常进阶习惯

- **先写简报再干活**：大活按 [`briefs/_TEMPLATE.md`](briefs/_TEMPLATE.md) 写清目标与避坑，先让 Agent 最多提 5 个问题。
- **跑通即沉淀**：刚陪跑完的重复活，用 [`skill-capture`](skills/skill-capture/SKILL.md) 存成独立 Skill。
- **体检与自动迭代**：用 [`eval-run`](skills/eval-run/SKILL.md) 跑分定位短板，再用 [`skill-optimize`](skills/skill-optimize/SKILL.md) 在护栏内自动调优。
- **主编审稿守门**：重要交付前跑一遍 [`taste-review`](skills/taste-review/SKILL.md)，只找问题不代写；烦心重复活记入 [`annoyances.md`](annoyances.md)。
- **每周记忆大扫除**：定期用 [`brain-cleanup`](skills/brain-cleanup/SKILL.md) 清理过期、冲突、重复与超一页条目。
- **每周工作复盘（建议设定时任务）**：用 [`weekly-review`](skills/weekly-review/SKILL.md) 汇总近 7 天的 `handoffs/`、`inbox.md`、`git log`、`evals/` 与 `annoyances.md`，生成修改提案到 `proposed/`，严禁直接改正式文件，等你周一勾选审批再落盘。
- **勤开新会话**：上下文变长或车轱辘话时，用 [`handoff`](skills/handoff/SKILL.md) 存一页交接单再切新窗。

### 配置每周复盘定时任务（手动）

按安全铁律，本仓库不侵入任何系统级定时脚本，由你在所用 Agent 工具中手动开启每周一次的草稿任务：

- **Antigravity**：在对话框输入 `/automation` 或 `/schedule`，周期设为每周一次（如每周日 22:00）。
- **其他支持定时 / Routine 的工具**：按同样周期新建定时任务，直接复制以下提示词：
  ```plaintext
  请读取并执行 skills/weekly-review/SKILL.md，基于近 7 天仓库记录生成本周复盘提案写入 proposed/，严禁直接修改任何正式记忆文件或 SKILL.md。
  ```

---

## 进阶：多 Agent 并行（自动识别 + 手动指引）

`AGENTS.md` 已内置**多 Agent 并行准则**：当任务可拆成 ≥2 个互不依赖、终点明确的子任务时，Agent 会自动识别并先给出拆分方案，**经你确认后再启动并行执行**并在完工后做跨模型/独立上下文质检。手动组织多产线时配合以下习惯效果最好：

1. **隔离工作区**：用 `git worktree` 为同一仓库拆出互不打架的平行目录：
   ```shell
   git worktree add ../myapp-pricing-page -b pricing-page
   git worktree add ../myapp-onboarding -b onboarding
   git worktree add ../myapp-bug-412 -b bug-412
   ```
2. **养一个待办简报池**：把写好的独立简报提前放进 `briefs/queue/`，主窗口或调度 Agent 按序派发。
3. **跨模型质检**：尽量用另一家厂商的模型对照 `taste.md` 与 `GRADER.md` 做验收，把最强模型用在规划和质检上，批量执行交给更快更省的模型。
4. **分批集中验收**：不要每次 Agent 完工都立刻打断自己，让各产线把结果记入日志，每天固定早晚集中审两次。

---

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `AGENTS.md` | Agent 运行总规则（单一真相源）、目录索引与 Skill 速查表 |
| `me.md` | 角色重心、阶段目标、决策原则与 Agent 自主权边界 |
| `voice.md` | 高频输出体裁、语气规范、排版规则与表达黑名单 |
| `facts.md` | 带日期的跨项目业务事实、工具链、衡量指标与交付红线 |
| `decisions.md` | 历史重要决策台账（只追加、标废弃） |
| `taste.md` | 质量与输出审美标准（5 正 5 反提炼、红线与日常毙稿迭代） |
| `inbox.md` | 日常碎片速记入口（归档后仅末尾加状态标记，不删原文） |
| `annoyances.md` | 工作烦心事清单（高耗时重复活候选池） |
| `briefs/` | 可复用任务简报模板（`_TEMPLATE.md`）与待派池（`queue/`） |
| `handoffs/` | 跨会话一页纸交接单（只新建不覆盖） |
| `proposed/` | `weekly-review` 生成的每周记忆与 Skill 修改提案草稿（人工审批后落盘） |
| `projects/` | 项目档案目录（含 `_TEMPLATE.md` 模板） |
| `people/` | 合作对象档案目录（含 `_TEMPLATE.md` 模板） |
| `skills/` | 可复用标准作业流程（`SKILL.md`，新建参照 `_TEMPLATE/SKILL_TEMPLATE.md`） |
| `evals/` | 各 Skill 对应的评测集、二分法裁判、对账与盲测模板（含 `_TEMPLATE/`） |
| `.agents/` / `CLAUDE.md` / `.claude/` / `.cursor/` / `.workbuddy/` | 多 Agent 工具兼容配置与薄转发入口 |

---

## 内置 Skill 速查表

| Skill | 适用场景 | 路径 |
| --- | --- | --- |
| `init-brain` | 首次导入后交互式冷启动初始化（4 阶段可断点续跑） | `skills/init-brain/SKILL.md` |
| `sync-brain-pull` | 跨电脑拉取最新记忆并自动重读核心文件 | `skills/sync-brain-pull/SKILL.md` |
| `sync-brain-push` | 整理 `inbox.md` 归档 + 敏感信息检查 + 二次确认推送 | `skills/sync-brain-push/SKILL.md` |
| `brain-cleanup` | 每周记忆大扫除：过期、冲突、重复与超一页检查 | `skills/brain-cleanup/SKILL.md` |
| `weekly-review` | 每周工作复盘（支持手动定时）：生成修改提案到 `proposed/` | `skills/weekly-review/SKILL.md` |
| `handoff` | 切换新会话前沉淀一页纸交接单到 `handoffs/` | `skills/handoff/SKILL.md` |
| `skill-capture` | 把刚跑通的真活沉淀为标准化 Skill 并同步入口 | `skills/skill-capture/SKILL.md` |
| `eval-run` | 一条指令跑完指定 Skill 的全量 Eval 并输出分析建议 | `skills/eval-run/SKILL.md` |
| `skill-optimize` | 在固定 Eval 护栏内自动迭代优化 `SKILL.md` | `skills/skill-optimize/SKILL.md` |
| `taste-review` | 对照 `taste.md` 与 `voice.md` 审稿或挖掘隐性规则 | `skills/taste-review/SKILL.md` |

---

## 开源协议与致谢

- 本项目基于 [MIT License](LICENSE) 开源。
- 设计方法论参考 Greg Isenberg 的实战指南：[《7-step AI Agent playbook》](https://x.com/gregisenberg/status/2128546860163879229)。

