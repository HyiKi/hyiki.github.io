---
layout: post
title: "换个项目，我怎样从零搭出好用的 Agent"
date: 2026-12-24 17:48:00 +0800
category: Original
tags: [AI, Agent, Codex, MCP, Trellis]
excerpt: "关掉旧工作区，给我一个陌生仓库和一份 Skill，我能重建多少能力？我用一次包裹分流失败画出两条完整时序，再换成 CSV 导入项目，把接入过程从头跑了一遍。"
---

* content
{:toc}

<style>
article img[src*="/img/project-agent/"] { display: block; margin: 1.35em auto; }
article details.rebuild { margin: 1em 0 1.3em; padding: .75em 1em; background: #edf4fa; border-radius: 8px; }
article details.rebuild summary { cursor: pointer; color: #1f5276; font-weight: 600; }
article details.rebuild[open] summary { margin-bottom: .7em; }
.page[post] article table { width: 100%; margin: 1.4em 0; line-height: 1.55; border: 0; }
.page[post] article th { background: #132f47; color: white; border: 0; }
.page[post] article th, .page[post] article td { padding: .64em .6em; vertical-align: top; }
.page[post] article tbody tr:nth-child(even) { background: #e5f2f0; }
@media (max-width: 768px) {
  .page[post] > .left > h1 { padding-right: 32px; text-wrap: balance; }
}
</style>

如果明天换个项目，旧会话、业务规则、数据库和群聊都留在原地，我还能带走什么？

我把接手项目的方法写成了 `bootstrap-project-agent`，拿它做了一次迁移实验。从查包裹分流换到查 CSV 导入，代码和数据全变了，问题却很像。**最新一次明明成功了，第一次为什么失败？**

我的验收标准是，关掉搭建时的对话，换个新会话，Agent 依然知道该查哪次记录、缺什么证据，也不会替我重试。

## 一份 Skill 怎样落到新仓库

我把整个 Skill 目录带走，保留说明、脚本、模板和参考资料。在项目根打开 Codex，第一次用它搭建，以后直接走新项目自己的入口。

[![我用搭建 Skill 生成项目入口、术语、地图、操作卡和测试。日常两个入口共用项目流程，定时复盘再把经验送回项目。](/assets/img/project-agent/architecture.svg?v=3)](/assets/img/project-agent/architecture.svg?v=3)

<details class="rebuild" markdown="1">
<summary>展开我在新项目里使用的第一条提示词</summary>

```text
请使用 $bootstrap-project-agent 接入当前项目。
先读已有规则、文档、代码、测试和未提交的修改，确认项目根。
找一个有人验收的真实流程，对照一件成功样本和一件异常样本。
画系统、执行、领域、数据、变更和风险六张图，标明证据和反例。
设计项目路由、主责 Skill、必要依赖及相似问法的回归测试。
接入 Trellis 和 Hook，梳理 Codex、飞书 Bridge、MCP、
定时任务、会话记忆和持续改进所需的项目文件与宿主配置。
先预览差异，保留原规则和已有改动，实际创建本地文件并离线验证。
最后用一个真实问题演示取证、验证和经验沉淀，列出未接通的环节。
缺证据就标明，模拟和实测分开。不要连生产、替我信任 Hook、
发消息或注册真实定时任务。给出下次新会话可直接问的第一句话。
```

这是我自己整理的 Skill。没有安装时，可以把第一行换成“先只读盘点当前项目，按下面的目标给我接入方案”，从一条流程开始。

</details>

我先用 `inventory` 盘点仓库，分清项目根、改代码的 worktree 和任务目录。每个项目有独立身份和记忆空间。

全新项目先预览并接入兼容的 Trellis。已有 Trellis 或 Hook，我在仓库外生成候选再比对。接着用 `draft` 起草，填入业务证据和路由，`plan` 看差异，`apply` 只新增文件。原有入口逐项合并。

## 我先找一件能复现的失败

收录这个 Skill 时，每周的同步脚本返回了 0，刚放进仓库的文件却没了。

我在临时目录做了两组实验。两个 Git 仓库镜像里都有文件，只有 B 组的源目录也有一份。

[![A、B 的镜像原来都有文件。A 的源目录没有文件，同步后镜像丢失。B 的源目录有文件，同步后保留。两组都返回 0。](/assets/img/project-agent/sync-experiment.svg?v=3)](/assets/img/project-agent/sync-experiment.svg?v=3)

`--delete` 会移除镜像独有的文件。**对 A 组来说，删掉文件正是同步成功的条件。** 我把 Skill 放回源目录，让 Codex 指向它，再核对镜像。

<details class="rebuild" markdown="1">
<summary>展开可复现的 Bash 对照实验</summary>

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

我还会问，**看到什么证据就该换方向？** 文件仍在，Codex 却找不到它，我就该查加载路径、名称和描述。这条反例也要写进操作步骤。

## 我沿一条业务流程画六张地图

接手陌生业务，我找一线同事走一遍成功和失败的过程，问下游什么情况会退回，再沿着同一对象去看代码、测试和记录。

> 这个包裹为什么分流失败？

我用虚构的 P17 还原这类问题。分流就是给包裹选配送渠道。现在页面上已有渠道，客服仍然没法向客户解释上午的失败。

[![我从系统调用、本地复现、领域状态、数据关系、变更与回退、重试风险六个角度追 P17，数据图将包裹号连到每次尝试的输入。](/assets/img/project-agent/six-maps.svg?v=3)](/assets/img/project-agent/six-maps.svg?v=3)

我从一条边画起，比如“包裹 → 发起分流 → 尝试记录”，再标上证据出处、复核人、重查时机和反例。术语写进 `CONTEXT.md`，关系写进 `.agents/maps.json`，由 `agent.py draw` 生成图和证据表。

第四行改变了我的查法。**一个包裹能分流多次。** 查历史失败，我得再往下找一层，拿到尝试编号。

## 我从用户要的结果倒推 Skill

[![查询状态、解释失败、判断重试条件、执行重试、修改逻辑、设计巡检各有不同的交付结果。查清再修复要分两个阶段。](/assets/img/project-agent/intent-routing.svg)](/assets/img/project-agent/intent-routing.svg)

我在 `.agents/skills/` 里把每个 Skill 写成操作卡，写明触发条件、输入、步骤、停止点和回读方法。同一阶段只选一张主责卡。问“能再分一次吗”只解释条件，明确要求重试才进入执行流程。

**刚接项目时**，Codex 根据原话识别意图。模板将 `object.why` 分给领域里的 `diagnose`，按 `requires` 先读 `status`。记录解释不通时，才补读项目已声明的代码定位卡。

**流程稳定后**，我给高频问法加快捷路径。P17 编号明确，又在问失败原因，直接选“分流诊断”，跳过领域选择。数据库和日志查询都是它的只读步骤。

<details class="rebuild" markdown="1">
<summary>展开我怎样核对路由和实际动作</summary>

模板的 `fast_paths` 默认是空的。我给快捷路径补正例和易混反例，把它映射回同一张主责卡。看不出对象时先补问，不把“包裹号”当作诊断指令。

```sh
python3 -B .agents/agent.py plan object.why --via codex
python3 -B .agents/agent.py plan object.why --via feishu
python3 -B .agents/host.py eval
```

前两条验证已选意图对应的 `owner_leaf`、`read`、`maps` 和 `effect`。最后一条导出不带答案的问卷。我另开会话，只给用户原话，再核对实际读了哪些文件、调了哪些工具。在默认底稿里，`service.advice` 没有对应卡，会要求澄清。要稳定回答“能不能重试”，我还要用本项目规则补一张只读咨询卡。

</details>

## Codex 工作区的完整时序
{: #codex-sequence}

我选中 P17 的测试记录，问“这个包裹为什么分流失败”。两张图按执行逻辑绘制，假设 Hook 已启用并受信任，MCP 只读工具已接通。点图可放大。

[![工作区完整时序。选中 P17 后触发提问 Hook，Trellis 返回项目与会话状态。选中分流诊断卡，再查 MCP 参数、结果轨迹和当次日志，对照后答复，结束时自评。](/assets/img/project-agent/sequence-codex.svg)](/assets/img/project-agent/sequence-codex.svg)

我按三个时机加载上下文。

1. **提问时**，`AGENTS.md` 指路，`.agents/project.json` 标明身份、生命周期和路由。`UserPromptSubmit` 从 Trellis 读取本会话的任务状态，补入项目和执行模式。
2. **选路后**，Codex 按诊断卡读领域、数据、系统三张图和相关规则，执行卡上的步骤。
3. **取证时**，Codex 对照 `.agents/tools.json` 里的来源、参数和回读要求，通过 MCP（模型上下文协议）发现工具、核实参数，再查轨迹和日志。权限由平台判断。

这次直接查。若还要修代码，我才建 Trellis 任务，把验收、设计、验证分别写进 `prd.md`、`design.md`、`implement.md`。默认主会话处理，拆任务才触发 `SubagentStart` 补充角色材料。`Stop` 自评只提供复查线索。

## 飞书 Bridge 的完整时序
{: #feishu-sequence}

同事在飞书群里引用了上一条写着 P17 的消息，问了同一句话。我用按话题分会话的模式演示。

[![飞书完整时序。Bridge 去重并按群找项目、按话题恢复或新建线程，提交本轮引用。Codex 经过提问 Hook、Trellis、路由、操作卡、MCP 查询与复核，Bridge 按线程与轮次把答案送回原话题。](/assets/img/project-agent/sequence-feishu.svg)](/assets/img/project-agent/sequence-feishu.svg)

我靠三组标识排查串话。**消息 ID** 用来去重，**群和话题** 定位项目目录和 Codex 线程，**线程 ID 与轮次 ID** 把返回事件送回原话题。

续聊只补新增历史，重建线程才补齐必要上下文。首条回复后才拿到话题标识，就在那时补绑。引用里有三个包裹，我先问清是哪一个。

两边答案有出入，我先核对对象、项目版本、查询环境和失败时间，再看两边的路由。

## 我凭哪条记录回答“为什么”

我按失败时间和请求标识对齐轨迹与日志，核实时区、规则版本和输入，再找出**候选渠道第一次变成零**的那一步。

[![模拟记录。09:12 的 A1 缺邮编，规则 R7 拒绝。09:16 地址更新。09:18 的 A2 已有邮编，选中配送渠道。](/assets/img/project-agent/attempts.svg?v=3)](/assets/img/project-agent/attempts.svg?v=3)

> P17 在 09:12 的尝试 A1 中，服务收到的邮编为空。规则 R7 要求邮编，候选从两个降到零，返回 `POSTCODE_REQUIRED`。09:16 地址更新，09:18 的 A2 已选到渠道，无需再分流。
>
> 邮编为何为空，还要对照第一次提交的原文和服务收到的内容，才能分清是没填还是传递时丢了。

我会附上记录和日志位置。只有 A2 就只报现状，连接失败就说明没查成。若用户另行要求执行，提交超时先查原请求，状态未知时不重放。

## 我让定时任务接着做什么

我把六类任务按项目时区写进 `.agents/jobs.json`。当晚，我想验证一条经验。**查历史失败，先锁定那次尝试。**

[![每十分钟巡检。九点对照代码，九点半核查数据，傍晚提取会话错例，晚上等前置完成后比较新旧规则，每周检查趋势和缺口。](/assets/img/project-agent/daily.svg?v=3)](/assets/img/project-agent/daily.svg?v=3)

我合并两个入口的增量会话，按项目和线程去重，跳过自动任务和子任务。候选经验保存后才更新游标。个案留在任务里，反复验证的判断才进规范或 Skill。

[![新的诊断规则找到了正确的历史输入，却把能否重试当成了执行请求。两版各过两题，我保留旧版。](/assets/img/project-agent/regression.svg?v=3)](/assets/img/project-agent/regression.svg?v=3)

这张模拟成绩单里，两版各答对两题，新版却把咨询当成执行。我会保留旧版，把第三题收入回归集，修好后换另一批原话复测。

<details class="rebuild" markdown="1">
<summary>展开离线验收命令和定时任务中断测试</summary>

在使用这套模板生成的项目根目录运行。

```sh
python3 -B .agents/agent.py check
python3 -B .agents/agent.py replay
python3 -B .agents/host.py doctor
python3 -B .agents/jobs.py templates
```

常规巡检用脚本执行，周报单列取数缺口。当天的代码、数据和会话检查缺一项，晚上的评估就暂停。我用模拟时钟检验到期与依赖，用本地账本按项目、任务、计划窗口和输入版本去重。两个进程争领同一批工作，只有一个成功。扫描后中断，未确认的记录下一次还能读到。真实任务还要核对时区、数据到齐时间、缺失窗口、负责人、告警去向、停用和回退办法。

</details>

## 我用导入项目验收这套方法
{: #migration-check}

复核 `bootstrap-project-agent` 时，我拿空底稿做了测试。**六张空图、零个工具，也能通过结构检查。** 于是我换成一个临时导入项目，保留原规则和未提交的 CSV，从头接了一遍。

[![导入项目的离线演练。批次 17 第一次 CSV 只有 name 列，第二次有 id 和 name。按尝试读原文件证实第一次缺 id。](/assets/img/project-agent/import-rehearsal.svg)](/assets/img/project-agent/import-rehearsal.svg)

我依据源文件填完六图，写了诊断卡和工具契约。轻量版和 Trellis 原生版都跑通了。两种入口得到相同计划，模拟网关返回两次记录，我再打开原 CSV 核对。

我在便携版里补了两项验收。`check --rebuild` 列出空图和缺失的工具契约。`eval --actions` 核对逐题填报的动作范围和回读标记，缺少观察依据也会提示。**两项都不能代替真实联调。**

| 直接复用 | 项目定制 | 真实联调 |
|---|---|---|
| 初始化脚本、图和卡片模板 | 业务术语、证据与专属 Skill | Trellis 版本、Hook 信任 |
| 路由检查、工具适配器 | 数据来源、反例、回读规则 | 模型选路、MCP 凭据与权限 |
| 会话游标、调度账本 | 群映射、时区、巡检指标 | 飞书收发、定时唤醒和告警 |

第一天，我只跑通一件事。第一周，再用真实问法补地图和反例。等我在新会话里问“第 17 批第一次为什么失败”，它知道去找第一份 CSV，我才考虑把重复工作交给定时任务。
