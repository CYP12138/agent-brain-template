---
description: 个人 AI Agent 持久化记忆与工作系统总规则
alwaysApply: true
---

# 持久化记忆与工作系统规则（WorkBuddy 适配入口）

1. 每轮会话开始任何实际任务前，必须先阅读并严格遵守根目录 `AGENTS.md`，以及核心记忆文件 `me.md`、`voice.md`、`facts.md`。
2. 所有 Skill（包括 `init-brain`、`sync-brain-pull`、`sync-brain-push`、`brain-train`、`brain-review`、`handoff`、`skill-capture`、`eval-run`、`skill-optimize` 及后续沉淀的自定义技能）的完整标准作业流程均以根目录 `skills/<name>/SKILL.md` 为唯一真相源，执行时务必完整读取原文件并严格遵守其自检清单与确认闸门。
