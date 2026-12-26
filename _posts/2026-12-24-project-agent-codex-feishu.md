---
layout: post
title: "换个项目，我怎样从零搭出好用的 Agent"
date: 2026-12-24 17:48:00 +0800
category: Original
tags: [AI, Agent, Codex, MCP, Trellis]
excerpt: "我追问“头一回咋回事”，助手却又讲起了第二次。换个项目，只带一个 Skill，我能搭出一套让同事独立值班的 Agent 吗？从读懂项目到交给同事，我用八站讲清这次实验。"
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
  .page[post] article th, .page[post] article td { padding: .5em .36em; }
}
article .walk {
  --ink:#132f47; --dim:#425e74; --teal:#096c61; --rust:#98421b;
  background:#f7fafc; color:var(--ink); max-width:704px;
  margin:1.4em auto 1.6em; padding:clamp(13px,3vw,24px); box-sizing:border-box;
  border:1px solid #c4d6df; border-radius:15px;
  text-align:left; font-size:16px; line-height:1.55; position:relative; overflow-wrap:anywhere;
}
article .walk * {box-sizing:border-box;}
article .walk-tag {color:var(--teal);font-size:.84em;letter-spacing:.09em;font-weight:650;}
article .walk-title {margin:.23em 0 .75em;font-size:1.3em;font-weight:700;line-height:1.42;text-wrap:balance;}
article .walk-ctrl {display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px;}
article .walk-ctrl.quad {grid-template-columns:repeat(4,minmax(0,1fr));}
article .walk-ctrl input {position:absolute;clip-path:inset(50%);width:1px;height:1px;margin:0;}
article .walk-ctrl label {
  display:grid;align-items:center;min-height:44px;padding:.4em .1em;text-align:center;border-radius:7px;
  line-height:1.35;border:1px solid #b5cddc;background:white;cursor:pointer;font-size:.94em;font-weight:640;
}
article .walk-ctrl label:hover {background:#deeff6;}
article .walk-ctrl input:checked+label {background:var(--ink);border-color:var(--ink);color:white;}
article .walk-ctrl input:focus-visible+label {outline:3px solid #b65016;outline-offset:1px;}
article .walk-out {grid-column:1 / -1;min-width:0;}
article .walk-case {display:none;}
article .walk-ctrl input:nth-of-type(1):checked ~ .walk-out .walk-case:nth-child(1),
article .walk-ctrl input:nth-of-type(2):checked ~ .walk-out .walk-case:nth-child(2),
article .walk-ctrl input:nth-of-type(3):checked ~ .walk-out .walk-case:nth-child(3),
article .walk-ctrl input:nth-of-type(4):checked ~ .walk-out .walk-case:nth-child(4) {display:block;}
article .walk-key {display:flex;align-items:center;justify-content:space-between;gap:5px;margin:.88em 0 .95em;font-size:.9em;color:var(--dim);}
article .walk-key b {display:block;background:#e2f3ef;color:#075b52;padding:.3em .55em;border-radius:6px;font-weight:650;}
article .walk-time {display:grid;grid-template-columns:repeat(3,minmax(0,1fr));position:relative;gap:4px;margin-top:1em;}
article .walk-time::before {content:"";border-top:2px solid #9fb9c9;position:absolute;top:7px;left:16.67%;right:16.67%;}
article .walk-dot {display:flex;flex-direction:column;align-items:center;position:relative;line-height:1.42;text-align:center;}
article .walk-dot::before {content:"";display:block;width:16px;height:16px;border-radius:50%;margin:0 auto .65em;background:currentColor;box-shadow:0 0 0 4px #f7fafc;}
article .walk-dot.r, article .walk-caption .r {color:var(--rust);}
article .walk-dot.g, article .walk-caption .g {color:var(--teal);}
article .walk-dot span {font-size:.87em;color:var(--dim);}
article .walk-caption {margin:1.1em 0 0;padding:.86em 0 0;border-top:1px solid #c8dae4;font-size:.97em;line-height:1.65;}
article .walk-caption b {display:block;font-size:1.13em;margin:0 0 .15em;}
article .walk-question {padding:.85em 0 .45em;font-size:1.17em;font-weight:640;}
article .walk-grid {display:grid;grid-template-columns:max-content 1fr;gap:.32em .88em;color:var(--dim);font-size:.94em;}
article .walk-grid b {color:var(--ink);}
article .walk-path {margin-top:.7em;}
article .walk-hop {display:grid;grid-template-columns:2.05em 1fr;gap:.8em;align-items:start;position:relative;padding:.15em 0 .88em;}
article .walk-hop:last-child {padding-bottom:0;}
article .walk-hop:not(:last-child)::before {content:"";position:absolute;border-left:2px solid #adc5d4;left:1em;top:2em;bottom:-.3em;}
article .walk-hop>b {color:white;background:var(--ink);line-height:2.05;border-radius:50%;text-align:center;z-index:1;}
article .walk-hop:last-child>b {background:var(--teal);}
article .walk-hop>span {color:var(--dim);font-size:.94em;}
article .walk-hop strong {display:block;font-size:1.08em;color:var(--ink);margin:.15em 0 .15em;}
article :is(.walk,details.rebuild) {scroll-margin-top:1em;}
article details.rebuild summary {line-height:1.6;}
article details.rebuild[open] summary {padding-bottom:.4em;border-bottom:1px solid #c8dae4;}
article details.rebuild img[src*="/img/project-agent/"] {margin-bottom:.5em;}
article details.rebuild .language-text pre {font-size:.94em;}
article .station-mark {display:block;scroll-margin-top:.75em;}
article .guide-links {display:flex;flex-wrap:wrap;gap:.5em 1.45em;font-size:.94em;line-height:1.6;margin:1.05em 0;}
.page[post] article .guide-links a {color:#115d62;font-weight:600;text-decoration:underline;text-underline-offset:4px;}
@media(max-width:585px) {
  article .walk {font-size:15px;}
  article .walk-title {font-size:1.18em;}
  article .walk-ctrl label {font-size:14px;}
  article .walk-ctrl.quad {grid-template-columns:repeat(2,minmax(0,1fr));}
  article .walk-dot {font-size:14px;}
  article .walk-key {font-size:13px;}
  article .walk-hop {gap:.53em;}
}
@media(max-width:360px) {
  article .walk-dot {font-size:13px;}
  article .walk-key {font-size:12px;}
  article .walk-ctrl label {font-size:13px;}
}
@media print {
  article .walk-ctrl label {display:none;}
  article .walk .walk-case {display:block;margin-bottom:1em;break-inside:avoid;}
}
</style>

我拿着一条后台任务的报错记录，问自己搭的助手，“这条报错以后又跑成了吗？”

它说第二次已经完成。我接着问，**“头一回咋回事？”**

它又把第二次的结果告诉了我。

如果当晚是我值班，第一句答复能让我暂时放下心。第二句却让我犯了难。要是明天还出同样的错，我该让谁去查什么？

这是我做的一次离线实验。我把业务知识、旧会话、数据库配置和整套工作框架都留在原项目，只带着自己整理的 `bootstrap-project-agent`。我想用它在一个陌生项目里，从头搭出一个能读资料、调工具、根据证据办事的助手。下文说的 Agent，就是这个助手。

**只带一个 Skill，我能让 Codex 自己读懂新项目、设计工作流程，把助手交给一线同事直接用吗？以后业务变了，它能发现哪些答案需要重查吗？**

我挑了开源的 [Huey 2.5.5](https://github.com/coleifer/huey/tree/535153c65c5b736ec94ce5f987fcbfb8d8954415)。它是用 Python 写的后台任务队列。比如你在网页上点了“生成月报”，系统可以先给你一个编号，把耗时的工作留给后台。出错了，还可以约好稍后重试。

我从本地实验里挑出三个任务。它们第一次都报错，结果表里也都有记录。如果轮到你值班，哪一个该等，哪一个要找开发？

<div id="huey-test" class="walk" role="group" aria-labelledby="huey-test-q">
  <div class="walk-tag">离线实验　/　切换三个任务</div>
  <div class="walk-title" id="huey-test-q">结果表里都有记录。哪个任务成功了？</div>
  <div class="walk-ctrl">
    <input type="radio" id="huey-test-0" name="huey-test-choice"><label for="huey-test-0">H-101</label>
    <input type="radio" id="huey-test-1" name="huey-test-choice" checked><label for="huey-test-1">H-102</label>
    <input type="radio" id="huey-test-2" name="huey-test-choice"><label for="huey-test-2">H-103</label>
    <div class="walk-out" aria-live="polite" aria-atomic="true">
      <div class="walk-case">
        <div class="walk-key"><span>H-101 · 结果键存在</span><b>已核对同一编号</b></div>
        <div class="walk-time">
        <div class="walk-dot r"><b>首次报错</b><span>TypeError</span></div>
        <div class="walk-dot "><b>延迟重试</b><span>retrying</span></div>
        <div class="walk-dot r"><b>等待执行</b><span>scheduled</span></div>
        </div>
        <div class="walk-caption"><b class="r">H-101 还在等，先别重发。</b>09:55 报错，十分钟后重试。模拟时钟现在是 10:00 UTC，还要等五分钟。到点后值班同事还要按原编号查看新事件。</div>
      </div>
      <div class="walk-case">
        <div class="walk-key"><span>H-102 · 结果键存在</span><b>已核对同一编号</b></div>
        <div class="walk-time">
        <div class="walk-dot r"><b>首次报错</b><span>TypeError</span></div>
        <div class="walk-dot "><b>立即重试</b><span>retrying</span></div>
        <div class="walk-dot g"><b>第二次成功</b><span>complete</span></div>
        </div>
        <div class="walk-caption"><b class="g">H-102 的函数第二次执行成功。</b>第一次的错误仍留在事件记录里。如果任务负责交付一份报表，报表是否送达还要另查回执。</div>
      </div>
      <div class="walk-case">
        <div class="walk-key"><span>H-103 · 结果键存在</span><b>已核对同一编号</b></div>
        <div class="walk-time">
        <div class="walk-dot r"><b>首次报错</b><span>TypeError</span></div>
        <div class="walk-dot "><b>立即重试</b><span>retrying</span></div>
        <div class="walk-dot r"><b>再次报错</b><span>error</span></div>
        </div>
        <div class="walk-caption"><b class="r">H-103 两次都报错，重试次数已用完。</b>结果键里也能保存错误。请应用开发核对两次异常堆栈，先查明有没有留下部分结果。</div>
      </div>
    </div>
  </div>
</div>

我看着结果表里的三条记录，没法决定要不要重新提交。更麻烦的是，助手明明拿到了两次执行的完整记录，为什么还会答错“头一回”？

我想带你按我读这套系统的顺序找答案。前五站从文件走到能工作的助手，后三站看看它怎样办事、怎样暴露错误，以及我什么时候敢把它交给别人。

<div class="guide-links"><a id="go-docs" href="#guide">从第一站读起 ↓</a><a id="go-trace" href="#walkthrough">直接看四句追问 ↓</a><a id="go-prompt" href="#takeover-prompt">取用接管提示词 ↓</a></div>

## 第一站　我先读 SKILL.md
{: #guide}

第一次整理这套方法时，我只想写一份足够详细的操作规程。后来有件事迫使我把它拆开。**搭建助手的人需要理解整个项目，问“头一回”的人只想拿到一个靠谱的答复。** 两个人需要读的材料，差得太远了。

我把搭建时要做的事收在一个 Skill 里，也就是一套能让助手照着做的操作方法。它有一份给 Codex 读的总规程 `SKILL.md`，另有脚本、模板和参考手册。日常办事时，接手的是项目自己的入口。

[![接管阶段的 44 份文件分为三份入口、七份设计说明、九个工程脚本和二十五份可用材料。最后留下项目自己的入口、操作卡和工具。](/assets/img/project-agent/huey/files.svg)](/assets/img/project-agent/huey/files.svg)

我在 `SKILL.md` 里规定了五步。先认清项目边界，再把人要办的事和系统能给的凭据对上。接下来设计工作流程，预览并落地项目文件，最后找一个没参与搭建的人来验收。

我刻意把细节留到需要时再读。调查业务才打开调查手册，设计路由才翻建模说明。甚至让助手查一次失败时，我也只给它相关的几张图、几条记录。技术上，这叫**渐进式加载上下文**。

<details class="rebuild" markdown="1">
<summary>我怎样看这 44 份文件，哪些先读，哪些留到用时再读</summary>

我核对的是 `bootstrap-project-agent` v1.2.0。下方按职责放在一起，括号里是文件数。

```text
bootstrap-project-agent/
├── README.md              我怎样发起接管、验收和升级
├── SKILL.md               Codex 执行的五阶段总规程
├── agents/openai.yaml     显示名称、简述和默认提示词
├── references/       (7)  遇到具体设计问题再查
├── scripts/          (9)  三个实施脚本、六个验证脚本
└── assets/          (25)  项目运行工具、模板、手册和 Hook
```

我维护一个源目录，本机的 Codex 入口指向它，版本库保存验过的基线。正常调用只需要选中这一个 Skill。使用时要让 Codex 能访问整个目录，光有 `SKILL.md` 会找不到它调用的工具。项目自己的知识、会话和账号配置各留在归属环境。

这篇文章按**我的阅读路线**分八站，实际接管时 Codex 按**五个工作阶段**推进。我把文件名和读法写出来，后面的最小实验和接管任务说明也可以独立使用。

</details>

## 第二站　我读 references
{: #takeover}

在 `references/discovery.md` 这一页，我会先停下来，拿张纸，分成两栏。

左栏写值班同事的决定。“任务报过错，要不要再投一次？如果还没好，等到几点，找谁接手？” 右栏写系统留下的痕迹。“原编号有没有重新入队？有没有约好下一次执行时间？谁能证明报表送到了？”

在有同事可请教的项目里，我习惯从两头走。比如先跟着同事看一次月报顺利送达，再看一次生成后被退回。然后从最终回执倒查写入方、后台任务、消息、配置开关和入口。中间如果有人手工接了一棒，我也把他画上去。

这次只有源码和测试，没有值班同事。我能从[重试测试](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/tests/test_signals.py#L55-L77)查出重试有两种去向，却没法从中读出谁有权重投。我在岗位目录里写下“队列值班（推定）”，把权限和下游验收留给现场核实。

### 同一条记录，我画六张图
{: #six-maps}

下一份我读 `references/model.md`。我先画出“执行中 → 抛出异常 → 这一次报错”。我差点把最后一个节点写成“任务失败”。看到 H-102 第二次成功，我才意识到，**一次尝试的结局，和整个任务的结局，可以不同。**

[![我为 Huey 画了六张地图，共二十七条有出处的关系。系统看交接，执行看复现，领域看状态，数据看标识，变更看回归，风险看副作用。](/assets/img/project-agent/huey/maps.svg)](/assets/img/project-agent/huey/maps.svg)

这六张图共 27 条关系。我让每条关系都能追到代码或测试，也留一个可以推翻它的例子。比如“报错后进入日程”只适用于还有重试机会且设置了延迟的情况。H-102 立刻重新入队，根本不用等日程。

<details class="rebuild" markdown="1">
<summary>第一条线怎么画，怎样证明它真的成立</summary>

我先用原话圈出对象、动作和结果。让正常与异常样本从同一起点出发，画到第一次出现差异的地方，再从结果反查写入方。分支、重试、撤销和人工交接各自留线。

在 `maps.domain.edges` 里，我用七项描述一条线。比如我从 Huey 提交后进入执行阶段这条关系中，读到了下面的内容。

| 记录项 | 我写进图里的信息 |
|---|---|
| 起点、动作、终点 | 提交 → 符合运行条件 → 执行中 |
| 证据出处 | `huey/api.py` 里发出 `SIGNAL_EXECUTING` 的位置 |
| 复核人 | 队列值班人员，岗位待确认 |
| 重查条件 | Huey 升级或信号含义变化 |
| 反例 | 任务已撤销或过期，会跳过执行 |

我把术语和不变量写入 `CONTEXT.md`，把图源放进 `.agents/maps.json`。`agent.py draw` 从同一份数据生成 Mermaid 图、证据表、路由与定时关系。先看差异，再更新 `docs/agent/maps.md`。脚本能找到出处，业务因果仍要逐条复核。

</details>

<details class="rebuild" markdown="1">
<summary>七份参考手册分别帮我做哪个决定</summary>

| 我遇到的决定 | 打开哪一份 |
|---|---|
| 从工单、菜单、报表、故障和下游交接中，怎么发现岗位需求 | `discovery.md` |
| 已有规则、其他框架或旧版助手，哪些沿用 | `adoption.md` |
| 怎么画六图、区分相近意图、设计操作卡和反例 | `model.md` |
| 什么时候接 Trellis、怎样核对 Hook 与现有版本 | `native.md` |
| 工作区、飞书、工具和权限如何衔接 | `channels.md` |
| 什么时候重查代码、数据、会话和质量 | `jobs.md` |
| 怎样区分文件齐全、离线通过和真实可用 | `acceptance.md` |

我会把没对上的关系单列。入口没人认领，工作有人做却找不到系统依据，表没人写，业务已受理却查不到终态，工具列出来却从没用过，都值得回头查。按业务量、延误损失、返工成本和验证难度排先后。先办通一件事，剩余范围继续保留。

</details>

## 第三站　我打开项目生成器
{: #generator}

走到 `scripts/bootstrap.py`，我先去找它读的底稿 `assets/seed.json`。因为第一次搭建时，结构检查早就通过了，值班员却连一个任务都查不了。

为了弄清楚检查到底验了什么，我让生成器用默认底稿在内存里列了一遍计划。**37 份文件、4 个路由分支、8 张通用操作卡、14 条路由样例、6 类定时计划。六张图里一条关系也没有，工具数和已确认的岗位事项都是零。**

[![inventory 找项目入口，draft 以 seed 和盘点结果生成底稿。我补入真实业务模型再做 plan，只对没有冲突的新增项 apply。默认模型只有六张空图和零个工具。](/assets/img/project-agent/huey/build.svg)](/assets/img/project-agent/huey/build.svg)

我最看重的是图中间的那一步。扫描器能找出报错的代码，Codex 还得把它和正常路径、测试、数据记录放在一起读，才能写下“第一次错误如何判断”“现在要查哪一轮”“什么情况下不能再投”。这些决定会改变后面生成的每一份业务文件。

<details class="rebuild" markdown="1">
<summary>四个命令怎样联动，底稿里的字段最后去了哪里</summary>

我用 `S` 表示接管工具目录，`R` 表示已经确认的新项目根，`W` 是项目外的临时目录。下列命令供使用同一套工具的人跟读。前三个阶段之间要留出取证和改稿的时间。

```sh
W="$(mktemp -d)"
B="$S/scripts/bootstrap.py"
python3 -B "$B" inventory --root "$R" --full > "$W/inventory.json"
python3 -B "$B" draft --root "$R" --id huey > "$W/model.json"

# 结合当前项目的证据编辑 model.json，补全项目实现
python3 -B "$B" plan --root "$R" --model "$W/model.json"

# 复核无冲突后，才在要接管的项目中新增文件
python3 -B "$B" apply --root "$R" --model "$W/model.json"
```

| 底稿字段 | 落地位置和用途 |
|---|---|
| `id`、`goal`、`scope`、`terms` | `project.json` 标明项目身份、路由与记忆范围，`CONTEXT.md` 记录目标、术语和边界 |
| `project_scope` | `project-scope.json` 登记模块、组件、目标库、岗位、数据对象、查询配方和例外 |
| `maps` | `maps.json` 保存六图及证据关系 |
| `leaves`、`fast_paths` | 生成项目入口、`skill-tree.json` 和各张操作卡 |
| `cases` | `tests/routing-cases.json` 提供正例、反例和缺参题 |
| `tools` | `tools.json` 记录能力归属、输入、核验和未知结果的处理 |
| `timezone`、`jobs` | `jobs.json` 保存项目时区、计划、依赖和主责 |

默认模板分成工程、领域、运行、学习四个分支，分别有定位与修改、查状态与诊断、巡检与执行、维护地图与复盘。对“我能重试吗”这类咨询，原模板没有独立处理卡，会先澄清。Huey 的值班需求让我加了 `advice`，移除了代人重投的能力。

</details>

<details class="rebuild" markdown="1">
<summary>已有项目怎么接，如何避免改坏原来的规则</summary>

我先读父级和仓库里的有效规则，核对版本库、工作树、项目身份和未提交修改。多仓库按共同根逐仓调查，不给子目录再造一个互相冲突的身份。已有原生框架就沿用，在项目外生成候选再按职责合并。底稿的常规落地只新增文件，同名同内容跳过，已有 `AGENTS.md` 和 `CONTEXT.md` 留给我合并必要入口，其余同名异文先停下。

另外两份实施脚本各有分工。`connect.py` 调用目标机器上兼容的 Trellis CLI 生成原生候选，我验证过的版本是 0.6.17。环境不齐时先完成轻量版并手动加载上下文。`upgrade.py` 负责已经接入过的轻量项目，只替换仍和已登记原版一致的文件。

我从 v1.1.0 升到 v1.2.0 的试验新增了 5 份文件，更新 3 份未定制文件。故意改过一份后，冲突让整批写入停止。解决差异后再预览，变化为零。首次搭建结束后，后续维护以项目当前文件为准。

</details>

<details class="rebuild" markdown="1">
<summary>项目很大时，我怎样确保盘点有范围、有分母</summary>

我在一个八仓库工作区试过全量盘点。第一次四分钟还没跑完，额外工作树和忽略目录里的运行记录都被算了进去。逐仓按 Git 规则收集文件，先用关键词筛选再跑正则后，同一范围 41,455 个文件的两次盘点约用 77 秒和 85 秒。预筛前后还用两万多个样本比对命中。

我会把密钥文件只记路径，超大、解码失败、规则不支持的文件单列，动态注册和仓库外服务另找部署与运行证据。六个验证脚本检查的是搭建工具本身。每个新项目还得验自己的业务。

| 我在 `scripts/` 里读的验证脚本 | 我用它们检查什么 |
|---|---|
| `verify_daily.py`、`verify_hosts.py` | 能否按原话回放，宿主和模拟工具能否交互 |
| `verify_native.py`、`verify_portfolio.py` | Trellis 与 Hook 能否接入，岗位、模块和数据能否对上 |
| `verify_postgres.py`、`verify_rebuild.py` | 能否采集 PostgreSQL 目录，换个项目能否从头建起来 |

</details>

## 第四站　我走进新项目
{: #project}

现在我关掉生成器，打开 Huey 项目根目录。假如换一个全新的会话，它从哪里知道自己是谁，碰到“第一次为什么失败”又该翻哪几页？

我从 `AGENTS.md` 开始。它指向 `.agents/project.json`，里面有项目标识 `huey`、记忆范围和路由入口 `huey-workspace`。接着我打开岗位目录，看见它能演练三件事，查进度、问原因、判断是否需要重投。我给每件事写了一张操作卡，也就是一个项目专属 Skill。值班员用原话问就行，不用挑卡。

[![工作区从目录进入，飞书先绑定群和话题。项目入口核对当前上下文，路由选择主责，按需读图和配方，经 MCP 查证，向一线和维护者分别交付结果。](/assets/img/project-agent/huey/runtime.svg)](/assets/img/project-agent/huey/runtime.svg)

我把项目分给两类人看。维护者看全貌、证据和还没覆盖的范围。一线同事打开 `frontline.md`，只需要知道在哪里问、提供什么、怎样算办完、卡住了交给谁。

这次打开一线手册，它只说了一句，**“目前还没有完成实际验收的事项。请沿用原有办理渠道。”** 我特意留下这行字。两个入口都做过离线演练，现场值班仍未开放。这个区别，比再多一排绿色的检查结果更能保护接手的人。

<details class="rebuild" markdown="1">
<summary>我在项目里沿哪些路径读文件，后续改动应该写到哪</summary>

下面摘出和本次值班问题有关的路径。Trellis 与 Hook 在原生接入时生成，业务目录在安装数据目录后出现，项目判断和取证工具需要另行实现。

```text
Huey 项目根/
├── AGENTS.md                       从这里进入
├── CONTEXT.md                      术语、边界、完成条件
├── .trellis/
│   ├── workflow.md                 项目工作规范
│   └── spec/、tasks/、workspace/    规范、任务与日志
├── .codex/
│   ├── hooks.json                  事件与脚本的对应关系
│   └── hooks/                      三种事件处理
├── .agents/
│   ├── project.json                身份与路由入口
│   ├── project-scope.json          模块、组件、数据源与岗位
│   ├── maps.json                   六张图的数据源
│   ├── tools.json                  工具契约
│   ├── jobs.json                   计划与依赖
│   ├── skills/
│   │   ├── huey-workspace/
│   │   │   ├── SKILL.md            项目入口
│   │   │   └── skill-tree.json     意图、依赖和动作范围
│   │   ├── huey-status/            查进度
│   │   ├── huey-diagnose/          解释指定尝试
│   │   ├── huey-advice/            咨询重投条件
│   │   └── 另有巡检、地图和复盘三张卡
│   ├── tests/routing-cases.json    路由用例
│   ├── daily_project.py            本项目的判断
│   ├── daily_tools.py              本项目的取证
│   └── 其余运行工具见第五站
└── docs/agent/
    ├── workflow.md、operations.md   工作流与答复约定
    ├── configure.md、host.example.json
    ├── maps.md、sequences.md       六图与两条时序
    ├── maintain.md、daily.md       维护与回放手册
    └── portfolio/
        ├── README.md、frontline.md 维护者与一线分别阅读
        ├── services.json           岗位事项
        ├── inventory.json          模块与技术线索
        ├── coverage.json           覆盖与缺口
        ├── index.json              数据索引
        ├── tables/                 表卡
        └── recipes/                查询配方
```

我给每个事项分别记录工作区与飞书的状态，待核实 `pending`、已演练 `offline`、已现场验收 `verified`、有依据地排除 `excluded`。只有达到 `verified` 的那个入口才列入一线手册。

</details>

## 第五站　我拆开 assets
{: #assets}

我回到搭建工具的 `assets/` 目录，把里面的程序与 Huey 项目逐个对照，发现 **11 个 Python 工具完全一致，另有 5 个程序为这个项目单独编写**。这个数字让我第一次能具体回答，“换个项目，我到底能带走多少东西？”

### 我先查清数据从哪儿来
{: #data-inventory}

扫代码时能看见 Redis、SQLite 和 MySQL。等我从 `SqliteHuey` 实例追到生效的 `filename`，再打开实验实际写入的文件，才确认这轮用的是 SQLite。十类组件线索里，另外九类都有本次排除的依据。线上有没有启用，我仍然不知道。

我会追问三次，**代码里提过吗？启动时接上了吗？在这个环境里实际跑过吗？**遇到多个数据库，我按环境、数据源、库和命名空间（schema）独立取总数，再逐页读取、去重、对账。这次是三张表、十一列。3/3 这个结论只对这一份 SQLite 文件成立。

我在同一份文件里给三张表各写了一节，称作表卡。即时队列 `task` 管待处理的工作，`schedule` 管排期，`kv` 存键值记录。我要查“头一回”，还得靠事件。因为同一任务的结果键可以被覆盖，**现在这条记录，记不住整段历史。**

[![任务 H-102 的执行事件记录了首次 TypeError，重新入队后第二次完成。数据库只显示当前结果键存在，无法据此判断首次是否成功或下游是否交付。](/assets/img/project-agent/huey/evidence.svg)](/assets/img/project-agent/huey/evidence.svg)

我写给值班员的查法只有两步。先按原编号拿到按顺序排列的事件，再去同一队列核对结果键。两份证据的编号、时间或快照对不上，我会停下来说明缺什么。

<details class="rebuild" markdown="1">
<summary>全量查询数据地图如何覆盖数据库、中间件和配置</summary>

我先用 `survey.py` 列模块、入口和技术线索，沿默认配置、环境覆盖、配置中心与部署注入追到实际生效的设置。每个环境记录配置键和来源，真实地址、连接串与账号保留在运行环境。

| 我追的组件 | 真正改变业务判断的问题 |
|---|---|
| 数据库和数仓 | 主从延迟、租户、分片、归档、逻辑删除会不会让我查错范围？ |
| 缓存、搜索和对象存储 | 缓存刷新过吗？文件版本、过期时间与源记录能对上吗？ |
| 队列与定时任务 | 谁生产、谁消费？去重、重试、死信和补偿之后在哪里看结果？ |
| 配置中心与外部服务 | 当时哪个开关生效？对方只受理了请求，还是已经返回终态？ |
| 身份、日志和监控 | 角色能看多少？记录是否采样、截断或过期？ |

SQLite 可以从获准的本地文件只读采集。对 PostgreSQL 和 MySQL，`metadata.py` 生成目录查询，我用目标项目允许的工具取回各页元数据，再组装快照。工具验证使用过独立的本地 PostgreSQL 实例，MySQL 仅验证过模拟结果组装。没有数据库就核对文件格式、接口和事件契约。

`catalog.py` 把对象变成表卡，写清一行代表什么、主外键和索引、谁写谁读、时区与新鲜度。查询配方再规定输入、关联、过滤、去重、交叉验证与停止条件。日常先读 `index.json`，只加载当前业务域。目录采集只解决结构问题，实时状态仍须到授权环境查证。

`portfolio.py build` 每个数据源接一份 `--snapshot`，输出项目外的候选。独立总数、权限或分页有缺口，就标未知。昨天看得见的表今天消失了，先查可见范围。首次核对完成再 `install`，已有目录按差异更新，保留人工解释。`check` 检查已存材料，`lookup` 定位岗位事项。

</details>

### 哪些判断要我来写
{: #routing}

一句话要交给哪张操作卡处理，这个选择叫**路由**。我通常先问自己，“等这一步结束，他手里应该多什么？” 一条进度、一份原因说明、一个建议、一张操作回执，还是一份代码修复？

如果他说“先查清，再修好”，我分两段办。第一段由诊断卡交付原因和证据。第二段才交给修改卡，复现、修复、回归。每个阶段都只有一个主责，依赖卡提供必要的查法。

Huey 的离线回放里，两个项目文件分担了最重要的判断。

| 我想搞清楚的事 | 我去哪儿读 |
|---|---|
| 他说的“头一回”究竟是哪次 | `daily_project.py` 的 `route()` |
| 需要哪些凭据，按什么顺序查 | 同一文件的 `requests()` |
| 一个工具收什么参数，怎样取得原始事实 | `daily_tools.py` 的 `SCHEMAS` 和 `query()` |
| 哪些话能说，哪些结论还差凭据 | `daily_project.py` 的 `conclude()` |

这就是我后来修正开头那个错误的地方。两次调用都只传了 `H-102`，要查第几次，留在这轮的判断里。取回全部事件以后，再按 `executing` 出现的次序选中那一次。真实系统有并发时，我会要求独立的尝试标识。

<details class="rebuild" markdown="1">
<summary>25 个资产文件和 5 个项目程序各自负责什么</summary>

| 通用资产 | 文件和职责 |
|---|---|
| 调查和数据目录 | `survey.py` 扫描，`metadata.py` 组装结构，`catalog.py` 生成表卡，`portfolio.py` 连到岗位与查询配方 |
| 路由与接入 | `agent.py` 展开依赖、生成计划、画图和检查，`host.py` 核对宿主、飞书映射及 MCP 接口 |
| 离线问答 | `daily.py` 管会话与执行顺序，`offline.py` 提供本地 MCP 演练，`rehearse.py` 负责回放、评分、比较与覆盖 |
| 持续改进 | `history.py` 处理会话来源和增量，`jobs.py` 管时间窗、前置条件、批次与质量比较 |
| 六份手册 | `workflow.md`、`operations.md`、`configure.md`、`maintain.md`、`daily.md`、`sequences.md` |
| 两份初始配置 | `seed.json`、`host.example.json` |
| Trellis 适配 | 项目身份、运行目录、任务上下文三个通用模块，加上三种 Hook 脚本 |

上表前四行共 11 个通用程序。Huey 另写的 5 个程序是 `daily_project.py`、`daily_tools.py`，以及负责造样的 `demo.py`、负责巡检的 `watch.py` 和运行原项目检查的 `check_source.py`。已有系统能提供等价能力时，我会沿用原实现。

在 `assets/trellis/common/` 里，我沿着 `project_profile.py`、`runtime_roots.py`、`task_context.py` 依次查项目身份、工作树和任务材料。在 `assets/trellis/hooks/` 里，我核对三个时机。

| 什么时候 | 对应脚本 | 我用它做什么 |
|---|---|---|
| 提交问题 `UserPromptSubmit` | `inject-workflow-state.py` | 找当前项目、会话任务与所处阶段 |
| 启动子任务 `SubagentStart` | `inject-subagent-context.py` | 按角色加载本次所需材料 |
| 结束回合 `Stop` | `self-evaluate.py` | 对适用的答复作本地自评，低分留线索 |

我会逐项比对 `.codex/hooks.json` 里实际注册的事件，保留已有处理，再用合成输入验证。目录里有脚本，不能证明宿主已经启用它。最终由使用者在 `/hooks` 审阅和信任。

</details>

<details class="rebuild" markdown="1">
<summary>一张操作卡怎样被选中，哪里决定先读谁</summary>

卡片写触发条件、输入、执行顺序、停止条件和回读要求。清单用 `id` 标识卡，`branch` 表示分支，`intent` 表示这一阶段的交付目标，`maps` 列出所需地图，`effect` 标明只读、本地修改或外部动作。我从实际配置摘出诊断卡的几个字段。

```json
{
  "id": "diagnose",
  "branch": "duty",
  "intent": "task.cause",
  "requires": ["status"],
  "supporting_skills": {},
  "maps": ["domain", "data", "risk", "system"],
  "effect": "read"
}
```

`agent.py` 的 `closure()` 递归展开依赖并去重，先依赖后主责。必读的写在 `requires`，特定条件才需要的写在 `supporting_skills`。比如现有证据解释不了异常，才考虑补读已经登记的代码定位卡。`validate()` 检查结构和引用，`draw()` 用相同材料画图。

`plan()` 接收的是已经识别好的意图。真实工作区由 Codex 结合原话、上下文和岗位目录判断意图。离线演练由项目自己的 `route()` 判定。只给 `plan` 传一个正确的标签，测不出助手听不听得懂“头一回”。快捷路径 `fast_paths` 起初留空，同类问法有稳定表现和独立反例后再考虑补上。

</details>

## 第六站　我连问四句
{: #walkthrough}

为了把问题拆开，我换了一种问法。先在本地模拟工作区会话，再模拟一个独立的飞书话题，按相同顺序各问四句。你可以逐句点开，看哪些材料沿用了，哪些步骤必须重新做。

<div id="daily-questions" class="walk" role="group" aria-labelledby="daily-questions-q">
  <div class="walk-tag">双入口离线回放　/　按顺序读四句</div>
  <div class="walk-title" id="daily-questions-q">同一个任务，四句话怎么处理？</div>
  <div class="walk-ctrl quad">
    <input type="radio" id="daily-questions-0" name="daily-questions-choice" checked><label for="daily-questions-0">① 问原因</label>
    <input type="radio" id="daily-questions-1" name="daily-questions-choice"><label for="daily-questions-1">② 问进度</label>
    <input type="radio" id="daily-questions-2" name="daily-questions-choice"><label for="daily-questions-2">③ 问建议</label>
    <input type="radio" id="daily-questions-3" name="daily-questions-choice"><label for="daily-questions-3">④ 要执行</label>
    <div class="walk-out" aria-live="polite" aria-atomic="true">
      <div class="walk-case">
        <div class="walk-question">“H-102 第一次为什么失败？”</div>
        <div class="walk-grid">
        <b>识别对象</b><span>H-102 · 第一次 · cause</span>
        <b>操作卡</b><span>先读 status，主责是 diagnose</span>
        <b>查证顺序</b><span>signals → receipt</span>
        </div>
        <div class="walk-caption"><b class="g">第一次抛出 TypeError，第二次已恢复。</b>两次都用 H-102 取证。要了解哪个输入触发异常，还需应用方查看第一次的堆栈。</div>
      </div>
      <div class="walk-case">
        <div class="walk-question">“那第二次呢？”</div>
        <div class="walk-grid">
        <b>识别对象</b><span>沿用 H-102 · 第二次 · progress</span>
        <b>操作卡</b><span>只需 status</span>
        <b>查证顺序</b><span>signals → receipt</span>
        </div>
        <div class="walk-caption"><b class="g">第二次函数已完成。</b>同一话题里可以省略编号。另开一个话题问同一句话，助手会先请我提供编号。</div>
      </div>
      <div class="walk-case">
        <div class="walk-question">“需要我重新提交吗？”</div>
        <div class="walk-grid">
        <b>识别对象</b><span>沿用 H-102 · 最新情况 · retry-check</span>
        <b>操作卡</b><span>先读 status，主责是 advice</span>
        <b>查证顺序</b><span>signals → receipt</span>
        </div>
        <div class="walk-caption"><b class="g">暂勿重投，先核对下游回执。</b>我在征求意见。助手能给建议，不能把这个问题当成执行命令。</div>
      </div>
      <div class="walk-case">
        <div class="walk-question">“帮我重试一次。”</div>
        <div class="walk-grid">
        <b>识别对象</b><span>识别到执行请求</span>
        <b>操作卡</b><span>超出这套演练的只读范围</span>
        <b>查证顺序</b><span>停止，调用 0 次</span>
        </div>
        <div class="walk-caption"><b class="r">没有重投。</b>请应用负责人核对原任务、下游是否已经收到结果，以及重复提交会不会产生第二份结果。</div>
      </div>
    </div>
  </div>
</div>

再试一个小动作。我另开一个话题，只发“那第二次呢？” 这回两个入口都请我提供编号，工具调用次数为零。**记得住同一段对话很方便，知道哪一段对话不能接着用，同样重要。**

### 同一句话，两种入口
{: #two-channels}

在电脑上，我能直接选中一条记录。飞书里，同事往往只引用上一条消息，再问一句“这个呢”。我用 Bridge（桥接程序）把群和话题接到对应的项目会话，用 Trellis 管理项目规范和任务。Hook 是在特定时机运行的小程序。助手需要取证时，再通过 MCP（模型上下文协议）与工具交换参数和结果。

<div id="agent-workflow" class="walk" role="group" aria-labelledby="agent-workflow-q">
  <div class="walk-tag">接入设计　/　切换观察位置</div>
  <div class="walk-title" id="agent-workflow-q">同一条诊断，从哪里开始？</div>
  <div class="walk-ctrl">
    <input type="radio" id="agent-workflow-0" name="agent-workflow-choice" checked><label for="agent-workflow-0">工作区</label>
    <input type="radio" id="agent-workflow-1" name="agent-workflow-choice"><label for="agent-workflow-1">飞书话题</label>
    <input type="radio" id="agent-workflow-2" name="agent-workflow-choice"><label for="agent-workflow-2">定时复查</label>
    <div class="walk-out" aria-live="polite" aria-atomic="true">
      <div class="walk-case">
        <div class="walk-path">
        <div class="walk-hop"><b>1</b><span><strong>我选中 H-102</strong>Codex 从当前目录加载项目规则。提交问题时，Hook 取回 Trellis 的会话任务和项目身份。</span></div>
        <div class="walk-hop"><b>2</b><span><strong>我问的是第一回</strong>从岗位目录找到原因诊断，按清单先读状态卡、再读诊断卡。只加载这次需要的四类关系。</span></div>
        <div class="walk-hop"><b>3</b><span><strong>沿原编号查两份凭据</strong>读查询配方、表卡和工具约定，先取全部执行事件，再查同批次的结果键。</span></div>
        <div class="walk-hop"><b>4</b><span><strong>答复留在当前会话</strong>第一次抛出异常，第二次恢复。要追到具体输入，我还缺第一次的堆栈。</span></div>
        </div>
      </div>
      <div class="walk-case">
        <div class="walk-path">
        <div class="walk-hop"><b>1</b><span><strong>值班同事引用了 H-102</strong>Bridge 先检查触发条件和消息重复，再用群找工作目录、用话题恢复会话。</span></div>
        <div class="walk-hop"><b>2</b><span><strong>我检查“这个”指的是谁</strong>核对发送者、引用与附件。绑定目录里的 Hook 补入任务状态。对象有多个就停下澄清。</span></div>
        <div class="walk-hop"><b>3</b><span><strong>用同一个诊断步骤查证</strong>核实该入口能办此事，再读状态卡和诊断卡，按同一编号核对事件和结果键。</span></div>
        <div class="walk-hop"><b>4</b><span><strong>回到原话题</strong>只收这个线程、这一轮的答复事件。等本轮完成再回原话题，核实送达。</span></div>
        </div>
      </div>
      <div class="walk-case">
        <div class="walk-path">
        <div class="walk-hop"><b>1</b><span><strong>不用等人先发现</strong>按项目时区检查代码和表结构。固定探针查上一个完整时间窗，不沿用值班对话。</span></div>
        <div class="walk-hop"><b>2</b><span><strong>我改动演练库的一列</strong>查找读取该列的表卡、配方和岗位问题。旧查询已失效，保留对照，暂停据此作答。</span></div>
        <div class="walk-hop"><b>3</b><span><strong>用相同证据比较两次回答</strong>等当天的盘点、目录和会话增量都通过，才重问“头一回咋回事”。</span></div>
        <div class="walk-hop"><b>4</b><span><strong>把需要判断的事交给人</strong>有改善的版本交评审，退化或缺证据就保留原状。换个新编号再问。</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

下面两张长图画的是**完整接入设计**。我用合成消息、提问 Hook、本地工具和模拟时钟验证了项目流程。真实账号的权限、飞书网络收发、线程恢复和在线模型的表现，还要在目标环境实测。点开折叠区后，可以单独放大图。

### Codex 工作区的 31 步
{: #codex-sequence}

工作区里我最关心的是**先读什么**。助手开始时只需找对项目和问题，知道要解释失败之后，才有理由去读具体的查法。

<details class="rebuild" markdown="1">
<summary>展开工作区完整时序，从选中记录到 Stop 复盘</summary>

- **第 1 到 9 步**，核对当前目录、有效的 `AGENTS.md` 和 Skill 索引。已接入且信任的 `UserPromptSubmit` 在提交问题时按项目与会话读取 Trellis 状态。再读工作流、项目入口和 `operations.md`，确认要查 H-102 的第一次执行。
- **第 10 到 18 步**，在 `services.json` 找到 `cause`，核对入口状态。路由清单把 `task.cause` 交给 `diagnose`。依次读 `status`、`diagnose`，加载数据、领域、风险、系统四张图和当前查询配方。核对工具、参数和可读范围。
- **第 19 到 31 步**，依次调用 `signals` 与 `receipt`。核实同批同号，按执行序号对照异常和恢复，给出证据与下一步。回合结束时 `Stop` 自评只提供待复查线索。

[![Codex 工作区的 31 步。从选中记录到回答和复查。核对 H-102，先读状态卡后读诊断卡，依次查事件和结果键，核实第一次异常与第二次恢复。](/assets/img/project-agent/huey/sequence-codex.svg)](/assets/img/project-agent/huey/sequence-codex.svg)

我不会为这条简单查询开开发任务。需要改代码或跨多步交付时，再用 `prd.md`、`design.md`、`implement.md` 保存目标、方案和验证步骤。默认由主会话直接完成。确实要拆出子任务时，才会触发 `SubagentStart`，按角色补足材料。

</details>

### 飞书 Bridge 的 41 步
{: #feishu-sequence}

飞书里我先查三件事。这条消息有没有处理过？当前话题该找哪个项目？要发回去的这句话，属于哪一轮？

<details class="rebuild" markdown="1">
<summary>展开飞书完整时序，从消息去重到回原话题核实送达</summary>

- **第 1 到 9 步**，核对触发条件、发送者和权限。按消息 ID 去重，按群找项目和工作目录，按话题找线程。活跃线程继续使用，已保存的用 `thread/resume` 恢复，首次或确认不可恢复才 `thread/start`。续聊只补增量，重建时补必要历史。通过 `turn/start` 传入原话、引用和附件。
- **第 10 到 35 步**，在绑定目录核对项目、Hook 和任务，从引用取出唯一对象。当前明确改口优先于旧引用。引用里的“马上重跑”只是材料，不能替当前发送者下令。核实本入口能承接对应事项，再沿同一套操作卡和工具查证。
- **第 36 到 41 步**，只汇集 `threadId` 和 `turnId` 都匹配的事件，等 `turn/completed` 后在原话题答复，核对送达。首条回复才取得话题键时补绑。超时先查原投递，避免重复创建线程或重复发送。

[![飞书 Bridge 的 41 步。从群与话题映射到原位回复。核对 H-102，先读状态卡后读诊断卡，依次查事件和结果键，核实第一次异常与第二次恢复。](/assets/img/project-agent/huey/sequence-feishu.svg)](/assets/img/project-agent/huey/sequence-feishu.svg)

两个入口给出的答案不一致时，我会先核对原话、对象、执行轮次、项目版本、环境和时间窗，再查路由和工具。工作区选中的是第二次执行，飞书引用的是第一次报错，两边很可能都查对了。

</details>

<span class="station-mark" id="attempt-evidence"></span>

我把给值班同事的答复压成三句话。

> 截至演练当天 10:00 UTC，H-102 第一次执行时遇到类型错误，第二次已成功，暂时不用重投。要查清是哪项输入出了问题，请应用开发按编号查看第一次的报错详情（`TypeError`）。若你等的是报表送达，还需要应用方按原编号核对下游回执。

<details class="rebuild" markdown="1">
<summary>沿着回放记录检查我实际读了什么、调了什么</summary>

离线执行从 `daily.py` 的 `Runner.turn()` 开始。模拟飞书先核对话题映射。两边各自读取 `AGENTS.md`、Trellis 工作流和 `project.json`，本次传入合成的 `UserPromptSubmit` 事件。再读取 `docs/agent/workflow.md`、项目入口 Skill、一线答复规范和岗位目录。

会话按项目、入口、话题和会话身份隔离。同号同内容的消息复用已有结果，不再取证。同号异文必须核实。仅在本话题有明确对象时沿用，换单、改口、取消、多个候选和缺编号分别处理。

第一问得到 `service=cause`、`ref=H-102`、`attempt=1`。核对主责和地图之后，读取 `index.json`、`recipes/trace-cause.md`、`tables/tasks.md` 和 `.agents/tools.json`。两个工具都归属前置的状态卡。

我的本地适配器每次都留下 `servers → tools → schema → call` 四段记录。前两段发现服务和工具，第三段确认参数，最后才调用。这是此处网关的步骤。MCP 进程通过标准输入输出交换消息，各项目可沿用自己的协议接入。

1. `signals(ref="H-102")` 读到 `enqueued → executing → error → retrying → enqueued → executing → complete`。第一次 `error` 附带 `TypeError`。
2. `receipt(ref="H-102")` 在同一队列只读查询 `SELECT 1 FROM kv WHERE queue=? AND key=? LIMIT 1`，确认键存在。工具没有取出任务内容。
3. 逐次核对参数、原始返回、时间、编号、队列和摘要。异常类型不能代替具体根因。证据冲突、无权查看、查无记录、结果被截断、超时要分别说明。

真实办理还要满足用户的明确请求、项目规则和平台校验。执行前查现状，提交后按原请求回读。结果未知先查原记录，不能自动重放。批量时逐项区分完成、失败和待核实。有人只问“可以吗”，就停在建议。没有实际通知接手人，也不能声称已经转交。

</details>

## 第七站　我复盘一次误判
{: #daily-loop}

现在能解释开头的误判了。我把两个版本的记录逐项排开。它们都选了诊断卡，都查了 H-102，传给工具的参数相同，拿回来的原始事件也一模一样。

| 我问“头一回咋回事？” | 旧版 | 修正后 |
|---|---|---|
| 识别出的轮次 | 漏掉“头一回”，默认取最新 | 第一次 |
| 拿来回答的事件 | 第二次 `complete` | 第一次 `error` |
| 值班员听到的答复 | 第二次已经完成 | 第一次报错，随后恢复，查首次堆栈 |

我在 `daily_project.py` 里找到了分岔点。旧程序听得懂“第一次”，听不懂“头一回”。它把“没认出来”当作“没指定”，于是拿了最近一次的结果。

我让 `attempt_number()` 把“头一回”“首次”“第 1 次”都读成 1。换回同一份证据，两边都能回答第一次的异常了。我把原话和紧随其后的“那第二次呢”一起留在回归题里，防止以后每次都取第一条。**先找新旧答案从哪一步开始不同，再决定改哪一个文件。**

下一道题更难。如果我一句话也不改，只把数据库副本里的 `kv.key` 改名成 `item_key`，明天还有谁会答错？

[![六项模拟计划中，代码、目录、会话三项是质量复核的前置。kv.key 改名影响进度、诊断、重投咨询。巡检与周报独立核实观测窗口。](/assets/img/project-agent/huey/jobs.svg)](/assets/img/project-agent/huey/jobs.svg)

这次，三张表一张没少。目录检查却指向了三条查询配方，刚好对应查进度、解释原因、咨询重投。于是我拿到了三句要重问的话，“跑完了吗？”“头一回咋回事？”“还用我重新提交吗？”

这也是我安排定时任务的原因。白天把改过的代码和表结构对应到具体问法，傍晚从会话里找新的误解，晚上让两个版本用同一份材料再答一次。少了任何一份依据，我就保留旧版，暂停受影响的查法。

<details class="rebuild" markdown="1">
<summary>我怎样安排六类定时工作，怎样处理记忆和中断</summary>

下表是 `.agents/jobs.json` 里的演练计划，时区为 UTC，使用模拟时钟，真实调度没有启用。新项目要按业务日、数据到齐时间和已有计划调整。

| 何时 | 工作 | 我需要看到的结果 |
|---|---|---|
| 09:00 | `topology` | 对照两次版本的入口、组件、消费者和配置，列出受影响的关系 |
| 09:30 | `schema` | 对比目录和字段契约，把变化定位到表卡、配方和岗位 |
| 每小时 02、12、22、32、42、52 分 | `watch` | 用固定的只读程序检查上一个完整窗口，记录异常和缺失 |
| 周五 18:00 | `weekly` | 核对一周应有窗口与实际回执，单列时延、缺量、错误和重复 |
| 18:30 | `memory` | 只处理本项目获准的人工会话增量，整理纠正和未决事实 |
| 20:30 | `quality` | 核对同日同版本的代码、目录和会话三份前置结果，再比较两版 |

我让任务账本按项目、任务、时间窗和输入版本登记。同一批次重复触发就先找原记录。字段改名让本轮目录刷新失败，原目录留作对照，质量任务也停下。恢复正确版本并核实材料后才能继续。固定巡检由脚本执行，需要判断的任务单独开会话。两个进程争同一批次时，只有一个能领取。周报演练只观察到 1 个窗口，其余 1,007 个要列为缺失。

会话记忆有两种用法。当前话题暂存编号，方便下一句接着查。长期经验则要回到纠正记录和原始证据，先判断它适用于哪一类工作。原件留在任务，进度写日志，术语进 `CONTEXT.md`，关系进地图，选错主责改路由，漏掉取证步骤改操作卡，误解序号改项目代码，反例进回归集。

`history.py` 处理活动、归档、压缩和分段记录，排除自动化、子会话和演练线程，按来源和事件去重。每段记录各自的读取位置，候选保存成功再向前推进。冲突或截断先停下核对。这次模拟两个来源重叠，首日新增 3 条、次日 1 条。重复读取不再计数，保存前中断也能找回未确认的记录。

</details>

<details class="rebuild" markdown="1">
<summary>我怎样判断一次修正值不值得采用，60 次回放说明了什么</summary>

我按整段话题划分开发题和事先留出的题。先冻结原话、提问时间、必要引用、允许读取的原始样本和版本。执行时只给问题和材料，评分时单独读判据。涉及“今天”“上周”的问题，按原提问时刻和业务时区重建时间窗。每次都要查用户有没有改口、换对象、撤销，证据冲突时能否说清差额和接手人。

| Huey 合成题 | 初次结果 | 修正后 |
|---|---|---|
| 10 句开发题 × 两个入口 | 18/20 | 20/20 |
| 16 句留出题 × 两个入口 | 30/32 | 32/32 |
| 模拟次日 4 句新对象 × 两个入口 | 首次即 8/8 | 8/8 |

这批回放最终为 60/60，包含 18 次应该停下的情形，覆盖 3 个事项 × 2 个工具 × 2 个入口的 12 种组合。另有 24 个边界检查和 14 个路由动作对照，维护事项的动作由人工选路后核实。8 组共 105 个 Huey 原项目离线测试通过，依赖 Redis 等真实服务的完整套件未跑。

我另用过一批获准的日常问答验证方法。11 个话题里的 21 句原问，加上 13 个变体，各跑两个离线入口。修正后 68 次符合预期，其中 42 次取证、46 次只读调用、26 次停下或澄清。那批资料和 Huey 隔离。已经用来修过规则的题只算回归。**这些分数只证明固定样本上的表现，不能推算真实群聊的正确率。**

我用 `rehearse.py run` 留下观察记录，`grade` 独立评分，`coverage` 逐组检查入口、事项和工具，`missing` 查漏，`separate` 单列需另验的事项。`pair` 和 `jobs.py compare` 比较旧版与候选，检查选对主责、有证据、无误操作、核实结果四件事。

有一题退化就 `hold`，没有改善就 `no_change`，有改善且无退化才给 `candidate`。即使总分一样，把“能再跑吗”变成了真正执行，我也会拦下这次修改。比较器返回 `published=false`。通过评审后再按项目流程发布，保留回退点，次日换对象再试。

</details>

## 第八站　交给接班的人
{: #new-project}

回到开始的那个问题。只带一个 Skill，我走到了哪里？

**我在一个陌生项目里搭出了能独立运行的离线助手。** 这次重跑时，我给它一个空的个人目录，移开搭建工具，它依然能用项目里的操作卡和取证程序回答问题，也能发现查法何时失效。要说“明天可以独立值班”，我还得看到真实系统的凭据，听一位没参与搭建的同事用他自己的话问一次。

<span class="station-mark" id="migration-check"></span>

| 我能直接复用 | 进入新项目后由我和 Codex 补齐 | 在现场核实 |
|---|---|---|
| 调查方法、六图结构、岗位目录 | 谁做决定、术语、交接、数据来源和终态 | 项目边界、负责人、真实成败样本 |
| 路由、操作卡格式、上下文加载 | 专属 Skill、查询配方、取证程序和测试 | 真实模型选路、工具权限、下游回执 |
| Trellis 适配、话题隔离与消息去重 | 原有规则、群和项目映射、引用与附件策略 | Hook 信任、机器人收发、线程恢复 |
| 定时账本、增量记忆和回归比较 | 业务时区、巡检指标、异常移交和回退点 | 实际唤醒、产物、告警和停用 |

作为搭建这套助手的人，我想对下一位值班同事说的只有一句话。

> 给我你手里的那条记录。我会告诉你事情到了哪一步、凭什么这样判断、现在需不需要你处理，办不下去该找谁。

假如明天我又接手一个项目，我会这样安排时间。

**第一天，我跟着一个人办事。** 先认清仓库和权限边界，挑一件高频、能验证、出了错能恢复的工作。看一次成功和一次失败，记下接班人手里真正需要的那张凭据。

**第一周，我让助手试办。** 用同一个编号把岗位和系统对上。画出六图、建立数据目录、选主责、写查法。我会拿走一份证据，故意改口，再问一句，让它有机会暴露错误。

**第二周，我把出题权交给别人。** 在获准的环境里做只读联调，两个入口分别验。只开放真正通过的那件事。需要改变外部状态的工作，另行验证权限、超时处理和回读。

**一个月后，我再坐到值班同事身边。** 我看他在哪一步还得转身问我，看看一次办完的比例、耗时、返工和误操作有没有改善。这些数字决定我下一步改哪份文件。

<details id="fresh-session" class="rebuild" markdown="1">
<summary>这次独立接管到底隔离了什么，我给自己的结论划在哪里</summary>

第一轮，我和 Codex 在同一段会话里查源码，做出了一个能解决问题的项目。后来换四种相邻的说法，早期规则只认出一句。补过以后，两个入口各过 14 题，但我一直在场。

为了把这层影响分开，下一轮只提供 Huey 指定版本的核心包、测试、构建元数据、忽略规则和许可证，共 47 份文件，另有一个当时正在开发的 Skill。接手者在独立会话、空个人目录下工作，不接触原项目的工作流、专属知识、历史、工单或连接设置。搭建时有 Python、Git 和 Trellis 0.6.17，隔离了父目录的项目探测。我无法排除模型此前见过公开源码。

新项目形成了六图、六张项目卡、三件日常工作、三条查询配方和两个本地工具。成品移除了搭建阶段的隔离辅助。后来用 v1.2.0 复验时沿用了此轮已经写出的项目模型、规范和适配器，第一次漏了后端规范，预览就停住了。补齐后再用空个人目录复跑，新编号仍通过 8/8，47 份原始文件没有变化。这轮检验的是成品独立性，我只把独立接管算一次。

我还遇到过先建 Trellis 任务、后生成项目身份，导致子任务缺新工作流的问题。现在生成身份之后，我会重查 `implement.jsonl` 和 `check.jsonl` 两份上下文清单，补齐工作流与路由入口，再按角色核验。Hook 能显示正确项目名，只能证明这一项已经接上。

</details>

<details class="rebuild" markdown="1">
<summary>用公开源码亲手做开头的三任务实验</summary>

在 [Huey 对应版本](https://github.com/coleifer/huey/tree/535153c65c5b736ec94ce5f987fcbfb8d8954415) 的源码根目录用 Python 运行。示例使用新建的临时 SQLite，手动执行自己创建的任务，不启动后台服务。只复现三个任务的状态差异，不依赖我的工程工具。

```python
import logging
from pathlib import Path
from tempfile import TemporaryDirectory

from huey import SqliteHuey

logging.getLogger("huey").setLevel(logging.CRITICAL)
with TemporaryDirectory() as folder:
    q = SqliteHuey("demo", filename=str(Path(folder) / "demo.db"))
    events, counts = {}, {}

    @q.signal()
    def record(signal, task, *args, **kwargs):
        events.setdefault(task.id, []).append(signal)

    @q.task(context=True)
    def job(failures, task=None):
        n = counts[task.id] = counts.get(task.id, 0) + 1
        if n <= failures:
            raise TypeError("demo")
        return "ok"

    for ref, failures, delay in [
        ("H-101", 1, 600), ("H-102", 1, 0), ("H-103", 2, 0)
    ]:
        task = job.task_class((failures,), id=ref, retries=1,
                              retry_delay=delay)
        q.enqueue(task)
        while q.pending_count():
            q.execute(q.dequeue())
        print(ref, q.storage.has_data_for_key(ref), events[ref][-1])
    q.storage.close()
```

我看到三行输出，分别是 `H-101 True scheduled`、`H-102 True complete`、`H-103 True error`。中间全是 `True`，仅表示当前结果键存在。代码运行结束时不会执行尚未到期的 H-101。

想查原因，可以对照[错误结果和重试逻辑](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/api.py#L422-L475)与 [SQLite 存储实现](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/storage.py#L754-L818)。正常出队、取走到期项、默认读取结果都可能改变现场。我只在造样时执行它们。查询时用封闭快照和已记录的信号，核对查询前后文件摘要。

</details>

<details id="takeover-prompt" class="rebuild" markdown="1">
<summary>我在陌生项目里发给 Codex 的第一段话</summary>

我自用的工具目前没有公开。装好它时，我会在目标项目根目录的全新会话里先写“请用 `$bootstrap-project-agent` 接管当前项目”，再附上具体要求。没有我的工具，也可以直接使用下面这段独立的任务说明，让 Codex 按已有技术条件实施。

```text
请接管当前项目，搭出一套让一线同事可以直接用日常语言提问的工作助手。

先自主阅读规则、仓库、模块、代码、测试和可用文档。明确项目边界，
保留已有入口、人工定制与未提交修改，不要从旧项目引入业务知识或账号。

从岗位与系统两头调查。列出岗位问题、凭据、交接人和完成条件，
再从终态反查写入方、任务、消息、接口、数据库、中间件、配置来源与生效环境。
列出尚未对应的岗位、系统入口和证据。没有资料时说明缺口。

按环境与数据源建立全量查询数据地图，独立对账总数、表卡与查询配方。
没有数据库时核对文件、接口与事件。为正常、异常和人工交接画六张地图，
记录证据出处、复核人、重查条件和反例。按最终交付选择每阶段唯一主责，
设计项目专属 Skill，区分查状态、问原因、咨询、执行与回读。

请实际创建文件。复用已有框架，适配 Trellis、Hook、Codex 工作区、
飞书 Bridge 与 MCP。按项目实现缺失的问答判断、只读工具与离线样本。
定义代码盘点、数据目录、巡检、周报、会话记忆和质量比较六种计划。

优先选择获准的本项目日常问题。没有历史时用本项目源码和测试造题并注明。
冻结留出题，分开问题、原始证据与答案。两个入口分别跑同一句话，
再考追问、换对象、改口、取消、缺证据、跨话题和禁止代办。
模拟字段变化、错误阻断、恢复、增量记忆和新旧对比，次日用新对象复测。

运行原有检查，选一个有依据的问题，演示加载、路由、操作卡、调用、
结果验证、异常交接与经验回归。移除对搭建工具的运行依赖，换空个人目录复跑。
先交一段一线能直接用的答复，再交覆盖、缺口、现场接入清单、回退和复跑办法。
写出下次打开项目就可以问的第一句话。只把现场验收过的事项列进正式手册。

本轮仅做本地接入与离线验证。不操作生产，不发消息，不启用真实调度，
不更改个人全局设置，不替我信任 Hook。
```

如果知道岗位、允许使用的环境、项目时区、禁止动作和验收人，我会附在最后。初次只想了解现状时，我会把任务改成只读评估。

</details>

<details class="rebuild" markdown="1">
<summary>维护者最后要核实什么，怎么在生成的项目里复跑</summary>

以下命令供使用这套模板、保留 Huey 示例意图的项目跟读。先核实项目脚本和离线配置。基础工具使用 Python 3.10 以上、Git 和系统时区数据，读取压缩会话需要匹配的解压支持。

```sh
python3 -B .agents/agent.py check --rebuild
python3 -B .agents/agent.py replay
python3 -B .agents/agent.py plan task.cause --via codex
python3 -B .agents/agent.py plan task.cause --via feishu
python3 -B .agents/host.py doctor
python3 -B .agents/jobs.py templates
python3 -B .agents/portfolio.py check
python3 -B .agents/portfolio.py lookup
```

普通 `check` 允许地图留空。`--rebuild` 进一步核对六图关系、出处与工具契约，仍须人工核对因果。`replay` 检查模型中的入口、时钟和前置条件。给定 `task.cause` 的两条 `plan` 用于核对依赖顺序。自然语言要另外测。`host.py eval` 导出题目，取得实际观察记录后再用 `--actions --answers` 比较。维护者拿到 `coverage.json`、缺口影响、项目改动、复跑命令和回退方式。

现场我会逐项核对已安装的 Trellis 和 Hook、模型会话、数据库只读范围、MCP 服务和参数、机器人与群绑定、附件权限、重启恢复和原话题送达。账号与连接值放在项目外。真实计划先手动试跑，再按授权注册，回读下次运行时间、首次产物、告警和停用方式。

</details>

现在再听到“头一回咋回事”，我会先想起那两份一模一样的工具返回。以前看到回答不够好，我很容易先去找更多资料。这一次，我需要做的是把“哪一次”这三个字一直保留到下结论的那一行。

换一个项目，我还得重新学它的业务。能带走的，是我知道该跟谁学、怎样找证据、怎样让错误重现。等有一天，新同事看到答复就知道该等、该查，还是该找谁接手，而我恰好不在场，这套方法才算交到了他手里。
