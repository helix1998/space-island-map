**中文** · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

# 空间小岛地图 Space Island Map｜Muse空间沙滩皮肤与空间地图

**这是一个 Muse 空间模板——「空间小岛地图」空间地图模板。** 给 AI 空间越建越多、彼此通不通全靠记性的人用；装上它，你就多了一张海图空间：每个空间一座岛、真实联系一座桥、没桥的孤岛自动显形，能力链通没通看航线形态就知道。它属于 Muse空间沙滩皮肤体系，是非官方个人项目，与 Meta 及 Muse 官方无关。

> 岛与岛之间，有桥。能力在链上。把你越建越多的 AI 空间，画成一张能逛、能治理的海图。

**空间小岛地图是一套 Muse空间沙滩皮肤之上的空间地图玩法**：内层是空间群岛——每个空间一座岛，空间之间的真实联系是一座桥，没有桥的叫孤岛；外层是能力岛——每条「智能体 → 桥 → 外部系统」的能力链一座岛，航线长什么样，状态就长什么样（已通金色航线在跑、半通半截渐隐、搁置灰蓝虚线抛锚、未通探进雾里断掉）。如果你在找 Muse空间皮肤、Muse沙滩主题皮肤或一张能管住几十个空间的空间地图，这就是为你准备的方法、数据模型与模板。

关键词：Muse空间沙滩皮肤 · 空间地图 · Muse空间皮肤 · Muse沙滩主题皮肤 · 小岛地图 · 空间群岛 · 能力地图 · 个人 AI 工作台 · island map for personal AI workspace · space map template

> 非官方声明：本项目是个人独立项目，与 Meta 及 Muse 官方无关，未获得其背书；文中产品名仅用于说明适用场景，其商标归各自权利方所有。

![空间小岛地图头图：沙滩躺椅上展开海图，岛屿之间有木桥](assets/hero-bridges.jpg)

## 为什么合成，而不是二选一

本项目由两个真实自用的空间合成，源空间至今独立运行，本包是把两者的方法合成一套可搬走的地图玩法，不冒充已合并成一个产品：

- **空间联系（内层群岛）**回答「我的空间之间通不通」：几十个空间按域分组（治理驾驶 / 认知学习 / 生活行动 / 创造映射），已接通的联系记为桥（流什么、为什么连、证据、谁维护），没桥的自动显形为孤岛，巡视只提名候选桥，由你用「收录 / 不再推」二选拍板。
- **Muse能力地图（外层能力岛）**回答「我的智能体到底能连到哪」：每条能力链一座岛、一个地貌地标（看板礁、书岛、金库山、帆船码头、断桥双岛、雾中信封……凭形状认岛，不靠标签），航线形态即状态，点岛靠岸看这条链拿到什么上下文、能做什么、边界在哪、下一步是什么；链与链组合（链上链）才乘倍。

只选前者，地图缺了「能力通没通」的诚实状态；只选后者，地图缺了「空间孤不孤岛」的治理抓手。两者共用同一套沙滩皮肤、同一套二选否定权、同一个巡视提名机制，合成一张海图正好互补：**内层管空间关系，外层管能力边界，一眼看清全貌，点哪座岛治哪座岛。**

## 真实截图（脱敏）

| **内层：空间群岛，孤岛显形** | **外层：能力群岛，航线即状态** |
|---|---|
| ![空间群岛截图](assets/screenshots/space-bridges.jpg) | ![能力群岛截图](assets/screenshots/capability-islands.jpg) |
| 群岛地图 / 候选待选 / 全部联系 / 孤岛，四个入口一屏看清 | 拖动探索、双指缩放、点岛靠岸；个人链路标签已模糊脱敏 |

![能力岛主岛：船长与灯塔](assets/hero-atlas.jpg)

## 价值：有用、好玩、有价值

**有用**——空间建到几十个之后，最先失控的不是功能，是关系：谁和谁通着、哪座是孤岛、哪条能力链其实没通。这张地图把三件事变成一眼可见：孤岛自动显形、候选桥只提名等你二选、能力状态不许自报喜（搁置就画抛锚，未通就画进雾里）。

**好玩**——它不是一张后台关系图，是一片可以逛的海：每座岛有自己的地貌剪影与地标，航线上有帆船在跑，筛选时不相关的岛沉入雾中，点岛镜头飞过去靠岸。配合 Muse空间沙滩皮肤的椰树、躺椅、遮阳伞、海浪，打开像出海，不像查表。

**有价值**——桥和链都带证据字段：流什么、为什么连、证据、谁维护；拿到什么上下文、能做什么、边界/卡点、下一步。地图因此不只是好看，它是治理底账：巡视提名、你二选拍板、被否的记指纹永不再推，好原则可以跨岛迁移。

**核心价值：用 AI 不再焦虑，而是舒适**——空间越多越焦虑，往往是因为看不见全貌。把全貌画成一片从容的海，焦虑就变成逛地图。

## 用法三步

1. **盘岛**：列出你的全部空间（或全部能力链），按域分组，一座岛一个地标；先只标真实存在的，别为了好看编桥。
2. **记桥与航线**：用 [templates/island-map-data.json](templates/island-map-data.json) 的数据模型记每座桥/每条链的状态与证据；没桥的标孤岛，没通的标未通，诚实优先。
3. **巡视二选**：让智能体定期巡视只提名候选桥/候选链，你用「收录 / 不再推」拍板；点完按钮灰化、留撤销，不弹窗、不刷屏。也可以把 [templates/agent-prompt.md](templates/agent-prompt.md) 连同本仓库交给你的智能体，让它照着给你建一版。

## 设计思路

详见 [docs/design.md](docs/design.md)：为什么用岛不用表格、为什么每岛一个地标、航线形态如何编码状态、孤岛与候选二选如何治理、沙滩皮肤如何与地图同构。

## 常见问题

**这是什么？** 一套空间地图玩法与模板：内层空间群岛（岛=空间、桥=真实联系、孤岛=没桥的空间），外层能力岛（岛=能力链、航线形态=已通/半通/搁置/未通），共用 Muse空间沙滩皮肤与「收录 / 不再推」二选治理。方法与数据模型开源，真实空间清单与数据不在包内。

**Muse空间沙滩皮肤和空间地图是什么关系？** 沙滩皮肤是视觉与交互层（配色、留白、吉祥物、静默成功），空间地图是结构层（岛、桥、航线、孤岛、候选）。皮肤让地图不像后台，地图让皮肤不只是好看。

**适合谁？** 空间越建越多、开始记不清谁连着谁的个人 AI 重度用户；想把个人系统做成可探索世界、又不想维护一张枯燥关系表的独立开发者。空间少于十个时先别建地图，列表就够了。

**和直接让 AI 画一张关系图有什么区别？** 关系图画完就过期。这套玩法的关键是活的治理：巡视只提名、你二选、被否永不再推、状态诚实标注、桥带证据与维护人。图是结果，治理是本体。

**免费吗？** 个人使用免费：代码与模板 AGPL-3.0，文档与自有设计 CC BY-NC-SA 4.0。闭源或商业使用需单独购买商业授权，见 [COMMERCIAL.md](COMMERCIAL.md)。

**怎么开始？** 三步：盘岛、按模板记桥与航线、巡视二选。或把 templates/agent-prompt.md 交给你的智能体照着建。

**怎么联系作者？** 作者不公开个人邮箱。日常问题在本仓库开议题（Issue）或参与讨论（Discussions）；商业授权见 [COMMERCIAL.md](COMMERCIAL.md)。

**可以赞助吗？** 可以，¥1 起一次性支持（爱发电，即将开放）。核心功能不锁，赞助不等于商业授权。

## English Summary

Space Island Map is a space-map playbook on a beach skin for personal AI workspaces: an inner archipelago where each space is an island, real connections are bridges, and bridgeless spaces surface as lone islands; plus an outer ring of capability islands where each agent-to-system chain is an island and the route itself encodes status — golden and sailing when connected, fading when partial, anchored when parked, lost in fog when not connected. Patrols only nominate candidate bridges; you decide with a two-choice veto (collect / never show again). Personal use is free under AGPL-3.0 (code and templates) and CC BY-NC-SA 4.0 (docs and design); commercial use needs a separate license. Unofficial community project, not affiliated with Meta or Muse.

## 许可证

- 代码与模板：[GNU AGPL-3.0](LICENSE)。个人免费使用、修改、分享；衍生与网络服务须同许可证开源并保留版权声明。闭源或商业使用见 [COMMERCIAL.md](COMMERCIAL.md)。
- 文档与自有设计（`docs/`、`assets/`）：CC BY-NC-SA 4.0，非商用、署名、衍生同条款分享。

版权归 Tan (@helix1998) 所有。项目名与标识的使用见 [TRADEMARK.md](TRADEMARK.md)。

## 赞助与商业授权

欢迎 ¥1 起一次性支持（爱发电，即将开放）：¥1 贝壳、¥2 海风、¥3 椰青、¥5 椰子水、¥6 遮阳伞、¥8.8 创始沙滩椅、¥18.8 创始冲浪板。赞助不等于商业授权；闭源或商业使用请按 [COMMERCIAL.md](COMMERCIAL.md) 联系。

## 非官方声明

非官方声明：本项目是个人独立项目，与 Meta 及 Muse 官方无关，未获得其背书；文中产品名仅用于说明适用场景，其商标归各自权利方所有。

---

Created by Tan (@helix1998) — Space Island Map

## 星标增长

[![Star History Chart](https://api.star-history.com/svg?repos=helix1998/space-island-map&type=Date)](https://star-history.com/#helix1998/space-island-map&Date)

## 同体系其他项目 More from the beach

这一套是同一个沙滩皮肤体系的几个公开项目，按需要逛，不用全装：想找灵感先看72种玩法，想整套换皮肤看 Helix Beach OS，只缺一个空间就挑下面对应的单个模板。

- [Muse 的72种玩法](https://github.com/helix1998/muse-72-ways) — 72个一句话看懂、复制就能建的空间玩法，先玩一个
- [Muse 72 配套技能](https://github.com/helix1998/muse-72-skills) — 72种玩法逐条配套技能，装一个，你的 Muse 就知道怎么做、守什么边界、怎么验收
- [Helix Beach OS](https://github.com/helix1998/helix-beach-os) — 整套沙滩皮肤与治理方法：从容预算、静默成功、二选否定权、季节模式
- [有事起奏](https://github.com/helix1998/court-approve) — 审批空间：大事带明细一处批完，没事退朝
- [百选三](https://github.com/helix1998/top3-of-100) — 从100个候选只选3个，并写清与另外97个的不同
- [电子魏征](https://github.com/helix1998/wei-zheng-watch) — 监督谏官：毒舌挑毛病，防规矩被悄悄侵蚀
- [沙滩办公室](https://github.com/helix1998/beach-office-3d) — 谁在干活一眼看：忙撑伞、闲躺椅
- [蜂群空间](https://github.com/helix1998/swarm-spaces) — 群体智能联动，信息素达阈值才上报
- [提问热力图](https://github.com/helix1998/question-heatmap) — 看见自己的提问节奏与好奇心

非官方社区项目，与 Meta 及 Muse 官方无关。
