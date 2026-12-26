---
layout: post
title: "换个项目，我怎样从零搭出好用的 Agent"
date: 2026-12-24 17:48:00 +0800
category: Original
tags: [AI, Agent, Codex, MCP, Trellis]
excerpt: "如果只能带走一个 Skill，我能从陌生源码里重建一套一线人员会用的 Agent 吗？我拿开源队列 Huey 做了次隔离实验。两个任务离开队列，也都有结果，但只有一个真正完成了。"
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
@media (min-width: 771px) {
  .page[post] .right > .wrap { max-width: calc(22.5vw - 20px); }
}
@media (max-width: 768px) {
  .page[post] > .left > h1 { padding-right: 32px; text-wrap: balance; }
  article details.rebuild { padding: .68em .75em; }
  .page[post] article #migration-check ~ table:first-of-type th:first-child { min-width: 5.25em; }
  .page[post] article #migration-check ~ table:first-of-type td:first-child { word-break: keep-all; }
  .page[post] article th, .page[post] article td { padding: .5em .36em; }
}
</style>

> 假设明天我离开现在的项目，所有业务知识、历史对话、数据库配置和个人经验都无法带走，只允许我携带一个 Skill。
>
> 我能否让 Agent 自主认识一个陌生项目，理解它的业务、掌握它的工具、建立自己的工作流程，并最终交付给一线人员直接使用，还能随着业务变化持续进化？

我把以前那套 Agent 留在原地，挑了一个开源任务队列 [Huey 2.5.5](https://github.com/coleifer/huey/tree/535153c65c5b736ec94ce5f987fcbfb8d8954415)，新建了一个空项目。新仓库里只有源码、测试和构建、许可等必要文件。我带去的一个 Skill 叫 `bootstrap-project-agent`。

**能重建到离线办事这一步。** 新助手查出了一个容易误判的故障，也发现了旧查询什么时候会失效。只凭代码，我还无法把它交给一线直接值班。一个“要不要再发一次”的问题，让我看清了这条界线。

## 队列空了，我还要再发一次吗
{: #huey-test}

假设我在值班。刚才任务 A 报了错，现在队列里一个任务都没有，结果表里却已经有了它的记录。重发，可能执行两遍。不重发，会不会把这件事漏掉？

我让 A 第一次执行时故意报错，给它一次重试机会，延迟 60 秒。同一个队列里，再让 B 一次成功。我没有启动后台消费者，自己一步步推进，想看两个任务从哪一步开始不同。

[![本地跑 Huey，A 和 B 都离开了即时队列，也都有结果键。只有 A 在等重试。另一批样本推进 61 秒并执行到期项后，A 才完成。](/assets/img/project-agent/retry-evidence.svg?v=5)](/assets/img/project-agent/retry-evidence.svg?v=5)

**队列空了，结果也有了。这两个条件，在还没办完的 A 和已经办完的 B 身上同时成立。**

我翻回 [任务执行代码](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/api.py#L422-L475)。工作进程先把消息取走，执行失败也会写入错误结果。还有重试次数且设置了延迟，原任务就被放进日程。再看 [上游测试](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/tests/test_api.py#L777-L813)，那里已经写出了这个反直觉的组合，队列为零，日程为一。

于是，我把下面这段话定为第一项交付。

> 任务 A 首次执行报错，原任务已排到 12:01 UTC 重试。先别重发。到点后按原任务核对完成记录，如果还没完成，把原任务编号交给执行端值班员。

我另起一批，用新编号重建相同初态，把时钟往前拨了 61 秒，手动取出到期项再执行。A 第二次才成功，B 只执行了一次。这里的“完成”只到任务函数返回。假如它负责发货，还得有仓库的出库回执，我才敢说货发了。

<details class="rebuild" markdown="1">
<summary>用公开源码复现这个反例，不需要我的 Skill</summary>

在 Huey 2.5.5 源码根目录用 Python 运行下面的例子，只写临时 SQLite。这个短例只演示第一次执行，运行结束前不会启动重试。

```python
from huey import SqliteHuey
from pathlib import Path
from tempfile import TemporaryDirectory
import logging

with TemporaryDirectory() as tmp:
    q = SqliteHuey('demo', filename=str(Path(tmp) / 'test.db'))
    logging.getLogger('huey').setLevel(logging.CRITICAL)
    events = {}

    @q.signal()
    def record(signal, task, *args, **kwargs):
        events.setdefault(task.id, []).append(signal)

    @q.task(retries=1, retry_delay=60)
    def demo(name):
        if name == 'A':
            raise ValueError('test')
        return 'ok'

    for name in ['A', 'B']:
        result = demo(name)
        q.execute(q.dequeue())
        print(name, q.storage.has_data_for_key(result.id),
              events[result.id][-1])
    print(q.pending_count(), q.scheduled_count(), q.result_count())
    q.storage.close()
```

我得到 `A True scheduled`、`B True complete` 和 `0 1 2`。最后三个数依次是即时队列、日程和结果记录的数量。要判断哪一项在等，仍得按原任务 ID 查。

</details>

## 把旧框架拿走，还剩下什么

我做了两轮对照。第一轮，原样套用 v1.1.0 模板。结构检查通过了，可我找不到一条能查任务 A 的查询。第二轮，我让 Codex 照着 Skill 查源码、读测试、画图，写出这个项目自己的操作卡和取证工具。

| 我检查的东西 | 只初始化 | 按项目重新搭建 |
|---|---|---|
| 六张地图 | 六张空图 | 16 条关系，有出处和反例 |
| 操作卡 | 8 张通用卡 | 8 张项目卡，补了只读咨询，移除了代人执行 |
| 值班事项与工具 | 都是 0 | 查进度、问原因、问重发建议，共用 1 个只读工具 |
| 定时任务 | 6 类计划 | 模拟窗口跑过六类，现场启用 0 个 |
| 给一线正式开放 | 0 项 | 仍是 0 项，两条离线路径各跑了 3 项 |

这两轮让我看清了一个容易漏掉的角色。**Skill 把我的调查办法带过去，Codex 还得在新项目里当一次工程师。** 初始化命令不知道“完成”对这个团队意味着什么，几个模板也推不出值班的同事敢不敢点重发。

[![搭建时用一个 Skill 整理项目。日常一线从 Codex 或飞书提问，维护者查覆盖报告，定时任务把变化带回原问题。](/assets/img/project-agent/architecture.svg?v=5)](/assets/img/project-agent/architecture.svg?v=5)

我把交付物分成两份。维护者拿到项目范围、证据和待接入清单。一线同事只看那一页已经验收的事项，用原话、单号或附件提问。每件事都得答清进度、依据、下一步和接手人。没有真的转交，就不能说已经通知了谁。

<details class="rebuild" markdown="1">
<summary>这次到底隔离了什么，哪里仍然可能有先验知识</summary>

我把上游提交 `535153c` 中的核心包、测试、构建元数据、忽略规则和许可证共 47 个文件导出到新仓库。没带项目文档、示例、提交历史或旧项目的规则、专属 Skill、会话和连接配置。搭建工具在隔离的用户目录下运行，仍使用通用的 Git、Python 和 Trellis 0.6.17。一个 Skill 指包含脚本、模板和参考资料的完整目录。

我没有清空当前模型会话，也无法排除模型读过公开源码。岗位和问法是我为实验设定的，数据由 Huey 在本地真实执行测试任务产生。没有外部业务数据。上游两项重试测试和三项 SQLite 测试通过。只在导入测试模块时替代了两次 Redis 版本探测，未跑整套上游测试。

最后，我把生成的项目打包，去掉版本库和个人运行状态，换到另一个空目录解压。在空的用户目录里，不给搭建用的 Skill，也不接远端，复跑结果一致。这一轮验证了交付物能独立运行。要验证模型能否独自接管，还得另开空白会话，只交给它仓库和 Skill，再请一线同事拿未公开的题目验收。

</details>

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

第一次搭建，我用 `inventory --full` 分清项目根、子仓库、改代码的 worktree 和 Trellis 任务目录。每个项目有自己的身份、工作目录、任务和会话存储。交付前还要新开会话，确认它看不到旧项目的专属 Skill。

新仓库先预览兼容的 Trellis 接入方案。已有 Trellis、Hook 或其他框架，就在仓库外生成候选，逐项比较。缺少原生环境时先用轻量版，手动加载上下文。

我用 `draft` 起草，填入查过的业务事实，再用 `plan` 查差异。确认没有冲突才用 `apply` 新增文件，原有入口手动合并。真实连接和群映射保存在项目外。以后大家只走项目自己的入口，通用方法和项目知识各自维护。

</details>

## 代码能告诉我多少业务

刚到一个项目，我先写下两列。左边是人每天要做的决定，右边是系统能拿出的凭据。这次右边有源码，左边一个同事也没有。我能从测试推断“任务可以重试”，却查不出有人等了多久、谁有权补发、下游能不能去重。我把“值班员”写成待现场核实的角色。

[![按岗位列事项、凭据、异常和交接，按系统列模块、入口、定时任务和依赖，两边用同一业务对象对账。](/assets/img/project-agent/two-ends.svg?v=5)](/assets/img/project-agent/two-ends.svg?v=5)

到真实团队，我会翻菜单、工单、退回记录和报表，看同事各办一次成功和失败的流程，再问下游，什么情况你会退回来？另一头，从最终记录倒查写入方、消费者、队列、任务、入口和部署版本。拿同一个对象把两列对上，手工交接也要占一行。对不上的地方，按业务量、延误损失、返工成本和验证难度排序，请能补证的人核实。

拿 Huey 来说，扫描给了我 Redis、SQLite、MySQL 和 `datasource` 四条线索。只有我亲自用 `SqliteHuey` 创建实例，追到 `filename` 和对应文件，才把 SQLite 记为本次实际使用的存储。**扫描命中过、启动时接上了、这个环境确实跑过，是三件事。**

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

<details class="rebuild" markdown="1">
<summary>如果有八个仓库，我怎样避免把同一份代码算两遍</summary>

这是此前在另一个多仓库工作区的记录。第一次扫描卡住时，子仓库忽略的运行记录也被扫了，工作树又把相同代码算了一遍。四分钟还没结束，每个文件都要跑 30 个带前后断言的正则。我改成逐仓按 Git 规则取文件，先找关键词，命中再跑正则。

[![多仓库实测。逐仓确定范围并加预筛后，两次扫描分别用时约 77 秒和 85 秒。](/assets/img/project-agent/scan-fix.svg?v=5)](/assets/img/project-agent/scan-fix.svg?v=5)

同一工作区的 8 个仓库、41,455 个文件，改完两次分别用了 77 秒和 85 秒。重复统计会算错覆盖率，跑不完就没法每天核查。我把范围和耗时一起写进验收条件。

每个仓库分别取已跟踪和未被忽略的文件，跳过两个额外的工作树检出，7 个密钥或证书文件只记路径。77 秒那次最大常驻内存约 255 MB。用两万多个随机和针对性样本比较预筛前后的正则命中，这批样本中没有漏检。

每类入口在每个文件最多留 20 行。超过 16 MB 或无法按 UTF-8 解码的文件另列，本次这类文件为零。入口可按行、文件或目录归属，未归属的按目录汇总。我会给排除项写理由，不用根目录一次排除整个项目。

扫描只识别规则里列出的语言和框架。动态注册、运行时注入、动态表名和仓库外服务还得靠启动清单、实际注册与运行记录来补。

</details>

### 我怎么知道数据地图是全的

这次只涉及一个离线数据源。SQLite 的 `main` 独立计数是 3，实际读到 3 张表。即时队列 `task`、延迟日程 `schedule`、键值记录 `kv`。这份 3/3 只说明这个文件里的对象齐了。若生产还有其他后端，我连它们的分母都没有。

换到大项目，工具返回了 52 张表，我怎么知道还有没有第 53 张？我按**环境、数据源、schema** 分开计数，再稳定翻页、去重、逐项核对。没有权限、漏页或总数未知就留空。昨天看过的表今天消失了，先查可见范围。

[![示意数字。两个 schema 可见数量与独立总数吻合，另两个分别缺总数和权限。地图再按业务域组织表卡和查询配方。](/assets/img/project-agent/data-map.svg?v=5)](/assets/img/project-agent/data-map.svg?v=5)

我让每个对象有一份**表卡**，交代一行代表什么、主外键和索引、谁读谁写、时区、新鲜度和失效条件。再把一线问题写成**查询配方**，规定参数、关联键、去重、交叉验证和停止条件。日常从 `index.json` 只加载命中的业务域。

A 的配方里，最要紧的一句是“日程的行号不能当成任务编号”。造样时我保留了行和原任务的对应关系。查证时，核对同批次、同一队列、同一任务的事件、日程行及摘要，另查结果键。**我还得检查查询本身会不会改变现场。** 这版 Huey 的 [存储实现](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/storage.py#L754-L818) 会取走到期项，默认读结果也可能移除记录。我用只读连接查快照，比较查询前后的文件摘要。

<details class="rebuild" markdown="1">
<summary>展开目录如何采集、安装和更新</summary>

SQLite 从已确认的本地文件只读采集元数据。PostgreSQL 和 MySQL 先由 `metadata.py` 生成只读目录 SQL，用目标项目允许的工具执行，再把各页的计数、对象、列、索引和外键组装成快照。这里清点的是结构，业务记录要在回答问题时另查。无数据库的项目就查文件格式、接口和事件契约。

范围定义在 `.agents/project-scope.json`。我让 `portfolio.py build` 为每个数据源接收一份快照，在项目外生成候选。先看缺口，首次安装才用 `install`。已有目录逐项比较，保留人工补过的解释。部分安装仍报告未完成。`check` 能检查已存快照与当前项目是否一致，远端最新状态得重新取证。

</details>

<details class="rebuild" markdown="1">
<summary>我怎样学会用对照实验查失败，明明同步成功，文件却消失了</summary>

我怎么知道写下的查法靠得住？收录这份 Skill 时，周同步脚本返回了 0，刚加进仓库的文件却没了。是脚本漏拷，还是它主动删了？

我在临时目录摆了两组文件。开始时两个镜像都有 `SKILL.md`，只有 B 组的源目录也有一份。跑同一条命令，只改这一个条件。

[![两组同步都返回 0。A 组文件只存在镜像里，同步后消失。B 组源目录也有一份，同步后保留。](/assets/img/project-agent/sync-experiment.svg?v=5)](/assets/img/project-agent/sync-experiment.svg?v=5)

`--delete` 会移除镜像独有的文件。**对 A 组来说，删掉文件恰好是同步成功的条件。** 我把 Skill 放回源目录，让 Codex 从那里加载，再核对镜像。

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

从那以后，我写排查步骤会多留一句，**看到什么证据就该换方向？** 如果文件一直在，只是 Codex 找不到，我就去查加载路径、名称和描述。这个反例能让下一位接手的人少走一段弯路。

</details>

## 六张图从哪一笔画起

我先画 A 的一条线。工作进程取走任务，执行报错，原任务进入日程。再画 B 的成功路径。每多画一条线，都得找到一处能推翻它的条件。比如重试延时为零，原任务可能直接回即时队列。

| 我在画什么 | 在 Huey 里我实际追了什么 |
|---|---|
| 系统图 | 提交端、队列、执行端、调度器怎样接力 |
| 执行图 | 怎么造出失败，再把时钟推进 61 秒验证 |
| 领域图 | 已受理、在等待和执行完成，各由什么事件证明 |
| 数据图 | 如何从原任务 ID 找到对应日程和结果键 |
| 变更图 | 修改重试策略后跑哪些测试，何时保留旧版 |
| 风险图 | 哪些读操作会取走消息，什么时候要停止判断 |

这套画法最早来自我做过的包裹分流。用一个虚构的 P17 来看，同事问“这个包裹为什么分流失败？” 分流就是给包裹选配送渠道。现在页面上已经有渠道了，他想解释的却是上午那次失败。

[![用 P17 画系统、执行、领域、数据、变更和风险六张地图。数据图把包裹号连接到尝试编号，再连到当时的输入。](/assets/img/project-agent/six-maps.svg?v=5)](/assets/img/project-agent/six-maps.svg?v=5)

我先画“包裹 P17 → 发起分流 → 一次尝试”，再用同版本的一次成功和一次失败往下追。第四张图改变了查法。**包裹号能找到这件事，尝试编号才能找到那次失败。** 换成队列，原任务编号也得配上具体执行轮次。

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

## 怎么从一句话选到一张操作卡

我习惯先补完一句话，**这轮办完，对方手里应该多什么？** 一份进度、一条原因、一个建议，还是实际操作回执？我按交付结果拆路由，每个阶段只给一个主责。

[![同一个包裹可以查状态、问原因、咨询重试、要求执行、修代码或设计巡检。查清再修复分成两段。](/assets/img/project-agent/intent-routing.svg?v=5)](/assets/img/project-agent/intent-routing.svg?v=5)

“能再分一次吗？”要的是条件。“请再分一次”才进入执行流程，核对权限、对象和已有结果，执行后按原请求查终态。“查清再修复”先交付诊断，再切换到代码修改和回归。每个独立结果对应一张项目 Skill，写清触发、输入、查证顺序、停止条件和回读。只换了单号就沿用原卡。

### 我怎样让助手亲自查一次 A

1. **认项目。** 工作区从当前目录进入。模拟飞书入口多做一步，核对群、话题和会话归属。两个入口都读项目规则、Trellis 工作流和项目身份，用合成请求跑 `UserPromptSubmit`，核对项目和记忆范围。
2. **认目标。** 从岗位目录找到“需要重新提交吗”，核对该入口的演练状态。我给这个项目加了 `service.advice`。路由计划先读 `status`，再读 `advice`，补数据、领域和风险图，定位表卡、配方和工具契约。
3. **取证。** 网关先查可用服务、列工具和参数定义，再按 A 调一次 `queue-evidence`。本机的两个进程用 MCP 标准输入输出通信。工具只读本地快照，不能发任务。
4. **验结果。** 按原 ID 找到 `error → retrying → scheduled`，还要有匹配的未到期日程，我才建议先等。B 有 `complete`、结果键且没有对应日程，才报函数完成。去掉完成信号，或者把两批证据混起来，都应回答未知。

我差点把这条路径当成验收终点。接着我换了四种说法，第一版只认出一句。

| 追加的原话 | 第一版 | 补过规则后 |
|---|---|---|
| A 还用我再投一次吗？ | 给建议 | 给建议 |
| A 要不要我再跑一遍？ | 要求澄清 | 给建议 |
| 请把 A 再跑一遍 | 要求澄清 | 说明无法代跑 |
| 任务 B 处理好了吗？ | 要求澄清 | 查到已完成 |

最初十句在写入口前就列好了。我把这四句加进去一起回放，两个入口各有 14 句符合预期。每个入口有 5 句在调用前停下，9 句调用了工具，其中 2 句找不到对象，明确报未知。两个话题误绑同一会话的测试也被挡住了。

**这里测的是我写的有限规则和本地执行流程。** 我看过这些题，也用其中四句改过规则。28 次符合预期，不能换算成模型在真实群聊里的准确率。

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

## 同一个包裹问题，两个入口怎样取证

如果把“这个包裹为什么分流失败”交给工作区和飞书，两边最先要解决的都是“这个”到底指哪一个包裹。

我用 Trellis 保存项目和任务状态，用 Hook 在特定时机补上下文，通过 MCP（模型上下文协议）接入工具。路由表和操作卡都是 Codex 读取的文件。下面用 P17 画完整接入设计，假设快捷路径已配置、Hook 已受信任、只读工具已接通。Huey 实验没有实际收发飞书消息，也没有替用户信任 Hook。点图可放大。

### Codex 工作区的 31 步
{: #codex-sequence}

我选中 P17 的记录，问“这个包裹为什么分流失败”。上下文分三次加载。

1. **第 1 到 9 步，认项目、认对象。** 打开目录加载 `AGENTS.md` 和 Skill 索引，按 `.agents/project.json` 核对身份、生命周期和路由。提交时 `UserPromptSubmit` 从 Trellis 取当前会话的任务和执行模式。Codex 读工作流，从选中内容取出 P17。
2. **第 10 到 14 步，定这次要查什么。** 先看岗位和意图，确定只读诊断，再按依赖顺序读状态卡、诊断卡。只补领域、数据、系统三张图和命中的规范、表卡、查询配方与工具契约。
3. **第 15 到 31 步，拿到当次证据。** 按 `.agents/tools.json` 通过 MCP 查可用服务、列工具、核对环境和参数 schema。先查 P17 的轨迹，拿到 A1 才按标识和时间窗查日志。核对两次输入后答复，最后触发 `Stop`。平台负责权限与业务校验。

<details class="rebuild" markdown="1">
<summary>展开图 09 · Codex、Hook、Trellis、操作卡与 MCP 的完整时序</summary>

[![Codex 工作区 31 步时序。选中记录，加载项目和会话状态，从岗位目录确定只读诊断，先读依赖再取证，复核 A1、A2 后答复并自评。](/assets/img/project-agent/sequence-codex.svg?v=5)](/assets/img/project-agent/sequence-codex.svg?v=5)

</details>

简单查询直接办。查清还要修复时，我才建 Trellis 任务，用 `prd.md`、`design.md`、`implement.md` 记录验收、设计和验证。默认主会话完成，拆分给子任务才触发 `SubagentStart` 按角色补材料。`Stop` 自评只提供复查线索。

### 飞书 Bridge 的 41 步
{: #feishu-sequence}

同事在群里引用写有 P17 的消息，问同一句话。Bridge 按话题分会话，我靠三组标识排查串话。

1. **第 1 到 9 步，消息 ID 去重，群和话题找项目与线程。** 核对触发条件与权限。活跃线程继续用，存档线程用 `thread/resume`，首次或确认无法恢复才用 `thread/start`。续聊只补增量，重建再补齐必要历史。`turn/start` 带上原话、发送者、引用和附件。
2. **第 10 到 35 步，从引用确定对象。** Codex 在绑定目录读规则，Hook 取 Trellis 状态。引用里有三个包裹就先问是哪一个。对象唯一时，核对飞书入口能办的事，按同一顺序读卡、查轨迹和当次日志。
3. **第 36 到 41 步，线程 ID 和轮次 ID 筛选回复。** Bridge 聚合本轮事件，等到 `turn/completed`，把结果、依据和后续接手方送回原话题，核实送达。首条回复后才有话题标识，就在那时补绑。回执不明先查原投递。

<details class="rebuild" markdown="1">
<summary>展开图 10 · 飞书消息、线程恢复、诊断到原话题回复的完整时序</summary>

[![飞书 Bridge 41 步时序。消息去重，按群和话题恢复线程，传入引用和附件，核对项目后执行诊断，过滤本轮事件，更新原话题并核对回执。](/assets/img/project-agent/sequence-feishu.svg?v=5)](/assets/img/project-agent/sequence-feishu.svg?v=5)

</details>

两边答案不一致，我先对对象、项目版本、环境和失败时间，再查路由。工作区选中的可能是第二次成功记录，飞书引用的却是第一次报错。

### 哪条记录能解释失败

我把尝试编号、请求标识和时间窗对上，核实时区、当时的规则版本和输入，找候选渠道**第一次从有变成没有**的地方。

[![虚构的 P17 时间线。09:12 的 A1 缺邮编，09:16 地址更新，09:18 的 A2 已选中渠道。](/assets/img/project-agent/attempts.svg?v=5)](/assets/img/project-agent/attempts.svg?v=5)

我会这样回客服。

> P17 已经选到配送渠道，无需再分流。09:12 第一次尝试 A1 收到的邮编为空。规则 R7 要求邮编，两个候选渠道都被筛掉了，返回 `POSTCODE_REQUIRED`。09:16 地址更新，09:18 第二次尝试 A2 成功。
>
> 还不能确定邮编在哪一步丢了。要继续查，请提交方拿第一次提交的原文，和 A1 实际收到的内容对照。

我会附上能定位的记录和日志。只有 A2，我就只报现状。连接失败，直接说明没查成。如果另有执行请求，遇到超时先查原请求，结果未知就不重放。批量办理时，逐项区分已完成、未完成和待核实。

## 业务变了，它能自己学会吗

我复制了演练数据库，只改了副本里的一个列名。第二天，值班员还会用同样的话来问。系统怎么知道昨天的答案今天还能不能用？

[![按项目时区，上午核对代码与数据，白天按窗口巡检，傍晚提取错例，晚上用独立样本比较新旧规则，每周看趋势。](/assets/img/project-agent/daily.svg?v=5)](/assets/img/project-agent/daily.svg?v=5)

我在 `.agents/jobs.json` 里按项目时区安排了六类计划。下面用模拟时钟走一遍，实际调度保持关闭。

- **09:00 和 09:30**，`topology` 查入口、模块和消费者，`schema` 拿当日结构和旧目录比较。
- **每 10 分钟和周五 18:00**，`watch` 用固定脚本核对完整时间窗，`weekly` 汇总七天的时延、缺量、错误和重复。这次探针只查了 A、B，周报只收了一个有回执的窗口，其余标成缺口。
- **18:30 和 20:30**，`memory` 定位新增人工会话，`quality` 等同一业务日、同一版本的代码、目录和记忆三项都成功，再比较新旧规则。

[![将 schedule.timestamp 改成 due_at，表数没有变。模拟刷新定位到三条查询和三个岗位事项，需要停止更新和复查。](/assets/img/project-agent/field-drift.svg?v=5)](/assets/img/project-agent/field-drift.svg?v=5)

把 `schedule.timestamp` 改成 `due_at` 后，表数依然是 3/3。刷新却报了三处缺列，列出了查进度、解释报错和咨询重发三条配方以及对应的三个事项。**我终于知道，一次字段改名后，要把哪三句话再问一遍。** 这轮候选没有覆盖原目录，晚上的比较因缺前置结果而停下。原目录保留下来只为对照，失效的查法不能继续给人下结论。

另一轮，我给两个入口各造了一条人工会话，再混入一条自动化记录。第一次只收两条，第二天没有新增，读到零条。游标能帮我少读一遍。究竟该改哪条规则，还要回到当时的纠正和凭据。

[![模拟回归里两版各答对两题。新版能找到历史输入，却把能否重试当成了执行请求。](/assets/img/project-agent/regression.svg?v=5)](/assets/img/project-agent/regression.svg?v=5)

图里的模拟成绩单很能说明我的标准。两版各答对两题，新版能解释历史失败，却把“能再分一次吗”当成了执行命令。我会保留旧版。实测时我给比较器输入两组构造的评判记录，分别得到了候选和拦截。**它能提醒我重查、拦住退化。自动发现正确业务规则、自己发布并持续变好，这次没有证明。**

<details class="rebuild" markdown="1">
<summary>展开定时刷新、会话记忆、版本比较和中断恢复的细节</summary>

`refresh topology` 和 `refresh schema` 各自领取批次、记录结果。候选留在项目外，`report.json` 列出受影响的模块、配方和岗位。快照不在本业务日、目录有缺口，刷新就记为失败，原目录保留。未见的对象留待核实。

我把工作区和飞书的增量记录按项目、线程和事件去重，跳过自动化、子会话和演练。每个线程单独记进度，候选保存成功再推进游标。个案和原件位置留在任务里，会话进展记入日志。多次核实后，术语改回 `CONTEXT.md`，关系改图源，选错主责改路由，漏查一步改操作卡。

每次只改一个原因，用同一批独立样本看主责、依据、动作和回读。任一题选错主责、缺证据、误执行或漏回读，`compare` 都给 `hold`。全过且有改善才给 `candidate`，没有改善就保留原状。工具只比较填入的观察记录，`published=false`。评审通过后按项目流程发布，次日换个对象再试，留好上一版。

此前验证模板时，我用模拟时钟测了到期、缺前置和相邻分钟。账本用项目、任务、窗口和输入版本去重。两个进程争同一批次，只有一个领取成功。保存进度前中断，下次还能重新读到未确认的记录。

真正启用前，我先核对已有计划、时区、数据到齐时间、缺失窗口、负责人、告警、停用和回退办法。先手动试跑，再按授权注册，回读下一次运行时间和首次实际产物。缺少输入就报告缺口，不能报一切正常。

</details>

## 换个项目，我到底带走了什么
{: #migration-check}

我用另一件事检查自己的方法有没有被“队列”绑住。假设值班员问“第 17 批第一次导入为什么失败？现在显示通过，还要再传吗？”

[![批次 17 的 a.csv 只有 name，b.csv 有 id 和 name。模拟工具返回两条记录，逐份打开原文件验证。](/assets/img/project-agent/import-rehearsal.svg?v=5)](/assets/img/project-agent/import-rehearsal.svg?v=5)

> 第一次文件缺少必填的 `id` 列。第二次已经通过表头校验，先不用重复提交。实际写进去了多少行，还得请导入方按批次核对入库回执。

包裹要找当次邮编，导入要找原始表头，队列要找原任务那一轮的信号。我发现自己一直在追问同样的两件事。**当时系统实际收到了什么？现在谁有证据证明事情办完了？**

<details class="rebuild" markdown="1">
<summary>此前的 CSV 演练，六步验证这条方法能不能换项目</summary>

我在临时仓库里保留原规则和未提交的 CSV，轻量版和原生 Trellis 版各跑一遍。这里用的是模拟工具，Huey 实验另外使用了本机的 MCP 服务与真实 SQLite。

| 步骤 | 我怎么检查 |
|---|---|
| 加载上下文 | 核对工作区目录和模拟飞书话题绑定。原生版用合成提问触发 Hook，检查项目身份 |
| 选择路由 | 查到值班员的“导入失败原因”。给定 `import.failed`，两个入口都选只读诊断 |
| 执行 Skill | 先读 `status`，再读 `diagnose`，按批次和尝试编号区分两份文件 |
| 调用工具 | 模拟 MCP 网关依次记录发现服务、列工具、取参数定义和只读调用，返回两次校验记录 |
| 验证结果 | 我分别打开原 CSV，核对表头和每次返回码，找不到入库完成的证据 |
| 答复与沉淀 | 回答能证明的那一步，把“表头通过，数据就入库了吗”留下做反例 |

</details>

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

此前验证通用模板时，`verify_portfolio` 的 7 项和 `verify_hosts` 的 16 项通过。`verify_rebuild` 跑了轻量版和 `--native`，`verify_native` 核对了 Trellis 0.6.17 的任务、会话隔离、Hook 和归档。`verify_postgres` 用不监听网络的临时 PostgreSQL 14.14 实例验证目录。MySQL 只验证了模拟返回的组装。

已有项目先预览 `upgrade.py`。与 v1.0.0 发布版逐字节一致的运行工具可以直接替换。遇到项目定制和新版冲突，脚本列出冲突，整批不写，逐项合并后再跑旧错例和相邻反例。

</details>

## 明天接手一个陌生项目，我怎么做
{: #new-project}

我会先写一条能当场验收的承诺。

> 值班员只给一个编号，就能知道卡在哪一步、该找谁。每个结论都能指回当次凭据。是否重新提交，由有权决定的人来定。

[![第一天核对边界并盘点，第一周对账画图和试办，第二周只读联调及盲测，之后按变化复查。](/assets/img/project-agent/takeover.svg?v=5)](/assets/img/project-agent/takeover.svg?v=5)

**第一天**，保留已有改动，盘点可见范围，记下耗时和没读到的地方。挑一件高频、规则稳定、结果能核对、出错能恢复的事，跟完一次正常和一次异常。没有样本就写清缺哪份原件。

**第一周**，让岗位、系统和每个数据源的总数互相对得上。先画六图，再写路由、操作卡、停止条件和反例。固定动作交给脚本，解释和判断写进操作卡，需要裁量的决定留给人。

**第二周**，让工作区、飞书和工具做只读联调。请没参与写规则的人用自己的话问，正常、失败、含糊、容易误操作的都试。哪个入口通过，手册就先开放那个入口的那件事。

| 我能直接带走 | 每个项目要重新弄清 | 交给同事前要现场验收 |
|---|---|---|
| 初始化、扫描、地图和卡片模板 | 岗位、术语、流程、证据和专属 Skill | 项目隔离、Trellis 版本、Hook 信任 |
| 路由检查、工具适配和回放 | 库与中间件配置来源、查询配方、反例和回读 | 原话选路、MCP 权限和业务终态 |
| 增量游标、调度账本、回归比较 | 群与项目映射、时区、巡检指标和接手人 | 飞书收发、定时唤醒、告警和回退 |

**一个月后**，我请一位新同事独自办一件事，看他在哪一步停下来问我。找不到材料就补地图，答非所问就改路由，工具查错环境就修配置，拿受理当完成就补回读。再看同类问题一次办完的比例、耗时和返工有没有改善。

回到开头。只能带走一个 Skill，我会带上这套逼自己找证据、找反例、找交接人的方法。它能把我从一个陌生仓库带到一件能验证的工作。最后那段路，我还得交给一个没参与搭建的人走。

那天他看完答复，如果只说一句“好，我等到十二点零一分再查原任务”，我就知道这套方法真正交到了他手里。
