# 刘衡慧_C5A_仓库分析：neolaf2/neoskills

> 分析对象：`https://github.com/neolaf2/neoskills`（本地 clone 于 2026-12-02，commit `7c4dada`）
> 方法：完整阅读 README / CLAUDE.md / TASKS.md / 65 个 Python 源文件 / 2 个技能定义 / 本体设计文档，并用 `git log` 复核演进轨迹。文末"验证与局限"说明了哪些结论是读代码得出的、哪些是实际跑出来的。

---

## 一、一句话概括

neoskills 是一个 **"技能界的 Homebrew"**：把 AI 编程 Agent 的技能（一个带 `SKILL.md` 的目录）集中托管在 `~/.neoskills/taps/`（本质是 git clone 下来的仓库），再通过**每个技能一条符号链接**部署到 Claude Code / OpenCode / OpenClaw 的技能目录，并用一层可选的**本体属性图**（`ontology.yaml` 侧车文件）描述技能之间的依赖、组合与生命周期。

一句话版本：**它解决的不是"写技能"，而是"技能多了以后怎么管、怎么部署、怎么发现关系"。**

---

## 二、仓库基本盘（可复核）

| 项 | 值 | 来源 |
| --- | --- | --- |
| 默认分支 | `main` | `git branch -a` |
| 提交数 | 40 | `git rev-list --count HEAD` |
| 时间跨度 | 2026-02-06 → 2026-03-30 | `git log --reverse` / `git log -1` |
| 标签 | v0.2.0 / v0.2.1 / v0.3.0 / v0.3.1 / v0.4.1 / v0.4.2 | `git tag` |
| 许可 | MIT | LICENSE |
| 语言/构建 | Python ≥ 3.13，hatchling，Click CLI，发布到 PyPI | pyproject.toml / README |
| 源码规模 | `src/` 下 65 个 `.py`，约 6.3k 行；`tests/` 17 个文件，文档称 172 个测试 | 目录扫描 / README |
| 仓库内技能 | 2 个（`bank-status`、`skill-dedup`） | `skills/` |

演进轨迹很清晰：v0.1 是"跨 Agent 技能银行 + 迁移系统"（`neoskills_v0_1.md`、`v0_2.md`、`v0_21.md`、`v0_3.md` 四份设计稿留档），v0.3 转向 Homebrew 式的 tap/link 模型，v0.4 加上了本体图。`core/cellar.py` 的类注释直接写着 "Simplified from Workspace — no LTM/STM/bank/mappings hierarchy"——**这是一次真实的架构收敛：把复杂的"记忆/银行/映射"三层结构砍成"tap + 符号链接"一件事。**

---

## 三、目录结构（带注解）

```
neoskills/
├── src/neoskills/
│   ├── cli/            17 个 Click 命令模块：main.py 负责懒加载注册，
│   │                   tap/link/list/doctor/create/install/push/migrate/ontology…
│   ├── core/           工作区与文件系统层：
│   │                   cellar.py（~/.neoskills 目录 + config.yaml）
│   │                   linker.py（符号链接的建/删/体检）
│   │                   tap.py（git clone 技能仓库）、config.py、frontmatter.py
│   │                   checksum.py（SHA256）、index.py、resolver.py、manifest.py
│   ├── ontology/       v0.4 属性图图层：models（6 种节点/边枚举）、graph（SkillGraph，
│   │                   倒排索引 + 传递闭包 + 环检测）、loader（文件系统 → 图）、
│   │                   writer（图 → ontology.yaml）、engine（OntologyEngine 高层 API）、
│   │                   taxonomy（两级领域表）、lifecycle（状态机）、versioning（semver）、
│   │                   composition（pipeline/ensemble/selector）、export（Mermaid/DOT/JSON/ASCII）
│   ├── adapters/       三个 Agent 目标的适配器：claude / opencode / openclaw
│   ├── runtime/claude/ plugin.py —— 把 neoskills 包成 Claude Code 的 MCP server（12+ 工具）
│   ├── meta/enhancer.py "Claude 驱动的技能增强"（audit/normalize/add-docs/add-tests）
│   └── plugin/         plugin schema 与上下文
├── skills/             仓库自身作为"一个 tap"提供的技能：
│   ├── bank-status/    纯提示词技能（只读状态汇总）
│   └── skill-dedup/    带脚本的技能（scripts/dedup_scan.py，SHA256 去重）
├── tests/              unit（12 个模块）+ integration
├── docs/               ontology-design.md（31KB 设计文档，本体图的设计依据）
├── agents/             skill-dedup / deployer / importer / scanner 四个子 Agent 提示词
├── commands/ns.md      /ns 斜杠命令
├── .claude-plugin/plugin.json   插件清单
├── .github/workflows/  CI（lint + pytest）
├── pyproject.toml / uv.lock / Dockerfile / main.py
└── neoskills_v0_1.md … neoskills_v0_3.md   四代设计稿（很罕见、很值得读）
```

值得注意的一点：**工作区结构（`~/.neoskills/`）与仓库结构是两套东西**。仓库是"技能的源代码"；用户机器上的 `~/.neoskills/` 才是运行时工作区（`taps/`、`cache/`、`config.yaml`）。这是读这个仓库最容易混淆的地方，我在第四节拆开讲。

---

## 四、它到底怎么运转（架构）

### 4.1 四层结构

```
[CLI / MCP 插件]  用户与 Agent 的入口（Click 命令 或 Claude Code 内的 12+ 工具）
       ↓
[Ontology 图层]   可选：把技能建成属性图，做检索/依赖/组合/生命周期
       ↓
[Cellar + Tap]    ~/.neoskills/ 工作区；taps/ 是 git clone 来的技能仓库
       ↓
[Linker]          每个技能一条符号链接 → ~/.claude/skills/<skill-id>
```

### 4.2 数据流（`neoskills install kstar-loop` 一次调用发生了什么）

1. `Cellar.tap_skills_dir()` 在默认 tap（`mySkills`）里找到 `skills/kstar-loop/`；
2. `checksum.py` 对技能目录算 SHA256，写进索引，作为"内容身份"；
3. `Linker.link()` 在目标目录建 `kstar-loop` 符号链接，指回 tap 里的目录；
4. 若目标位置已有真实目录，`Linker` 会先把它移到 `cache/backup_<id>` 再建链接（可回滚）；
5. 之后 `ontology loader` 扫描 taps，读取每个 `SKILL.md` 与 `ontology.yaml`，物化成图。

### 4.3 三个关键设计决策（我认为这是仓库最值钱的部分）

**决策一：状态从文件系统推导，不存状态文件。**
`linker.py` 的注释是 "No state.yaml — derives all state from filesystem inspection"。`list_links()` 每次现扫目录：`is_symlink()` + `resolve()` + `is_relative_to(taps_dir)` 判定"是否受管、是否断链"。好处是**没有状态漂移**——用户手动删了链接，工具立刻知道；坏处是每次操作 O(n) 扫盘，技能上万时会有压力。

**决策二：元数据放侧车，不塞进 SKILL.md。**
`ontology.yaml` 与 `SKILL.md` 平级存放，且 CLAUDE.md 明确写 "excluded from checksums"。这保住了 `SKILL.md` 作为"给模型看的提示词"的纯净，同时让 20 多个本体字段可以独立演进；代价是**双文件一致性**要靠工具维护（`writer.py` 负责回写）。

**决策三：渐进式增强 L0→L3。**
L0 只有 `SKILL.md` 也能用（默认值兜底），L1 加类型/领域/标签，L2 加边，L3 加生命周期+版本+能力清单。这是一个**对存量技能零迁移成本**的设计——不强迫用户一次性补全元数据，`enrich` 可以批量升级。对"技能库"这种天然长尾、质量参差的资产，这个取舍是对的。

### 4.4 本体图实现细节

- `SkillGraph` 同时维护 `dict` 主存 + 多组倒排索引（domain / type / state / tag / namespace / enrichment），`discover()` 做多面交集检索；
- `dependencies/dependents(transitive=True)` 用 `_transitive_closure()` 做 BFS 闭包，并带深度保护（`find_path(max_depth=10)`）；
- `validate()` 检查断边（端点不存在）与环（按边类型分别检测）；
- `export.py` 支持 Mermaid / DOT / JSON / ASCII 树四种输出，意味着这个图**可以贴进文档、可以进 Graphviz、可以被别的程序消费**；
- `composition.py` 有 pipeline / ensemble / selector 三种组合语义，`compose` 会生成 `type=composite` 的新节点。

一个细节能看出作者的工程习惯：`OntologyLoader(skip_defaults=True)` 专为测试隔离而设，避免单测读到开发者本机真实的 `~/.neoskills/`——这是"测试不该依赖环境"的正确做法。

---

## 五、技能清单（逐个）

仓库里只有 2 个技能，但这两个恰好代表了两种基底，很有代表性。

| 技能 | 类型/基底 | 输入 | 输出 | 适用场景 |
| --- | --- | --- | --- | --- |
| `bank-status` | task / pure-prompt（只有 SKILL.md） | 用户一句"我的技能库里有什么" | 技能总数、按 tap/目标分布、断链告警、L0 待增强清单 | 日常盘点、排障前的体检 |
| `skill-dedup` | meta / script（`scripts/dedup_scan.py`） | 多个技能目录（bank + 各 Agent 目标 + 插件） | 三类重复报告（完全重复/内容分叉/命名相似）+ 可执行的合并方案，支持 `--json`、`--dry-run` | 导入前查重、清理历史遗留副本 |

`skill-dedup` 的分类逻辑值得单独说：它不是简单比文件名，而是

1. **完全重复** —— SHA256 相同，可直接把目标副本换成指向 bank 的符号链接；
2. **内容分叉** —— 同 ID 不同内容，脚本按"文件更多者更丰富"推荐保留方向；
3. **命名相似** —— ID 不同但名称/描述接近，标记为需人工判断（不自动合并）。

**这是"把不可靠的自动判断收敛到可 dry-run 的建议"的典型做法**：能确定的（哈希相同）自动做，不能确定的（语义相近）只报告。技能类资产最怕误删，这个分级很克制。

---

## 六、我觉得最有意思的技能：`skill-dedup`

理由不是它功能多强，而是它**把"技能库"当成一个有熵增问题的文件系统来治理**。

技能这种东西天然会重复：从 Claude Code 导入一份、从 OpenCode 导入一份、插件里再带一份，同一个技能三个副本，改了一个忘了另两个。`skill-dedup` 用内容寻址（SHA256）+ 分级策略 + dry-run，把这个"慢性病"变成一次可审计的操作。而且它自身是 **meta 类型技能**（操作其他技能），正好呼应本体里的 `SkillType.META`——仓库用自己的技能验证了自己的类型系统，这种自洽挺漂亮。

次要原因：它是仓库里唯一带可执行脚本的技能（`scripts/dedup_scan.py`），也是 `SkillSubstrate.SCRIPT` 的唯一实例，等于一份"脚本型技能长什么样"的活样例。

---

## 七、改进建议（每条都指到具体文件）

**1）`skills/bank-status/SKILL.md` 的内容已经过期，且会误导 Agent（我已修复，见第八节）**
它仍然让 Agent 去读 `~/.neoskills/registry.yaml`、`state.yaml`、`LTM/mappings/targets/`，并建议执行 `neoskills scan / import / embed`——这些路径和命令在 v0.3 重构（`Cellar` 取代 `Workspace`）后**全部不存在**。Agent 照着做会连续报"文件不存在"。这是文档漂移最危险的形态：不是人读到过时说明，而是**模型被指示去做无效操作**。

**2）版本号有两处真源，靠人肉同步**
`pyproject.toml` 与 `src/neoskills/__init__.py` 各写一遍，CLAUDE.md 用加粗强调"必须一起改"。而提交历史 `7c4dada chore: bump to 0.4.2 — fix version string in installed package` 正是一次"忘了同步"的现场。建议改成 hatch 的动态版本（`[tool.hatch.version] path = "src/neoskills/__init__.py"`），让 pyproject 从包内读取，物理上消灭双写。

**3）`ontology validate` 对 `belongs_to → domain` 边会误报断边**
CLAUDE.md 的 Known Issues 自己承认了：领域节点没有和技能节点放进同一张图，校验器按"边两端都必须是技能"来判断，于是所有 `belongs_to` 边都成了"broken edge"。建议二选一：把 `DomainNode` 提升为图的一等节点（`graph.add_domain` 已经存在，只差 `validate` 认它），或在 `validate()` 里按 `EdgeType.BELONGS_TO` 单独放行并校验 domain id 是否在 `taxonomy.get_all_domain_ids()` 里。

**4）符号链接模型在 Windows 上是"半可用"的**
`Linker.link()` 直接用 `Path.symlink_to()`。Windows 上创建符号链接需要开发者模式或管理员权限，普通用户会拿到 `OSError: [WinError 1314]`。仓库 CI 若没跑 Windows 的 link 测试，这个坑不会被发现。建议加一层 fallback：`symlink_to` 失败时退化为目录联接（`mklink /J`，无需特权）或 copy + 校验和记录，并在 `doctor` 里显式报告当前平台的部署模式。这不是吹毛求疵——C5A 这次挑战要求"clone 到本地电脑"，Windows 恰恰是主战场。

**5）仓库自称技能管理器，但自带技能只有 2 个，且没有 `ontology.yaml`**
`skills/*` 下两个技能都是 L0（只有 SKILL.md），`ontology discover / stats` 在这个仓库自己身上几乎没有可展示的内容。一个"技能库工具"最有力的 demo 是自己的库。建议给这两个技能补 `ontology.yaml`（L1），再加 2–3 个真实在用的技能，让 `ontology graph` 的输出能直接放进 README 当截图。

**6）（可选）`cli/main.py` 的懒加载把错误吞掉了**
`_register_later_commands()` 里 `except (ImportError, AttributeError): pass`——命令模块写崩了，CLI 只是少一个命令，用户看到的是"命令不存在"而不是"导入失败在第几行"。建议在 `NEOSKILLS_DEBUG=1` 时打印异常，或至少把失败模块名收集起来在 `doctor` 里提示。

---

## 八、我做了什么（Level 3 贡献）

分支 `docs/zh-cn-readme`（基于 `7c4dada`），两个提交：

| commit | 内容 |
| --- | --- |
| `6f73c9a docs: add Chinese README (zh-CN) for neoskills` | 新增 `docs/README.zh-CN.md`（256 行）：安装、快速上手、`~/.neoskills` 目录结构、符号链接部署模型、本体 L0–L3、CLI 速查、开发约定，全部按 v0.4 实际代码核对，而非直译 |
| `3955b6e fix(skill): update bank-status paths to v0.4 workspace layout` | 修掉第七节第 1 条：把 `bank-status` 的读取路径换成 `config.yaml` + `taps/<tap>/skills/` 实际布局，把已删除的命令换成 `list / info / ontology stats / doctor`，并在正文说明"状态由文件系统推导、没有注册表文件" |

为什么这样选：中文 README 解决"中文用户上手成本"，而 `bank-status` 修复解决"模型被错误指令带偏"。前者是加法，后者是止血，两者都不改运行时逻辑，PR 风险低、易被接受。

---

## 九、学习收获：关于 Agent 技能设计

1. **技能是"目录"而不是"文件"。** 一个 `SKILL.md` + 可选 `scripts/`、`references/`、`assets/`，天然支持"提示词 + 可执行代码 + 参考资料"三种载体。这比把一切塞进一个巨大的 prompt 更可维护——脚本跑得动的东西不该让模型"想象着做"。
2. **渐进增强优于强制规范。** L0 能跑、L1 才补元数据，让存量资产零成本接入。反过来（先要求全字段）会导致大量技能永远填不全，元数据反而变成噪音。
3. **元数据与提示词分离（侧车文件）是正确的边界。** `SKILL.md` 是给模型读的行为指令，`ontology.yaml` 是给工具读的机器元数据；混在一起会让两边都变脏，还会污染校验和。
4. **状态能从文件系统推导，就不要写状态文件。** 少一份"需要维护的真相"，就少一类"状态和现实不一致"的 bug。
5. **技能之间需要类型化的边。** 只有名字和描述时，技能库是一堆散点；有了 `requires / composes_with / conflicts_with`，才能做依赖检查、组合成流水线、发现冲突。这是从"文件柜"到"知识图谱"的分水岭。
6. **文档漂移是技能系统的头号隐性故障。** 代码重构砍掉一层目录，技能里的路径就全错，而模型会照做。技能文档需要和代码一起被测试（比如断言文中出现的 `~/...` 路径都真实存在）。

---

## 十、验证与局限（诚实说明）

**实际做过的：**
- `git clone https://github.com/neolaf2/neoskills.git`（真实克隆，非网页下载 zip）；
- `git log/tag/branch/rev-list` 复核提交数、时间跨度、作者、标签；
- 逐文件阅读 65 个源文件中的核心模块（cli/main、core/cellar、core/linker、ontology/models、graph、loader、engine、taxonomy 的方法清单），统计行数与模块职责；
- 完整阅读 README（412 行）、CLAUDE.md、TASKS.md、两个 `SKILL.md`、`docs/ontology-design.md` 的结构；
- 在 `docs/zh-cn-readme` 分支上完成两次提交，并用 `git show --stat` 核对改动范围。

**没有做/做不到的：**
- 未运行 `pytest`（172 个测试）：需要 Python 3.13 + `uv sync` 拉取全部依赖，本机环境不具备（详见 AAR 的"环境排错"一节）。因此"测试是否全绿"我没有结论，本文所有判断都来自**静态阅读**，没有拿测试结果当证据。
- 第 4 条建议（Windows 符号链接）是基于 `linker.py` 代码与本机平台常识的推断，我没有在 neoskills 里实际触发 `WinError 1314`（没有安装其依赖来跑 `install`）。
- 未向原仓库提交 PR（无 GitHub 登录态，见 AAR）。

> 结论的可信度分级：结构描述、命令清单、模块职责 = 直接读代码/文件得出；架构意图与设计取舍 = 读代码 + 设计文档 + 提交历史的推断；改进建议 = 推断 + 已知问题清单，其中第 1 条已在本地修复并被 `git diff` 验证。

