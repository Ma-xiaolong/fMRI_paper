# Codex 项目协作说明

## 首次进入项目

依次阅读：

1. `00_project/research_brief.md`
2. `00_project/research_questions.md`
3. `10_handoff/PROJECT_CONTEXT.md`
4. `10_handoff/CURRENT_STATE.md`
5. `10_handoff/NEXT_ACTIONS.md`
6. `10_handoff/DECISION_LOG.md`
7. `10_handoff/MATERIAL_INDEX.md`

## 工作规则

- 不编造论文、引用、实验结果或统计结论。
- 新结论必须能追溯到文献、代码、实验产物或人工确认。
- 原始 fMRI 数据、个人身份信息、密钥及大文件不得提交到 GitHub。
- 代码放入 `03_code/src/`，配置放入 `03_code/configs/`，测试放入 `03_code/tests/`。
- 每次阶段工作结束后更新 `CURRENT_STATE.md`、`NEXT_ACTIONS.md` 和 `DECISION_LOG.md`。
- 重要对话结论写入 `10_handoff/SESSION_SUMMARIES/`，不要依赖原始聊天记录作为唯一上下文。
- 改动实验结果前保留可追溯的运行编号、配置和环境信息。

## 每次任务开始

- 先运行 `git status -sb`，确认工作区状态。
- 在工作区干净时运行 `git pull --rebase origin main`。
- 如果存在未提交修改或拉取冲突，先向用户说明，不得擅自覆盖。
- 阅读交接文件后，用一句话复述当前状态和准备执行的下一项任务。

## 每次任务结束

- 更新 `10_handoff/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`DECISION_LOG.md` 和 `MATERIAL_INDEX.md`。
- 在 `10_handoff/SESSION_SUMMARIES/` 创建带日期和主题的摘要。
- 运行 `git status --short`，逐项判断哪些文件属于本次工作。
- 只暂存明确需要上传的文件；暂存后运行 `git diff --cached --name-status` 和必要的内容检查。
- 推送前确认不存在 `.env`、凭据、参与者身份信息、原始影像、模型权重或意外大文件。
- 未经用户明确要求，不使用 `git add -f` 绕过 `.gitignore`。
- 完成提交和推送后，向用户报告提交哈希、远端分支、检查结果和未上传内容。

