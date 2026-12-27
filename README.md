# CXL Coop Analyzer

星际争霸 II 合作模式的录像分析工具和游戏内叠加层。免费使用。
A replay analyzer and in-game overlay for StarCraft II co-op. Free to use.

- 主页 Homepage: <https://cxlcoop.com>
- 合作贡献排行榜 Contribution ranking: <https://rank.cxlcoop.com>
- 下载 Download: [Releases](https://github.com/cxl99999/CXLCoopAnalyzer/releases/latest)

这个仓库只放说明和安装包，不含源代码。程序是专有软件，见 [LICENSE.txt](LICENSE.txt) 和 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
This repository holds the notes and the packages only, no source code. The program is proprietary; see the two files above.

残酷+ 种子复算算法由 BBX 提供。 The Brutal+ seed reconstruction algorithm is provided by BBX.

## 中文

### 安装

1. 在 [Releases](https://github.com/cxl99999/CXLCoopAnalyzer/releases/latest) 下载最新的 zip。
2. 解压到任意文件夹，运行 `CXLCoopAnalyzer.exe`。不需要安装，也不需要 Python。
3. 需要 Windows 10 或 11 和 WebView2 运行时（Windows 11 自带）。
4. 升级时解压新包覆盖旧文件即可。数据在 `%LOCALAPPDATA%\CXLCoopAnalyzer\`，升级不会删除。

程序没有代码签名，第一次运行时 Windows 可能提示“未知发布者”，选择“仍要运行”。

### 功能

- 对局列表、统计、每周突变进度、玩家记录。
- 游戏内叠加层：对局结束后的数据卡片、队友概览、开局流程提示。
- 残酷+ 突变因子复算和深度复核。
- 中文和英文界面。

<a id="data-upload"></a>
### 数据上传

**两项上传默认都是关闭的。** 第一次启动时程序会问一次，可以只开一项、都开或都不开。关掉提示或按 Esc 等于都不开。不上传也能正常使用。

- **设备与使用统计**：程序版本、Windows 版本、显示器分辨率和缩放、CPU 和显卡名称、内存（取整到 GB）、部分设置、启动耗时、错误次数，以及本机的星际争霸 II 账号（账号编号、名字、地区）。每个版本每天最多一次。
- **对局记录**：官方合作模式对局的摘要，包括地图、结果、时长、难度、突变因子、双方指挥官、等级、威望、精通、APM、击杀，以及**你和队友的账号编号和名字**。自定义地图和非合作对局不上传。

**排行榜**：上传的对局记录会用于公开的贡献排行榜 rank.cxlcoop.com。不开启上传，你就不会以你的名字出现在排行榜上；但队友上传的对局里仍然包含你的数据。开启上传后也可以打开“在排行榜上匿名”。

**不会上传**：录像文件、聊天内容、玩家备注、文件路径、Windows 用户名、电脑名、硬件序列号、MAC 地址、热键组合。

上传走 HTTPS 发到 `https://api.cxlcoop.com`（Cloudflare），加载和游戏进行中暂停。服务器只记录国家或地区代码，不保存 IP 地址。

在 **设置 → 常规 → 数据上传** 里可以：预览将要发送的内容；随时关掉任一项；选择“停止上传并删除我的数据”，从服务器删除你上传的内容。被其他玩家的上传引用到的对局和账号可能保留。

更新检查和反馈与这两项无关：更新检查只读取本仓库的发布信息；反馈只有在你点“发送”时才发出。

### 反馈

程序里的“反馈”页可以直接发给作者。

## English

### Install

1. Download the latest zip from [Releases](https://github.com/cxl99999/CXLCoopAnalyzer/releases/latest).
2. Extract it anywhere and run `CXLCoopAnalyzer.exe`. No installer, no Python.
3. Requires Windows 10 or 11 and the WebView2 runtime (included in Windows 11).
4. To upgrade, extract the new package over the old files. Your data stays in `%LOCALAPPDATA%\CXLCoopAnalyzer\`.

The program is not code-signed. Windows may show an “unknown publisher” prompt on first run; choose “Run anyway”.

### Features

- Games list, statistics, weekly mutation progress, player records.
- In-game overlay: post-game card, ally summary, opening build-order panel.
- Brutal+ mutator reconstruction and deep review.
- English and Chinese interface.

### Data upload (English)

**Both options are off by default.** The app asks once on first launch. You can choose either, both or neither. Closing the prompt or pressing Esc leaves both off. The analyzer works without sharing data.

- **Device and usage statistics**: app version, Windows version, display resolution and scaling, CPU and GPU names, memory rounded to whole GB, some settings, start-up times, error counts, and the local StarCraft II accounts (account IDs, names, regions). At most once per day per app version.
- **Match records**: summaries of official co-op games, including map, result, duration, difficulty, mutators, both commanders, level, prestige, mastery, APM, kills, and **the account IDs and names of you and your ally**. Custom maps and non-co-op games are excluded.

**Ranking**: uploaded matches are used for the public contribution ranking at rank.cxlcoop.com. Without uploads you will not appear by name on the ranking; matches uploaded by a teammate still contain your data. With uploads on, you can also choose to be anonymous on the ranking.

**Never uploaded**: replay files, chat, player notes, file paths, Windows user names, computer names, hardware serial numbers, MAC addresses, hotkey combinations.

Uploads go to `https://api.cxlcoop.com` (Cloudflare) over HTTPS and pause during loading and play. The service records a country or region code and does not store your IP address.

Under **Settings → General → Data upload** you can preview what would be sent, turn either option off at any time, or choose “Stop uploading and delete my data” to remove your uploads from the server. Matches and accounts that other players' uploads still reference may remain.

The update check and feedback are independent of these options: the update check only reads this repository's release information; feedback is sent only when you press Send.

### Feedback

Use the Feedback page inside the program.

---

StarCraft II and its artwork, icons and names are property of Blizzard Entertainment. This program is not affiliated with or endorsed by Blizzard Entertainment.
