## 开发洞察 · ChiTank 实战长文 / Dev Insights: How This Was Built

不写一行代码，全靠 Axure 原生交互。深度长文首发于「人人都是产品经理」。
No code, all Axure native interactions. In-depth write-ups published on woshipm.com (Chinese).

### 01 · 我用 Axure RP 11 做了一个坦克对战原型：不是为了证明 Axure 能做游戏
**I built a tank-battle prototype with Axure RP 11 — not to prove Axure can make games**</ br>
[woshipm.com/share/6477618](https://www.woshipm.com/share/6477618.html)

当 AI 让原型生成变得唾手可得，Axure 似乎被贴上了过时标签。但一位产品经理用不到 1M 的纯原生控件和 Emoji，做出了可在线玩的坦克对战原型。本文深度拆解伪事件模拟、结界优化、避免共振等 8 个原创技术点，证明 Axure 的真正价值在于不写代码也能组织复杂逻辑。
AI makes throwaway prototypes cheap — and Axure gets dismissed as obsolete. Yet with under 1 MB of native widgets and Emoji, this playable tank-battle prototype proves Axure's real value: organizing complex logic without writing code. Eight original techniques dissected, including pseudo-events, moat optimization, and resonance avoidance.

### 02 · Axure RP 逻辑组织方法——用伪事件模拟程序结构
**Axure RP logic organization: simulating program structure with pseudo-events**</ br>
[woshipm.com/share/6479721](https://www.woshipm.com/share/6479721.html)

Axure 缺乏程序结构，交互一多就乱成麻。本文提出「伪事件」方法，用用户界面不会调用的交互事件模拟函数，实现分支、调用、传参、嵌套与复用。从基础模式到四种终止方法，再到多层嵌套与实战案例，系统讲解如何用 Axure 写出可维护的复杂逻辑。
Axure lacks program structure — interactions tangle fast. This piece introduces "pseudo-events": interaction events no user action will trigger, used as function entries. Branching, calls, parameters, nesting and reuse, from basic patterns to four termination methods — a systematic way to write maintainable logic in Axure.


### 03 · Axure RP 时序控制方法——给事件精确硬塞时序
**Axure RP timing control: forcing precise sequencing onto events**</ br>
[woshipm.com/share/6482355](https://www.woshipm.com/share/6482355.html)

Axure 单线程异步引擎让坦克大战原型 Bug 频发：子弹掉头、坦克卡墙、手雷漏炸。作者深挖根因，发现全是时序问题，并总结出延时初始化、并发加等待、错峰避免共振等一套时序控制方法，甚至获得 Axure 官方邮件认可。
Axure's single-threaded async engine breeds ghost bugs: bullets reversing, tanks spawning inside walls, grenades missing kills. The root cause is always timing — solved with delayed initialization, inter-event waits, and coprime staggered loops to prevent resonance. The approach was even acknowledged by the Axure team by email.