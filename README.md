# fMRI_paper

面向 fMRI 计算机论文研究、实验、写作、审稿与投稿的可复现项目仓库。

## 安全边界

根目录的 `.gitignore` 默认排除以下内容：

- `.env`、密钥、凭据和本机 Codex 配置。
- 原始或可识别的 fMRI/神经影像文件，例如 NIfTI、DICOM、FreeSurfer 文件。
- `participants.tsv`、`participants.json` 和常见私有数据目录。
- Python/R/MATLAB/Jupyter 缓存与虚拟环境。
- 模型权重、检查点、日志和大部分生成结果。

需要注意：`.gitignore` 只阻止尚未被 Git 跟踪的匹配文件被普通 `git add` 加入。已经提交过的文件、使用 `git add -f` 强制添加的文件，仍可能上传。因此每次推送前都要查看暂存清单，不能把 `.gitignore` 当作唯一的保密措施。

## 第一次在一台设备上使用

1. 新设备克隆仓库：`git clone git@github.com:Ma-xiaolong/fMRI_paper.git`
2. 进入目录：`cd fMRI_paper`
3. 在 Codex 中打开整个仓库根目录，不要只打开其中一个子目录。
4. 把 `10_handoff/CODEX_PROMPTS.md` 中的“开始工作提示词”发送给 AI。

## 每次开始工作

先确保上一台设备已经完成推送，然后在项目根目录执行：

```powershell
git status
git pull --rebase origin main
```

如果 `git status` 显示有未提交修改，不要直接拉取或覆盖；先让 AI 解释这些修改属于什么，再决定提交、暂存或放弃。多人或多设备不要同时修改同一文件。

拉取完成后，让 AI 阅读：

- `AGENTS.md`
- `00_project/research_brief.md`
- `10_handoff/PROJECT_CONTEXT.md`
- `10_handoff/CURRENT_STATE.md`
- `10_handoff/NEXT_ACTIONS.md`
- `10_handoff/DECISION_LOG.md`
- `10_handoff/MATERIAL_INDEX.md`

## 工作过程中

- 代码放入 `03_code/src/`，配置放入 `03_code/configs/`，测试放入 `03_code/tests/`。
- 每个实验记录实验编号、配置、随机种子、代码提交号和输出位置。
- 重要决定及时写入 `10_handoff/DECISION_LOG.md`。
- 原始数据保存在 Git 仓库外部或受控存储中；仓库只记录数据说明、版本和访问位置。
- 不要让 AI 编造文献、结果、统计数字或已经完成的实验。

## 每次结束工作并上传

把 `10_handoff/CODEX_PROMPTS.md` 中的“结束并上传提示词”发送给 AI。AI 应完成：

1. 更新 `CURRENT_STATE.md`：本次完成内容、结果、问题和可复现入口。
2. 更新 `NEXT_ACTIONS.md`：按优先级列出下一步。
3. 更新 `DECISION_LOG.md` 和 `MATERIAL_INDEX.md`。
4. 在 `SESSION_SUMMARIES/` 新增本次会话摘要。
5. 运行 `git status --short`，检查未跟踪和已修改文件。
6. 仅暂存本次应上传的文件，并运行 `git diff --cached --name-status`。
7. 确认没有隐私数据、原始影像、密钥或大型文件后提交并推送。
8. 报告分支、提交哈希、推送结果和未上传文件。

人工操作时可使用：

```powershell
git status --short
git add <确认安全的文件或目录>
git diff --cached --name-status
git diff --cached
git commit -m "描述本次成果"
git push origin main
```

不建议不检查就执行 `git add .`。如需确认某个文件为何被忽略：

```powershell
git check-ignore -v "文件路径"
```

## 在另一台设备继续

1. 确认旧设备已经推送。
2. 在新设备项目根目录执行 `git pull --rebase origin main`。
3. 检查 `git status` 应处于干净状态。
4. 将“开始工作提示词”发给新设备上的 Codex。
5. AI 根据 `10_handoff` 恢复项目状态，再继续下一项任务。

GitHub 会同步项目文件、代码和交接摘要，但不会把 Codex 原始聊天界面同步到另一台设备。需要保留的对话结论必须写入 `SESSION_SUMMARIES`。

## 目录

- `00_project`：研究目标、问题、术语和决策。
- `01_literature`：检索、文献、阅读笔记和引用库。
- `02_baselines`：基线方法、外部仓库和复现记录。
- `03_code`：本论文自行编写的代码、配置、测试和环境文件。
- `04_experiments`：实验计划、运行记录、检查点和原始结果。
- `05_analysis`：统计、消融、误差分析和整理后结果。
- `06_figures`：绘图脚本、源数据、参考样式和导出图。
- `07_manuscript`：证据链、章节规划、论文草稿和定稿。
- `08_reviews`：自审、AI 预审、人工审阅和回复跟踪。
- `09_submission`：期刊规则、投稿检查表和最终提交包。
- `10_handoff`：供不同设备和新 Codex 任务恢复上下文的交接文件。

## 紧急情况

如果怀疑敏感文件已经提交或推送，立即停止继续提交，不要只删除工作区文件。应检查 Git 历史并更换已经暴露的密钥；历史清理可能影响所有克隆，需要单独处理。
