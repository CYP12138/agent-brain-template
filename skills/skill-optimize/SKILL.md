---
name: skill-optimize
description: 在固定 Eval 护栏内自动迭代优化 SKILL.md（只改一处、涨分本地 commit、跌分回滚，最多 20 轮，最后跑留底盲测）。当我说「自动优化 Skill」「跑通宵迭代」「skill-optimize」时触发。
---

# Skill 自动迭代闭环（skill-optimize）

## 适用场景

当某个 Skill 已经具备可信的 `evals/<skill-name>/GRADER.md`、`cases/`（以及 `holdout/` 留底盲测题），需要系统性提升通过率时使用。

## 执行前必读

读取 `AGENTS.md`（特别是第 6 条本地自迭代授权）、`skills/eval-run/SKILL.md` 与目标 `skills/<skill-name>/SKILL.md`。

## 硬性护栏（绝不突破）

1. **唯一允许修改的业务文件**：`skills/<skill-name>/SKILL.md`（外加记录 `evals/<skill-name>/log.md` 与产出/结果文件）。**严禁修改任何 `cases/`、`holdout/` 与 `GRADER.md`**，防止改题刷分。
2. **只盯一个指标**：练习集通过率；一次只做**一处小改动**。
3. **只做本地 Git 操作**：允许且仅允许对 `skills/<skill-name>/SKILL.md` 执行本地 `git commit` 与 `git checkout --` 回滚，**严禁 `git push`**。

## 标准操作步骤

1. **前置检查**
   - 运行 `git status --short skills/<skill-name>/SKILL.md`，若该文件存在**未提交的本地改动**，立即停下请用户先处理，防止回滚误伤。
   - 确认 `evals/<skill-name>/GRADER.md` 与 `cases/` 就绪。
2. **迭代循环（最多 20 轮；练习集通过率达到 95% 时提前停止）**
   - **第 1 步**：按 `eval-run` 跑练习集（`include_holdout=false`），记录本轮前通过率。
   - **第 2 步**：阅读所有失败案例，找出出现最频繁的一类问题。
   - **第 3 步**：对 `skills/<skill-name>/SKILL.md` 做**一处**有针对性的小改动。
   - **第 4 步**：重跑 `eval-run` 验证：
     - **通过率上升**：执行 `git add skills/<skill-name>/SKILL.md` 与 `git commit -m "skill-optimize <skill-name> round N: <简述改动与分数>"`；
     - **未上升或下降**：立刻执行 `git checkout -- skills/<skill-name>/SKILL.md` 回滚撤销。
   - **第 5 步**：往 `evals/<skill-name>/log.md` 的「skill-optimize 迭代日志」追加一行（轮次、改动、前→后通过率、保留/回滚、commit hash）。
3. **最终盲测验收**
   - 循环结束后，若有 `holdout/` 目录，以 `include_holdout=true` 跑一次盲测；向用户汇报**练习集通过率 vs 盲测通过率差距**（差距明显过大说明过拟合，提示人工复核）。

## 交付前自检清单（Self-Check）

- [ ] `cases/`、`holdout/`、`GRADER.md` 全程零改动？
- [ ] 是否每轮只改一处、未涨分均已回滚、且未执行任何 `git push`？
- [ ] 结束时是否汇报了练习集与 `holdout/` 盲测对比结果？

## 常见易错点备忘

- **错误 1**：为了提分去改松 `GRADER.md` 或改写案例。→ **纠正**：绝对红线，一旦触发立刻中止。
- **错误 2**：一轮同时改三处规则，结果涨了分也分不清哪处起作用。→ **纠正**：每轮严格只做一处小改动。
