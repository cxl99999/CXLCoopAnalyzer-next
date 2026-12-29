# CXL Coop Analyzer

| **English** | [简体中文](README.zh-CN.md) | [Release notes](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.29.2#user-content-cca-20261229-2-en) | [Download for Windows x64](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/download/v2026.12.29.2/CXLCoopAnalyzer_2026.12.29.2.zip) |
| :---: | :---: | :---: | :---: |

**Free to use. Portable. No changes to in-game data.**

CXL Coop Analyzer (CCA) helps you review StarCraft II Co-op replays and compare both commanders during a mission. Extract the ZIP and launch the app. CCA reads local match data and displays it in a separate overlay. It does not change game files or in-game values, inject code, access SC2 process memory or issue orders for you.

The Windows package includes both English and Simplified Chinese. Choose **English** at startup or click **EN** in the lower left to switch languages.

[Website](https://cxlcoop.com) · [Contribution rankings](https://rank.cxlcoop.com) · [All releases](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases)

## Start playing

1. Close any earlier copy. Download **CXLCoopAnalyzer_2026.12.29.2.zip** from [this release](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.29.2). The automatic source archives contain documentation only.
2. Extract the entire ZIP to a new folder. Run `CXLCoopAnalyzer.exe`. Keep the companion engine `cca-backend.exe` and the `Voices` folder beside it. Windows 10 or 11 x64 and Microsoft Edge WebView2 are required. No installer or Python is needed.
3. In **Quick start**, choose Modern CCA, Classic CCA or Old SCO. You can turn off individual panels and reminders at any time. **Voice & preview → Race voices** lets you preview both languages. In a match the voice follows the interface language.
4. Start CCA before a mission and leave it open through the results screen. Local settings and history stay in `%LOCALAPPDATA%\CXLCoopAnalyzer` when you replace the program files.

This build is unsigned. If Windows reports an unknown publisher, verify the ZIP against the SHA-256 on the release page. The in-app update checker still tracks the original repository. For the latest builds in this series, use [this repository’s releases](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/latest).

## What to try

- **Inside a mission** · Compare damage dealt and taken, recovery received, and resources. SC2 usually supplies snapshots every 30 seconds of game time. Check the timestamp on the results card because the last sample can precede the end of the mission.
- **Opening practice** · Follow the game clock or step through a build manually. Use Ctrl+Alt+X to toggle the panel and Ctrl+Alt+C to change routes, unless you have remapped them. Advice covers 18 commanders, their prestiges and upgrades.
- **Alerts** · Tychus speaks for Terran, Karax for Protoss and Abathur for Zerg. Automatic attack warnings require Darkness or Afraid of the Dark. Objective timers, mutator tracking and custom timers work independently.
- **After a game** · Scrub a timeline, compare matches, inspect ally contributions, and estimate production time saved. Check weekly mutations, player history, and reconstructed Brutal+ mutators. BBX contributed the Brutal+ seed reconstruction algorithm.

## How it works

A separate engine analyzes replays, SC2’s local game clock and temporary sync files. Settings and match history stay in your Windows profile. Enabling Start with Windows changes your startup settings. Optional post-game replay analysis may launch SC2 separately. Follow the rules of your game and any event you enter.

<a id="data-upload-english"></a>

## Data upload

**Device statistics, match uploads and error reporting are off by default on a fresh install.** You can decline all three and continue using local analysis. Use **Settings → General → Data upload and privacy** to preview the data and change your choices.

| Choice | What it shares if enabled |
| --- | --- |
| Device and usage statistics | App and OS versions, display and hardware details, selected settings, usage summaries, and local SC2 account IDs, names, previous names and regions. |
| Match records | Eligible past and new official co-op match summaries. These may include match time, mission, outcome, difficulty, mutators, commanders, levels, prestige, mastery, APM, kills, idle time, departure time and **both players’ account IDs and names**. |
| Error reports | Diagnostic reports if you enable them separately. You can also send feedback manually. Review any screenshots before sending. |

Device and match uploads go to `https://api.cxlcoop.com` over HTTPS and pause while loading or playing. Those uploads exclude replay files, chat, player notes, file paths, Windows usernames, computer names, hardware serial numbers, MAC addresses and hotkeys.

The contribution ranking uses uploaded match records. **Ranking anonymity changes what people see.** An ally may independently submit the same match. You can turn off either upload or use **Stop uploading and delete my data** to request removal of this installation’s uploads. Records referenced by other players may remain. Update checks and manual feedback are separate.

## Distribution and support

Use **Feedback** in the app for reports. Include the mission, commanders and game time if a number looks wrong.

This repository hosts the Windows builds and documentation. CCA is free to use under a proprietary license. See [License](LICENSE.txt) and [Third-party notices](THIRD_PARTY_NOTICES.md). Voice playback is local. Of the 42 alerts, 36 are AI-generated and six use original or processed game recordings. Please respect the rights of the original creators. StarCraft II and its names and artwork belong to Blizzard Entertainment. CCA is independent and has no Blizzard endorsement.
