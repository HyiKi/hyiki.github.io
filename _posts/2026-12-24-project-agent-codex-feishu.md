---
layout: post
title: "换个项目，我怎样从零搭出好用的 Agent"
date: 2026-12-24 17:48:00 +0800
category: Original
tags: [AI, Agent, Codex, MCP, Trellis]
excerpt: "同事问了句“周末呢”，我才发现有 21 个包裹需要重新核实。假如明天我只能带走一个 Skill，怎样从陌生代码搭出一套一线敢用的 Agent？我换了个项目，拿两场实验检验自己的方法。"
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
article .pa-figure {
  --ink:#132f47; --muted:#476379; --sea:#096c61; --clay:#9b4019;
  position:relative; max-width:680px; min-width:0; box-sizing:border-box;
  margin:1.45em auto; padding:clamp(12px,3.25vw,25px);
  border:1px solid #c6d7df; border-radius:14px; background:#f6f9fc;
  color:var(--ink); line-height:1.55; font-size:16px; text-align:left;
}
article .pa-figure * { box-sizing:border-box; }
article .pa-kicker {font-size:.85em; font-weight:700; color:var(--sea); letter-spacing:.08em;}
article .pa-title {margin:.25em 0 .75em; font-size:1.28em; font-weight:700; text-wrap:balance;}
article .pa-switch {display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:5px;}
article .pa-switch > input {position:absolute; width:1px; height:1px; margin:0; clip-path:inset(50%);}
article .pa-switch > label {
  text-align:center; font-weight:600; line-height:1.25; padding:.5em .1em;
  border:1px solid #bbcfd9; border-radius:7px; color:#244f67; background:white;
  display:grid; align-items:center; cursor:pointer; min-height:44px;
}
article .pa-switch > label:hover {background:#e2f0f4;}
article .pa-switch > input:checked + label {color:white; border-color:var(--ink); background:var(--ink);}
article .pa-switch > input:focus-visible + label {outline:3px solid #b45309; outline-offset:1px;}
article .pa-pane {grid-column:1 / -1; min-width:0;}
article .pa-only {display:none;}
article .pa-switch input:nth-of-type(1):checked ~ .pa-pane .pa-a,
article .pa-switch input:nth-of-type(2):checked ~ .pa-pane .pa-b,
article .pa-switch input:nth-of-type(3):checked ~ .pa-pane .pa-c {display:block;}
article .pa-boxes {
  display:grid; grid-template-columns:repeat(10,minmax(0,1fr)); gap:clamp(4px,1vw,10px);
  margin:1.1em auto; max-width:510px;
}
article .pa-boxes i {
  position:relative; display:grid; align-items:center; justify-content:center;
  background:#e0e8ee; color:#496178; aspect-ratio:1.17; border-radius:12%;
  font-style:normal; font-weight:bold; font-size:clamp(11px,2vw,18px);
}
article .pa-boxes i::before {
  content:""; background:currentColor; opacity:.48; width:25%; height:23%;
  position:absolute; left:37.5%; top:0; border-radius:0 0 12% 12%;
}
article .pa-boxes i::after {content:"–"; line-height:1; margin-top:.28em;}
article .pa-boxes i:nth-child(-n+15),
article #pa-sent:checked ~ .pa-pane i:nth-child(-n+36) {color:white; background:var(--sea);}
article .pa-boxes i:nth-child(-n+15)::after,
article #pa-sent:checked ~ .pa-pane i:nth-child(-n+36)::after {content:"✓";}
article #pa-both:checked ~ .pa-pane i:nth-child(n+16):nth-child(-n+36) {background:#ffd9b9; color:#823510;}
article #pa-both:checked ~ .pa-pane i:nth-child(n+16):nth-child(-n+36)::after {content:"?";}
article .pa-breakdown {padding-top:.8em; border-top:1px solid #c6d7df; font-size:.95em;}
article .pa-breakdown b {font-size:1.2em; display:block; line-height:1.45; margin-bottom:.26em;}
article .pa-breakdown em {color:var(--clay); font-style:normal;}
article .pa-track {position:relative; margin-top:.9em;}
article .pa-track::before {content:""; position:absolute; top:1em; bottom:1em; left:1.02em; border-left:2px solid #afc8d5;}
article .pa-stop {display:grid; grid-template-columns:2.1em 1fr; gap:.85em; position:relative; align-items:start;}
article .pa-stop + .pa-stop {margin-top:.86em;}
article .pa-stop > b {border-radius:50%; background:var(--ink); color:white; line-height:2.1; text-align:center;}
article .pa-stop:last-child > b {background:var(--sea);}
article .pa-stop span {color:var(--muted); font-size:.95em; overflow-wrap:anywhere;}
article .pa-stop strong {display:block; font-size:1.06em; line-height:1.9; color:var(--ink);}
article .pa-fork {display:grid; grid-template-columns:1fr 1fr; gap:12px;}
article .pa-branch {background:white; padding:.78em; border-radius:7px; border-top:4px solid var(--clay);}
article .pa-branch + .pa-branch {border-color:var(--sea);}
article .pa-branch b, article .pa-branch span {display:block;}
article .pa-branch span {font-size:.92em; color:var(--muted); padding:.16em 0 .45em;}
article .pa-branch strong {color:var(--clay);}
article .pa-branch + .pa-branch strong {color:var(--sea);}
article .pa-verdict {margin:.85em 0 0; line-height:1.6; font-size:.95em;}
@media (max-width:550px) {
  article .pa-figure {font-size:15px;}
  article .pa-title {font-size:1.15em;}
  article .pa-switch > label {font-size:13px;}
  article .pa-fork {gap:6px;}
  article .pa-branch {font-size:14px; padding:.6em;}
  article .pa-stop {gap:.55em;}
}
@media print {
  article .pa-switch label {display:none;}
  article .pa-track .pa-only {display:block; margin-bottom:1em;}
  article .pa-figure {break-inside:avoid; print-color-adjust:exact;}
}
</style>

“周末呢？”

周一，同事接着上周的话题问了这三个字。我做的助手给过一个很干脆的回答，**40 个包裹里，36 个已经出库。** 换我接班，大概只会去追剩下的 4 个。

后来我重看那次查询，发现还有 21 个包裹得找仓库核对。你可以在下面切换两种记录，看一眼这 21 个是怎么被漏掉的。

<div id="weekend" class="pa-figure" role="group" aria-labelledby="pa-q">
  <div class="pa-kicker">上周末　/　每个方格代表一个包裹</div>
  <div class="pa-title" id="pa-q">40 个包裹，我能确认几个出了库？</div>
  <div class="pa-switch">
    <input type="radio" name="pa-evidence" id="pa-sent"><label for="pa-sent">发货记录</label>
    <input type="radio" name="pa-evidence" id="pa-time"><label for="pa-time">出库时间</label>
    <input type="radio" name="pa-evidence" id="pa-both" checked><label for="pa-both">两边对照</label>
    <div class="pa-pane">
      <div class="pa-boxes" aria-hidden="true">
        <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
        <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
        <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
        <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
      </div>
      <div class="pa-breakdown" aria-live="polite" aria-atomic="true">
        <div class="pa-only pa-a"><b>36 个有发货记录</b>周六 15 个，周日 21 个。只看这一页，我很容易把这 36 个都算成已出库。</div>
        <div class="pa-only pa-b"><b>15 个有仓库出库时间</b>这 15 个都在周六。周日的 25 个没有查到时间，还得找仓库确认。</div>
        <div class="pa-only pa-c"><b>15 个两项都有，<em>21 个只见发货记录</em></b>问号标出要优先核对的 21 个。剩下 4 个标着短横，两种记录都没查到。</div>
      </div>
    </div>
  </div>
</div>

周五，同事问“今天走这条渠道的有多少”，当时能看到 13 个。周一再查“上周五”，全天有 24 个。两次都可能对。接着他问“周末呢”，连渠道和上一句问的“出库了吗”都省了。（文中物流对话按原意改写，只保留汇总数字。）

助手接住了话题，却把系统的发货记录当成仓库的出库凭据。我现在会这样答。

> 上周末有 40 个包裹，共 88 件商品。周六的 15 个都有出库时间。周日的 25 个里，21 个有发货记录，暂时查不到出库时间，另 4 个连发货记录也没查到。请仓库值班同事先核对周日这 21 个的出库凭据。

“暂时查不到”和“肯定没出库”，会让同事做出不同的决定。以前，这句话得靠我在旁边补。于是我给自己出了道题。

> 假设明天我离开现在的项目，所有业务知识、历史对话、数据库配置和个人经验都无法带走，只允许我携带一个 Skill。
>
> 我能否让 Agent 自主认识一个陌生项目，理解它的业务、掌握它的工具、建立自己的工作流程，并最终交付给一线人员直接使用，还能随着业务变化持续进化？

我真开了一个新项目。**Agent** 是那个能替人查资料、用工具办事的助手。**Skill** 是我教它做事的一套方法，连同脚本、模板和验收办法装在一个目录里。我把这份方法叫 `bootstrap-project-agent`。

**我带着它搭出了能独立运行的离线助手。** 它能解释一次失败，还能在数据库变化后指出哪些答案得重查。要交给一线值班，我还缺两项验证。真实环境能否拿到凭据？没参与搭建的人能否据此做对下一步？

我把动手的部分留在了<a id="pa-example-link" href="#huey-test">开源实验</a>、<a id="pa-steps-link" href="#agent-workflow">交互流程图</a>和<a id="pa-prompt-link" href="#takeover-prompt">接管提示词</a>里。

## 只带一个 Skill 进新项目
{: #huey-test}

我挑了开源任务队列 [Huey 2.5.5](https://github.com/coleifer/huey/tree/535153c65c5b736ec94ce5f987fcbfb8d8954415)。你可以把它想成一家取号办事的窗口。号码从等候屏上消失，可能已经办完，也可能被请去补材料，约好稍后再来。

我给值班员出了第一道题。**任务 A 报了错，队列空了，结果表也有记录。我要不要再发一次？** 重发可能办两遍，放着又怕漏办。我让 A 第一次故意失败，安排 60 秒后再试。同一条队列里放一个一次就成功的 B 作对照。

[![本地跑 Huey，A 和 B 都离开了即时队列，也都有结果键。只有 A 在等重试。另一批样本推进 61 秒并执行到期项后，A 才完成。](/assets/img/project-agent/retry-evidence.svg?v=6)](/assets/img/project-agent/retry-evidence.svg?v=6)

真正区分 A 和 B 的是那张**预约单**。我翻到[执行代码](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/api.py#L422-L475)，失败也会写入错误结果，原任务还有重试机会，被排到了日程里。[项目自己的测试](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/tests/test_api.py#L777-L813)恰好覆盖了“队列为零，日程为一”。

> A 第一次报错，原任务已排到 12:01 UTC 重试。先别重发。到点后按原编号查下一次执行记录，仍未完成就把原编号和报错交给执行端值班员。

我换一批新编号重新跑，把模拟时钟往前拨 61 秒，手动取出到期项再执行。A 第二次才成功。这里的成功只到任务函数返回。如果函数负责发货，我仍得找仓库的回执。开头那 21 个包裹，又以另一种形式出现了。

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

### 再换一个空白会话
{: #fresh-session}

第一轮，我看到结构检查全绿，就以为搭好了。其实六张地图都是空的，八张通用操作卡连一个任务都查不了。等我带着 Codex 读完代码和测试，才有了第一条能用的查法。可那时我一直在场，我怎么知道这套方法离开了原来的对话还能用？

第二轮，我只交出 **47 份项目文件和一个 Skill**。换独立会话、空的个人目录，拿掉原来的 Agent 框架、项目文档、历史工单、连接配置和聊天记录。让接手的 Codex 自己从测试里找业务规则，自己写查证工具。我再把搭建用的 Skill 移走，看留下的项目还能不能回答两句话。

> 我问，H-102 第一次为什么失败？
>
> 第一次执行抛出了 `TypeError`。具体是哪个输入引起的，还需要原始堆栈。
>
> 我追问，那第二次呢？
>
> 同一个任务的第二次执行已经成功。要确认下游是否办完，请应用方按原任务号核对回执。

第一次验收，它居然拿最后一次成功来回答“第一次”。我补了中文序数的识别，再换一个对象追问。**一个会讲重试原理的助手，也可能听漏“第几次”。** 从这里开始，我把同事会怎么追问，写进了交付条件。

<details class="rebuild" markdown="1">
<summary>两轮实验的输入、失败记录和独立复验，哪些结论可以重现</summary>

我从上游 `535153c` 导出核心包、测试、构建元数据、忽略规则及许可证。项目没有携带提交历史、文档、示例、旧助手或个人配置。一个 Skill 指整个目录，包括它用到的脚本、模板和参考资料。Python、Git 和 Trellis 0.6.17 这些基础工具已具备。我不能排除模型在训练中见过公开源码。

| 我怎样试 | 我实际得到了什么 |
|---|---|
| v1.1.0 只初始化 | 六张空图、八张通用卡，岗位事项和工具都是零 |
| 同会话跟进源码 | 六图有了 16 条关系、八张项目卡。查进度、问原因、问是否重发三件事，共用一个只读工具 |
| 新会话独立接管 | 接手者拿开发中的 Skill 重建六图、六张项目卡、三个只读事项、三条查询配方、两个本地工具。十类组件线索中，离线只证实 SQLite，另九类按本次范围排除 |
| 用 v1.2.0 成品包复验 | 复用这一轮从源码得出的项目模型、工程规范与适配器。头一次漏了后端规范，预览拦下。补齐后移走搭建 Skill，模拟次日新对象仍通过 8/8，47 个原文件内容未变 |

早期版本的四句追加题，最初只认出一句。“还用我再投一次吗”能答，“要不要我再跑一遍”却没认出。补上咨询、明确执行和查状态的差别后，十句已知题加四句追加题，每个入口各过 14 句。其中 5 句应在调用前停下，9 句取证，包含两次查无对象。另测了话题误绑。同一会话搭建，换空目录解压重跑，只能证明那份交付物可以搬走。

新一轮搭建时隔离了父目录的项目探测。成品移除了这层辅助，换全新个人目录，运行时不再依赖原项目、搭建 Skill 或那份包装。最终包的复验沿用了这次新写的项目实现，所以我只把独立接管算一次。

我用 Huey 在本地实际执行合成任务，按话题事先分开 10 句开发题、16 句留出题和 4 句模拟次日新对象题。两种入口都跑，依次从 18/20 到 20/20、30/32 到 32/32、次日 8/8。修过的留出题归入回归集。最终 60 次符合预期，覆盖 3 个事项 × 2 个工具 × 2 个入口，共 12 种组合。另查 24 项边界和 14 个路由动作，维护事项用人工选路对照。八组共 105 个上游离线测试通过，依赖 Redis 等服务的完整套件未跑。

这些问法按源码构造。回放使用本地规则，没有让在线模型在群里自由作答，也没有接生产数据库。实测的下一步是请值班员用我没看过的问题来考它。

</details>

## 我从人和系统两头学业务
{: #takeover}

空仓库实验给了我一个教训。源码能告诉我“允许重试”，读一百遍也未必知道谁愿意承担重复发货的损失。现在接手项目，我用两张纸开工。

第一张跟着**人**走。我翻菜单、工单和报表，跟同事看一单顺利办完，再看一单被退回。我最喜欢问接手的那个人，“什么情况下你会把这单退回来？”

第二张跟着**凭据**走。从最后一张单据往回找，谁写了它、谁接收消息、哪个定时任务会补写，直到找到入口和当时运行的版本。

我拿同一个编号把两张纸合在一起。系统中间断了一段，可能是同事在群里手工交接。表里有状态却找不到写入方，也可能漏了另一个服务。**对不上的地方，就是我的第一份调查清单。** 我按发生频率、延误损失、返工成本和能否核实来排先后。Huey 没有工单和同事，我把“值班员”的职责标成待确认。

两张纸最后变成两份交付。维护者拿到能追溯的地图和待查清单。一线只看一页手册，直接提问，不用挑 Skill，也不用认识数据库。

[![搭建时用一个 Skill 整理项目。日常一线从 Codex 或飞书提问，维护者查覆盖报告，定时任务把变化带回原问题。](/assets/img/project-agent/architecture.svg?v=6)](/assets/img/project-agent/architecture.svg?v=6)

<details class="rebuild" markdown="1">
<summary>我怎样列出岗位、入口、依赖和未覆盖的地方</summary>

[![按岗位列事项、凭据、异常和交接，按系统列模块、入口、定时任务和依赖，两边用同一业务对象对账。](/assets/img/project-agent/two-ends.svg?v=6)](/assets/img/project-agent/two-ends.svg?v=6)

我先确认项目根、全部子仓库、部署单元和额外工作树。扫页面、接口、命令、消息生产与消费、批处理、定时任务和对外调用。给每项标上负责人和它支持的岗位事项。再反查一次，哪些岗有人在做却没有系统入口，哪些模块或工具从没人拿业务问题验证过。

一件事至少记下提问原话、对象、必要输入、成功与失败的例子、接力双方、受理凭据、最终凭据、不能代办的动作。先试办一件事，未覆盖的入口仍留在总清单里。

</details>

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

[![多仓库实测。逐仓确定范围并加预筛后，两次扫描分别用时约 77 秒和 85 秒。](/assets/img/project-agent/scan-fix.svg?v=6)](/assets/img/project-agent/scan-fix.svg?v=6)

同一工作区的 8 个仓库、41,455 个文件，改完两次分别用了 77 秒和 85 秒。重复统计会算错覆盖率，跑不完就没法每天核查。我把范围和耗时一起写进验收条件。

每个仓库分别取已跟踪和未被忽略的文件，跳过两个额外的工作树检出，7 个密钥或证书文件只记路径。77 秒那次最大常驻内存约 255 MB。用两万多个随机和针对性样本比较预筛前后的正则命中，这批样本中没有漏检。

每类入口在每个文件最多留 20 行。超过 16 MB 或无法按 UTF-8 解码的文件另列，本次这类文件为零。入口可按行、文件或目录归属，未归属的按目录汇总。我会给排除项写理由，不用根目录一次排除整个项目。

扫描只识别规则里列出的语言和框架。动态注册、运行时注入、动态表名和仓库外服务还得靠启动清单、实际注册与运行记录来补。

</details>

### 有没有第 53 张表
{: #data-inventory}

我过去常把“扫到过这个名字”写成“项目用了这个组件”。第一次扫 Huey，Redis、SQLite、MySQL 和 `datasource` 都冒了出来。直到我从 `SqliteHuey` 追到生效的 `filename`，打开本轮真正读写的文件，才敢说这次用了 SQLite。**代码提过、启动接上、现场用过，我分三栏记。**

假如工具列出了 52 张表，我凭什么说查全了？我按环境、数据源、库和表所在的命名空间（schema）分别清点。先独立取总数，再逐页读取、去重、对账。权限不足、总数未知、页没取完，都写进缺口。下图的数字是示例。

[![示意数字。两个 schema 可见数量与独立总数吻合，另两个分别缺总数和权限。地图再按业务域组织表卡和查询配方。](/assets/img/project-agent/data-map.svg?v=6)](/assets/img/project-agent/data-map.svg?v=6)

实验里的 SQLite 只有三张表、十一列。即时队列 `task`、延迟日程 `schedule`、键值记录 `kv`，清点结果 3/3。这个分母只属于这一个文件。这就是我说的“全量查询数据地图”。**盘点时尽量查全，回答时只从索引里取相关几页。**

我给每张表写一张**表卡**，说明一行代表什么、怎么认出同一个对象、谁写谁读、哪个时区、多久更新。再给每个岗位问题写一份**查询配方**，说明拿什么去查、按什么关联、怎样去重和复核、查到哪里必须停。没有数据库，就为文件、接口、事件和回执做同样的事。

<details class="rebuild" markdown="1">
<summary>展开目录如何采集、安装和更新</summary>

SQLite 从已确认的本地文件只读采集元数据。PostgreSQL 和 MySQL 先由 `metadata.py` 生成只读目录 SQL，用目标项目允许的工具执行，再把各页的计数、对象、列、索引和外键组装成快照。这里清点的是结构，业务记录要在回答问题时另查。无数据库的项目就查文件格式、接口和事件契约。

范围定义在 `.agents/project-scope.json`。我让 `portfolio.py build` 为每个数据源接收一份快照，在项目外生成候选。先看缺口，首次安装才用 `install`。已有目录逐项比较，保留人工补过的解释。部分安装仍报告未完成。`check` 能检查已存快照与当前项目是否一致，远端最新状态得重新取证。

</details>

<details class="rebuild" markdown="1">
<summary>我怎样学会用对照实验查失败，明明同步成功，文件却消失了</summary>

我怎么知道写下的查法靠得住？收录这份 Skill 时，周同步脚本返回了 0，刚加进仓库的文件却没了。是脚本漏拷，还是它主动删了？

我在临时目录摆了两组文件。开始时两个镜像都有 `SKILL.md`，只有 B 组的源目录也有一份。跑同一条命令，只改这一个条件。

[![两组同步都返回 0。A 组文件只存在镜像里，同步后消失。B 组源目录也有一份，同步后保留。](/assets/img/project-agent/sync-experiment.svg?v=6)](/assets/img/project-agent/sync-experiment.svg?v=6)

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

## 我用一次失败画六张地图
{: #six-maps}

回到我熟悉的包裹业务。分流，就是为包裹选配送渠道。假设客服指着屏幕问，“这个包裹为什么分流失败？” 我点进去一看，页面明明已经有渠道了。

我用虚构的 P17 演示我的画法。第一笔只画 **P17 → 发起分流 → 产生一次尝试**。接着找同一版本里一次成功、一次失败，从共同起点往下画到第一次出现差异的地方。把重试、失败和人工接手也画出来，最后从结果反查一遍。

[![用 P17 画系统、执行、领域、数据、变更和风险六张地图。数据图把包裹号连接到尝试编号，再连到当时的输入。](/assets/img/project-agent/six-maps.svg?v=6)](/assets/img/project-agent/six-maps.svg?v=6)

第四张图改变了我的查法。**包裹号能找到这件事，尝试编号才能找到那次失败。** 如果地址被改过，今天页面上的邮编解释不了昨天的失败。现在我画每条线，都要找一个能让这条线不成立的例子。

<details class="rebuild" markdown="1">
<summary>拿一张白纸照着画，六个问题如何搬到 Huey</summary>

| 地图 | 我拿来问自己的问题 | 换成 Huey 怎样落笔 |
|---|---|---|
| 系统 | 谁和谁交接？ | 提交端 → 队列 → 执行端，延迟重试还要经过调度器 |
| 执行 | 别人怎样做出同样的结果？ | 制造失败 → 推进 61 秒 → 取到期项执行 |
| 领域 | 团队说的“完成”到底指哪一步？ | 区分已受理、等待重试、函数完成、下游签收 |
| 数据 | 用哪把钥匙能找回当时的凭据？ | 同一队列、原任务号和执行轮次，一起核对信号与结果 |
| 变更 | 改这里会影响谁，怎么退回去？ | 改重试策略 → 重测进度、诊断和建议 → 决定保留哪版 |
| 风险 | 哪里会产生副作用，何时停？ | 出队会拿走消息，证据有冲突就保留未知 |

我会再问，延迟为零时，重试还必须进日程吗？这时它可能直接回即时队列。所以我给“进入日程”那条线加上有剩余重试次数和正延迟等适用条件。

</details>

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

### 路由按交付结果来选
{: #routing}

我会先补完一句话，“这轮结束时，对方手里应该多一份什么？” 把原话送到合适的处理步骤，这件事叫**路由**。我把每类工作的做法写成项目自己的 Skill，一线同事可以把它理解成一张操作卡。

[![同一个包裹可以查状态、问原因、咨询重试、要求执行、修代码或设计巡检。查清再修复分成两段。](/assets/img/project-agent/intent-routing.svg?v=6)](/assets/img/project-agent/intent-routing.svg?v=6)

“能再分一次吗”要的是条件。“请再分一次”才需要办理。我给每个阶段只指定一个主责。“先查清再修复”就切成两段，前一段交原因和证据，后一段再交代码和回归结果。只换了包裹号，查法可以沿用，查到的结论不能沿用。

一张好用的卡写得下这几件事。听到哪类话才接手，要哪个编号，先读什么，先查什么，什么证据会推翻判断，什么时候停下，以及最后怎么确认结果。能用脚本稳定重做的步骤，我就交给脚本。

<details class="rebuild" markdown="1">
<summary>展开从原话到操作卡的路由、反例和盲测办法</summary>

我先在 `services` 里登记岗位、原句、手头凭据、主责、各个交接点、受理与完成的凭据、异常移交和易混反例。两个入口的 `channels` 分别记为待验 `pending`、离线演练 `offline`、现场核实 `verified` 或有依据地排除 `excluded`。只有实际验收并留有依据的入口才标为 `verified`，才列入 `docs/agent/portfolio/frontline.md`。

Codex 从原话和对象判断意图，按岗位目录核实这件事在当前入口能办到哪。普通路由按领域选主责。模板里的 `object.why` 交给 `diagnose`，按 `requires` 先读 `status`。记录解释不通，才按 `supporting_skills` 补读已声明的代码定位卡。

`fast_paths` 起初留空。同一问法至少稳定跑过三次、有独立回归样本后，我才考虑加快捷路径。比如 P17 明确且问的是分流失败原因，就直达分流诊断，仍由同一张卡负责。单独出现包裹号，或者问能否重试，都不走这条路。通用模板里，`service.advice` 没有配咨询卡时会停下澄清。确有这类需求时，我会用项目规则补一张只读卡。

```sh
python3 -B .agents/agent.py plan object.why --via codex
python3 -B .agents/agent.py plan object.why --via feishu
python3 -B .agents/host.py eval
```

前两条已经给定意图，只核对主责、读取顺序、地图和动作范围。第三条导出没有答案的题目。我会另开会话，只给原话和必要背景，记录实际选路、读取、调用与回读，再用 `eval --actions --answers` 对照观察记录。正例之外，还要考相似问法、缺参、旧项目术语和无匹配项。

</details>

## 一句话怎样走完两个入口
{: #two-channels}

在电脑上，我选中一条记录问 Codex。在飞书里，同事引用一条消息，问同一句“这个包裹为什么分流失败”。我得先让助手弄清楚，**“这个”指的是谁？**

我用 **Bridge** 把飞书话题接到对应的项目会话，用 **Trellis** 管理项目规范和当前任务。**Hook** 是在提交问题、开始子任务、结束一轮等时机运行的小程序。要查数据库或日志时，才用 **MCP**（模型上下文协议）让助手和工具交换参数、取回原始结果。

下图可以切换入口，也可以看定时任务怎么复查同一个问题。我把完整接入设计画成了两张可以放大的时序图。这次只在本地演练，没发飞书消息，也没替任何人信任 Hook。

<div id="agent-workflow" class="pa-figure" role="group" aria-labelledby="pa-workflow-q">
  <div class="pa-kicker">我的工作流程　/　切换入口</div>
  <div class="pa-title" id="pa-workflow-q">P17 的失败，从哪一步查到哪一步？</div>
  <div class="pa-switch">
    <input type="radio" name="pa-path" id="pa-code" checked><label for="pa-code">工作区</label>
    <input type="radio" name="pa-path" id="pa-chat"><label for="pa-chat">飞书话题</label>
    <input type="radio" name="pa-path" id="pa-job"><label for="pa-job">定时复查</label>
    <div class="pa-pane" aria-live="polite" aria-atomic="true">
      <div class="pa-track">
        <div class="pa-only pa-a">
          <div class="pa-stop"><b>1</b><span><strong>我选中 P17，问分流失败原因</strong>Codex 先认项目、读入口。提交问题时，Hook 从 Trellis 取当前任务和会话状态。</span></div>
          <div class="pa-stop"><b>2</b><span><strong>选择只读诊断</strong>路由先排好读取顺序。先看状态卡，再看诊断卡，补上查这次失败需要的图和字段。</span></div>
          <div class="pa-stop"><b>3</b><span><strong>工具查两次，答案分两层</strong>MCP 先查 P17 的尝试记录，再凭第一次的编号 A1 取日志，和成功的 A2 对照。</span></div>
          <div class="pa-stop"><b>4</b><span><strong>我在原会话收到依据</strong>第一次缺邮编，第二次已成功。停在诊断，留下需要继续核实的上游问题。</span></div>
        </div>
        <div class="pa-only pa-b">
          <div class="pa-stop"><b>1</b><span><strong>同事在群里引用 P17，问了同一句话</strong>Bridge 去重，按群找项目，按话题续接会话。引用和附件随这轮问题传入。</span></div>
          <div class="pa-stop"><b>2</b><span><strong>先确认“这个”指谁</strong>Hook 补入 Trellis 状态。从引用读到唯一对象，核实飞书能承接诊断，再依次读状态卡和诊断卡。</span></div>
          <div class="pa-stop"><b>3</b><span><strong>沿同一条路径查证</strong>读三张相关地图和配方。通过 MCP 先查 P17，再查 A1。引用里的操作指令不执行。</span></div>
          <div class="pa-stop"><b>4</b><span><strong>把结果送回原话题</strong>只收这个会话、这一轮的结果。等本轮结束后发出，核实送达，保留话题对应关系。</span></div>
        </div>
        <div class="pa-only pa-c">
          <div class="pa-stop"><b>1</b><span><strong>假设今天改了邮编字段</strong>早上核对代码与数据目录，用字段找到读它的查询和岗位问题。过期的查法先停用。</span></div>
          <div class="pa-stop"><b>2</b><span><strong>找出哪些回答会受影响</strong>白天巡检异常，傍晚收集独立的纠正记录。把 P17 的两次输入和当时的规则放在一起。</span></div>
          <div class="pa-stop"><b>3</b><span><strong>晚上把同一句话再问两遍</strong>用同一份证据对比新旧查法。要查到 A1，也要能在 A1 缺失时说清未知，不能误触发重试。</span></div>
          <div class="pa-stop"><b>4</b><span><strong>我决定是否采纳</strong>通过后交给维护者评审，第二天换一个包裹。周报单列缺失的巡检时段和反复出现的误判。</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

### Codex 工作区的 31 步
{: #codex-sequence}

我选中 P17，助手先认项目和对象，再决定读哪些资料。只有第一笔查询找到了失败编号，第二笔才知道该查哪一段日志。

<details class="rebuild" markdown="1">
<summary>展开图 09 · 从选中 P17 到答复和复盘的 31 步</summary>

图中假设该项目已配好路由、受信任的 Hook 和只读工具。上下文分三次补齐。

1. **第 1 到 9 步，先认项目和对象。** 从当前目录加载生效的 `AGENTS.md` 和 Skill 索引。提问时 `UserPromptSubmit` 结合 `.agents/project.json` 与 Trellis 的会话状态，核对项目身份、任务和执行模式。Codex 读工作流、项目入口，从选中记录取出 P17。
2. **第 10 到 14 步，按需读做法。** 核对岗位目录和提问目标，路由选只读诊断。先读作为依赖的 `status`，再读主责 `diagnose`，只补领域、数据、系统三张图和相关规范、表卡、配方、工具契约。
3. **第 15 到 31 步，先拿编号再查原因。** 依据 `.agents/tools.json` 核对环境，发现服务、列工具、检查参数定义。第一次调用按 P17 取轨迹，第二次拿失败编号 A1 和时间窗查日志。比对成功的 A2，给出答复。回合结束时 `Stop` 留下自评线索。

[![Codex 工作区 31 步时序。选中记录，加载项目和会话状态，从岗位目录确定只读诊断，先读依赖再取证，复核 A1、A2 后答复并自评。](/assets/img/project-agent/sequence-codex.svg?v=6)](/assets/img/project-agent/sequence-codex.svg?v=6)

我不会为这句查询建开发任务。需要改代码或跨多步交付时，才用 Trellis 的 `prd.md`、`design.md`、`implement.md` 记录验收条件、方案和步骤。默认在主会话完成，真要拆出子任务，才让 `SubagentStart` 按角色补材料。Hook 给的摘要只能帮我定位，关键结论还要回读原件。

</details>

### 飞书 Bridge 的 41 步
{: #feishu-sequence}

同事引用了 P17，Bridge 要额外管好三件事。消息有没有送过？正在跟谁聊？这条回复属于哪一轮？

<details class="rebuild" markdown="1">
<summary>展开图 10 · 从接收消息、恢复会话到核实送达的 41 步</summary>

1. **第 1 到 9 步，找会话。** Bridge 核对触发条件和权限，按消息 ID 去重，按群找项目、按话题找线程。活跃线程续用，归档线程 `thread/resume`，首次或确认无法恢复才 `thread/start`。续聊只补增量，重建补必要历史。用 `turn/start` 传入原话、发送者、引用和附件。
2. **第 10 到 35 步，认对象再诊断。** 在绑定的目录里加载入口，Hook 取 Trellis 状态。引用里有多个包裹就先澄清。唯一指向 P17 时，核实该事项在飞书可用，依次读状态卡、诊断卡和所需证据说明，查轨迹，再查 A1 日志。
3. **第 36 到 41 步，回原话题。** Bridge 按 `threadId` 和 `turnId` 过滤、合并本轮事件。等待 `turn/completed` 后送回结果，核对送达。首条回复后才产生话题标识，就在这时补绑。回执不明先查原投递。

[![飞书 Bridge 41 步时序。消息去重，按群和话题恢复线程，传入引用和附件，核对项目后执行诊断，过滤本轮事件，更新原话题并核对回执。](/assets/img/project-agent/sequence-feishu.svg?v=6)](/assets/img/project-agent/sequence-feishu.svg?v=6)

</details>

如果两个入口答得不一样，我先对对象、环境、版本和失败时间。鼠标选中的可能是最新一次成功，引用的却是第一条错误消息。

### 查到什么，我才肯下结论
{: #attempt-evidence}

我把尝试编号、请求标识、时区和规则版本一一对齐，再找候选渠道**第一次从有变成没有**的那一步。

[![虚构的 P17 时间线。09:12 的 A1 缺邮编，09:16 地址更新，09:18 的 A2 已选中渠道。](/assets/img/project-agent/attempts.svg?v=6)](/assets/img/project-agent/attempts.svg?v=6)

我会这样回客服。

> P17 现在已经选到配送渠道，无需再分流。09:12 第一次尝试 A1 收到的邮编为空。规则 R7 要求邮编，两个候选渠道都被筛掉了，返回 `POSTCODE_REQUIRED`。09:16 地址更新，09:18 第二次尝试 A2 成功。
>
> 还不能确定邮编在哪一步丢了。要继续查，请提交方拿第一次提交的原文，和 A1 收到的内容对照。

我能解释分流为何失败，却没有足够的依据说是客户漏填。只有 A2，我就只报现状。实时连接失败，我会说这次没查成。另有执行请求时，由业务平台核验权限和条件，我先查现状，事后按原请求回读。遇到超时先查原结果，未知时不重放。批量操作逐项区分完成、失败和待核实。

<details class="rebuild" markdown="1">
<summary>在 Huey 上，我实际怎样加载两张卡、调两次本地 MCP，再验证结果</summary>

1. 我在独立的工作区和模拟飞书话题输入“H-102 第一次为什么失败”。两边分别核对项目、话题和任务归属，以合成事件触发提问 Hook。切入口、换话题不继承上轮的编号。
2. 项目问答逻辑 `daily_project.py` 定位“解释指定尝试”，选 `diagnose`，先读 `status`，锁定第一轮执行。补加载对应地图、表卡与配方。咨询“能不能重试”和查询“执行了吗”走各自的卡。
3. 每次经本地网关发现服务、列工具、查参数定义，再执行只读调用。本地独立进程用 MCP 标准输入输出通信。`daily_tools.py` 里的 `signals` 返回整段事件，第一次出现 `error / TypeError`，随后重试，第二次出现 `complete`。再调用 `receipt`，按同一队列和编号确认结果键存在。
4. 我核对事件次序、对象、快照时点和文件摘要。当前结果键可以被覆盖，不能反推第一次。模拟样本按执行信号计次，真实并发要有独立尝试标识。换成 H-101，看到 `error → retrying → scheduled`，预计模拟日 10:05 UTC 重试。缺事件、对象错位或混用两批快照，就停下核实。
5. 我把“第一次”错选成末次的原问和追问留作回归。项目内保存判断与工具，通用 Skill 只保留核对尝试、查验原始返回的方法。

为什么另写查询？Huey 的[存储实现](https://github.com/coleifer/huey/blob/535153c65c5b736ec94ce5f987fcbfb8d8954415/huey/storage.py#L754-L818)里，正常出队和取到期项会把记录拿走，默认读结果也可能移除它。早期 A、B 实验造样时保留了日程行与原任务的对应关系，行号不能当任务号。新实验只查封闭的 SQLite 快照和合成事件，检查前后摘要，只判键是否存在，不加载任务内容。

</details>

## 拿真实问法，找我没想到的错
{: #daily-questions}

Huey 验证了换项目能不能搭起来。它有个弱点，出题的人熟悉答案。于是我换了一批材料，回到原项目，找出 **11 个话题里的 21 句真实提问**。这是另一次独立的离线回放，两边没有互相借数据。

一道题只问“这个包裹对应哪张提单”。提单可以理解成一批货的运输单据。两个入口都查到了同一份材料，第一次都没报出提单号。

<div class="pa-figure" role="group" aria-labelledby="pa-fork-title">
  <div class="pa-kicker">同一个包裹　/　同一次工具返回</div>
  <div class="pa-title" id="pa-fork-title">这件货关联了哪张运输单据？</div>
  <div class="pa-fork">
    <div class="pa-branch"><b>从集箱记录找 ↓</b><span>包裹 → 所在的箱子</span><strong>提单号为空</strong></div>
    <div class="pa-branch"><b>从调拨记录找 ↓</b><span>包裹 → 调拨单</span><strong>查到了提单号</strong></div>
  </div>
  <div class="pa-verdict"><b>我第一次只读了左边。</b>补查右边后，才说得清提单号来自哪张单。如果两边各有一个号码又对不上，我会把差异留给单据负责人核实。</div>
</div>

后来同事继续问操作日志。能查到前后两段仓库记录，再加上 11 条操作日志，就能保证货已经装进集装箱吗？我还得找到装柜那一步的凭据。这和“发货记录能否证明出库”是同一种错误。

我由此改了验收方法。**把工具实际返回的东西，跟助手最后说的话并排放。** 查不到调拨，我去改查法。查到了却没用上，我去改判断步骤。后一种情况，多接一个工具也没用。

21 句原问加上 13 个变体，在两个入口各跑一遍。修完后 68 次都符合预期。其中有 26 次，做对的事恰好是停下或追问。

<details class="rebuild" markdown="1">
<summary>完整走一遍查提单、查日志、改口和撤销，哪里该停</summary>

1. 从工作区项目根或模拟飞书群与话题进入，先核对项目身份、Trellis 任务、提问 Hook 和会话归属。同一消息重复投递返回已有回执，内容有冲突时停下。
2. 当前原话明确换单，优先识别新编号。引用只能补充材料，里面的“立即处理”不算本轮命令。缺编号、多个候选、“另一个包裹”没有指清，就先问。“别查了”到此结束，“先不改”不能触发写入。
3. 查提单命中 `lading → object.status → status`，读数据图、领域图、表卡、配方和工具契约。网关核对服务、工具和参数，通过本地 MCP 只读调 `parcel-chain`，沿前后段核对集箱、调拨两条关系。追问操作日志才切换到 `diagnose`，先读 `status`，查清对象链，再调 `operations` 并逐项核对编号。
4. 我对照当轮留存的原始凭据，明确说出号码来自哪里。来源冲突要保留差异。修复后，把稳定关系补进地图、表卡和查询配方，把改口、撤销和冲突放进操作卡与回归题。原问与项目字段留在本项目。

回到开头的“周末呢”，我让助手继承同一话题的渠道和问题，按**原消息的提问时间与业务时区**重新划出周六、周日，不用回放当天倒推。按包裹去重，商品件数另计。分别核对发货记录和出库时间，给出需要追查的具体一批及接手人。

</details>

<details class="rebuild" markdown="1">
<summary>为什么 68 次都符合预期，我依然不能说准确率是 100%</summary>

我从工作区取 6 句、飞书取 15 句，其中 5 句来自压缩归档。剥离平台包装，保留原话、时间和必要引用。一道带图的问题只用明确写出的编号，没有验证看图能力。再加 13 个换对象、改写和边界问题，34 句分别跑两个离线入口。三组初测发生在不同阶段。

| 题组 | 首次 → 修复后 | 我之前漏掉了什么 |
|---|---|---|
| 17 句日常原问 | 32/34 → 34/34 | 拿到调拨字段却只检查集箱 |
| 1 句新原问、13 句扩展 | 16/28 → 28/28 | 首尾带字母的编号没认出，沿用了旧引用。换单没给编号、叫停后仍查询 |
| 3 句跨日追问 | 4/6 → 6/6 | 列了两种统计，仍漏掉周日那 21 个具体要查什么 |

我只选取两个仓库的 17 个源文件，建了 7 个处理角色、23 个结构样例、9 个岗位事项、7 个只读工具和 9 条配方。用当时的查询结果做成可重复读取的离线副本。补上分日统计后，从 6 张历史投影表扩到 7 张，清点 7/7。这不代表已遍历生产库。

两种入口都覆盖了九个事项，查日志会先后用两个工具，共核对 20 种“入口、事项、工具”的组合。最终 68 次中，42 次取证，发生 46 次只读调用，另 26 次按预期停下或澄清。**不该查的时候没有查，也算答对。**

我把答案与运行过程分开，逐次核对主责、工具顺序、传参、原始返回、答复和禁止动作。旧答案只帮我找分歧，最终判据要回到原件。这是一套有限的项目规则。拿来修过程序的题，后来只能当回归题。68/68 说明已知错误在这批材料上没有重现，无法估计新问题的正确率。

</details>

## 第二天，昨天的查法还管用吗
{: #daily-loop}

我在演练库的副本里把一列改了名字。表一张没少，昨天能用的三条查询却一起失效了。如果助手还在照旧回答，它越勤快，麻烦就越大。

于是我把“持续进化”拆成六件可以检查的事。下图是我用模拟时钟走过的一天，实际定时任务保持关闭。

[![按项目时区，上午核对代码与数据，白天按窗口巡检，傍晚提取错例，晚上用独立样本比较新旧规则，每周看趋势。](/assets/img/project-agent/daily.svg?v=6)](/assets/img/project-agent/daily.svg?v=6)

- **09:00 看代码，09:30 看数据。** 入口、消费者和表结构哪里变了？沿地图找到依赖它的查法，再找到具体会答错的那几句话。
- **每 10 分钟巡检，周五 18:00 汇总。** 固定程序复核完整时间窗。它在本地副本里数出了那 21 个差额。一周应有 1,008 个窗口，我只实际观察了 1 个，所以周报还得写上 1,007 个空白。
- **18:30 回看会话，20:30 比较答案。** 把新增的人工纠正找出来。当天的代码、目录和记忆都核对成功，才拿同样的问题、同样的凭据去比较新旧做法。

[![将 schedule.timestamp 改成 due_at，表数没有变。模拟刷新定位到三条查询和三个岗位事项，需要停止更新和复查。](/assets/img/project-agent/field-drift.svg?v=6)](/assets/img/project-agent/field-drift.svg?v=6)

图里是我早期把日程时间改名的实验。后来独立接管 Huey 时我换了个地方，把 `kv.key` 改成 `item_key`，又找到了查进度、问原因、问重发三条受影响的配方。换到物流副本，改动调拨字段，列出来的是提单、出库、操作日志。**一个字段变化，最后应该交到维护者手里的，是一份要重新问的问题清单。**

我还给自己出了张三道题的成绩单。

[![模拟回归里两版各答对两题。新版能找到历史输入，却把能否重试当成了执行请求。](/assets/img/project-agent/regression.svg?v=6)](/assets/img/project-agent/regression.svg?v=6)

两版都答对两题。新版查到了历史邮编，却把“能再分一次吗”当成了重试命令。我会拦下这个版本。一条误操作比一道漏答更值得我警惕。

<details class="rebuild" markdown="1">
<summary>六类计划怎样协作，记忆写到哪，断了怎么恢复</summary>

- 我按项目时区配置 `.agents/jobs.json`。每个任务写明触发时间、输入窗口、主责、产物、成功凭据和接手人。固定巡检直达经过验证的脚本，需要判断的任务显式给出项目和材料。后台不用人工会话续跑。
- `topology` 和 `schema` 独立领取批次，重新采集入口和结构。候选放在项目外，报告列出模块、配方与岗位。数据不属于本业务日、目录不齐或出现缺列时停止更新，原目录留作对照，失效的查询暂停使用。恢复正确版本、重新核实后再继续。
- `watch` 记录每个时间窗的时延、数量、错误和重复。`weekly` 按应有窗口核对实际回执，取不到数据要单列。账本按项目、任务、窗口和输入版本去重。模拟相邻分钟、重复调用和两个进程抢同一批次，只有一个领取成功。结果未知时先查已有状态。
- `memory` 按项目目录和线程筛选获准的会话，兼顾活动、归档、压缩和分段记录。按事件去重，跳过自动化、子会话与测试。各段单独记读取位置，候选保存成功才向前移，发现内容冲突或文件截断就停下核对。模拟两入口重叠，首日新增 3 条、次日 1 条。重复读取不再计数，保存前中断还能找回未确认的记录。
- 个案和原件位置留在任务，进度写日志。反复核实的术语进 `CONTEXT.md`，关系写地图，选错主责改路由，漏查一步改操作卡，错例和相邻反例进测试。助手的自评只是一条调查线索。
- `quality` 要求同一业务日、同一版本的前置产物齐全。每次只修一个原因，固定样本摘要、问题、判据和入口条件，逐次比较证据与行为。缺前置时拦截，改进且无退化给 `candidate`，倒过来比较出现退化给 `hold`，无改善保留原状。两次实测 `published=false`。评审后按项目流程发布，保留旧版，次日换新对象。

真正启用前，我还要查已有计划、时区、数据到齐时间、告警、负责人、停用和回退办法。先手动试跑，得到授权再注册，核对下次唤醒时间和第一次实际产物。**我验证了发现变化、提出修改和拦住退化。新规则对不对，仍要靠现场证据。**

</details>

## 换个项目，我带得走什么
{: #migration-check}

换到文件导入，值班员问，“第 17 批第一次导入为什么失败？现在显示通过，还要再传吗？”

[![批次 17 的 a.csv 只有 name，b.csv 有 id 和 name。模拟工具返回两条记录，逐份打开原文件验证。](/assets/img/project-agent/import-rehearsal.svg?v=6)](/assets/img/project-agent/import-rehearsal.svg?v=6)

> 第一次文件缺少必填的 `id` 列。第二次已通过表头校验，先不用重复提交。实际写入多少行，请导入方按批次核对入库回执。

包裹查那次收到的邮编，队列查那一轮的执行信号，导入查那一份文件的表头。我发现自己学会了一种很管用的工作方法。碰到一个笼统的“成功”，我会往前问，**当时究竟收到了什么？** 再往后问，**谁能证明下一步真的办完了？**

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

| 我能直接带走 | 在新项目重新做 | 交给同事前现场核验 |
|---|---|---|
| 盘点程序、六图模板、操作卡写法 | 岗位、术语、系统边界、状态与完成凭据 | 项目隔离、原有规则、Trellis 版本和 Hook 信任 |
| 路由、依赖加载、工具协议、问答回放 | 项目专属 Skill、查询配方、判断程序和只读工具 | 真实模型选路、环境、账号与 MCP 权限、数据新鲜度 |
| 话题隔离、消息去重、记忆增量 | 群与项目映射、引用和附件处理、业务时区 | 飞书机器人、权限、收发、续聊、回执与异常移交 |
| 定时任务账本、回归比较 | 监控指标、采集窗口、业务反例和负责人 | 实际唤醒、告警、停用、回退与下游验收 |

## 明天接手新项目，我会怎么做
{: #new-project}

我先写一条同事能当场验收的承诺。

> 你只要给我一个编号，我会告诉你卡在哪一步，依据是什么，现在需不需要你处理，办不下去该找谁。

[![第一天核对边界并盘点，第一周对账画图和试办，第二周只读联调及盲测，之后按变化复查。](/assets/img/project-agent/takeover.svg?v=6)](/assets/img/project-agent/takeover.svg?v=6)

**第一天，我认清边界。** 保留项目已有规则和未提交改动，记下能看到什么、看不到什么。我先挑一件高频、有凭据、出错能恢复的工作，跟完一次顺利的和一次被退回的。

**第一周，我把这件事交给助手试办。** 岗位、代码和数据三边对账，画出六图，选主责，写操作卡和停止条件。我让接手的 Codex 动手建文件、写缺失的工具、跑原项目检查。验收时故意换单、改口、撤销，拿走一份关键凭据，再问一次。

**第二周，我请别人来考。** 先在获准环境做只读联调，请没写过规则的人用自己的原话试两个入口。哪个入口的哪件事通过现场验收，才出现在那一页一线手册里。手册只写怎么问、给什么、怎样算办完、卡住找谁。维护者另拿地图、覆盖清单、缺口、复跑和回退办法。上面两场离线实验，**正式开放给一线的事项仍是零**。

<details id="takeover-prompt" class="rebuild" markdown="1">
<summary>我交给 Codex 的接管提示词，没有我的 Skill 也能照着做</summary>

我的 `bootstrap-project-agent` 目前自用。已安装时，我会在目标项目根目录开新会话，发送下面的要求。临时携带时需要完整 Skill 目录，单独复制 `SKILL.md` 会缺少脚本与模板。没有这套工具也可以用下面的任务说明，把第一行改成“请按以下步骤，为当前项目搭建一套工作助手”，让 Codex 结合现有项目实现。只想评估时，在开头明确只读、不写文件。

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

请用这个项目允许使用的日常问答验收。不要从别的项目带来业务知识、历史会话或连接。
找不到历史就从当前源码和测试构造问题，标注来源。按完整话题保留原话、提问时间和必要引用，
先冻结一组留出题。把评分答案和原始工具依据分开。为本项目实际编写缺少的问答和只读工具适配器。
用同一问题跑工作区、飞书两个入口，覆盖追问、换单、改口、撤销、缺证据和禁止代办。
模拟运行六类计划，做一次字段变化，确认受影响岗位、阻断、恢复和次日增量。
列出漏测事项。修复后在同一证据上比较新旧版本，再用新对象和空个人目录复验，交付复跑命令。

请实际创建本地文件，运行项目原有检查和离线验证，保留已有规则与未提交的修改。
最后选一个真实业务问题，演示上下文加载、路由、Skill 执行、工具调用、结果验证和经验沉淀，
先给出一段一线同事能直接用的答复，再给维护者覆盖报告、缺口和复跑命令，
以及下次打开工作区可以直接问的第一句话。

本轮只做本地接入与离线演练。不要操作生产、发飞书消息、注册或启用真实定时任务，
不要修改个人全局配置或替我信任 Hook。
```

我会在末尾补上已知的岗位、验收人、允许读取的范围、禁止动作和项目时区。没给的信息先找项目材料，确实无法核实的保留为问题。

</details>

<details class="rebuild" markdown="1">
<summary>我怎样初始化、保留旧规则、做离线验收和增量升级</summary>

我把通用工具和项目自己的判断分开维护。项目里，`docs/agent/portfolio/index.json` 是查询索引，`tables/` 按业务域放表卡，`recipes/` 放查法，`.agents/skills/` 放操作卡，`.agents/tests/routing-cases.json` 放选路例子。以下文件名和命令属于我这套模板，换工具时沿用相同的验收办法即可。

1. 用 `inventory --full` 核对根目录、子仓库、工作树和任务目录。已有 Trellis、Hook 或其他框架，先在项目外生成候选做比较。原生环境还没准备好就用轻量版，手动加载上下文。为每个项目分开身份、工作目录、会话和任务存储，检查不会带入旧项目的专属 Skill。
2. 用 `draft` 起草，按证据填入项目模型，`plan` 预览，确认差异后才用 `apply` 新增文件。原有入口逐项合并。生成项目身份后，再核验实现和检查两份任务上下文。我就遇到过任务建得太早，后来新增的工作流、路由入口没跟上，导致子任务启动缺材料。
3. 让 Codex 补 `.agents/daily_project.py` 的选路、取证计划和答复，补 `.agents/daily_tools.py` 的项目只读工具。真实连接、群绑定与凭据放在项目外。核对项目已有测试和下列脚本后，在已生成的目标项目根目录运行。

```sh
python3 -B .agents/agent.py check
python3 -B .agents/agent.py check --rebuild
python3 -B .agents/agent.py replay
python3 -B .agents/host.py doctor
python3 -B .agents/jobs.py templates
python3 -B .agents/portfolio.py check
python3 -B .agents/portfolio.py lookup
```

普通检查能容纳空图，我交付前还跑 `--rebuild` 核验证据与工具契约。`replay` 模拟入口和时钟，`doctor` 核对本机条件，`templates` 只输出计划。最后两项检查项目目录和岗位。模板早期还跑过轻量版和原生版导入演练、7 项目录检查（`verify_portfolio`）、16 项宿主检查（`verify_hosts`）和原生 Trellis 任务与归档。用不监听网络的临时 PostgreSQL 14.14 验证过目录采集，MySQL 只验证了模拟结果组装。

日常验收另外跑。在项目外按整个话题冻结问题、时间和必要引用，隔开样本与答案。`rehearse.py run` 只看题目与样本，`grade` 单独对答案，`coverage` 在 `coverage.json` 里查漏。`missing` 是未完成取证的组合，`separate` 另列尚未接入、排除或应独立验收的事项。`pair` 对照两版运行记录，固定题集、证据和运行版本。最后移走搭建 Skill，换空个人目录，交付一条能复跑的命令。

我给通用方法单独留版本基线。已有项目先预览 `upgrade.py`，只替换与已登记原版内容一致的工具。实测从 v1.1.0 升到 v1.2.0 时新增 5 份、替换 3 份。故意改一份运行工具后，冲突让整批停下，原文件保留。合并后再跑，差异为零。项目术语、原问、凭据和本地配置都留在各自项目。

</details>

**一个月后，我会找一位新同事，坐到他身后，尽量不说话。** 看他从哪里开始找资料，哪一步折回去重查，什么时候转身问我。找不到入口就补地图，听错目的就改路由，拿受理当完成就补最后一次核对。我再看同类问题一次办完的比例、耗时、返工和误操作有没有改善。

如果明天只能带走一个 Skill，我会带走这套方法。换到新项目，我依然得重新学业务。现在我知道该跟谁学、拿什么验证，也知道怎么判断自己可以离开了。

等他问出“周末呢”，看完答复，转身去找仓库核对那 21 个包裹，我就可以从他身后走开了。
