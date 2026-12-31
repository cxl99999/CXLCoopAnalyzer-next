# CXL Coop Analyzer

| [English](README.md) | **简体中文** | [版本说明](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.30.20#user-content-cca-20261230-20-zh) | [下载 Windows x64 版](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/download/v2026.12.30.20/CXLCoopAnalyzer_2026.12.30.20.zip) |
| :---: | :---: | :---: | :---: |

**免费使用，绿色免安装，不修改任何游戏内数据。**

CXL Coop Analyzer（CCA）是《星际争霸 II》合作任务的录像分析和局内叠加层工具。完整解压后即可运行。CCA 读取本机对局数据，在独立悬浮窗显示双方表现。不修改游戏文件或局内数值，不向游戏注入代码，不读写游戏进程内存，不代替玩家操作。

同一份 Windows 便携包提供中英文界面和语音。首次启动可选择语言，之后可在主窗口左下角随时切换。

[界面实览](#user-content-screenshots) · [蓝奏云备用下载](https://wwauj.lanzouc.com/b01jtng6pg)（密码 `h6mn`） · [主页](https://cxlcoop.com) · [合作贡献排行榜](https://rank.cxlcoop.com) · [全部版本](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases)

## 2026.12.30.20 更新

**红点会显示 Tier。**T1 到 T7 表示下一波兵种的科技档，数值来自 15 张图的任务脚本。

**语音提前播报。**红点提醒说完时还剩约 15 个游戏秒，升级提醒说完时还剩约 5 秒。

**设置更好找。**设置分成 8 个区，左侧可以直接开关实时伤害、红点与提醒、语音播报和开局指引。浮窗都留在屏幕右侧。

**检测不到对局时会说明原因。**如果星际要用的端口被别的程序占用，CCA 会写出是哪个程序，以及该怎么办。

**更新不再只靠 GitHub。**发现新版后点「立即更新」。连不上 GitHub 时，CCA 会改从自己的备用站 dl.cxlcoop.com 下载。核对 SHA-256 后才替换文件并重启，任何一步失败都会保留现有文件。

**更新时能看到进度。**进度条会显示已下载大小和百分比，直到 CCA 重启。

### 2026.12.30.15 新增

**进图就认出指挥官和地图。**开局约 1 秒就能显示双方指挥官、威望和地图，以前要等约 30 个游戏秒。

**红点倒计时会跟着本局进度走。**15 张地图的进攻时间和方向都对照任务脚本重新核对过。净网行动、熔火危机、升格之链和亡者之夜的倒计时会随任务进度变化。有些波次出兵时才随机选方向，CCA 会列出候选。

**支持两人选不同难度。**CCA 会读出两个难度，按每一波自己的规则判断，已在一局困难加普通的营救矿工里核对。休闲和普通难度的时间大多来自任务脚本，还没有对局核对。

失败的对局也能保留实时伤害，开局认出的本人指挥官也不会中途丢掉。新点的升级最多要 30 个游戏秒才会显示。启动游戏后的第一局，如果双方是同种族指挥官，仍可能分不清本人，请在设置里手动选择。

### 2026.12.30.7 新增

开局面板上多了一个写着快捷键的「精简 / 完整」按钮。对局中直接点它，或按 **Ctrl+Alt+B**，就能在两种面板之间切换。不用进入「可交互」模式。只有按钮接收鼠标，面板其余部分仍然鼠标穿透。选择会保存。

新装默认使用 **Modern CCA**，「快速上手」里的 25 项局内辅助默认开启，可以逐项关闭。赛后自动计算伤害、设备统计、对局上传和错误报告仍然默认关闭，需要自己打开。

按 **Ctrl+]** 一键收起或恢复实时统计和战术面板。按 **Ctrl+Alt+L** 摆放四块面板，不用进入对局也能调。三种布局的队友卡片都会显示估算范围条和平均击杀占比条。

出兵建议在针对已确认敌方编队的建议旁边保留一条通用阵容。语音报秒会扣除前导短句占用的时间。「帮助队友（治疗/护盾）」只计作用在队友单位上的效果，无法归属时留空。

### 自 2026.12.29.3 起

单屏默认显示双方累计伤害、收到的恢复量，以及当前指挥官的开局动作和下一步。关掉「精简伤害浮窗」或「精简开局建议」即可单独展开对应面板。

扩展桌面下，CCA 优先选择游戏所在屏以外的显示器，也可在「设置 → 叠加层 → 显示器」指定屏幕。拔掉后自动切回可用屏幕。在「可交互」模式下可拖动两个浮窗，位置会分别保存。

18 位指挥官共有 72 套出兵思路。升级播报配有金色提示条，重要任务支持离线报秒，语音默认跟随 SC2 已保存的主音量。

## 开始使用

1. 从托盘退出旧版，从[本次发布页](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.30.20#user-content-cca-20261230-20-zh)下载 **CXLCoopAnalyzer_2026.12.30.20.zip**。请在 Assets 中选择 Windows 便携包。
2. 完整解压到新文件夹，运行 `CXLCoopAnalyzer.exe`。同目录的 `cca-backend.exe` 是分析引擎，请一并保留。语音已内置在程序里，包里不再有单独的 `Voices` 文件夹。需要 Windows 10 或 11 x64 和 Microsoft Edge WebView2。免安装，无需 Python。
3. 「快速上手」默认选中 Modern CCA，也可以换成 Classic CCA 或 Old SCO。面板和提醒随时可单独开关。「语音与试听 → 按种族播报」支持分别试听中英文，局中跟随界面语言。
4. 进入任务前打开 CCA，保持运行到结算。升级时只更换程序文件，本机设置与历史保存在 `%LOCALAPPDATA%\CXLCoopAnalyzer`。

默认情况下，点击主窗口的 **×** 会将 CCA 最小化到系统托盘，程序继续在后台运行。单击托盘图标恢复窗口，右键选择「退出」关闭程序。升级保留原有设置。从 2026.12.30.10 起，可以在 CCA 里点「立即更新」升级，更早的版本需要手动安装一次。

若 Windows 提示未知发布者，请核对发布页列出的 ZIP 文件 SHA-256。从 2026.12.29.3 起，内置更新检查指向[本仓库发布页](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/latest)。从 2026.12.30.20 起，连不上 GitHub 时会改问 dl.cxlcoop.com。

<a id="screenshots"></a>

## 界面实览

以下截图来自 **2026.12.29.3**，点击图片可放大。下面用凯瑞甘的开局对照精简和展开后的浮窗。2026.12.30.7 起，开局面板上还多了「精简 / 完整」按钮。

### 单屏精简

两步开局和双方累计伤害、收到的恢复常驻在屏幕边缘。这张示例关闭了出兵建议，把列车预警提前量设为 45 秒。

<p align="center"><a href="docs/screenshots/zh/compact.png"><img src="docs/screenshots/zh/compact.png" alt="左侧列出凯瑞甘当前和下一步开局操作，右侧显示双方累计伤害、收到的恢复和列车倒计时。"></a></p>

### 展开详情

单屏也能分别展开两个面板。展开计分可看近 30 秒伤害、承伤和击杀，按需显示矿气和战损估算。文字提醒保持简短，泰凯斯手雷等技能计分只在明细和复盘中显示。

<p align="center"><a href="docs/screenshots/zh/expanded.png"><img src="docs/screenshots/zh/expanded.png" alt="凯瑞甘开局时间和阿巴瑟战术建议，旁边显示双方近 30 秒伤害、击杀、承伤、矿气和列车倒计时。"></a></p>

### 移动面板

按 **Ctrl+Alt+L**，或在「对局」页及「设置 → 叠加层」中点「编辑布局」。拖动面板即可移动，鼠标指向面板时滚动滚轮可缩放，按住 Shift 拖动可一起移动所有面板。双击拖动条可复位单个面板。再按一次 **Ctrl+Alt+L** 锁定布局，恢复鼠标穿透。也可以在「对局」页把「穿透模式」切到「可交互」，按住面板标题或正文拖动。

<p align="center"><a href="docs/screenshots/zh/interactive.png"><img src="docs/screenshots/zh/interactive.png" alt="计分面板顶部的拖动条已高亮，可双击复位或点击穿透。"></a></p>

### 霍纳与汉 P1 · 混沌模范夫妻

在「设置 → 局内定时提醒 → 指挥官升级与出兵思路」选择霍纳与汉 P1。先用磁力雷拦路，再用收割者配合恶火压进。切换预览不会改变本局设置。

<p align="center"><a href="docs/screenshots/zh/army.png"><img src="docs/screenshots/zh/army.png" alt="霍纳与汉 P1 出兵思路，展示收割者与恶火的搭配、对空选择及威望注意事项" width="680"></a></p>

### 2026.12.29.2 旧版截图

以下 21 张截图来自更早的版本。旧版局内面板仅供对照，新版样式见上方四图。示例使用模拟对局、脱敏录像或虚构玩家名。

<details>
<summary><strong>2026.12.29.2 旧版局内浮窗 · 伤害、装备和提醒</strong></summary>

伤害浮窗展示湮灭快车 25:30 的读数。装备和攻势提醒分别演示不同场景。

| **双人实时伤害** | **装备建议与任务提醒** |
| :---: | :---: |
| <a href="docs/screenshots/zh/live.png"><img src="docs/screenshots/zh/live.png" alt="湮灭快车 25:30，泰凯斯和凯拉克斯的累计伤害、承伤与收到恢复"></a> | <a href="docs/screenshots/zh/gear.png"><img src="docs/screenshots/zh/gear.png" alt="天狼星和萨姆的装备建议及护甲研究进度"></a><br><a href="docs/screenshots/zh/alerts.png"><img src="docs/screenshots/zh/alerts.png" alt="黑暗因子下的攻势预警与上路列车计时"></a> |

</details>

<details>
<summary><strong>三套结算布局 · 同一场模拟对局</strong></summary>

| **Modern CCA** | **Classic CCA** | **Old SCO** |
|:---:|:---:|:---:|
| <a href="docs/screenshots/zh/modern.png"><img src="docs/screenshots/zh/modern.png" alt="Modern CCA · 双方数据分区对照，附最后一次有效采样"></a> | <a href="docs/screenshots/zh/classic.png"><img src="docs/screenshots/zh/classic.png" alt="Classic CCA · 经典三栏对照"></a> | <a href="docs/screenshots/zh/sco.png"><img src="docs/screenshots/zh/sco.png" alt="Old SCO · 顶部击杀占比条，纵排单位列表"></a> |

</details>

<details>
<summary><strong>2026.12.29.2 旧版开局面板与指挥官升级</strong></summary>

**凯瑞甘开局，阿巴瑟担任顾问。查看挨打杯群打码实局的建营与出兵顺序。**

<p align="center"><a href="docs/screenshots/zh/opening.png"><img src="docs/screenshots/zh/opening.png" alt="凯瑞甘开局，阿巴瑟担任顾问。查看挨打杯群打码实局的建营与出兵顺序。" width="370"></a></p>

**泰凯斯 P2 · 基础攻防、专属科技和威望建议**

<p align="center"><a href="docs/screenshots/zh/upgrade.png"><img src="docs/screenshots/zh/upgrade.png" alt="泰凯斯 P2 · 基础攻防、专属科技和威望建议" width="680"></a></p>

</details>

<details>
<summary><strong>敌军编队与突变跟踪</strong></summary>

**对局情报 · 按已见兵种和因子筛选编队与周常**

<p align="center"><a href="docs/screenshots/zh/intel.png"><img src="docs/screenshots/zh/intel.png" alt="对局情报 · 按已见兵种和因子筛选编队与周常"></a></p>

**突变跟踪 · 核对本局已识别因子和下个事件，逐项校时**

<p align="center"><a href="docs/screenshots/zh/mutations.png"><img src="docs/screenshots/zh/mutations.png" alt="突变跟踪 · 核对本局已识别因子和下个事件，逐项校时" width="680"></a></p>

</details>

<details>
<summary><strong>伤害、队友治疗与 SCV 维修核对</strong></summary>

**对局页分列生命伤害、护盾伤害、恢复和资源存量**

<p align="center"><a href="docs/screenshots/zh/damage.png"><img src="docs/screenshots/zh/damage.png" alt="对局页分列生命伤害、护盾伤害、恢复和资源存量"></a></p>

**单局贡献明细 · 区分收到的恢复和给队友的治疗**

<p align="center"><a href="docs/screenshots/zh/effects.png"><img src="docs/screenshots/zh/effects.png" alt="单局贡献明细 · 区分收到的恢复和给队友的治疗"></a></p>

**SCV 维修速率核对 · 仅凭速率吻合不能判定维修来源**

<p align="center"><a href="docs/screenshots/zh/repair.png"><img src="docs/screenshots/zh/repair.png" alt="SCV 维修速率核对 · 仅凭速率吻合不能判定维修来源"></a></p>

</details>

<details>
<summary><strong>对局曲线、矿气目标与生产加速收益</strong></summary>

**对局曲线 · 定位自己、队友和双方合计的关键 60 秒**

<p align="center"><a href="docs/screenshots/zh/timeline.png"><img src="docs/screenshots/zh/timeline.png" alt="对局曲线 · 定位自己、队友和双方合计的关键 60 秒"></a></p>

**储备目标 · 估计矿气何时达标**

<p align="center"><a href="docs/screenshots/zh/reserve.png"><img src="docs/screenshots/zh/reserve.png" alt="储备目标 · 估计矿气何时达标"></a></p>

**诺娃与凯拉克斯 · 逐项估算时空提速、提速力场与时间波给并行队列带来的收益**

<p align="center"><a href="docs/screenshots/zh/production.png"><img src="docs/screenshots/zh/production.png" alt="诺娃与凯拉克斯 · 逐项估算时空提速、提速力场与时间波给并行队列带来的收益" width="611"></a></p>

</details>

<details>
<summary><strong>三族语音试听与首次引导</strong></summary>

**语音试听 · 选择泽拉图时，神族播报员为凯拉克斯**

<p align="center"><a href="docs/screenshots/zh/voice.png"><img src="docs/screenshots/zh/voice.png" alt="语音试听 · 选择泽拉图时，神族播报员为凯拉克斯" width="680"></a></p>

**快速上手 · 选择叠加层样式、统计和提醒**

<p align="center"><a href="docs/screenshots/zh/guide.png"><img src="docs/screenshots/zh/guide.png" alt="快速上手 · 选择叠加层样式、统计和提醒" width="536"></a></p>

</details>

<details>
<summary><strong>录像库、玩家与统计</strong></summary>

**录像库 · 选中对局查看双方指挥官与任务详情**

<p align="center"><a href="docs/screenshots/zh/games-full.png"><img src="docs/screenshots/zh/games-full.png" alt="录像库 · 选中对局查看双方指挥官与任务详情"></a></p>

**玩家 · 查看合作记录，可筛掉不足四分钟的短局**

<p align="center"><a href="docs/screenshots/zh/players.png"><img src="docs/screenshots/zh/players.png" alt="玩家 · 查看合作记录，可筛掉不足四分钟的短局"></a></p>

**统计 · 按地图对比战绩，按地区与难度筛选**

<p align="center"><a href="docs/screenshots/zh/stats.png"><img src="docs/screenshots/zh/stats.png" alt="统计 · 按地图对比战绩，按地区与难度筛选"></a></p>

</details>

## 对局中能看什么

| 想做什么 | CCA 提供的帮助 |
| --- | --- |
| 对照双方表现 | 精简浮窗并排显示累计伤害和收到的恢复，展开可看近 30 秒伤害、承伤和击杀。矿气存量与战损交换估算可单独开启。两个账号都在本机时，可手选本人槽位。 |
| 跟练开局 | **18 位指挥官、46 条路线**。跟随游戏时间，也能手动前进、后退和重练。对照多局中位时间和挨打杯群的 76 个实局示例（玩家名已打码），查看建营、出兵及 5 分钟和 8 分钟阵容。实局覆盖 52 种指挥官与威望组合，缺少样本时给通用建议。 |
| 规划科技和装备 | P0 至 P3 共 **72 种组合**都有基础攻防、专属科技和威望建议。识别到泰凯斯的亡命之徒后，根据已招募队员、已购装备和敌军编队推荐下一件装备。P2 跳过终极装备。 |
| 准备下个任务目标 | 15 张常规地图支持任务与波次计时。湮灭快车看轨道，亡者之夜看昼夜。能读到任务进度时会动态校准。**仅在「暗无天日」或「惧怕黑暗」时自动预警敌军红点。** |
| 应对敌军和突变 | 有可靠证据时自动识别敌军编队，也可按已见兵种从 19 种编队中筛选。可跟踪本局突变、单独校准某个因子，按地图、指挥官和方向添加自定义提醒。 |

### 怎样读懂数据

- **局中伤害是采样估算。** SC2 通常每 30 个游戏秒提供一次同步快照。结算卡标明最后一次有效采样时间，可能漏掉最后一段交火。大数字始终看累计伤害，想找爆发时段可在曲线中点「关键 60 秒」。
- **收到恢复记在受益方。** 斯旺修理凯拉克斯的航母时，凯拉克斯一侧的恢复会增加。若能确认唯一来源，可另列科学球等给队友的治疗。仅凭防御矩阵的记录，还不能确定实际吸收了多少伤害。
- **生产加速收益按队列累计。** 分别核对时空提速、提速力场、时间波带来的进度，支持诺娃及霍纳与汉的部分充能。十条队列可以在同一分钟里各多推进一分钟。
- **录像测伤按需开启。** 程序会在后台另启本机 SC2，分别从双方视角测量对关键目标的伤害，通常需要数分钟、约 2–5 GB 内存。也可单独核对本机战后摘要中的技能计分，这项查询无需启动游戏。

### 任务提醒和播报音量

- **72 套出兵思路。** 18 位指挥官从 P0 到 P3 都有中英文建议，包括主力、转型、对空、对地和威望注意事项。单独开启「局内出兵建议」，开局结束后仍显示简短的主力提示。
- **升级提示。** 播报升级时，金色短条会显示具体建议。按时间触发的提醒不代表你漏了升级。
- **15 张地图的任务日程。** 可查看列车、穿梭机、虚空撕裂者、昼夜、熔岩、上传和采集机器人等关键事件。能读取本局计时时按进度校准，部分时点依靠估算。需要玩家触发或信息不足的事件，可能无法提前倒计时。
- **语音报秒。** 提醒触发时若剩余 1–60 个游戏秒，可播报距发车、出兵或任务节点还有多久。实际抵达时间取决于路线。普通局静音后仍可看奖励列车、双列车等重要倒计时。仅「暗无天日」或「惧怕黑暗」会触发自动红点预警。
- **播报音量。**「设置 → 局内定时提醒 → 语音与试听」默认开启「跟随 SC2 主音量」。实际音量为 SC2 已保存的主音量乘以 CCA 的「播报比例」，游戏保存设置后生效。暂时读不到时沿用上次读数，首次没有读数则用手动值。关闭跟随后可手动调节。CCA 只读取声音设置，不改游戏音量，也不录音。

## 录像、队友与每周突变

- **对局**　下次启动自动补录 CCA 关闭期间的录像。可按日期、服务器、难度和胜负筛选，查看单位击杀、任务目标、人口、部队价值和资源采集曲线。选中一局可以重看结算叠加层，或保存透明背景 PNG。
- **队友信息**　查看共同局数、合作胜率、双方击杀占比、每分钟有效操作数（EPM）和备注。可选的 1 至 5 档相对水平只比较两人共同对局的表现，并附样本置信度。
- **玩家**　按游戏账号合并曾用名，区分同名玩家。可以纠正本人账号归属，展开玩家所在行即可查看队友卡。
- **统计 → 我的表现对比**　把自己的击杀占比和 EPM 与本机录像中使用相同指挥官的队友比较。可排除不足 4 分钟的短局，原始对局记录仍保留。
- **每周突变**　按 182 条挑战定义统计通关进度。支持中英文搜索，筛选尚未通关的挑战。仅在录像中观察到的组合单独列出。
- **残酷+**　当录像和游戏版本满足条件时，首次挑战就能复算突变因子。尚未核实的名单会标明，也能利用可选录像测量的结果交叉核对。感谢 BBX 提供种子复算算法。

## 按自己的习惯调整

**Modern CCA** 分区并排对照双方，**Classic CCA** 保留三栏布局，**Old SCO** 用顶部击杀占比条和纵向单位列表。可以调整缩放、透明度与配色，隐藏精通，或把伤害浮窗换到其他角落。若叠加层被游戏盖住，请在 SC2「选项 → 图像」中选择「窗口模式（全屏）」。

| 操作 | 用途 |
| --- | --- |
| `Ctrl+\` | 默认显示或隐藏结算叠加层 |
| `Ctrl+Alt+X` | 显示或隐藏开局面板 |
| `Ctrl+Alt+C` | 面板打开时切换路线 |
| `Ctrl+Alt+B` | 在精简和完整开局面板之间切换，和点面板上的按钮效果相同 |
| `Ctrl+]` | 一键收起或恢复实时统计和战术面板 |
| `Ctrl+Alt+L` | 编辑四块面板的布局，再按一次锁定 |
| **对局 → 穿透模式** | 切换到「可交互」后可点击和滚动面板，透明区域仍可操作游戏。 |
| **设置 → 热键 → 查看快速上手** | 重新选布局、逐项开关功能。在热键页还可设置跟练步骤、提醒校时和伤害窗快捷键。 |

| 指挥官种族 | 战术指导立绘 | 局内播报 |
| --- | --- | --- |
| 人族 | 泰凯斯 | 泰凯斯 |
| 神族 | 泽拉图 | 凯拉克斯 |
| 虫族 | 阿巴瑟 | 阿巴瑟 |

保留原有 42 条录音，新增三族中英文共 6 个离线报秒音库。CCA 在本机用 606 段 AI 合成的语音片段拼出报秒提示。可按种族试听、调音量、分类静音，也能改用系统语音或自备语音包。新安装默认打开常用局中统计、开局和提醒。最多 12 局的本机曲线历史、贡献明细、SCV 维修核对、战后摘要核对和自动录像测伤按需开启。

[查看截至 2026.12.29.2 的功能更新](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.29.2#user-content-cca-20261229-2-zh) · [回看上期 B 站实测视频](https://www.bilibili.com/video/BV1z9SwzmExh/)

## 运行原理

独立引擎读取本机游戏时钟、临时同步文件和录像。设置与历史会写入本机，开启随 Windows 启动后会配置启动项。可选的战后录像复测可能另行启动 SC2。请遵守游戏及赛事规则。

<a id="data-upload"></a>

## 数据上传

**新安装时，设备统计、对局上传、错误报告默认关闭。** 全部拒绝仍可在本机分析。在「设置 → 常规 → 数据上传与隐私」里可预览数据和修改选择。

| 项目 | 授权后可能发送的内容 |
| --- | --- |
| 设备和使用统计 | 软件与系统版本、显示和硬件概况、部分设置、使用摘要，以及本机星际 II 账号的编号、昵称、曾用名和地区。 |
| 对局记录 | 符合条件的历史和新官方合作对局摘要。可含对局时间、地图、胜负、难度、因子、指挥官、等级、威望、精通、APM、击杀、无操作时长、离开时间，以及**双方账号编号和名字**。 |
| 错误报告 | 单独开启后提交错误诊断。也可以在反馈页主动发送问题，发送前请检查所附截图。 |

设备和对局记录通过 HTTPS 发往 `https://api.cxlcoop.com`，加载和游戏进行中暂停。这两项上传不含录像文件、聊天、玩家备注、文件路径、Windows 用户名、电脑名、硬件序列号、MAC 地址和热键组合。

贡献排行榜使用授权上传的战绩。**排行榜匿名只隐藏展示的昵称。** 已授权上传的记录仍可能包含昵称和账号编号。此偏好在开启设备统计后同步。 队友也可能独立上传同一局。可随时关闭任一项，或点击「停止上传并删除我已上传的数据」，请求删除本次安装上传的内容。其他玩家上传时引用的记录可能保留。更新检查和手动反馈各自独立。

## 版本沿革

旧版 CCA 源自 FluffyMaguro 的 StarCraft II Co-op Overlay（SCO），采用 GPL-3.0 许可，现已停止分发。新版使用独立的 Rust 分析引擎，适用[本版许可](LICENSE.txt)。升级请完整解压到新目录，旧版的 Python 运行目录无需复制过来。

## 分发与反馈

请通过程序内「反馈」报告问题，可粘贴或附加最多三张截图。涉及数字时，附上地图、双方指挥官和游戏时间，便于核对。

本仓库提供可免费下载的 Windows 程序和文档。CCA 采用专有许可。请参阅[许可](LICENSE.txt)和[第三方声明](THIRD_PARTY_NOTICES.md)。语音均在本机播放，原有 42 条提醒中，36 条由 AI 合成，6 条使用游戏原声或处理版。新增报秒片段均由 AI 合成。第三方素材权利归原权利人所有。《星际争霸 II》及相关名称、美术资源归暴雪娱乐所有。CCA 独立开发，未获暴雪官方背书。
