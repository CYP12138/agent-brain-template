---
name: skill-capture
description: 把刚陪用户跑通的真活沉淀成标准化 Skill。当我说「整理成 Skill」「把刚才这个做成技能」「skill-capture」时触发。
---

# 沉淀工作流为 Skill（skill-capture）

## 适用场景

刚陪用户完整跑通一件真实重复任务、并改到用户满意后，把这套验证过的做法沉淀为可复用的 `skills/<skill-name>/SKILL.md`。也可用于初始化阶段 2 沉淀首个痛点 Skill。

## 执行前必读

读取 `AGENTS.md`、`skills/_TEMPLATE/SKILL_TEMPLATE.md`，以及 `me.md`、`voice.md`、`facts.md`。确认新 Skill **只干一件事**。

## 标准操作步骤

1. **回顾本轮会话的关键素材**
   - 触发场景与用户平时口头派活的原话（用于写 `description`）；
   - 实际跑通的执行顺序与判断口径；
   - 用户本轮纠正过的每一个错误、以及规则背后的**「为什么」**；
   - 什么状态算「完成」（让后续 Agent 知道何时停手）。
2. **按模板起草 `SKILL.md`（控制在一页以内）**
   - 以 `skills/_TEMPLATE/SKILL_TEMPLATE.md` 为骨架，`skill-name` 使用英文小写连字符（如 `weekly-update`）。
   - 关键约束后必须写清**「因为……」**；把本轮踩过的坑带 `[YYYY-MM-DD]` 写入「历史避坑记录」。
   - 询问用户是否有 1～3 份满意历史成品样本可放入 `skills/<skill-name>/examples/`。
3. **展示草稿并等待用户确认**
   - 获批后落盘 `skills/<skill-name>/SKILL.md`（及 `examples/` 样本，如有）。
4. **同步多工具入口与索引**
   - 生成 `.claude/commands/<skill-name>.md` 与 `.workbuddy/skills/<skill-name>/SKILL.md` 两个薄转发壳（`name`、`description` 与根目录完全一致）。
   - 更新 `AGENTS.md` 速查表、`README.md` 速查表、`CLAUDE.md` 与 `.cursor/rules/agent-brain.mdc` 中的 Skill 列表。
5. **验收与后续建议**
   - 提示用户做**「全新空对话验收」**：开一个零历史上下文的新窗口直接派同一个活；如果中途还需手动补背景，就把那段背景补回 `SKILL.md`。
   - 建议下一步用 `eval-run` 为该 Skill 搭起评测集。
   - **日常迭代说明**：以后每次用该 Skill 纠偏，无需重跑本流程，直接把教训按 `[YYYY-MM-DD]` 追加进它的「历史避坑记录」即可。

## 交付前自检清单（Self-Check）

- [ ] `description` 是否直接写了平时口头派活的原话？
- [ ] 是否控制在一页以内、且关键规则都写明了「因为……」？
- [ ] 是否同步补齐了 `.claude/commands/`、`.workbuddy/skills/` 与四处索引表？

## 常见易错点备忘

- **错误 1**：一个 Skill 塞进两件不相关的活，或没写「什么叫完成」。→ **纠正**：一个 Skill 只干一件事，明确停手条件。
- **错误 2**：只建了根目录 `SKILL.md`，忘了转发壳和索引。→ **纠正**：落盘时同步生成两个转发壳并更新四处索引。
