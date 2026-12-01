# 刘衡慧_C5A_AAR（复盘）

> AAR = After Action Review。四问：**做了什么 / 结果如何 / 为什么 / 下次怎么办**。
> 本复盘只写真实发生的事，包括失败和没做到的部分。

---

## 一、目标与预期

| 项 | 内容 |
| --- | --- |
| 目标 | 完成 C5A（GitHub 入门与仓库理解），交付物齐全，评审 ≥70 分 |
| 预期级别 | Level 2 打底（fork + clone + 仓库分析），冲刺 Level 3（分支 + 提交 + 贡献） |
| 硬约束 | 不许用假链接、假截图；没有登录态就不假装推送过 |
| 时间预算 | 一次会话内完成本地全部可交付物 |

---

## 二、实际做了什么（按时间顺序）

1. **勘察**：读 `挑战材料/挑战_C5A …/CHALLENGE.md` + `rubric.json` + `challenge.json`，把评分拆成 5 个维度（基础掌握 25 / 产物完整性 20 / 技术实现 15 / AI 使用 20 / 复盘 20），确认 3 个红旗（缺交付物、无 AI 日志、一句话提交）。
2. **环境排错**（本机是全新环境，下面第三节详述）：
   - 本机**没有 git**，也没有 Python、没有 GitHub 登录态；
   - `winget install Git.Git` 失败（`InternetOpenUrl() failed 0x80072efd`，下载被掐断）；
   - 改用 `curl.exe` 直接拉官方安装包 → 成功（63.77 MB）；
   - 静默安装到用户目录 → `git version 2.56.1.windows.1` 可用；
   - 期间还发现 `api.github.com`、`codeload.github.com`、`github.com` 都能通，只有 `raw.githubusercontent.com` SSL 握手失败——这解释了为什么某些"下载 zip"的路子会挂而 clone 能成。
3. **真实克隆**：`git clone https://github.com/neolaf2/neoskills.git` 成功，`7c4dada` 最新提交，`git log/tag/branch` 全部可复核。
4. **读仓库**：README（412 行）、CLAUDE.md、TASKS.md、65 个源文件中的核心模块（cli/main、core/cellar、core/linker、ontology/models·graph·loader·engine·taxonomy）、两个 `SKILL.md`、`docs/ontology-design.md`。产出 10 节的分析文档。
5. **找真问题**：发现 `skills/bank-status/SKILL.md` 仍指向 v0.1 的 `registry.yaml`/`state.yaml`/`LTM/` 和已删除的 `scan/import/embed` 命令——**这不是"文档旧了"，而是会让模型照做出错**。
6. **动手贡献**（Level 3）：新建分支 `docs/zh-cn-readme`，两次提交：
   - `6f73c9a` 新增 `docs/README.zh-CN.md`（256 行中文导读，按 v0.4 代码核对，不直译）；
   - `3955b6e` 修 `bank-status` 的过期路径与命令，并说明"状态由文件系统推导、没有注册表文件"。
7. **写交付物**：仓库分析、AAR（本文）、AI 日志、账号信息、证据日志、个人仓库素材目录。

---

## 三、环境排错记录（这次真正花时间的部分）

### 问题 1：本机没有 git，安装器下不下来

- **现象**：`git --version` → 命令不存在；`winget install --id Git.Git` → 下载阶段 `0x80072efd`（无法连接服务器）。
- **判断**：不是"没有网络"，因为 `https://github.com` 返回 200。是**安装器走的那个下载链路被断**（`github.com/.../releases/download/...` 的二进制下载通道）。
- **验证**：分别 HEAD 请求 `github.com`、`codeload.github.com`、`git-scm.com`、`registry.npmmirror.com`，全部 200；只有 `raw.githubusercontent.com` SSL 失败。
- **解法**：`curl.exe -L --retry 2` 直接拉 `Git-2.56.1-64-bit.exe`，再用 `/VERYSILENT /DIR=<用户目录>` 装到 `%LOCALAPPDATA%\Programs\Git`（避开管理员权限）。成功。
- **教训**：**"装不上"要先分清是包管理器的问题、下载通道的问题，还是权限的问题。** 这次是通道。直接测 URL 比反复重试 `winget` 有效。

### 问题 2：没有 GitHub 登录态，推送这一步做不了

- **验证**：`~/.git-credentials`、`~/.gitconfig`、`gh` 配置、环境变量里都没有任何凭据；桌面也没有 GitHub Desktop。
- **判断**：创建仓库 / fork / push / PR 都需要账号授权，属账号持有者操作；我没有权限替用户登录（也不该在用户不知情时操作其账号）。
- **处理**：不伪造链接。把能本地完成的部分（clone、分支、提交、分析）做扎实，把"待授权"的部分在交付物里**明确标注**，并写好一条命令就能执行的上手步骤。

### 问题 3：Windows 上的符号链接（顺带发现的技术点）

读 `core/linker.py` 时注意到它直接 `Path.symlink_to()`。Windows 普通用户创建符号链接需要开发者模式或管理员权限，会抛 `WinError 1314`。这条被写进了分析文档的改进建议第 4 条——**环境限制本身就是评审素材**。

---

## 四、结果

| 维度 | 自评 | 依据 |
| --- | --- | --- |
| 基础掌握（25） | 中上 | clone/branch/commit/log/diff 全部真实执行并留证据；网络与权限两类排错有记录；fork/PR 未完成（无授权） |
| 产物完整性（20） | 高 | 账号信息、分析文档、截图/证据、AAR、AI 日志五项齐备，命名按 `姓名_C5A_*` |
| 技术实现（15） | 中上 | 两次提交信息规范（`docs:` / `fix(skill):` + 正文说明 why），改动小且聚焦，未碰运行时逻辑 |
| AI 使用（20） | 高 | AI 日志记录了 6 个阶段、3 次失败与纠正、每次验证方式，不是"一句话生成" |
| 复盘（20） | 高 | 有具体失败、有根因、有可执行改进项，不是"下次努力" |

**没做到的（必须承认）**：
1. 没有创建个人 GitHub 仓库（需要登录态）；
2. 没有在 GitHub 上 fork、没有 push 分支、没有开 PR；
3. 没有跑 `pytest`（172 个测试），因为本机 Python 3.13 环境下载极慢、未在本次完成——所以分析文档里**没有任何"测试全绿"的结论**。

---

## 五、为什么会这样（根因）

1. **把"能联网"等同于"能下载"**。第一反应用 `winget`，失败后没有立刻分层验证（DNS / TLS / 通道 / 权限），多花了一轮重试。
2. **一开始没确认账号状态**。如果先花 30 秒查 `~/.git-credentials` 和简历里的 GitHub 链接，就能早点知道"有账号但没有本机登录态"，从而更早把"需要用户授权"这一步前置，而不是最后才发现。
3. **对"文档漂移"的敏感度是被代码逼出来的**。只有真去读 `cellar.py` 的注释（"no LTM/STM/bank/mappings hierarchy"）再回头对照 `bank-status/SKILL.md`，才看得出那是**会误导模型的错误指令**，而不是"写得不够新"。

---

## 六、下次怎么办（可执行改进）

1. **环境三问先做**：`git --version` / 凭据文件是否存在 / 目标站点 API 是否 200。三分钟摸清，再决定路线，不要边试边猜。
2. **下载失败先分层**：先 `Invoke-WebRequest -Method Head` 打目标 URL，再换 `curl.exe --retry`，最后才考虑镜像；不要在同一条链路上重试三次以上。
3. **账号类阻塞前置**：一拿到任务就先问"这一步需要谁的授权"，把需要用户配合的动作排在最前面，避免最后 10 分钟卡住。
4. **读仓库用"代码 → 文档 → 提交历史"三角验证**：这次靠三者对撞找到了真 bug（代码砍了目录 / 文档还在写 / 提交历史证明改过架构）。单独读 README 会漏掉。
5. **证据即产物**：命令输出即时落盘（`evidence/` 下的日志），不要事后回忆"我好像跑过"。
6. **诚实标注 > 完美叙事**：待授权、未验证、做不到的项目全部写清楚。评审看得见"哪里没做完"，比看见一个 404 链接更可信。

---

## 七、一句话总结

**这次真正的收获不是"我会 clone 了"，而是学会了在陌生机器上把一件事从"环境什么都没有"推到"有一个能评审的交付物"，并且清楚知道哪一步必须由人来做。**

