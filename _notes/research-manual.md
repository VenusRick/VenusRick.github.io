---
title: "Human-AI Collaborative Research Manual"
date: 2026-12-04
category: "Methodology"
tags: [Workflow, LLM Agents, Playbook]
summary: "An end-to-end human-AI research workflow and prompt playbook covering literature review, baseline reproduction, idea vetting, experimentation, paper writing, and rebuttal (in Chinese)."
---

| 点这里直达 | 你现在想干嘛 |
|---|---|
| [Step 0 项目初始化](#step-0) | 开一个新课题，先建好规范目录和 Agent 铁律 |
| [1.1 单篇论文快采入库](#step-1) | 刷到一篇不错的论文，让 CLI 立刻吃透并入库 |
| [1.2 – 1.4 批量调研与找空白](#step-1) | 系统调研一个方向、建文献表、查审稿雷区 |
| [Step 2 基线复现与验毒](#step-2) | 复现论文代码、查论文与代码出入、测数据泄漏 |
| [Step 3 立意交锋与定主线](#step-3) | 有几个模糊想法，想让多视角 Agent 互相挑刺 |
| [Step 4 方案设计与代码实现](#step-4) | 设计创新点、写开关化代码、核对公式与退化验证 |
| [Step 5 实验设计跑数与复盘](#step-5) | 冻结评测协议、核对评测口径、派单跑实验、复盘 |
| [Step 6 论文写作](#step-6) | 按节写论文（方法/实验/摘要/Intro/结论/RW）与画图 |
| [Step 7 终审模拟审稿与闭环](#step-7) | 交稿前抓错、模拟审稿、写 Rebuttal 与结项复盘 |
| [附录：最小模板库](#appendix) | 查目录结构、`AGENTS.md`、`spine.md` 等模板原文 |

---

<h2 id="step-0">Step 0 项目初始化</h2>

**目的**：一次性建好目录、Agent 规则文件和三份贯穿文件（`spine.md`、`decisions.md`、`ledger.csv`）。
**人把关**：填好课题名、目标会议、领域专项风险。

<details markdown="1">
<summary><strong>【0.1】一键初始化课题脚手架</strong>（开新课题跑一次）</summary>

```text
你是科研工程助手，帮我在当前目录初始化一个新课题工作区。

输入：
- 课题名：[填入课题短名]
- 研究方向：[例：加密恶意流量检测]
- 目标会议与截稿日期：[例：CCS / NDSS / S&P，YYYY-MM-DD]
- 领域专项风险：[例：IP/端口/五元组/证书/时间戳捷径泄漏；random split 高估；类不平衡；概念漂移]

执行步骤：
1. 创建以下目录结构：
   - research/R1_survey/papers/
   - research/R2_repro/
   - research/R3_conference/
   - research/R4_method/
   - research/R5_exp_design/
   - research/R6_results/
   - paper/outline/  paper/points/  paper/draft/  paper/figures/scripts/  paper/final_check/
2. 在根目录生成以下文件（已有文件不覆盖）：
   - AGENTS.md：写入通用铁律（1.不擅自停止/跳步/降级，遇阻保留现场上报；2.事实标来源，缺失写[缺失]；3.区分[已验证]/[推断]/[待查]；4.产出写指定文件且不覆盖旧版；5.同步记录领域专项风险）
   - spine.md：主线卡（含场景任务、Motivation填空句、一句话立意、创新点↔实验表、Claim↔证据表、假摘要、冻结评测协议指针）
   - decisions.md：决策日志表（日期|阶段|决策|备选|理由|依据文件|影响范围）
   - notation.md：符号表（符号|含义|维度/范围|首次出现位置）
   - research/R6_results/ledger.csv：表头 exp_id,method,dataset,split,metric,seed,value,log_path,commit,exec_sheet,date,status

输出：列出创建的全部路径。
```

</details>

---

<h2 id="step-1">Step 1 文献收集与方向扫描</h2>

**目的**：日常看到好论文随时入库；开题期系统摸清领域主流路线、审稿雷区与真空白。
**人把关**：A 档论文亲自读原文；抽查 5 行文献矩阵防编造；拍板 1–2 篇进 Step 2 复现（记入 `decisions.md`）。

<details markdown="1">
<summary><strong>【1.1】单篇论文快采入库</strong> <code>[可随时用]</code>（刷到好论文立刻丢给 CLI）</summary>

```text
你是领域研究助手，快速精读下面这篇论文并结构化入库。

输入：
- 论文：[贴链接 / arXiv ID / 本地 PDF 路径 / 标题]
- 关注侧重（可选）：[例：它的数据划分与特征构造，以及能不能当基线复现]

执行步骤：
1. 提取论文核心事实（原文未提直接写[未提及]）：
   - 基本信息：标题、年份、出处、开源代码链接
   - 问题与假设：解决什么场景问题、指出前人哪条默认假设失效
   - 核心方法：输入输出、关键模块与机理（分条，3–5 句）
   - 实验设定：数据集、划分方式与分组键、指标、主要基线与核心数值
   - 局限与隐患：作者自述局限 + 从审稿人视角看到的潜在漏洞（数据泄漏/划分偏差/基线公平/部署代价）
2. 写入单篇精读卡：research/R1_survey/papers/[年份]_[短名].md
3. 将该论文追加为一行到 research/R1_survey/lit_matrix.md（文件不存在则先建表，列：ID|标题|年份|出处|档位|场景|任务|方法要点|数据集|划分方式|指标|开源|局限）。
4. 若根目录存在 spine.md，对比说明该论文与当前主线的关系（可作基线 / 撞车风险 / Motivation 佐证 / 仅作相关工作）。

输出：在终端给出 5 行内快报（核心价值、是否建议精读/复现、与当前课题关系）及写入路径。
```

</details>

<details markdown="1">
<summary><strong>【1.2】方向批量扫文献与建矩阵</strong>（系统摸底一个方向）</summary>

```text
你是领域调研员，对指定方向做系统文献扫描并建立文献矩阵。

输入：
- 方向与任务：[填入方向描述]
- 时间范围：[例：近 5 年]
- 优先来源：[目标会议/期刊列表] + 高影响力 arXiv
- 目标规模：约 [30] 篇核心论文

执行步骤：
1. 设计至少 5 组检索词（同义词、任务名、典型方法名），联网或查库检索。
2. 挑 3–5 篇高被引核心论文，向前查关键引用、向后查近期跟进工作。
3. 将纳入论文分三档：
   - A 档（约 3 篇）：奠基或当前 SOTA，优先复现
   - B 档（约 10 篇）：精读对比
   - C 档（其余）：扫摘要、主图与主表
4. 按原文提取每篇字段写入文献矩阵，原文缺失写[未提及]。
5. 写 300 字内方向全景：典型场景、核心任务、主流路线、公认难题（每条判断后附支撑论文 ID）。

输出：写入 research/R1_survey/lit_matrix.md（若已有单篇快采记录则合并去重，不覆盖已有条目），含「文献矩阵表」「检索词与命中记录表」「方向全景」。
```

</details>

<details markdown="1">
<summary><strong>【1.3】OpenReview / 审稿意见雷区提炼</strong></summary>

```text
你是顶会领域审稿分析员，提炼本方向审稿人的真实关注点与拒稿雷区。

输入：
- 文献矩阵：research/R1_survey/lit_matrix.md（优先取 A/B 档；若目标会不公开审稿，补充同方向 OpenReview 公开记录，接收与被拒均纳入）

执行步骤：
1. 检索并收集每篇的审稿意见、作者 Rebuttal、AC Meta-review 及原始链接。
2. 按类别归档质疑：新颖性 / Motivation / 实验充分性 / 基线公平 / 泛化与鲁棒 / 可复现 / 写作。
3. 统计各类出现频次，每类摘 1–2 条代表原话并附出处链接。
4. 提炼：接收论文如何有效化解核心质疑（3–5 条模式）；被拒论文的致命死穴（3–5 条）。

输出：写入 research/R1_survey/review_insights.md（频次与原话表 + 审稿人最在意的 5 件事 + 有效回应模式 + 常见致命问题）。
```

</details>

<details markdown="1">
<summary><strong>【1.4】研究空白三分类</strong></summary>

```text
你是研究选题分析员，基于文献与审稿记录筛选真正值得切入的研究空白。

输入：
- research/R1_survey/lit_matrix.md
- research/R1_survey/review_insights.md

执行步骤：
1. 列出至少 8 条候选空白，每条一句话，附来源（论文局限 / 审稿质疑 / 观察）。
2. 将每条严格归入三类之一：
   - 没人做：经多组检索与引用追踪未命中（必须附检索词、库、日期，仅写“检索未命中”）
   - 做不了：卡在数据、算力、标注或伦理（写清具体卡点）
   - 不值得做：场景过小、提升上限低或已有足够好方案（写清依据）
3. 对「没人做」条目补充评估：重要性（谁在乎/何场景）、所需数据与算力、与现有条件的匹配度。

输出：写入 research/R1_survey/gaps.md，按三类分节，「没人做」用表格输出。
```

</details>

---

<h2 id="step-2">Step 2 基线复现与验毒</h2>

**目的**：跑通 1–2 个强基线作底座，查清论文与代码的出入、测出数据集捷径泄漏，把异常现象攒成 Motivation 证据。
**人把关**：核对代码差异项；亲看复现与泄漏探针原始日志；拍板基座基线及 commit（记入 `decisions.md`）。

<details markdown="1">
<summary><strong>【2.1】基线复现执行</strong></summary>

```text
你是实验工程师，严格按官方设置复现目标基线。

输入：
- 论文与官方仓库：[论文名] | [仓库 URL @ commit]
- 论文报告参考值：[表号 / 数据集 / 指标 / 数值]
- 运行环境：[服务器 / conda 环境 / GPU]
- 路径：代码 [路径]，数据 [路径]，输出 [新建独立目录]
- 复现容差：[例：主指标差距 ≤ 1.0%]

执行步骤：
1. 对照 README 与论文实验节，列出全部配置（超参、种子、预处理、划分、epoch、模型选择），每项标注来源（论文/代码/缺失）。缺失项先列清单等我确认，不自行猜测。
2. 按官方原样配置运行 3 个种子（[0, 1, 2]），计算 mean±std。
3. 记录每条执行命令、commit、配置路径和日志路径。

硬约束：
- 严禁修改官方结构与超参；严禁用测试集选任何东西；严禁覆盖已有结果目录。
- 遇报错、OOM、数据缺失或掉点超容差：立即保留现场，列出现象、已试方法与可选方案上报，不擅自换小数据、减轮数或降级。

输出：写入 research/R2_repro/repro_report.md（论文vs复现对比表 + 配置来源表 + 完整命令）。
```

</details>

<details markdown="1">
<summary><strong>【2.2】基线代码 vs 论文一致性核对</strong> <code>[新会话]</code></summary>

```text
你是独立代码审计员（只核对，不改代码），逐项比对基线代码是否与论文声明一致。

输入：
- 论文：[论文标题或路径]
- 基线代码：[仓库路径 @ commit]

执行步骤：
1. 从论文提取声明清单：各模块结构、损失函数、训练流程、数据预处理、划分、评测指标与超参（附节号/公式号/表号）。
2. 在代码中逐条定位实现（文件:行号），判定为：一致 / 不一致（写差异）/ 代码多出（隐藏技巧或后处理）/ 论文有但代码未实现。
3. 必查 5 项，逐项答「是/否」并附代码行号证据：
   a. 归一化、编码器、词表等统计量是否仅在训练集 fit
   b. 划分是否在去重后进行；同会话/同主机/同时间窗样本是否跨集
   c. 阈值、早停、模型选择是否碰过测试集
   d. 指标平均方式（macro/micro/weighted）、计算级别是否与论文一致，有无静默漏类
   e. 测试阶段是否混入全局统计或训练集映射
4. 对每处不一致或隐藏操作，标注对结果的影响方向（高估/低估/不确定，标[推断]）。

输出：写入 research/R2_repro/code_paper_check.md（逐条对照表 + 必查 a–e 证据 + 需我裁决项）。
```

</details>

<details markdown="1">
<summary><strong>【2.3】数据集捷径与泄漏探针</strong></summary>

```text
你是数据审计员，检测数据集是否存在非语义捷径泄漏，并测试基线在更严划分下的掉点。

输入：
- 数据集：[名称与路径]
- 已复现基线：[名称与 commit]
- 探针字段组（按当前方向调整，以下为加密流量默认示例）：
  - G1 端点：IP、端口
  - G2 五元组整体
  - G3 明文元数据：证书字段、SNI 等
  - G4 时间/批次：绝对时间戳、采集批次
  - G5 平凡统计参照：流总字节数 / 包数

执行步骤：
1. 用简单模型（逻辑回归 / 随机森林 / 浅层 MLP），按基线相同划分，对 G1–G5 逐组单独训练评测（3 种子）。
2. 在更严格划分下重复（跨时间 / 跨端点 / 跨采集环境，按数据字段可用性选；不可用说明原因）。
3. 同步跑基线在原划分 vs 严格划分下的成绩，计算掉点幅度。

输出：写入 research/R2_repro/leakage_probe.md（探针结果表 + 结论：哪些字段构成捷径、基线在严格划分下掉点多少）。
```

</details>

<details markdown="1">
<summary><strong>【2.4】复现异常归档（攒 Motivation 弹药）</strong></summary>

```text
你是科研复盘助手，把复现阶段发现的所有异常收敛成潜在研究切入点。

输入：
- research/R2_repro/repro_report.md
- research/R2_repro/code_paper_check.md
- research/R2_repro/leakage_probe.md
- 运行日志目录：[路径]

执行步骤：
1. 汇总全部反常点：论文与代码出入、复现掉点、训练异常、数据异常、捷径探针发现。
2. 每条评估研究价值：可做 Motivation / 实验设计须避坑 / 无价值。
3. 选出价值最高的 Top 3，每条写清：为什么值得深挖、还缺哪一个最小实验就能坐实。

输出：写入 research/R2_repro/anomaly_log.md（异常汇总表 + Top 3 深挖方案）。
```

</details>

---

<h2 id="step-3">Step 3 立意交锋与定主线</h2>

**目的**：用多视角独立挑刺把候选立意的逻辑漏洞与撞车风险提前打穿，再由你拍板定 `spine.md`，并用最小动机实验验证。
**CLI 实操方式**：
1. 先跑 `3.1` 打包事实材料。
2. 开 1 个会话跑 `3.2a`（作者提 2–3 个立意）。
3. 并行开 3 个 `[新会话]` 分别跑 `3.2b` 导师、`3.2c` 审稿人 A、`3.2d` 审稿人 B（互相不可见）。
4. 视需要让作者会话再跑 1 轮回应，3 个审稿会话复议；最后开 1 个 `[新会话]` 跑 `3.2e` AC 汇总。
**人把关**：亲读原始意见 + 审稿人 A 找到的最致命 1–2 篇撞车论文；拍板立意写进 `spine.md` 与 `decisions.md`；看动机实验结果决定继续或回退。

<details markdown="1">
<summary><strong>【3.1】打包立意会前材料</strong></summary>

```text
你是资料汇编员，把前两步的已有事实压缩成一份中立会前材料包（只汇编，不加新判断，不替人选题）。

输入：research/R1_survey/ 与 research/R2_repro/ 全部文件
资源约束：[填写数据、GPU 算力、可用时间、目标会议及截稿日期]

执行步骤：
1. 方向概览（≤300 字，引 lit_matrix ID）。
2. A/B 档关键文献各一句话总结（附 ID）。
3. gaps.md 中「没人做」类全部条目。
4. review_insights.md 的审稿人最在意 5 件事与常见致命问题。
5. R2 复现事实：基线分数、代码-论文差异、泄漏探针结论、异常日志 Top 3。
6. 附上资源约束。每条事实标明来源文件。

输出：写入 research/R3_conference/materials.md。
```

</details>

<details markdown="1">
<summary><strong>【3.2a】立意角色：作者（陈述 / 回应）</strong></summary>

**第 1 轮：陈述立意**

```text
你是论文作者，基于材料包提出 2–3 个候选立意（所有论据须来自材料包）。

输入：research/R3_conference/materials.md

每个候选立意按以下 6 点输出：
1. 一句话立意（≤40 字）
2. Motivation 填空：现有方法默认 [A]；在场景 [S] 下 A 失效；导致 [M] 下降 [Z]（标证据来源；缺数据写[需动机实验]）
3. 一句话解决思路
4. 为什么是现在（新数据 / 新场景 / 新发现）
5. 预期贡献类型（新问题 / 新视角 / 新方法 / 新基准）
6. 最怕被问的 3 个问题

输出：写入 research/R3_conference/round1_author.md。
```

**第 2 轮：回应质疑（同一作者会话继续发）**

```text
读完本轮全部导师与审稿人意见（research/R3_conference/round2_*.md），逐条回应：
1. 每条明确表态：接受并修改 / 部分接受 / 附证据反驳。
2. 输出修订版候选立意（同 6 点结构），标出相对第 1 轮的具体改动。

输出：写入 research/R3_conference/round3_author.md。
```

</details>

<details markdown="1">
<summary><strong>【3.2b】立意角色：导师（价值与体量把关）</strong> <code>[新会话]</code></summary>

```text
你是[填入方向]领域资深导师，发过多篇[目标会议]论文。评估作者的候选立意是否值得做、能否在[时间约束]内做成并撑起目标会议。

输入：research/R3_conference/materials.md、research/R3_conference/round1_author.md

执行步骤：
1. 逐个候选评估 4 项：
   - 价值：谁在乎（工业界/学术界）？痛点真不真？
   - 可行性：现有数据/算力/时间够不够？最大风险点在哪？
   - 体量：做成后够不够一篇[目标会议]？缺什么？
   - 延展性：能否承接我的长期主线[长期方向]？
2. 明确拍板推荐 1 个候选（或建议合并哪两个）并给硬理由。
（若为复议轮：读 round3_author.md，说明推荐是否改变及原因。）

输出：写入 research/R3_conference/round2_mentor.md（复议轮写 round4_mentor.md）。
```

</details>

<details markdown="1">
<summary><strong>【3.2c】立意角色：审稿人 A（新颖性查重）</strong> <code>[新会话]</code></summary>

```text
你是[目标会议]资深审稿人，主审新颖性，对“换数据集/拼模块”严格把关。

输入：research/R3_conference/materials.md、research/R3_conference/round1_author.md

执行步骤：
1. 必须实际联网/查库检索，不凭记忆：为每个候选设计至少 3 组检索词，查近 3 年 arXiv / DBLP / Semantic Scholar / Google Scholar，列出最相近的 3–5 篇（标题、年份、出处、链接）。
2. 逐篇对比与候选立意的相同点与实质差异。
3. 给出新颖性判定：新问题 / 新视角 / 新方法 / 增量组合 / 已被做过。
4. 判为增量组合或已被做过时，点出最致命的撞车论文，并写明作者必须拿出什么证据才能翻盘。
（若为复议轮：读 round3_author.md，逐条判定质疑是否解除及剩余缺口。）

输出：写入 research/R3_conference/round2_reviewerA.md（复议轮写 round4_reviewerA.md）。
```

</details>

<details markdown="1">
<summary><strong>【3.2d】立意角色：审稿人 B（Motivation 与实验挑刺）</strong> <code>[新会话]</code></summary>

```text
你是[目标会议]审稿人，专挑逻辑漏洞、替代解释和实验缺陷。

输入：research/R3_conference/materials.md、research/R3_conference/round1_author.md

执行步骤：
对每个候选立意逐项审问：
1. 逻辑链：A → S → M 哪一环证据最弱？
2. 替代解释：观察到的现象能否用更简单原因解释（数据特性、实现 bug、评测口径、捷径特征）？
3. 现实性：场景 S 在真实部署中常见吗？有无数据支撑？
4. 实验门槛：证明该立意最少需哪些实验？现有数据够不够？
5. 领域专项风险：[例：加密流量——端点/证书/五元组/时间戳泄漏、random split 高估、类不平衡、分布漂移]。
6. 打分（1–10）并给出最主要拒稿理由；每条质疑必须写成可验证形式：“若作者能展示 X，则该顾虑解除”。
（若为复议轮：读 round3_author.md，逐条判定顾虑是否解除并更新分数。）

输出：写入 research/R3_conference/round2_reviewerB.md（复议轮写 round4_reviewerB.md）。
```

</details>

<details markdown="1">
<summary><strong>【3.2e】立意角色：AC（汇总分歧清单）</strong> <code>[新会话]</code></summary>

```text
你是领域主席（AC），汇总本次立意交锋的共识与分歧，供研究者最终拍板（你不做最终决定）。

输入：research/R3_conference/ 下全部轮次记录

执行步骤：
1. 评估每个候选与[目标会议]口味的契合度。
2. 一句话检验：用一句话概括每个候选“解决什么问题 + 为何重要”，写不顺的直接标注。
3. 出总对照表：| 候选 | 一句话 | 导师推荐 | 审稿A判定 | 审稿B分数 | 核心支持 | 核心反对 | 未解除质疑 |
4. 列核心分歧清单：每条注明双方论据与出处文件，以及需要研究者裁决的具体问题。
5. 给出可迅速破局的补充验证建议（哪些分歧靠一个小实验或一次检索就能定案）。

输出：写入 research/R3_conference/minutes.md。
```

</details>

<details markdown="1">
<summary><strong>【3.3】动机实验设计 + 假摘要 v0</strong>（你拍板并填完 <code>spine.md</code> 1–3 节后跑）</summary>

```text
你是科研方案助手，为已拍板的主线设计最小动机实验，并起草假摘要 v0。

输入：
- spine.md（已更新第 1–3 节）
- 已复现基线：[名称 @ commit]

执行步骤：
【部分一：最小动机实验】
1. 设计严格对照（常规设定 vs 场景 S 设定），基线结构与超参完全不变。
2. 加入至少 1 个排除替代解释的对照组（如去捷径字段 / 换划分方式 / 打乱标签）。
3. 实验前写死判读规则：什么量化结果支持 Motivation，什么结果推翻它。
4. 给出 Figure 1 草图规格（横纵轴、对比项、预期形态）和直接可跑的运行命令。

【部分二：假摘要 v0】
1. 按「问题 → 现有缺口 → 本文思路 → 预期结果 → 意义」写一版摘要（英文 150–200 词或中文 ~300 字）。
2. 无实测数据时统一用占位符 [X%]，不写过程与局限。

输出：
- 动机实验方案写入 research/R3_conference/motivation_exp_plan.md
- 假摘要 v0 写入 spine.md 第 6 节（标明 v0 与日期）
```

</details>

---

<h2 id="step-4">Step 4 方案设计与代码实现</h2>

**目的**：把已验证的 Motivation 拆解为技术障碍 → 设计精炼方案（1 核心 + ≤2 辅助）及消融替代 → 开关化写代码 → 新会话逐公式核对并做退化验证。
**人把关**：每个模块回指 Motivation；理论命题假设自己验算；实现核对全绿 + 开关全关与基线逐值一致。

<details markdown="1">
<summary><strong>【4.1】方法卡与消融替代清单</strong></summary>

```text
你是算法架构师，把 Motivation 拆解为可实现的方法设计，并同步规划消融替代方案。

输入：
- spine.md
- 动机实验结果：[路径]
- 基线代码：[路径 @ commit]

执行步骤：
1. 拆解「问题—原因—模块」映射表：
   | 问题 | 根因 | 对应方案 | 核心/辅助 | 作用机理 | 验证实验 |
   约束：核心创新严格 1 个，辅助模块 ≤2 个，多余想法放入文末「备选」。
2. 为每个模块写清：输入输出张量 shape 与类型、在基线代码中的具体改动点（文件/函数）、新增参数量与计算量估计、关键数学公式。
3. 理论分析：列出可推导的性质命题草稿（收敛性/不变性/误差界/复杂度）及所需假设，标明待严格证明处。
4. 消融替代清单：为每个核心/辅助模块列 2–3 个更简单替代——① 直接去掉(w/o) ② 最朴素版（如均值池化/固定权重） ③ 文献常见替代（标出处），写清审稿人为何会问及预期差异[推断]。

输出：
- research/R4_method/method_card.md
- research/R4_method/alternatives.md
```

</details>

<details markdown="1">
<summary><strong>【4.2】方法代码实现（开关化 + 单测 + 冒烟）</strong></summary>

```text
你是深度学习算法工程师，按方法卡在基线代码上实现新模块与消融替代。

输入：
- research/R4_method/method_card.md
- research/R4_method/alternatives.md
- 基线代码：[路径 @ commit]
- 目标新分支名：[分支名]

执行步骤：
1. 从基线 commit 切出新分支，确保基线原配置可原样运行。
2. 仅在方法卡列出的改动点实现各模块与替代方案，全部做成独立 config 开关便于消融；需改范围外代码先列清单上报。
3. 为每个新增模块写最小单元测试（验证输入输出 shape 及关键数学性质，如权重归一化和为 1）。
4. 跑小步冒烟测试（[子集/步数]），仅验证前向/反向/日志无报错，不作实验结果。

硬约束：
- 严禁修改评测代码、数据划分、预处理脚本。
- 发现方法卡设计在实现上跑不通，保留问题上报，不擅自魔改设计。

输出：汇报代码 diff 摘要表（文件|函数|改动|对应方法卡项）、配置开关清单、单测与冒烟日志路径。
```

</details>

<details markdown="1">
<summary><strong>【4.3】实现核对：代码 vs 方法卡 + 退化验证</strong> <code>[新会话]</code></summary>

```text
你是独立代码审计员（只核对，不改代码），逐公式审查实现是否与方法卡严格一致，并运行退化验证。

输入：
- research/R4_method/method_card.md
- 实现分支：[分支名 @ commit]
- 基线代码：[路径 @ commit]

执行步骤：
1. 从方法卡逐条提取计算步骤与公式，在代码中定位（文件:行号），判定：一致 / 不一致 / 代码多出 / 未实现。
2. 必查 6 项，逐项答「是/否」并附代码证据：
   a. 张量维度与公式下标一致
   b. norm / softmax / pooling 作用维度正确
   c. mask 方向与填充取值正确
   d. 无意外梯度截断（detach / no_grad / inplace）
   e. train 与 eval 模式差异（dropout / BN / 采样）处理正确
   f. 损失函数各项权重与正负号正确
3. 退化验证：将全部新模块开关关闭，用同一种子跑通与基线相同的输入，逐值比对输出与 loss；若不一致则定位根因。

输出：写入 research/R4_method/impl_check.md（逐条核对表 + 必查 a–f 证据 + 退化验证命令与对比结果 + 待修复清单）。
```

</details>

---

<h2 id="step-5">Step 5 实验设计、跑数与复盘</h2>

**目的**：先预判审稿人问题再反推实验；冻结评测协议并独立核对评测代码；批量派单跑数；独立对账并复盘回写假摘要。**证据未站稳就回到 Step 4/5 循环，站稳后冻结证据转入写作。**
**人把关**：审定并冻结 `eval_protocol_frozen.md`（记日期与 commit 进 `decisions.md`）；亲自核对手算样例；抽查 ≥2 份原始训练日志；审批假摘要更新与证据冻结。

<details markdown="1">
<summary><strong>【5.1】审稿人问题清单 + 实验矩阵 + 评测协议草案</strong></summary>

```text
你是实验架构师，从目标会议审稿人视角反推完整实验矩阵与评测协议草案。

输入：
- spine.md
- research/R4_method/method_card.md、alternatives.md
- research/R1_survey/review_insights.md
- 参考对齐论文：[论文列表与表号]

执行步骤：
1. 列审稿人最可能提的 5 类问题：有效吗(主结果) / 为什么有效(消融机制) / 何时有效(泛化鲁棒) / 代价多大(效率部署) / 边界在哪(失效案例)。每题标概率(高/中/低)与不答后果(致命/扣分/次要)。
2. 设计四类实验填进实验矩阵，确保全部「致命」问题有对应实验：
   - 对齐实验：严格复用参考论文数据集、划分、指标、基线（标明照搬哪篇哪表）
   - 主场实验：体现本文核心优势的真实/严格设定（标明对应创新点）
   - 消融实验：覆盖 alternatives.md 全部替代方案
   - 分析实验：敏感性、可视化、案例、吞吐/延迟/显存
3. 起草评测协议草案：写死数据集版本、预处理、划分方式与分组键、指标定义与函数参数、模型/早停/阈值选择规则、种子数与报告方式。

输出：
- research/R5_exp_design/reviewer_questions.md
- research/R5_exp_design/exp_matrix.md
- research/R5_exp_design/eval_protocol_draft.md（待我审定后另存为 eval_protocol_frozen.md 冻结）
```

</details>

<details markdown="1">
<summary><strong>【5.2】评测代码 vs 冻结协议核对 + 手算样例</strong> <code>[新会话]</code></summary>

```text
你是独立评测审计员（只核对，不改代码），确保本文代码与所有基线代码严格遵守冻结的评测协议。

输入：
- 冻结协议：research/R5_exp_design/eval_protocol_frozen.md
- 本文代码：[路径 @ commit]
- 各基线代码：[逐个列出路径 @ commit]

执行步骤：
1. 提取协议全部口径项（数据版本、预处理、划分与分组键、指标公式与参数、选模/早停/阈值规则、种子数），做三方对照（协议 vs 本文代码 vs 基线代码），定位文件:行号并判定一致与否。
2. 必查 7 项，逐项答「是/否」并附代码证据：
   a. 测试集零参与训练、调参、早停、阈值与模型选择
   b. 归一化/编码器/词表仅在训练集 fit
   c. 按分组键划分，同组样本零跨集
   d. 本文与全部基线共用同一划分文件与预处理输出
   e. 指标函数参数（average/labels/pos_label/FPR阈值等）与协议一致
   f. 报告数值取自按规则选出的最终模型，非测试集峰值 epoch
   g. 基线沿用官方配置，未被私改
3. 手算验证：构造 5–10 条极小虚拟样本，手工算出各项指标值，再调用项目评测函数运行对比，附上样本、手算步骤和程序输出。

输出：写入 research/R5_exp_design/eval_code_check.md（三方对照表 + 必查 a–g 证据 + 手算验证记录 + 待修复清单）。
```

</details>

<details markdown="1">
<summary><strong>【5.3】实验执行单</strong>（每批跑实验填好直接丢给执行 Agent）</summary>

```text
你是实验执行工程师，严格按以下执行单运行本批实验并入账。

任务信息：
- 实验 ID：[如 E1, E2]（对应问题：[Q1, Q2]）
- 环境：[服务器 / conda / GPU / 绑核]
- 代码与冻结评测：[路径 @ commit]
- 数据与划分文件：[路径]
- 输出目录：[新建目录，禁止覆盖旧目录]

运行步骤：
1. [命令 1，含配置文件路径]
2. [命令 2]
- 固定种子：[例：0, 1, 2]

硬约束与遇阻上报：
- 禁止改基线结构/超参、禁止改冻结评测与划分、禁止用测试集选参、禁止擅自缩小规模或减种子。
- 遇报错、OOM、NaN、不收敛、结果超正常区间（[下界, 上界]）或基线偏离 R2 复现值超容差：立即保留现场并汇报现象、已试排错与建议，等待指令。

验收与输出：
1. 完成数必须 = 实验数 × 种子数，每行带日志路径与 commit。
2. 将逐次结果追加到 research/R6_results/ledger.csv（不覆盖旧行）。
3. 终端按表回报：| 实验ID | 状态(passed/failed/not_run) | mean±std | 日志路径 | 异常说明 |
```

</details>

<details markdown="1">
<summary><strong>【5.4】结果对账</strong> <code>[新会话]</code></summary>

```text
你是独立审计员，跳过执行回报总结，直接基于原始日志与结果文件做全量重算对账。

输入：
- 执行单：[路径]
- 原始结果与日志目录：[路径]
- research/R6_results/ledger.csv

执行步骤：
1. 直接解析原始日志/输出文件，重新计算每项实验的 mean±std。
2. 与执行回报及 ledger.csv 逐项比对，标出任何偏差。
3. 完整性检查：实验数×种子数是否齐全；commit 是否匹配执行单；评测脚本与划分文件是否仍为冻结版本。
4. 合理性检查：基线值是否仍在 R2 复现容差内；标记离群种子；抽查 2 条训练曲线确认正常收敛。

输出：写入 research/R6_results/reconcile_[YYYYMMDD].md（重算对照表 + 完整性与合理性结论）。
```

</details>

<details markdown="1">
<summary><strong>【5.5】复盘报告与假摘要回写</strong></summary>

```text
你是科研复盘分析师，基于对账后的真实结果评估实验假设、更新主线并起草新版假摘要。

输入：
- 最新对账报告：research/R6_results/reconcile_[YYYYMMDD].md 与 ledger.csv
- research/R5_exp_design/exp_matrix.md、reviewer_questions.md
- spine.md

执行步骤：
1. 逐实验判定：对照对应问题判「支持 / 不支持 / 不确定」，附数字证据与统计检验（配对检验或 bootstrap 置信区间；增益小于种子 std 不判为提升）。
2. 意外发现：单列未预期但有价值的现象，评估能否升级为更强卖点。
3. 更新 Claim–证据状态表（已支撑 / 部分支撑 / 无证据 / 被反驳）。
4. 给出假摘要 v[n+1] 修改提案：用实测数字替换占位符，改写或删去被反驳的 claim，附逐句 diff 与改动理由（不直接覆盖 spine.md）。
5. 列出下一步选项供我拍板（继续补哪些实验 / 改哪块方案 / 证据已稳可冻结转写作），写明各选项收益与代价。

输出：写入 research/R6_results/review_[YYYYMMDD].md。
```

</details>

> **证据冻结确认点**：确认 `spine.md` 待写 Claim 全为「已支撑」、`ledger.csv` 记录 commit/tag、评测协议未改动，在 `decisions.md` 记一笔即进入 Step 6。写作期间若补实验，回 Step 5 走完对账入账再引用。

---

<h2 id="step-6">Step 6 论文写作</h2>

**目的**：按 **方法 → 实验 → 摘要 → Intro → 结论 → Related Work** 顺写，每节在同一个 CLI 会话里分三步推（**L1 段落骨架 → 人审 → L2 带来源要点 → 人审 → L3 成文**），成文后立即开 `[新会话]` 过红区核查，最后人逐句精读。
**四条写作原则**：
1. 论文是学术发布会不是实验日记，只呈现成立的因果链。
2. 优势明说，断言严格匹配证据（“首个”需查重记录，“显著”需统计检验）。
3. 影响核心结论的负面结果不删，可收紧 Claim 或调整解释框架。
4. 所有数字 100% 来自 `ledger.csv`，符号统一遵循 `notation.md`。

<details markdown="1">
<summary><strong>【6.0】红区文字核查</strong> <code>[新会话]</code>（每写完一节必跑一次）</summary>

```text
你是独立论文审校员（只报问题，不重写全文），逐句核查本节草稿的全部红区风险。

输入：
- 本节草稿：paper/draft/[章节]_v[n].[tex/md]
- 唯一事实源：notation.md、research/R6_results/ledger.csv、research/R1_survey/lit_matrix.md
- 目标会议格式要求：[模板/页数/匿名要求]

逐句核查 8 项：
1. 语法、拼写、冠词、单复数、时态。
2. 术语、符号、缩写前后不一致，或与 notation.md 冲突；缩写首次未给全称。
3. 数字与 ledger.csv 不一致或小数位不统一（标出台账正确值与行号）。
4. 引用条目不在 lit_matrix 中，或引用表述与原文不符。
5. 图、表、公式、章节编号与交叉引用断链。
6. 违反会议格式（模板、字体、匿名泄露、图表排版）。
7. 长难句、指代不明、一段多主张、AI 腔套话（英文避开 Additionally / crucial / highlight / underscore / landscape / pivotal / showcase / enhance / foster、-ing 尾巴、serves as、not just... it's...；中文避开显著地/全面的/值得注意的是/总之）。
8. 断言超出证据、自我削弱措辞（如“仅”“遗憾的是”）。

输出：写入 paper/draft/[章节]_v[n]_check.md，表：| 位置(段#/句#) | 原文 | 问题类别 | 建议改法 | 级别(错误/建议) |
```

</details>

<details markdown="1">
<summary><strong>【6.1】W1 方法节 + Figure 2 架构图</strong>（同会话按 L1→L2→L3 推进）</summary>

```text
你是顶会论文写作搭档，协助我完成「Method 方法节」（语言：[英文/中文]，篇幅：[目标页数/词数]）。

输入：
- spine.md、research/R4_method/method_card.md、research/R4_method/impl_check.md、notation.md

工作流（严格分步，每步完成后停下等我审批再进下一步）：
- L1 段落骨架：只输出表 | 段# | 本段一句话主张 | 对应 spine/模块 | 所需公式或引用 | 与上段衔接 |，存 paper/outline/method_v1.md。
- L2 要点展开：每段展成 3–6 条要点，每条标类型(论点/定义/机理/过渡)与来源(代码位置/公式号)，存 paper/points/method_v1.md。
- L3 正式成文：严格按已批要点成文，每段首句为核心主张，文末列「最没把握的 3 句话」，存 paper/draft/method_v1.tex。

本节专属规则：
1. 结构：问题形式化（同步更新 notation.md）→ 总体框架与 Figure 2 → 各模块（核心创新置顶且篇幅最大，每模块按“回指 Motivation → 设计 → 公式 → 机理”写）→ 理论分析（显式写假设，证明放附录，标出待验算步骤）→ 复杂度分析。
2. 每个公式必须在 impl_check.md 中有对应代码，无对应不写。
3. 不写实现流水账，超参细节留给实验节或附录。

【可选附加】在成文同步输出 Figure 2 架构图说明（paper/figures/fig2_spec.md）：全量模块/数据流/关键 shape/损失项、核心模块视觉突出方式、与 notation.md 一致的符号、完整图注与布局草图。

现在先执行 L1 段落骨架。
```

</details>

<details markdown="1">
<summary><strong>【6.2】W2 实验节 + 图表脚本</strong>（同会话按 L1→L2→L3 推进）</summary>

```text
你是顶会论文写作搭档，协助我完成「Experiments 实验节」（语言：[英文/中文]，篇幅：[目标页数/词数]）。

输入：
- research/R5_exp_design/exp_matrix.md、eval_protocol_frozen.md、reviewer_questions.md
- research/R6_results/ledger.csv 及最新复盘报告

工作流（每步停下等我审批）：
- L1 段落骨架：表 | 段# | 一句话主张 | 回答的问题编号 | 对应图表/台账 |，存 paper/outline/experiments_v1.md。
- L2 要点展开：每段 3–6 条要点，所有数字标明 ledger.csv 行号，存 paper/points/experiments_v1.md。
- L3 正式成文：按要点成文，文末列「最没把握的 3 句话」，存 paper/draft/experiments_v1.tex。

本节专属规则：
1. 结构：实验设置（数据集/分组键/指标/基线/细节，与冻结协议一致）→ 主结果(对齐) → 主场实验 → 消融 → 分析 → 效率。
2. 每小节首句直接点明本实验回答什么核心问题。
3. 主表标清 mean±std 与种子数，最优加粗、次优下划线，基线标明复现值或引用原文。
4. 增益小于种子 std 不写“提升”，无统计检验不写“显著”。

【图表与绘图脚本】同步输出 paper/figures/figure_plan.md（表：图表#|一句话结论|类型|台账筛选条件|自包含图注）并在 paper/figures/scripts/ 编写直接读取 ledger.csv 的绘图脚本（严禁手抄硬编码数字）。

现在先执行 L1 段落骨架。
```

</details>

<details markdown="1">
<summary><strong>【6.3】W3 摘要</strong></summary>

```text
你是顶会论文写作搭档，基于定稿主线与主表起草「Abstract 摘要」（语言：[英文/中文]，字数上限：[会议要求]）。

输入：spine.md（含最新假摘要）、实验主表（来自 ledger.csv）

规则：
1. 严格 5–7 句结构：问题(1 句) → 缺口与 Motivation(1–2 句) → 方法与创新(2 句) → 最强量化结果(1 句，1–2 个关键数字且与主表一致) → 意义(1 句)。
2. 前五句内同时出现问题与核心贡献。
3. 不写探索过程，不写局限。
4. 一次性输出 3 个侧重版本供我挑选合并：A 问题驱动 / B 方法驱动 / C 结果驱动。

输出：写入 paper/draft/abstract_v1.md。
```

</details>

<details markdown="1">
<summary><strong>【6.4】W4 Introduction + Figure 1 动机图</strong>（同会话按 L1→L2→L3 推进）</summary>

```text
你是顶会论文写作搭档，协助我完成「Introduction 引言」（语言：[英文/中文]，篇幅：[目标页数/词数]）。

输入：spine.md、定稿摘要、动机实验结果（ledger.csv）、research/R1_survey/lit_matrix.md、R3 审稿人 A 查重记录

工作流（每步停下等我审批）：
- L1 段落骨架（存 paper/outline/intro_v1.md）→ L2 带来源要点（存 paper/points/intro_v1.md）→ L3 成文（存 paper/draft/intro_v1.tex）。

本节专属规则：
1. Intro 是摘要的展开版，按 7 步走：场景重要性 → 现有方法默认假设 → 失效场景与 Motivation 证据(引 Figure 1) → 核心 insight → 方法概述 → 结果概述 → 可验证的贡献列表（每条指明对应节/实验）。
2. 数字和主张与摘要逐句一致；不提前写局限。
3. 若出现“首个/首次”类表述，必须附 R3 查重记录并在交稿前复查。

【Figure 1 动机图】同步输出 paper/figures/fig1_spec.md 与直读 ledger.csv 的绘图脚本：对比项最少化，确保读者 5 秒看懂现有方法在场景 S 下失效，图注首句直给结论。

现在先执行 L1 段落骨架。
```

</details>

<details markdown="1">
<summary><strong>【6.5】W5 Conclusion 结论</strong></summary>

```text
你是顶会论文写作搭档，起草「Conclusion 结论」（语言：[英文/中文]，篇幅：[150–250 词]）。

输入：定稿摘要、Intro 贡献列表

规则：
1. 与摘要一体两面：重申解决的问题、提出的方法、验证的核心结果与意义。
2. 严禁引入正文未出现的新结果或新数字。
3. 未来工作最多 1–2 句，写成正向延展方向；结尾不加自我否定。

输出：写入 paper/draft/conclusion_v1.tex。
```

</details>

<details markdown="1">
<summary><strong>【6.6】W6 Related Work 相关工作</strong>（同会话按 L1→L2→L3 推进）</summary>

```text
你是顶会论文写作搭档，协助我完成「Related Work 相关工作」（语言：[英文/中文]，篇幅：[目标页数/词数]）。

输入：research/R1_survey/lit_matrix.md、gaps.md、实验全部基线列表、spine.md

工作流（每步停下等我审批）：
- L1 主题与段落骨架（存 paper/outline/rw_v1.md）→ L2 带文献 ID 要点（存 paper/points/rw_v1.md）→ L3 成文（存 paper/draft/rw_v1.tex）。

本节专属规则：
1. 按技术路线或问题维度分 2–4 组，每组按「脉络 → 代表工作 → 共同假设/适用范围 → 本文区别」展开，每段末句必落回本文区别。
2. 实验节所有对比基线必须全部覆盖说明，并交代 Motivation 依据的前人观察来源。
3. 以“假设不同/适用场景不同”客观区分前人工作，不贬低。
4. 所有引用仅取自 lit_matrix 或经核实的新增条目（新增同步回写 lit_matrix）。

现在先执行 L1 段落骨架。
```

</details>

---

<h2 id="step-7">Step 7 终审、模拟审稿与闭环</h2>

**目的**：交稿前做最后一道机器+人工全量防线；投稿后高效打 Rebuttal；把踩坑和经验回流到下一篇课题，跑成完整闭环。
**人把关**：所有数字与引用 100% 核实；处置模拟审稿 Top 3 拒稿风险；从头到尾亲自逐句通读终稿。

<details markdown="1">
<summary><strong>【7.1】全文总对账 + 交稿前 10 项快检</strong> <code>[新会话]</code></summary>

```text
你是独立终审校对员，对全文做最终事实对账、格式验收与 10 项红线快检。

输入：
- 全文源文件/PDF：[路径]
- 事实基准：research/R6_results/ledger.csv、research/R1_survey/lit_matrix.md、notation.md、eval_protocol_frozen.md
- 会议投稿模板与格式清单：[要求]

执行步骤：
1. 数字全量对账：抽出摘要、正文、图表全部数字，对照 ledger.csv 出表 | 位置 | 文中值 | 台账值与行号 | 一致? |。
2. 引用全量核实：逐条查证 BibTeX 标题/作者/年份/出处真实存在，且正文引用与文献列表一一对应；无法核实的单列。
3. 一致性与格式：核查摘要/Intro/贡献/结论 Claim 一致、符号与 notation.md 一致、页数/匿名化/编号连续/交叉引用无断链。
4. 10 项交稿快检（逐条答是/否，不符期望给位置与改法）：
   1) 摘要前 5 句是否同时出现问题与贡献（期望：是）
   2) 有无“过程流水账”段落（期望：否）
   3) 有无在不占优的指标上开主战场（期望：否）
   4) 有无自找麻烦/扩大本文责任的句子（期望：否）
   5) 有无把局部现象夸大成普遍缺陷（期望：否）
   6) 有无超证据断言（首个/显著/通用）（期望：否）
   7) 结论有无突发自我否定（期望：否）
   8) 影响核心结论的负面结果是否被删（期望：否）
   9) 每个数字是否都能在台账定位（期望：是）
   10) 评测口径是否与冻结协议一致（期望：是）

输出：写入 paper/final_check/final_audit.md。
```

</details>

<details markdown="1">
<summary><strong>【7.2】模拟审稿会（3 审稿人 + AC + Rebuttal 预演）</strong> <code>[新会话]</code></summary>

**A. 独立审稿人（开 3 个新会话分别复制执行，互相不可见）**

```text
你是[目标会议]审稿人，角色为[三选一：R1 领域新颖性专家 / R2 方法与理论专家 / R3 实验与评测挑剔者]。
只读全文：[PDF/源文件路径]（不读任何内部笔记）。

按会议审稿表独立输出：
1. Summary（用自己话复述核心内容）
2. Strengths
3. Weaknesses（具体到节/图/表，写成可回应的明确问题）
4. Questions
5. Score（[会议分制]）与 Confidence

输出：写入 paper/final_check/mock_review/reviewer[1/2/3].md。
```

**B. AC 汇总（新会话）**

```text
你是 AC，综合 paper/final_check/mock_review/reviewer[1-3].md 输出：
1. 多人共识问题
2. 审稿人分歧点
3. 最可能导致拒稿的 Top 3 风险
4. 逐条定性：改写可解 / 需补实验 / 需补分析 / 固有边界

输出：写入 paper/final_check/mock_review/ac_summary.md。
```

**C. 作者 Rebuttal 预演**

```text
你是作者，基于 3 份审稿意见、ac_summary.md、全文与 research/R6_results/ledger.csv 逐条起草回应：
1. 仅用已有证据；需补实验的标 [需补实验] 并写最小实验方案。
2. 正文修改可解的，写清具体修改位置与改法。

输出：写入 paper/final_check/mock_review/rebuttal_preview.md。
```

</details>

<details markdown="1">
<summary><strong>【7.3】正式 Rebuttal 攻坚</strong> <code>[投稿后]</code></summary>

```text
你是 Rebuttal 策略助手，拆解真实审稿意见并起草反击方案。

输入：
- 真实审稿意见：[贴原文或文件路径]
- 全文、spine.md、decisions.md、research/R6_results/ledger.csv

执行步骤：
1. 将所有审稿意见拆成原子问题表：
   | 审稿人# | 问题摘要 | 致命度 | 策略(已有证据直答 / 补最小实验 / 正文澄清 / 礼貌反驳) | 对应证据或补实验单 |
2. 对需补实验项，按 Step 5.3 格式直接生成最小补实验执行单（严格沿用冻结评测口径）。
3. 起草逐条回复稿：先直接给结论与数字，再给机理与正文修改定位，严控会议字数上限。

输出：写入 paper/final_check/rebuttal_plan.md。
```

</details>

<details markdown="1">
<summary><strong>【7.4】结项沉淀与回流下一课题</strong> <code>[闭环终点]</code></summary>

```text
你是科研知识管理助手，在录用或转投后把本课题的可复用资产沉淀下来，反哺下一课题。

输入：decisions.md、research/R2_repro/、paper/final_check/

执行步骤：
1. 提炼 3 类可复用资产：
   - 已验证的基线代码 commit、数据泄漏探针与评测脚本路径
   - 审稿人高频质疑及验证有效的回应话术
   - 本课题踩过的工程/实验坑与排错结论
2. 把本课题新发现但未展开的线索整理成 2–3 条候选种子问题，可直接作为下一课题 Step 1 输入。

输出：写入 docs/postmortem_[课题名].md。
```

</details>

---

<h2 id="appendix">附录：最小模板库</h2>

<details markdown="1">
<summary><strong>A. 课题目录结构</strong></summary>

```text
<课题名>/
├─ AGENTS.md               # Agent 通用铁律（CLI 自动读取或 @AGENTS.md 引入）
├─ spine.md                # 主线卡（唯一叙事真相源）
├─ decisions.md            # 决策日志（记理由，留作 Rebuttal/答辩底稿）
├─ notation.md             # 符号表
├─ research/
│  ├─ R1_survey/           # papers/单篇卡、lit_matrix、review_insights、gaps
│  ├─ R2_repro/            # repro_report、code_paper_check、leakage_probe、anomaly_log
│  ├─ R3_conference/       # materials、round*_*.md、minutes、motivation_exp_plan
│  ├─ R4_method/           # method_card、alternatives、impl_check
│  ├─ R5_exp_design/       # reviewer_questions、exp_matrix、eval_protocol_frozen、eval_code_check
│  └─ R6_results/          # ledger.csv、reconcile_*、review_*
└─ paper/
   ├─ outline/             # L1 骨架
   ├─ points/              # L2 带来源要点
   ├─ draft/               # L3 成文 + check 核查报告
   ├─ figures/             # 图表 spec 与直读 ledger.csv 的 scripts/
   └─ final_check/         # final_audit、mock_review/、rebuttal_plan
```

</details>

<details markdown="1">
<summary><strong>B. AGENTS.md（项目级 Agent 铁律模板）</strong></summary>

```markdown
# 课题协作铁律（Agent 必读）

## 1. 核心禁令
- **不擅自停止、跳步、降级**：遇报错、OOM、数据缺失、结果异常，保留现场并回报现象、已试方法与可选方案，等待研究者拍板；禁止自行换小数据、减轮数、删基线、放宽评测。
- **不越界修改**：未授权不得改动冻结的评测脚本、数据划分、预处理与基线配置。
- **不覆盖产物**：结果文件、台账与文档只追加或递增版本号。

## 2. 证据与核对标准
- 每个事实陈述标明来源：论文(标题/年份/出处)、代码(`文件:行号`)、命令与日志路径。
- 缺失信息直接写 `[缺失]` 或 `[未提及]`，禁止猜测补全。
- 显式区分三类陈述：`[已验证]`（实际运行或读过原文）、`[推断]`、`[待查]`。
- 涉及代码实现与实验评测时，必须保证「代码 vs 方法目的」「代码 vs 评测口径」两项一致。
- 与研究者判断冲突时，直接摆证据指出。

## 3. 本课题上下文
- 主线卡：`spine.md`（动手前先读）
- 决策日志：`decisions.md`
- 结果唯一来源：`research/R6_results/ledger.csv`
- 领域专项风险：[按课题填写，如加密流量：IP/端口/五元组/证书/时间戳泄漏、random split 高估、类不平衡、分布漂移]
```

</details>

<details markdown="1">
<summary><strong>C. spine.md（主线卡模板）</strong></summary>

```markdown
# 主线卡  v1  更新于 YYYY-MM-DD

## 1. 场景与目标
- 场景与任务：
- 目标会议与截稿日期：

## 2. 问题与 Motivation
- 填空句：现有方法默认 [A]；在场景 [S] 下 A 失效；导致 [M] 下降 [Z]（证据：[实验ID/文献ID]）
- 证据状态：待验证 / 已验证

## 3. 一句话立意

## 4. 创新点 ↔ 实验
| 编号 | 创新点 | 解决的根因 | 核心/辅助 | 验证实验ID | 状态 |
|---|---|---|---|---|---|

## 5. Claim ↔ 证据
| 编号 | Claim | 证据(实验ID/台账行) | 状态(已支撑/部分支撑/无证据/被反驳) | 论文位置 |
|---|---|---|---|---|

## 6. 假摘要（当前 v0，YYYY-MM-DD）
（此处粘贴最新假摘要，每次复盘后更新）

## 7. 冻结评测协议
- 文件：research/R5_exp_design/eval_protocol_frozen.md
- 冻结日期： | commit：
```

</details>

<details markdown="1">
<summary><strong>D. decisions.md / notation.md / eval_protocol.md / ledger.csv 模板</strong></summary>

```markdown
# decisions.md 表头
| 日期 | 阶段 | 决策 | 备选方案 | 理由 | 依据文件 | 影响范围 |
|---|---|---|---|---|---|---|

# notation.md 表头
| 符号 | 含义 | 维度 / 取值范围 | 首次出现位置 |
|---|---|---|---|

# eval_protocol.md 核心结构
- 数据表：| 数据集 | 版本/来源 | 预处理 | 划分方式 | 分组键 | 比例 | 种子 | 划分文件路径 |
- 指标表：| 指标 | 定义 | 平均方式 | 计算级别 | 代码函数与参数 |
- 固定规则：模型选择 / 早停 / 阈值选择均仅用验证集；归一化与词表仅在训练集 fit；种子数与 mean±std；基线官方配置 commit。

# research/R6_results/ledger.csv 表头（只追加不改旧行，错行标 status=invalid）
exp_id,method,dataset,split,metric,seed,value,log_path,commit,exec_sheet,date,status
```

</details>
