# CXL Coop Analyzer

| **English** | [简体中文](README.zh-CN.md) | [Release notes](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.30.35#user-content-cca-20261230-35-en) | [Download from Google Drive](https://drive.google.com/drive/folders/1gxvq0c9P5Z5rAfXm7b7Y77GtOoS0Gibh) |
| :---: | :---: | :---: | :---: |

**Free to use. Portable. No changes to in-game data.**

CXL Coop Analyzer (CCA) helps you review StarCraft II Co-op replays and compare both commanders during a mission. Extract the ZIP and launch the app. CCA reads local match data and displays it in a separate overlay. It does not change game files or in-game values, inject code, access SC2 process memory or issue orders for you.

CCA speaks all twelve languages of the StarCraft II client: English, 简体中文, 繁體中文, 한국어, Русский, Español, Español (LatAm), Deutsch, Français, Polski, Português (Brasil) and Italiano. Choose yours at the first start or with the globe at the top left. Voice alerts are in English and Chinese; the other languages use the English voices.

[Screenshots](#user-content-screenshots) · [Backup download on GitHub](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/download/v2026.12.30.35/CXLCoopAnalyzer_2026.12.30.35.zip) · [Website](https://cxlcoop.com) · [Contribution rankings](https://rank.cxlcoop.com) · [All releases](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases)

## What’s new in 2026.12.30.35

**Every language of the StarCraft II client.** Polish, Brazilian Portuguese, Italian and Latin American Spanish are new, which makes twelve. Names come from the official client. The list at the top left now has a search box.

**Tell us if a translation sounds wrong.** Except in English and Simplified Chinese, parts of the interface are machine-translated. Use the Feedback page, and leave your email address or Discord name if you would like an answer.

### New in 2026.12.30.34

**Six more languages.** Traditional Chinese, Korean, Russian, Spanish, German and French join English and Simplified Chinese. Use the globe at the top left of the window. Names of commanders, maps, units and mutators are the official ones of your StarCraft II client.

**Wave forecasts for every client language.** CCA recognized the map and the enemy army only in English and Simplified Chinese games. It now knows their names in all twelve client languages. This was tested with the official names, not yet in a live match with each client.

### New in 2026.12.30.33

**CCA checks for updates at every start,** then every six hours. If nothing answers, it tries again a few times. “Later” hides the notice until the next start.

**A Windows notification when the window isn’t open.** If CCA is minimized or in the tray, Windows announces a new version, but not during a match or over a full-screen program. Nothing is downloaded until you select Update now.

### Changed in 2026.12.30.32

**If an update fails, the faster page opens.** Updates come from the fastest source in both languages. If one can’t be installed, CCA opens the faster of GitHub and Gitee, whichever language you use.

**Both download buttons are always there.** The update notice offers GitHub and Gitee side by side, also after a failed check. Both have the same package.

### Added in 2026.12.30.30

**Updates come from the fastest source for you.** CCA starts GitHub, Gitee and Cloudflare together, compares them for about four seconds and continues with the one that will finish first. If it slows down or stops, CCA switches. Gitee is hosted in mainland China and works there without a VPN. From 2026.12.30.29 or older, this one update still downloads the old way.

### Added in 2026.12.30.29

**Updates no longer wait for the match to end.** Select Update now during a match and CCA installs the new version and restarts. Nothing is downloaded until you select it.

**Sides as clock positions, if you like.** In Settings → Match reminders the overlay can write “7 o’clock” instead of “SW”, or both.

### Changed in 2026.12.30.28

**No more browser menu on the overlay.** Right-clicking a panel no longer opens a menu with Back, Refresh and Print. Panels still move with the left button in Interactive mode.

**“Pass through” stays on.** Switching between Brief and Full no longer brings Interactive mode back. The first drag after turning Interactive mode on now works too.

### Added in 2026.12.30.27

**Enemy drops get their own warning.** On Temple of the Past and Dead of Night, some enemies land by drop pod without the usual red marker. CCA shows them as “Drop” in purple, with the place, a countdown and a voice alert.

**Saved overlay pictures have no empty space.** The PNG ends at the panels, and the background stays transparent.

### Added in 2026.12.30.25

**The overlay comes back in exclusive fullscreen.** After Alt+Tab it returns within about a second, and the game keeps the screen.

**The enemy army stands out, with the units to watch.** The composition has its own color. Below it are the dangerous units and the tier that brings them, such as High Templar, Ultralisks and Ghosts.

**Two openings, economy or tech.** Tychus P2, Alarak P3, Zagara P3, Karax P3, Nova P1, Raynor P1 and Artanis P3 have both. By default CCA follows how you play. You can fix one in Settings.

**Army advice fits your prestige and your progress.** It names units you can already build and leaves out upgrades you have finished.

**Objectives update when something changes.** Clear one early and the next appears right away.

**Less talking about mutators.** Each mutator is announced once per match. Settings can change that to every time or never. Upgrade calls end with about 10 game seconds left.

### Added in 2026.12.30.20

Attack waves show their tier, T1 to T7, taken from the scripts of all 15 missions. An attack warning ends with about 15 game seconds left. Settings are sorted into groups, and the sidebar has switches for live damage, attack waves, voice and the opening guide.

If another program uses the port StarCraft II needs, CCA names it and tells you what to do.

When a newer version is found, click **Update now**. CCA compares GitHub, Gitee and Cloudflare (dl.cxlcoop.com and cca-download.pages.dev) and downloads from the one that will finish first. It checks the SHA-256, replaces its own files and restarts. If a step fails, your current files stay in place. A progress bar shows the size and percentage.

### Added in 2026.12.30.15

**Know who you’re playing and where within seconds.** CCA shows both commanders, their prestiges and the mission about a second into the match. This used to take about 30 game seconds.

**Attack timers follow your match.** Wave times and directions were rechecked on all 15 missions against each mission’s script. On Malwarfare, The Vermillion Problem, Chain of Ascension and Dead of Night, the countdown moves with the mission’s progress. When the game picks a side only at launch, CCA lists the possible sides.

**You and your ally can pick different difficulties.** CCA reads both and applies the rule each wave uses. This was checked in a Hard and Normal match on Miner Evacuation. Most Casual and Normal schedules come from the mission scripts and haven’t been checked in matches yet.

Lost matches keep their live damage, and CCA no longer forgets which commander is yours partway through. A new upgrade can take up to 30 game seconds to appear. If both players use commanders of the same race, CCA may not tell them apart in the first match after you start the game. If so, pick yours in Settings.

### Added in 2026.12.30.7

The opening panel now has a **Brief / Full** button with its shortcut written on it. Click it during a match or press **Ctrl+Alt+B**. You don’t need Interactive mode. Only the button takes the mouse, and the rest of the panel stays click-through. CCA saves your choice.

**Modern CCA** is the default layout on a fresh install, and the 25 in-game options in Quick start are on by default. Turn off any you don’t need. Automatic replay measurement, device statistics, match uploads and error reports stay off until you enable them.

Press **Ctrl+]** to hide or restore live stats and tactics together. Press **Ctrl+Alt+L** to arrange the four panels, even before a match. The ally card shows the estimate band and average kill-share bar in all three layouts.

Army tips keep a general recommendation next to the advice for the confirmed enemy composition. Voice countdowns allow for the time it takes to say the opening phrase. **Ally healing & shields** counts only effects that land on your ally’s units and stays blank when CCA can’t attribute them.

### Since 2026.12.29.3

On one screen, the compact panels show both players’ damage and recovery totals plus your commander’s current and next opening steps. Turn off **Compact damage panel** or **Compact opening panel** to expand either one.

CCA prefers a second screen and remembers where you drag each panel in **Interactive** mode. Choose a display under **Settings → Panels and layout → Monitor**. If you unplug it, CCA switches to an available screen.

Browse 72 army guides for all 18 commanders. A gold banner highlights upgrade suggestions. Offline voice alerts announce the time left until key mission events and follow SC2’s saved master volume by default.

## Start playing

1. Quit any earlier copy from the system tray. Download **CXLCoopAnalyzer_2026.12.30.35.zip** from [Google Drive](https://drive.google.com/drive/folders/1gxvq0c9P5Z5rAfXm7b7Y77GtOoS0Gibh). If Google Drive isn’t available, use [the GitHub release](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.30.35) and choose the Windows ZIP under Assets.
2. Extract the entire ZIP to a new folder. Run `CXLCoopAnalyzer.exe`. Keep the companion engine `cca-backend.exe` beside it. Voices are built into the program, so the package has no separate `Voices` folder. Windows 10 or 11 x64 and Microsoft Edge WebView2 are required. No installer or Python is needed.
3. **Quick start** opens with Modern CCA selected. Switch to Classic CCA or Old SCO if you prefer. You can turn off individual panels and reminders at any time. **Voice & preview → Race voices** lets you preview the English and Chinese voices. In a match you hear Chinese with the Simplified Chinese interface and English with all others.
4. Start CCA before a mission and leave it open through the results screen. Local settings and history stay in `%LOCALAPPDATA%\CXLCoopAnalyzer` when you replace the program files.

By default, **×** hides the main window and CCA keeps running. Click the tray icon to bring it back, or right-click and choose **Quit**. Upgrading keeps your saved settings. From 2026.12.30.10 on, you can use **Update now** inside CCA. From an older version, install by hand once.

If Windows reports an unknown publisher, compare the ZIP’s SHA-256 with the value on the release page. Since 2026.12.29.3, CCA checks [this repository’s releases](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/latest) for updates. Since 2026.12.30.30 it also asks [Gitee](https://gitee.com/cxl999_cxl/cxlcoop-analyzer/releases), dl.cxlcoop.com and cca-download.pages.dev.

<a id="screenshots"></a>

## CCA in action

Screenshots from **2026.12.29.3**. Select any image to enlarge it. Compare the compact and expanded panels using Kerrigan’s opening. Since 2026.12.30.7 the opening panel also carries the **Brief / Full** button.

### Compact view

Two opening steps and both players’ damage and recovery totals sit at the edge of the screen. This example has army tips off and a 45-second train warning.

<p align="center"><a href="docs/screenshots/en/compact.png"><img src="docs/screenshots/en/compact.png" alt="Kerrigan’s current and next build steps, both commanders’ damage and recovery totals, and a countdown to the next train."></a></p>

### Expanded view

Expand one panel or both, even on a single display. The score panel can show recent damage, damage taken, kills, resources and estimated losses. Alerts stay brief. Individual abilities such as Tychus’s grenade appear only in detailed stats and match review.

<p align="center"><a href="docs/screenshots/en/expanded.png"><img src="docs/screenshots/en/expanded.png" alt="Kerrigan’s build timings and Abathur’s advice alongside recent damage, kills, damage taken, resources and the next train."></a></p>

### Moving the panels

Press **Ctrl+Alt+L**, or choose **Edit layout** in Games or **Settings → Panels and layout**. Drag a panel to move it and scroll over it to resize it. Hold Shift while dragging to move all panels together. Double-click a panel’s drag bar to reset it. Press **Ctrl+Alt+L** again to lock the layout and return to click-through. You can also switch from **Click-through** to **Interactive** on the Games page and drag a panel by its title or body.

<p align="center"><a href="docs/screenshots/en/interactive.png"><img src="docs/screenshots/en/interactive.png" alt="The score panel’s highlighted drag handle supports double-click to reset. Pass through restores click-through."></a></p>

### Han & Horner P1 · Chaotic Power Couple

Try the P1 guide under **Settings → Match reminders → Upgrades and army composition**. Use Mag Mines to cover the approach, then push with Reapers and Hellions. Previewing another commander leaves your match settings unchanged.

<p align="center"><a href="docs/screenshots/en/army.png"><img src="docs/screenshots/en/army.png" alt="Han and Horner P1 army guide with Reapers, Hellions, anti-air options and prestige advice" width="680"></a></p>

### Screenshots from 2026.12.29.2

The following 21 screenshots show an earlier release. Compare the old in-game panels with the ones above. Examples use sample matches, anonymized replays or fictional player names.

<details>
<summary><strong>2026.12.29.2 · Previous in-game panels for damage, gear and alerts</strong></summary>

The damage sample is from Oblivion Express at 25:30. The alerts illustrate separate scenarios.

| **Live damage** | **Gear and mission alerts** |
| :---: | :---: |
| <a href="docs/screenshots/en/live.png"><img src="docs/screenshots/en/live.png" alt="Damage dealt, taken and recovery received by Tychus and Karax at 25:30 on Oblivion Express"></a> | <a href="docs/screenshots/en/gear.png"><img src="docs/screenshots/en/gear.png" alt="Sirius and Sam gear recommendations alongside armor research progress"></a><br><a href="docs/screenshots/en/alerts.png"><img src="docs/screenshots/en/alerts.png" alt="An attack warning with darkness mutators, plus the upper-track train timer"></a> |

</details>

<details>
<summary><strong>Three results layouts · the same sample match</strong></summary>

| **Modern CCA** | **Classic CCA** | **Old SCO** |
|:---:|:---:|:---:|
| <a href="docs/screenshots/en/modern.png"><img src="docs/screenshots/en/modern.png" alt="Modern CCA · side-by-side results and the last live sample"></a> | <a href="docs/screenshots/en/classic.png"><img src="docs/screenshots/en/classic.png" alt="Classic CCA · three columns for a compact comparison"></a> | <a href="docs/screenshots/en/sco.png"><img src="docs/screenshots/en/sco.png" alt="Old SCO · kill share above the unit lists"></a> |

</details>

<details>
<summary><strong>2026.12.29.2 · Previous opening panel and commander upgrades</strong></summary>

**Kerrigan’s opening with Abathur as her advisor. Build steps and the army plan come from a masked replay example.**

<p align="center"><a href="docs/screenshots/en/opening.png"><img src="docs/screenshots/en/opening.png" alt="Kerrigan’s opening with Abathur as her advisor. Build steps and the army plan come from a masked replay example." width="370"></a></p>

**Tychus P2 · weapon, armor and prestige checkpoints**

<p align="center"><a href="docs/screenshots/en/upgrade.png"><img src="docs/screenshots/en/upgrade.png" alt="Tychus P2 · weapon, armor and prestige checkpoints" width="680"></a></p>

</details>

<details>
<summary><strong>Enemy compositions and mutator tracking</strong></summary>

**Match intel · narrow down enemy compositions and weekly challenges**

<p align="center"><a href="docs/screenshots/en/intel.png"><img src="docs/screenshots/en/intel.png" alt="Match intel · narrow down enemy compositions and weekly challenges"></a></p>

**Active mutators · check the next event or correct a timer for this match**

<p align="center"><a href="docs/screenshots/en/mutations.png"><img src="docs/screenshots/en/mutations.png" alt="Active mutators · check the next event or correct a timer for this match" width="680"></a></p>

</details>

<details>
<summary><strong>Damage, healing and SCV repair checks</strong></summary>

**The Games page breaks damage down by life and shields and shows resource totals**

<p align="center"><a href="docs/screenshots/en/damage.png"><img src="docs/screenshots/en/damage.png" alt="The Games page breaks damage down by life and shields and shows resource totals"></a></p>

**Match contributions · separate recovery received from healing provided to an ally**

<p align="center"><a href="docs/screenshots/en/effects.png"><img src="docs/screenshots/en/effects.png" alt="Match contributions · separate recovery received from healing provided to an ally"></a></p>

**SCV repair rate check · a rate match alone cannot identify who made the repair**

<p align="center"><a href="docs/screenshots/en/repair.png"><img src="docs/screenshots/en/repair.png" alt="SCV repair rate check · a rate match alone cannot identify who made the repair"></a></p>

</details>

<details>
<summary><strong>Match timeline, resource targets and production time saved</strong></summary>

**Match timeline · compare each player’s best 60 seconds with the team’s best minute**

<p align="center"><a href="docs/screenshots/en/timeline.png"><img src="docs/screenshots/en/timeline.png" alt="Match timeline · compare each player’s best 60 seconds with the team’s best minute"></a></p>

**Resource targets · estimate when you’ll have enough minerals and gas**

<p align="center"><a href="docs/screenshots/en/reserve.png"><img src="docs/screenshots/en/reserve.png" alt="Resource targets · estimate when you’ll have enough minerals and gas"></a></p>

**Nova and Karax · estimated extra production from Chrono Boost, Chrono Field and Chrono Wave across parallel queues**

<p align="center"><a href="docs/screenshots/en/production.png"><img src="docs/screenshots/en/production.png" alt="Nova and Karax · estimated extra production from Chrono Boost, Chrono Field and Chrono Wave across parallel queues" width="611"></a></p>

</details>

<details>
<summary><strong>Voice alerts and quick start</strong></summary>

**Voice preview · Zeratul uses the Protoss announcer, Karax**

<p align="center"><a href="docs/screenshots/en/voice.png"><img src="docs/screenshots/en/voice.png" alt="Voice preview · Zeratul uses the Protoss announcer, Karax" width="680"></a></p>

**Quick start · choose a layout, stats and reminders**

<p align="center"><a href="docs/screenshots/en/guide.png"><img src="docs/screenshots/en/guide.png" alt="Quick start · choose a layout, stats and reminders" width="536"></a></p>

</details>

<details>
<summary><strong>Replay library, player history and statistics</strong></summary>

**Replay library · select a mission to review both commanders**

<p align="center"><a href="docs/screenshots/en/games-full.png"><img src="docs/screenshots/en/games-full.png" alt="Replay library · select a mission to review both commanders"></a></p>

**Players · review previous allies and exclude matches under four minutes**

<p align="center"><a href="docs/screenshots/en/players.png"><img src="docs/screenshots/en/players.png" alt="Players · review previous allies and exclude matches under four minutes"></a></p>

**Statistics · compare results by mission and filter by region or difficulty**

<p align="center"><a href="docs/screenshots/en/stats.png"><img src="docs/screenshots/en/stats.png" alt="Statistics · compare results by mission and filter by region or difficulty"></a></p>

</details>

## During a mission

| What you want to do | How CCA helps |
| --- | --- |
| Compare both players | The compact panel shows total damage and recovery received. Expand it to check damage over the last 30 seconds, damage taken and kills. Resource totals and estimated trade values are optional. If you play both accounts on one PC, you can pick your slot. |
| Practice an opening | Follow the clock or step back, advance and restart at your own pace. Browse **46 builds for all 18 commanders**. Compare typical timings with 76 replay examples from the Aida Cup community. Check the army at 5 and 8 minutes. Player names are masked. The examples cover 52 commander and prestige combinations. The rest use general guidance. |
| Plan your upgrades | Check weapon and armor research, commander tech and prestige tips for all **72 combinations** from P0 to P3. When CCA recognizes your Outlaws, it recommends gear based on your squad, purchases and the enemy army. Tychus P2 skips ultimate gear. |
| Prepare for the next objective | Track mission events across 15 maps. On Oblivion Express, check which track to cover. On Dead of Night, see when to pull back. Timers adjust to mission progress where possible. **Automatic attack wave warnings only appear with Darkness or Afraid of the Dark.** |
| Adapt to the enemy | Identify the enemy composition when match data allows, or narrow down 19 possibilities by entering units you’ve seen. Track active mutators, correct individual timers and set your own reminders by mission, commander and direction. |

### Which numbers can I trust?

- **Live stats are estimates.** SC2 usually writes a snapshot every 30 seconds of game time. The results card shows the last usable sample, which can miss the end of a fight. The large damage figure is cumulative. Use **Best 60s** on the timeline to revisit a burst of damage.
- **Recovery goes to the recipient.** If Swann repairs Karax’s Carrier, the Carrier’s owner gets the recovery. CCA can show healing provided to an ally when it can identify a single source, such as a Science Vessel. A Defensive Matrix record alone can’t tell you how much damage it absorbed.
- **Production time adds up across queues.** Review the extra work done during Chrono Boost, Chrono Field and Chrono Wave, including supported Nova and Han & Horner charge pools. Ten queues can each save a minute at the same time.
- **Replay damage analysis is optional.** It launches your installed copy of SC2 in the background to measure damage to key targets from both players’ perspectives. Allow several minutes and about 2–5 GB of RAM. Checking local post-game summaries for ability stats is a separate option that doesn’t launch SC2.

### Mission reminders and voice volume

- **72 army guides.** All 18 commanders have English and Simplified Chinese advice for P0–P3. Check the core army, transitions, anti-air, ground combat and prestige tips. The independent **In-game army tips** switch keeps a compact core army reminder visible after the opening.
- **Upgrade cues.** When an upgrade alert plays, a gold banner briefly shows what to research. A timed reminder alone doesn’t mean you missed an upgrade.
- **Mission timers on 15 maps.** Track trains, shuttle launches, Void Thrashers, day and night, lava, uploads and harvesting bots. CCA uses live timers where available and estimates other events. Some depend on player actions or lack enough data for a reliable countdown.
- **Spoken countdowns.** When an alert plays with 1–60 game seconds left, CCA can announce the remaining time until a departure, spawn or mission event. Travel time varies. Key timers, including bonus trains and double departures, stay visible when muted. Automatic enemy attack warnings still require **Darkness** or **Afraid of the Dark**.
- **Voice volume.** In **Settings → Match reminders → Voice & preview**, **Follow SC2 master volume** is on by default. CCA multiplies the saved master volume by your **Voice ratio**. Changes apply once SC2 saves them. If the setting is unavailable, CCA uses the last known value or, on first use, your manual level. Turn the option off for manual control. CCA reads the saved setting without changing game volume or recording audio.

## Replays, allies and weekly mutations

- **Games** fills in missing replays when you reopen CCA. Filter by date, region, difficulty or result. Select a match to review kills by unit, objectives, supply, army value and income. Reopen the results overlay or save a transparent PNG.
- **Ally info** shows your shared record, win rate, kill shares, effective actions per minute (EPM) and notes. The optional 1–5 estimate compares contributions in your games together. A confidence label tells you how much evidence there is.
- **Players** groups previous names by account and keeps separate players who share a name. Correct which accounts belong to you or open an ally card directly from an expanded row.
- **Statistics → My performance** compares your kill share and EPM with allies who played the same commander. You can exclude matches under four minutes from player comparisons without deleting those matches.
- **Weeklies** tracks clears across 182 challenge definitions. Search in English or Chinese and filter for challenges you still need. Combinations found only in replays are listed separately.
- **Brutal+** can reconstruct the mutators on a first attempt when the replay and game version support it. CCA flags uncertain results and can check them against evidence from an optional replay analysis. Thanks to BBX for the seed reconstruction algorithm.

## Make the overlay your own

Choose **Modern CCA** for side-by-side stats, **Classic CCA** for three columns or **Old SCO** for a large kill-share bar and stacked unit lists. Adjust scale, opacity and colors, hide mastery details or move the damage panel to another corner. The overlay also works in exclusive fullscreen. If it stays hidden, use **Options → Graphics → Windowed (Fullscreen)** in the game.

| Control | Action |
| --- | --- |
| `Ctrl+\` | Show or hide the results overlay by default |
| `Ctrl+Alt+X` | Show or hide the opening guide |
| `Ctrl+Alt+C` | Switch builds while the guide is open |
| `Ctrl+Alt+B` | Switch the opening panel between Brief and Full. The button on the panel does the same. |
| `Ctrl+]` | Hide or restore live stats and tactics together |
| `Ctrl+Alt+L` | Edit the layout of the four panels, then lock it again |
| **Games → Click-through** | Switch to Interactive mode to use the panels. Clicks in transparent areas still reach the game. |
| **Settings → Hotkeys → Show quick start** | Choose a layout and turn individual features on or off. You can also assign keys for practice steps, timers and the damage panel under Hotkeys. |

| Your commander’s race | Opening advisor | Voice alerts |
| --- | --- | --- |
| Terran | Tychus | Tychus |
| Protoss | Zeratul | Karax |
| Zerg | Abathur | Abathur |

The original 42 recordings remain available. Six offline voice banks for three races in two languages use 606 AI-generated audio fragments to assemble countdowns locally. Preview each race, adjust the volume, mute categories or use a system voice or your own voice pack. A fresh install enables live stats, openings and reminders. Saving up to 12 timelines locally, detailed contribution reports, SCV repair checks, summary lookup and automatic replay damage analysis are opt-in.

[Review the features added through 2026.12.29.2](https://github.com/cxl99999/CXLCoopAnalyzer-next/releases/tag/v2026.12.29.2#user-content-cca-20261229-2-en) · [Watch the earlier walkthrough in Mandarin](https://www.bilibili.com/video/BV1z9SwzmExh/)

## How it works

A separate engine analyzes replays, SC2’s local game clock and temporary sync files. Settings and match history stay in your Windows profile. Enabling Start with Windows changes your startup settings. Optional post-game replay analysis may launch SC2 separately. Follow the rules of your game and any event you enter.

<a id="data-upload-english"></a>

## Data upload

**Device statistics, match uploads and error reporting are off by default on a fresh install.** You can decline all three and continue using local analysis. Use **Settings → General → Data upload and privacy** to preview the data and change your choices.

| Choice | What it shares if enabled |
| --- | --- |
| Device and usage statistics | App and OS versions, display and hardware details, selected settings, usage summaries, the source of the last update, and local SC2 account IDs, names, previous names and regions. |
| Match records | Eligible past and new official co-op match summaries. These may include match time, mission, outcome, difficulty, mutators, commanders, levels, prestige, mastery, APM, kills, idle time, departure time and **both players’ account IDs and names**. |
| Error reports | Diagnostic reports if you enable them separately. You can also send feedback manually. Review any screenshots before sending. |

Device and match uploads go to `https://api.cxlcoop.com` over HTTPS and pause while loading or playing. Those uploads exclude replay files, chat, player notes, file paths, Windows usernames, computer names, hardware serial numbers, MAC addresses and hotkeys.

The contribution leaderboard uses uploaded match records. **Anonymous mode hides your displayed name.** It doesn’t remove names or account IDs from uploads. The preference syncs when device statistics are enabled. An ally may independently submit the same match. You can turn off either upload or use **Stop uploading and delete my data** to request removal of this installation’s uploads. Records referenced by other players may remain. Update checks and manual feedback are separate.

## Project history

The earlier CCA series grew out of FluffyMaguro’s StarCraft II Co-op Overlay (SCO) and was released under GPL-3.0. It is no longer distributed. This edition uses a separate Rust engine and ships under the [license for this edition](LICENSE.txt). When upgrading, extract the new package into its own folder. Leave the old Python runtime in the old folder.

## Distribution and support

Use **Feedback** in the app for reports. You can paste or attach up to three screenshots. Include the mission, commanders and game time if a number looks wrong.

This repository hosts the Windows builds and documentation. CCA is free to use under a proprietary license. See [License](LICENSE.txt) and [Third-party notices](THIRD_PARTY_NOTICES.md). Voice playback is local. Of the original 42 alerts, 36 are AI-generated and six use original or processed game recordings. The countdown fragments are AI-generated. Please respect the rights of the original creators. StarCraft II and its names and artwork belong to Blizzard Entertainment. CCA is independent and has no Blizzard endorsement.
