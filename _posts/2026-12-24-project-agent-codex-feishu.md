---
layout: post
title: "换个项目，我怎样从零搭出好用的 Agent"
date: 2026-12-24 17:48:00 +0800
category: Original
tags: [AI, Agent, Codex, MCP, Trellis]
excerpt: "值班员问我，第 17 批第一次为什么失败，还要再传一次吗？我把查包裹分流失败的方法带到一个 CSV 导入项目，试着用一个 Skill 摸清全貌，让没参与搭建的同事也能办完这件事。"
---

* content
{:toc}

<style>
article img[src*="/img/project-agent/"] { display: block; margin: 1.35em auto; max-width: 100%; height: auto; cursor: zoom-in; }
article details.rebuild { margin: 1em 0 1.3em; padding: .75em 1em; background: #edf4fa; border-radius: 8px; }
article details.rebuild summary { cursor: pointer; color: #1f5276; font-weight: 600; }
article details.rebuild[open] summary { margin-bottom: .7em; }
.page[post] article table { width: 100%; margin: 1.4em 0; line-height: 1.55; border: 0; }
.page[post] article th { background: #132f47; color: white; border: 0; }
.page[post] article th, .page[post] article td { padding: .64em .6em; vertical-align: top; }
.page[post] article tbody tr:nth-child(even) { background: #e5f2f0; }
article details.rebuild > p:last-child { margin-bottom: .3em; }
article details.rebuild pre, article details.rebuild .highlight { max-width: 100%; overflow-x: auto; }
article details.rebuild pre code { white-space: pre; }
article details.rebuild .language-text pre, article details.rebuild .language-text pre code { white-space: pre-wrap; overflow-wrap: anywhere; }
.page[post] article :is(td, th, p, li) { overflow-wrap: anywhere; }
.page[post] article :is(h2, h3) { scroll-margin-top: 1em; }
@media (max-width: 768px) {
  .page[post] > .left > h1 { padding-right: 32px; text-wrap: balance; }
  article details.rebuild { padding: .68em .75em; }
  .page[post] article #migration-check ~ table:first-of-type th:first-child { min-width: 5.25em; }
  .page[post] article #migration-check ~ table:first-of-type td:first-child { word-break: keep-all; }
  .page[post] article th, .page[post] article td { padding: .5em .36em; }
}
</style>

假设明天我接手一个做 CSV 导入的项目。要把 Agent 交给下周值班的同事，我会先拿他可能问的一句话当验收题。

> 第 17 批的第一次导入为什么失败？页面上明明显示通过了，我还要再传一遍吗？

只查最新状态，我解释不了第一次失败。贸然建议重传，我还可能让同一批数据写进去两次。

我原来查的是包裹分流。换个项目，代码、数据库、群聊和旧会话都留在原地，我能带走什么？我把自己的工作方法写成一个 Skill，叫 `bootstrap-project-agent`，拿临时导入项目试了一遍。

做到 v1.1.0，两个结果让我重新想了想验收标准。**六张空图、零个工具，也能通过结构检查。** 小项目里跑得好好的扫描，放进我的工作区，四分钟还没跑完。

现在我会**先列全貌，再按岗位逐件验收**。跑通一个样本能证明方法可行。那些没出现在演示里的工作，还得另找办法发现。

## 一套助手，两份交付

我用这一个 Skill 搭建项目。以后，同事直接在 Codex 工作区或飞书提问。维护者拿到覆盖报告和缺口清单，一线同事拿到一页手册，只列在对应入口验收过的事。

[![搭建时用一个 Skill 整理项目。日常一线从 Codex 或飞书提问，维护者查覆盖报告，定时任务把变化带回原问题。](/assets/img/project-agent/architecture.svg?v=4)](/assets/img/project-agent/architecture.svg?v=4)

同事贴一条消息、一张单据或一份附件，助手自己选库、找 Skill、查记录。答复先讲结果和下一步，再附依据。办不完就说清**查到了哪一步，拿什么找谁继续查**。没实际转交，就不能说已经通知了谁。

<details class="rebuild" markdown="1">
<summary>展开我在新项目发给 Codex 的第一条提示词，以及文件怎样落地</summary>

我把完整的 Skill 目录带到新机器，连同脚本、模板和参考资料一起加载。在目标项目根目录开新会话，安装好后我通常只发两行。

```text
请用 $bootstrap-project-agent 接管当前项目，搭出一线同事能直接使用的助手。
自主盘点全貌，实际创建文件，按岗位离线验收。保留已有改动，不操作生产、不发消息、不启用真实调度。
```

这份 Skill 目前是我自用的。下面是完整任务说明，没有安装也可以把第一句改成“请按以下目标，为当前项目搭建一套工作助手”，沿用自己的工具。若只想评估，就明确要求只读、不写文件。文中的具体命令依赖我这套模板。

```text
请使用 $bootstrap-project-agent 接管当前项目，搭出一线同事能直接使用的助手。

先自主阅读项目，核对项目根、所有子仓库、已有规则、工作区状态和未提交的修改。
从两头建立全貌。一头按岗位列出每天要办的事、手头凭据、交接人和办完的标志，
另一头盘点全部模块、入口、定时任务、消息、DB、缓存、配置中心和外部平台，
写清它们在哪个环境、从哪里取配置、谁读谁写。两边对不上的地方列成缺口。

建立全量查询数据地图。逐个数据源、逐个 schema 独立计数，生成表卡和查询配方，
查不到的范围标未知，不能当作不存在。再画系统、执行、领域、数据、变更、风险六张地图，
设计意图路由和项目专属 Skill，咨询、查询、诊断和执行分开。

按项目现状接入 Trellis、Hook、Codex 工作区、飞书 Bridge 和 MCP。
设计代码盘点、数据目录、巡检、周报、会话记忆和质量对比六类定时任务，
让字段改名、模块变化和真实错例能落到具体岗位问法上重测。
已有能力优先复用，冲突时保留原配置。

请实际创建本地文件，运行项目原有检查和离线验证，保留已有规则与未提交的修改。
最后选一个真实业务问题，演示上下文加载、路由、Skill 执行、工具调用、结果验证和经验沉淀，
先给出一段一线同事能直接用的答复，再给维护者覆盖报告、缺口和复跑命令，
以及下次打开工作区可以直接问的第一句话。

本轮只做本地接入与离线演练。不要操作生产、发飞书消息、注册或启用真实定时任务，
不要修改个人全局配置或替我信任 Hook。
```

第一次搭建，我用 `inventory --full` 分清项目根、子仓库、改代码的 worktree 和 Trellis 任务目录。每个项目有自己的身份、工作目录、任务和会话存储。我也会新开一个会话，确认它看不到旧项目的专属 Skill。

新仓库先预览兼容的 Trellis 接入方案。已有 Trellis、Hook 或其他框架，就在仓库外生成候选，逐项比较。缺少原生环境时先用轻量版，手动加载上下文。

我用 `draft` 起草，填入查过的业务事实，再用 `plan` 查差异。确认没有冲突才用 `apply` 新增文件，原有入口手动合并。真实连接和群映射保存在项目外。以后大家只走项目自己的入口，通用方法和项目知识各自维护。

</details>

## 从岗位和系统两头查

我先翻菜单、工单、退回记录和报表，请一线同事各走一遍成功和失败的流程，再问下游，什么情况下你会把它退回来？比如值班员说“导入通过了”，接收方要看到的可能是实际入库的行数。**同一句“通过了”，两个人确认的步骤差了一整段。**

我另开一张清单，从最终记录倒查写入方、消费者、队列、任务和入口，再对照各仓库的模块、配置与部署版本。依赖清单里声明过、启动时接上了、这个环境里确实跑过，我分开记录。

[![按岗位列事项、凭据、异常和交接，按系统列模块、入口、定时任务和依赖，两边用同一业务对象对账。](/assets/img/project-agent/two-ends.svg?v=4)](/assets/img/project-agent/two-ends.svg?v=4)

我用同一个批次号把两边对上。手工交接没有代码也占一行。图里五类对不上的地方，我按业务量、延误损失、返工和可验证程度排序，写清谁能补证。

<details class="rebuild" markdown="1">
<summary>展开我查数据库、中间件和配置时，具体追问的五组关系</summary>

我会把组件逐项从 `pending` 核实为 `confirmed` 或有依据的 `excluded`。每个环境单独记录配置键、来源、逻辑资源、读写职责和故障影响。按应用默认值、环境覆盖、配置中心、部署注入查出真正生效的顺序，只记键名和来源，连接值留在运行环境。

| 依赖 | 我要追清的关系 | 会改变哪句答复 |
|---|---|---|
| 数据库和数仓 | 主库与副本、同步进度、租户分片、逻辑删除和归档 | 还没写入、还没同步，还是查错了范围？ |
| 缓存、搜索、对象存储 | 源记录、刷新、过期和文件版本 | 列表滞后、链接过期，还是文件没生成？ |
| 队列和任务 | 生产、消费、去重键、重试、死信、补偿和最终落点 | 发出后有人处理了吗？重投前得查哪条原记录？ |
| 第三方接口和配置中心 | 当时的开关、受理回执、回调和结果查询 | 对方已受理、明确拒绝，还是结果仍未知？ |
| 身份、日志、监控 | 角色范围、请求标识、采样和保留时间 | 日志里没有这一条，现有范围足够下结论吗？ |

</details>

### 八个仓库的一次实测

第一次扫描卡住时，子仓库忽略的运行记录也被扫了，工作树又把相同代码算了一遍。每个文件还要跑 30 个带前后断言的正则。我改成逐仓按 Git 规则取文件，先找关键词，命中再跑正则。

[![多仓库实测。逐仓确定范围并加预筛后，两次扫描分别用时约 77 秒和 85 秒。](/assets/img/project-agent/scan-fix.svg?v=4)](/assets/img/project-agent/scan-fix.svg?v=4)

同一工作区的 8 个仓库、41,455 个文件，改完两次分别用了 77 秒和 85 秒。重复统计会算错覆盖率，跑不完就没法每天核查。我把范围和耗时一起写进验收条件。

<details class="rebuild" markdown="1">
<summary>展开这两次只读扫描的范围和限制</summary>

每个仓库分别取已跟踪和未被忽略的文件，跳过两个额外的工作树检出，7 个密钥或证书文件只记路径。77 秒那次最大常驻内存约 255 MB。用两万多个随机和针对性样本比较预筛前后的正则命中，这批样本中没有漏检。

每类入口在每个文件最多留 20 行。超过 16 MB 或无法按 UTF-8 解码的文件另列，本次这类文件为零。入口可按行、文件或目录归属，未归属的按目录汇总。我会给排除项写理由，不用根目录一次排除整个项目。

扫描只识别规则里列出的语言和框架。动态注册、运行时注入、动态表名和仓库外服务还得靠启动清单、实际注册与运行记录来补。

</details>

### 全量数据地图的分母

如果工具返回了 52 张表，我怎么知道还有没有第 53 张？我按**数据源、环境、schema** 分别做一次独立计数，再稳定翻页、去重、核对列和约束。用返回列表的长度给自己打分，永远能得满分。

[![示意数字。两个 schema 可见数量与独立总数吻合，另两个分别缺总数和权限。地图再按业务域组织表卡和查询配方。](/assets/img/project-agent/data-map.svg?v=4)](/assets/img/project-agent/data-map.svg?v=4)

图里的数字是示意。缺权限、缺页或总数未知，我只写已知范围。今天看不到昨天那张表，我得先去查权限和采集范围。

清点完，我还要把物理结构翻译成查问题的办法。

- **表卡**告诉我一行代表一个包裹、一次尝试，还是当前快照。还得写上谁读谁写、主外键、索引、时区、数据新鲜度和有效条件。
- **查询配方**告诉我怎么从包裹号找到那次尝试，按什么键关联和去重，拿哪份原件交叉验证，缺什么就停。

日常提问时，助手从 `index.json` 定位到一个业务域，只加载相关的表卡和配方。

<details class="rebuild" markdown="1">
<summary>展开目录如何采集、安装和更新</summary>

SQLite 从已确认的本地文件只读采集元数据。PostgreSQL 和 MySQL 先由 `metadata.py` 生成只读目录 SQL，用目标项目允许的工具执行，再把各页的计数、对象、列、索引和外键组装成快照。这里清点的是结构，业务记录要在回答问题时另查。无数据库的项目就查文件格式、接口和事件契约。

范围定义在 `.agents/project-scope.json`。我让 `portfolio.py build` 为每个数据源接收一份快照，在项目外生成候选。先看缺口，首次安装才用 `install`。已有目录逐项比较，保留人工补过的解释。部分安装仍报告未完成。`check` 能检查已存快照与当前项目是否一致，远端最新状态得重新取证。

</details>

## 先把一次失败查明白

我怎么知道写下的查法靠得住？收录这份 Skill 时，周同步脚本返回了 0，刚加进仓库的文件却没了。是脚本漏拷，还是它主动删了？

我在临时目录摆了两组文件。开始时两个镜像都有 `SKILL.md`，只有 B 组的源目录也有一份。跑同一条命令，只改这一个条件。

[![两组同步都返回 0。A 组文件只存在镜像里，同步后消失。B 组源目录也有一份，同步后保留。](/assets/img/project-agent/sync-experiment.svg?v=4)](/assets/img/project-agent/sync-experiment.svg?v=4)

`--delete` 会移除镜像独有的文件。**对 A 组来说，删掉文件恰好是同步成功的条件。** 我把 Skill 放回源目录，让 Codex 从那里加载，再核对镜像。

<details class="rebuild" markdown="1">
<summary>展开这个能在临时目录复现的 Bash 对照实验</summary>

需要 `rsync`。整段运行，文件读写都在新建的临时目录里完成。

```bash
(
  set -eu
  t="$(mktemp -d)"
  cd "$t"
  for group in A B; do
    mkdir -p "$group/source" "$group/mirror"
    echo '排查步骤' > "$group/mirror/SKILL.md"
  done
  cp B/mirror/SKILL.md B/source/

  for group in A B; do
    rsync -a --delete "$group/source/" "$group/mirror/"
  done
  test ! -e A/mirror/SKILL.md
  echo 'A 的文件消失'
  cmp B/source/SKILL.md B/mirror/SKILL.md
  echo 'B 的文件保留'
)
```

</details>

从那以后，我写排查步骤会多留一句，**看到什么证据就该换方向？** 如果文件一直在，只是 Codex 找不到，我就去查加载路径、名称和描述。这个反例能让下一位接手的人少走一段弯路。

## 用一个包裹画六张地图

> 这个包裹为什么分流失败？

这里用虚构的 P17 还原场景。分流就是给包裹选配送渠道。现在页面上已经有渠道了，客服想解释的却是上午那次失败。

我先在纸上画一条线，写下“包裹 P17 → 发起分流 → 一次尝试”。再拿同版本的一次成功和一次失败，沿着代码、测试和记录往下追。每换一个问题，我换一张图。

[![用 P17 画系统、执行、领域、数据、变更和风险六张地图。数据图把包裹号连接到尝试编号，再连到当时的输入。](/assets/img/project-agent/six-maps.svg?v=4)](/assets/img/project-agent/six-maps.svg?v=4)

系统图追谁调用谁，执行图追怎么复现，领域图追谁能改变状态，数据图追一行代表什么，变更图追如何发布和回退，风险图追什么时候必须停手。

真正改变我查法的是第四张。**一个包裹能分流多次。包裹号能找到这件事，尝试编号才能找到那次失败。**

<details class="rebuild" markdown="1">
<summary>展开我怎样把一条线写进项目，让别人能复核</summary>

我把术语和边界写进 `CONTEXT.md`，把关系写进 `.agents/maps.json`。每条线留七项。以 P17 为例，下面是画法示意，实际项目要用找得到的代码或测试替换示例出处。

| 这条线的内容 | 我会填什么 |
|---|---|
| 起点、动作、终点 | 一次分流尝试 → 保存当时收到的字段 → 本次输入快照 |
| 证据出处 | 保存快照的函数或测试所在的相对路径，加能定位的原文片段 |
| 复核人 | 维护分流记录的同事 |
| 重查时机 | 重试改成覆盖旧记录，或输入字段变化时 |
| 反例 | 地址页只显示最新邮编，无法证明第一次收到过邮编 |

我另画失败、重试和人工交接的分支，再从结果倒查写入方。用 `python3 -B .agents/agent.py draw` 输出 Mermaid 图和证据表，检查差异后更新 `docs/agent/maps.md`。脚本能找到文件和文字，线上的因果关系还要回到样本里核实。

</details>

## 从结果倒推路由和 Skill

我把同一个包裹的六种问法摆在一起，先补完一句话，**这轮办完，对方手里应该多什么？**

[![同一个包裹可以查状态、问原因、咨询重试、要求执行、修代码或设计巡检。查清再修复分成两段。](/assets/img/project-agent/intent-routing.svg?v=4)](/assets/img/project-agent/intent-routing.svg?v=4)

“能再分一次吗？”应该得到条件。“请再分一次”才进入执行流程，核对范围、权限和已有结果，执行后按原请求查到终态。“查清再修复”先交付诊断，再切换到代码修改和回归验证。每个阶段只有一个主责。

我把每类有独立结果的工作写成项目自己的 Skill，也就是一张操作卡。它要讲清什么时候用、缺什么输入、先查什么、何时停、办完怎么回读。只差一个单号的问法，沿用同一张卡。

<details class="rebuild" markdown="1">
<summary>展开从原话到操作卡的路由、反例和盲测办法</summary>

我先在 `services` 里登记岗位、原句、手头凭据、主责、各个交接点、受理与完成的凭据、异常移交和易混反例。两个入口的 `channels` 分别记为待验 `pending`、离线演练 `offline`、现场核实 `verified` 或有依据地排除 `excluded`。只有实际验收并留有依据的入口才标为 `verified`，才列入 `docs/agent/portfolio/frontline.md`。

Codex 从原话和对象判断意图，按岗位目录核实这件事在当前入口能办到哪。普通路由按领域选主责。模板里的 `object.why` 交给 `diagnose`，按 `requires` 先读 `status`。记录解释不通，才按 `supporting_skills` 补读已声明的代码定位卡。

`fast_paths` 起初留空。同一问法至少稳定跑过三次、有独立回归样本后，我才考虑加快捷路径。比如 P17 明确且问的是分流失败原因，就直达分流诊断，仍由同一张卡负责。单独出现包裹号，或者问能否重试，都不走这条路。模板没有给 `service.advice` 配咨询卡，会停下澄清。确有这类需求时，我会用项目规则补一张只读卡。

```sh
python3 -B .agents/agent.py plan object.why --via codex
python3 -B .agents/agent.py plan object.why --via feishu
python3 -B .agents/host.py eval
```

前两条已经给定意图，只核对主责、读取顺序、地图和动作范围。第三条导出没有答案的题目。我会另开会话，只给原话和必要背景，记录实际选路、读取、调用与回读，再用 `eval --actions --answers` 对照观察记录。正例之外，还要考相似问法、缺参、旧项目术语和无匹配项。

</details>

## 同一个问题，两条时序

我用 Trellis 保存项目和任务状态，用 Hook 在特定时机补上下文，通过 MCP（模型上下文协议）接入工具。路由表和操作卡都是 Codex 读取的文件。下面用 P17 演示，假设快捷路径已配置、Hook 已受信任、只读工具已接通。点图可放大。

### Codex 工作区的 31 步
{: #codex-sequence}

我选中 P17 的记录，问“这个包裹为什么分流失败”。上下文分三次加载。

1. **第 1 到 9 步，认项目、认对象。** 打开目录加载 `AGENTS.md` 和 Skill 索引，按 `.agents/project.json` 核对身份、生命周期和路由。提交时 `UserPromptSubmit` 从 Trellis 取当前会话的任务和执行模式。Codex 读工作流，从选中内容取出 P17。
2. **第 10 到 14 步，定这次要查什么。** 先看岗位和意图，确定只读诊断，再按依赖顺序读状态卡、诊断卡。只补领域、数据、系统三张图和命中的规范、表卡、查询配方与工具契约。
3. **第 15 到 31 步，拿到当次证据。** 按 `.agents/tools.json` 通过 MCP 查可用服务、列工具、核对环境和参数 schema。先查 P17 的轨迹，拿到 A1 才按标识和时间窗查日志。核对两次输入后答复，最后触发 `Stop`。平台负责权限与业务校验。

<details class="rebuild" markdown="1">
<summary>展开图 08 · Codex、Hook、Trellis、操作卡与 MCP 的完整时序</summary>

[![Codex 工作区 31 步时序。选中记录，加载项目和会话状态，从岗位目录确定只读诊断，先读依赖再取证，复核 A1、A2 后答复并自评。](/assets/img/project-agent/sequence-codex.svg?v=4)](/assets/img/project-agent/sequence-codex.svg?v=4)

</details>

简单查询直接办。查清还要修复时，我才建 Trellis 任务，用 `prd.md`、`design.md`、`implement.md` 记录验收、设计和验证。默认主会话完成，拆分给子任务才触发 `SubagentStart` 按角色补材料。`Stop` 自评只提供复查线索。

### 飞书 Bridge 的 41 步
{: #feishu-sequence}

同事在群里引用写有 P17 的消息，问同一句话。Bridge 按话题分会话，我靠三组标识排查串话。

1. **第 1 到 9 步，消息 ID 去重，群和话题找项目与线程。** 核对触发条件与权限。活跃线程继续用，存档线程用 `thread/resume`，首次或确认无法恢复才用 `thread/start`。续聊只补增量，重建再补齐必要历史。`turn/start` 带上原话、发送者、引用和附件。
2. **第 10 到 35 步，从引用确定对象。** Codex 在绑定目录读规则，Hook 取 Trellis 状态。引用里有三个包裹就先问是哪一个。对象唯一时，核对飞书入口能办的事，按同一顺序读卡、查轨迹和当次日志。
3. **第 36 到 41 步，线程 ID 和轮次 ID 筛选回复。** Bridge 聚合本轮事件，等到 `turn/completed`，把结果、依据和后续接手方送回原话题，核实送达。首条回复后才有话题标识，就在那时补绑。回执不明先查原投递。

<details class="rebuild" markdown="1">
<summary>展开图 09 · 飞书消息、线程恢复、诊断到原话题回复的完整时序</summary>

[![飞书 Bridge 41 步时序。消息去重，按群和话题恢复线程，传入引用和附件，核对项目后执行诊断，过滤本轮事件，更新原话题并核对回执。](/assets/img/project-agent/sequence-feishu.svg?v=4)](/assets/img/project-agent/sequence-feishu.svg?v=4)

</details>

两边答案不一致，我先对对象、项目版本、环境和失败时间，再查路由。工作区选中的可能是第二次成功记录，飞书引用的却是第一次报错。

## 哪条记录能解释失败

我把尝试编号、请求标识和时间窗对上，核实时区、当时的规则版本和输入，找候选渠道**第一次从有变成没有**的地方。

[![虚构的 P17 时间线。09:12 的 A1 缺邮编，09:16 地址更新，09:18 的 A2 已选中渠道。](/assets/img/project-agent/attempts.svg?v=4)](/assets/img/project-agent/attempts.svg?v=4)

我会这样回客服。

> P17 已经选到配送渠道，无需再分流。09:12 第一次尝试 A1 收到的邮编为空。规则 R7 要求邮编，两个候选渠道都被筛掉了，返回 `POSTCODE_REQUIRED`。09:16 地址更新，09:18 第二次尝试 A2 成功。
>
> 还不能确定邮编在哪一步丢了。要继续查，请提交方拿第一次提交的原文，和 A1 实际收到的内容对照。

我会附上能定位的记录和日志。只有 A2，我就只报现状。连接失败，直接说明没查成。如果另有执行请求，遇到超时先查原请求，结果未知就不重放。批量办理时，逐项区分已完成、未完成和待核实。

## 字段改名后，重测哪句话

假设保存邮编快照的字段改了名。维护者看到的是一列变更，客服明天遇到的却可能是“助手又用最新地址解释上周的失败”。**我希望定时任务最终交给我的是需要重测的那句话。**

我在 `.agents/jobs.json` 里按项目时区设计了六类任务。图中是示例排期，演练用模拟时钟。

[![按项目时区，上午核对代码与数据，白天按窗口巡检，傍晚提取错例，晚上用独立样本比较新旧规则，每周看趋势。](/assets/img/project-agent/daily.svg?v=4)](/assets/img/project-agent/daily.svg?v=4)

- 09:00 的 `topology` 看入口、模块和消费者的变化。09:30 的 `schema` 用当天的目录对比字段，沿着“字段 → 查询配方 → 岗位事项”找到要重测的问题。
- 每 10 分钟，`watch` 用固定脚本查上一个完整窗口的时延、缺量、错误和重复。周五 18:00 的 `weekly` 汇总七天趋势，把没取到数据的窗口单列。
- 18:30 的 `memory` 读取允许使用的新增人工对话。20:30 的 `quality` 等同一天、同一版本的代码、数据和记忆三项都成功，才比较新旧答法。

我拿“查历史失败，先锁定那次尝试”做了一份模拟成绩单。两版各答对两题，我会选哪版？

[![模拟回归里两版各答对两题。新版能找到历史输入，却把能否重试当成了执行请求。](/assets/img/project-agent/regression.svg?v=4)](/assets/img/project-agent/regression.svg?v=4)

新版修好了第一题，却替问“能再分一次吗”的人发起了重试。我会保留旧版，把这句咨询留下做回归，再换一批没参与写规则的原话复测。

<details class="rebuild" markdown="1">
<summary>展开定时刷新、会话记忆、版本比较和中断恢复的细节</summary>

`refresh topology` 和 `refresh schema` 各自领取批次、记录结果。候选留在项目外，`report.json` 列出受影响的模块、配方和岗位。快照不在本业务日、目录有缺口，刷新就记为失败，原目录保留。未见的对象留待核实。

我把工作区和飞书的增量记录按项目、线程和事件去重，跳过自动化、子会话和演练。每个线程单独记进度，候选保存成功再推进游标。个案和原件位置留在任务里，会话进展记入日志。多次核实后，术语改回 `CONTEXT.md`，关系改图源，选错主责改路由，漏查一步改操作卡。

每次只改一个原因，用同一批独立样本看主责、依据、动作和回读。任一题选错主责、缺证据、误执行或漏回读，`compare` 都给 `hold`。全过且有改善才给 `candidate`，没有改善就保留原状。工具只比较填入的观察记录，`published=false`。评审通过后按项目流程发布，次日换个对象再试，留好上一版。

我用模拟时钟测了到期、缺前置和相邻分钟。账本用项目、任务、窗口和输入版本去重。两个进程争同一批次，只有一个领取成功。保存进度前中断，下次还能重新读到未确认的记录。

真正启用前，我先核对已有计划、时区、数据到齐时间、缺失窗口、负责人、告警、停用和回退办法。先手动试跑，再按授权注册，回读下一次运行时间和首次实际产物。缺少输入就报告缺口，不能报一切正常。

</details>

## 用导入项目验收迁移
{: #migration-check}

回到开头的验收题。我的标准是，关掉搭建时的对话，换个新会话，**只凭项目和那句原话，助手还能找到第一份文件，知道缺什么证据，也不会替我重试。**

这次我先验证其中可以用脚本复现的环节。在临时仓库里保留原规则和未提交的 CSV，轻量版和原生 Trellis 版各跑一遍。

[![批次 17 的 a.csv 只有 name，b.csv 有 id 和 name。模拟工具返回两条记录，逐份打开原文件验证。](/assets/img/project-agent/import-rehearsal.svg?v=4)](/assets/img/project-agent/import-rehearsal.svg?v=4)

| 步骤 | 我怎么检查 |
|---|---|
| 加载上下文 | 核对工作区目录和模拟飞书话题绑定。原生版用合成提问触发 Hook，检查项目身份 |
| 选择路由 | 查到值班员的“导入失败原因”。给定 `import.failed`，两个入口都选只读诊断 |
| 执行 Skill | 先读 `status`，再读 `diagnose`，按批次和尝试编号区分两份文件 |
| 调用工具 | 模拟 MCP 网关依次记录发现服务、列工具、取参数定义和只读调用，返回两次校验记录 |
| 验证结果 | 我分别打开原 CSV，核对表头和每次返回码，找不到入库完成的证据 |
| 答复与沉淀 | 回答能证明的那一步，把“表头通过，数据就入库了吗”留下做反例 |

> 第 17 批第一次失败，是因为文件缺少必填的 `id` 列。第二次已经通过表头校验，先不用重复提交。实际写进去了多少行，还得请导入方按批次核对入库回执。

包裹要找当次邮编，导入要找原始表头。换项目还能用的，是**先找当次输入，再单独验证最终结果**的习惯。

<details class="rebuild" markdown="1">
<summary>展开离线验证命令、实测范围和旧项目升级办法</summary>

在已用这套模板搭建的项目根目录，我会先核对脚本，再运行项目原有检查和下面几项。

```sh
python3 -B .agents/agent.py check
python3 -B .agents/agent.py check --rebuild
python3 -B .agents/agent.py replay
python3 -B .agents/host.py doctor
python3 -B .agents/jobs.py templates
python3 -B .agents/portfolio.py check
python3 -B .agents/portfolio.py lookup
```

普通检查允许待补的空图。对于明确要交付六图和 MCP 的项目，我加上 `--rebuild` 检查图中证据和工具契约。`replay` 模拟入口和时钟，`doctor` 检查本机条件，`templates` 只输出计划。最后两项检查目录和岗位。维护者还会拿到 `coverage.json`、缺口、复跑办法和回退说明。

这次 `verify_portfolio` 的 7 项和 `verify_hosts` 的 16 项通过。`verify_rebuild` 跑了轻量版和 `--native`，`verify_native` 核对了 Trellis 0.6.17 的任务、会话隔离、Hook 和归档。`verify_postgres` 用不监听网络的临时 PostgreSQL 14.14 实例验证目录。MySQL 只验证了模拟返回的组装。

已有项目先预览 `upgrade.py`。与 v1.0.0 发布版逐字节一致的运行工具可以直接替换。遇到项目定制和新版冲突，脚本列出冲突，整批不写，逐项合并后再跑旧错例和相邻反例。

</details>

我在真实多仓库工作区做的是只读盘点，跨项目迁移用的是临时样本。**我还没在一个真实的陌生项目上完成整套接管，也没做模型盲测。** 真实飞书收发、目标环境的 MCP 权限、Hook 信任和定时运行都要单独验收。两份计划一致，只能证明给定意图后走法一致。

## 明天接手新项目，我怎么做
{: #new-project}

我会先把“希望助手更智能”改写成一条能当场验收的要求。

> 值班员只给一个批次号，就能知道卡在哪一步、该找谁。每个结论都能指回当次凭据。是否重新提交，由有权决定的人来定。

这里有一个结果、一条质量要求、一个我不能替人做的决定。接下来的时间，我会这样安排。

[![第一天核对边界并盘点，第一周对账画图和试办，第二周只读联调及盲测，之后按变化复查。](/assets/img/project-agent/takeover.svg?v=4)](/assets/img/project-agent/takeover.svg?v=4)

**第一天**，我保护原有改动，盘点全部可见范围，记下耗时和没读到的地方。拿一件高频、规则稳定、结果能核对、出错能恢复的事，跟完一条正常路径和一条失败路径。没有样本，就先留下要补的那份原件。

**第一周**，我把岗位、系统和每个数据源的总数对齐，补六张图、操作卡、停止条件和反例。固定动作交给脚本，判断和解释写进操作卡，需要授权与裁量的决定留给人。

**第二周**，我让工作区、飞书和工具先做只读联调。找一位没参与写规则的同事，用他自己的话同时试正常、失败、含糊和容易误操作的请求。哪个入口通过，手册就先开放哪个入口的那件事。

| 我能直接带走 | 每个项目要重新弄清 | 交给同事前要现场验收 |
|---|---|---|
| 初始化、扫描、地图和卡片模板 | 岗位、术语、流程、证据和专属 Skill | 项目隔离、Trellis 版本、Hook 信任 |
| 路由检查、工具适配和回放 | 库与中间件配置来源、查询配方、反例和回读 | 原话选路、MCP 权限和业务终态 |
| 增量游标、调度账本、回归比较 | 群与项目映射、时区、巡检指标和接手人 | 飞书收发、定时唤醒、告警和回退 |

**一个月后**，我会请一位新同事独自办一件事。我在旁边看，他在哪一步停下来问我。找不到材料就补地图，答非所问就改路由，工具查错环境就修配置，拿受理当完成就补回读。再看同类问题第一次就能办完的比例、耗时和返工有没有改善。

这次迭代让我学到，做 AI 应用架构，最费心的判断是**一份证据究竟能支持同事做哪一个决定**。值班员读完回答，知道先别重传，拿着批次号去核对入库回执。这时，他连背后有几张图都不用知道。
