---
name: eval-run
description: 一条指令跑完指定 Skill 的全量 Eval 评测集，生成得分矩阵、最差 3 案分析与一条修改建议。当我说「跑 Eval」「给 xxx 做体检」「eval-run」时触发。
---

# 运行 Skill 评测（eval-run）

## 适用场景

需要验证某个 `skills/<skill-name>/SKILL.md` 当前通过率、对比修改前后效果、或排查稳定性时使用。

## 执行前必读

读取 `AGENTS.md` 与目标 `evals/<skill-name>/GRADER.md`、`skills/<skill-name>/SKILL.md`。严格禁止在评测过程中修改 `cases/`、`holdout/`、`GRADER.md` 或 `SKILL.md`。

## 输入参数

- `<skill-name>`（必填）：目标 Skill 名称。
- `runs`（可选，默认 `1`）：`1` 或 `3`（设为 `3` 时每案跑 3 遍检查输出稳定性）。
- `include_holdout`（可选，默认 `false`）：默认**严禁触碰** `holdout/` 留底盲测题；仅在用户明确要求或 `skill-optimize` 最终验收时开启。

## 标准操作步骤

1. **前置结构检查**
   - 检查 `evals/<skill-name>/GRADER.md` 与 `cases/` 是否存在且至少有案例；若缺失直接停下告知用户需补全的项目。
2. **执行各案例生成输出**
   - 对 `cases/` 下每个案例严格按 `skills/<skill-name>/SKILL.md` 执行，产出写入 `output.md`（若 `runs=3`，写入 `output-run1.md` ～ `output-run3.md`）。
3. **严格二分法打分**
   - 优先使用 `grader.py`（如有）检查确定性硬指标。
   - 主观是非题**尽量换用另一家厂商的模型**担任严厉裁判；若当前环境无法切换模型，则**新开独立上下文（或子代理）**且只给输入、范本 `great.md`（如有）、本次输出与 `GRADER.md`，拿不准一律判 `FAIL`。
   - 逐案写入 `eval_result.md`；`runs=3` 时，3 遍全部 `PASS` 才算稳定通过，否则标记「不稳定」。
4. **汇总报告与分析**
   - 写入 `evals/<skill-name>/results/YYYY-MM-DD.md`：总通过率（如 `7 / 10 (70%)`）、逐案 `PASS/FAIL` 矩阵、不稳定案例清单、以及当前环境**真实可获取的**费用/耗时（拿不到就如实写「未记录」，严禁估算）。
   - 挑出得分最差的 **3 个案例**，逐一解释失分原因。
   - 提出**一条**最能一次性修复最多失败案例的 `SKILL.md` 修改建议（只提建议，不直接改文件）。
   - 往 `evals/<skill-name>/log.md` 追加一条基线记录。

## 交付前自检清单（Self-Check）

- [ ] 全程是否零修改 `cases/`、`GRADER.md` 与 `SKILL.md`？
- [ ] `include_holdout=false` 时是否完全未查看或运行 `holdout/`？
- [ ] 费用与耗时是否只写实测值或「未记录」，未估算？

## 常见易错点备忘

- **错误 1**：用 1～5 分打分或因「差不多」放过存疑项。→ **纠正**：只用 `PASS/FAIL`，一票否决，拿不准判 `FAIL`。
- **错误 2**：顺手把 `SKILL.md` 改了。→ **纠正**：本 Skill 只做体检和提一条建议，改文件交给人工或 `skill-optimize`。
