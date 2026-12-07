# Mode Feature Matrix

This note lists every local and online mode, the shared systems each one uses today, and the systems each mode still needs. It is the analysis for the v1.5.0 milestone (mode transition stability and screen isolation). Every row was read from the source named in the last section, not from older docs, so check the code again before relying on a cell after a later change.

## Shared Systems

| System | What it does | Where it lives |
| :--- | :--- | :--- |
| Draft | Ban and pick on the draft screen, order set per mode | `MODES` and `ROOM_MODES` in `src/data/10-modes.js`, orders in `src/data/11-bp-orders.js` |
| AI level | One shared level bar (`pickLevel`) for modes against the computer | `src/game/05-ui/21-buttons-01-screen-controls.js` |
| Terrain map | Map vote and terrain physics (`M.map`) | `mapsOn` and `mapNow` in `src/game/02-combat/08-fighter-02-maps-arena.js` |
| Battle map | Layered arenas for large team fights | `battleMapDef` in the same file |
| Mayhem rule | Ten times meter, no cooldowns | `mayhemOn` in the same file |
| Scrolls | Run buffs (`M.towerPerks`, `M.foeScrolls`) and drafted competitive scrolls | `scOn` and `scIds` in `src/game/04-modes/22-scrolls.js` |
| Commander | Tactics, formations and teammate tasks | `teamCmdEligible` in `src/game/04-modes/22-modes-17-command/` |
| Online room | Friend room rule for rollback netplay | `ROOM_MODES` in `src/data/10-modes.js` |
| Rematch and quit | What "again" starts and where "quit" returns to | `MODE_HANDLERS` and `toMenu` in `src/game/05-ui/22-match-flow.js` |
| Recording | Local replay and match review | `recBegin` in `src/game/02-combat/11-loop-03-replay.js` |
| Leaderboard | Public boards | `#lbTabs` in `src/pages/05-account-and-progression.html` |

## Fighting Modes

| Mode | Draft | AI level | Map | Mayhem | Scrolls | Commander | Online room | Quit returns to | Leaderboard |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 演武 Play vs AI (`cpu`) | duel | Yes | Flat | Yes | Drafted only | No | `normal` (3v3 snake draft) | Home | No (Ranked and wins count online matches) |
| 天机乱斗 Chaos (`chaos`) | open | Yes | Flat | No | Drafted only | No | `chaos` | Hall tab | No |
| 通天神决 Mayhem (`mayhem`) | open | Yes | Flat | Always | Drafted only | No | `mayhem` | Hall tab | No |
| 山河异境 Terrain Clash (`maps`) | open | Yes | Vote | Yes | Drafted only | No | `maps` | Home | No |
| 3v3 车轮战 Relay (`tag3`) | trio | Yes | Random roll | Yes | Drafted only | No | `normal` | Hall tab | 3v3 board |
| 2v2 (`2v2`, `watch2v2`) | duo | Yes | Random roll | Yes | Drafted only | When a teammate is AI | `pp_cc`, `pp_pp` | 2v2 hub | 2v2 board |
| 墨球蹴鞠 Ink Ball (`cuju`) | open or duo | Yes | Pitch | No | No | No | `cuju` / `cuju2v2` | Hall tab | No |
| 灵坛争锋 Altar (`koth`) | open or duo | Yes | Fixed altar map | No | No | 2v2 only | `koth` / `koth2v2` | Hall tab | No |
| 江湖百戏 Party (`party`) | open | Yes | Per game | No | No | No | `party` | Hall tab | No |
| 天枢守境 Bastion (`bastion`) | open | Yes | Bastion arena | No | No | No | `bastion` | Hall tab | No |

## Large Team Modes

| Mode | Draft | Map | Mayhem | Commander | Online room | Quit returns to |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 群雄会战 Grand Melee (`melee`) | large3 to large16 | Battle map by size | Yes | Yes | `melee` | Hall tab (fixed in v1.5.0) |
| 夺旗争锋 Capture The Flag (`ctf`) | large2 to large10 | Battle map by size | Yes | Yes | `ctf` | Hall tab (fixed in v1.5.0) |
| 四象争锋 Quad Clash (`quad`) | solo | Battle map by size | Yes | Yes | `quad` | Hall tab (fixed in v1.5.0) |
| 无尽试炼 Gauntlet (`gauntlet`) | solo | Flat | Yes | No | None | Hall tab (fixed in v1.5.0) |

## Story, Run And Training Modes

| Mode | Draft | Scrolls | Online | Quit returns to | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 侠客列传 Hero Chronicles (`saga`) | None | Per chapter | No | Hall tab | Retry restarts the same hero and chapter |
| 守关挑战 Stages (`stage`) | solo | Fresh draw per run (fixed in v1.5.0) | No | Stage list (Chronicles in the online edition) | Shelved in the online edition; wave stages run on the `raid` rules |
| 问剑密卷 Sword Pagoda (`tower`) | solo | Run scrolls, saved on quit | No | Hall (Chronicles tab while shelved) | Shelved in both editions |
| 同袍肉鸽 Raid (`raid`) | squad3 or squad2 | Run scrolls | `raid` | Raid setup | Rematch reopens the scroll pick after a win |
| 天魔讨伐 Global Boss (`boss`) | None | Boss affixes | Server | Boss page | Damage is submitted on quit |
| 训练场 Training (`train`) | solo | No | No | Training tab | Frame inspector and status panel belong only to dummy training |
| 新手教学 Tutorial | None | No | No | Home | Uses the training dummy; training tools stay hidden (fixed in v1.5.0) |
| 开放世界 Open World (`world`) | solo | World scrolls | Server | Home | Leaves through `worldLeave` |

## What Each Mode Still Needs

These are the gaps found while building the matrix and the mode switch audit. Each one is small enough for a single issue.

1. **Quit targets.** Training returns to its training tab, Raid reopens setup, and Stages returns to the story hall. The online edition routes shelved Stages to Chronicles. Quitting the tutorial returns home. 退出时训练、肉鸽和守关分别回到训练页、组队窗口和剧情大厅。
2. **Match state.** Local match starts and the menu clear mode options through the shared reset. Entering a synchronized tournament bout keeps its bracket identity. The browser audit compares the options after quitting with their values on a fresh page. 本地对局切换清理模式状态，联机赛事开局保留当前赛程。
3. **Online parity.** Ink Ball and Altar offer 1v1 and 2v2 friend rooms. The host and guest each control an opposing team. 墨球蹴鞠与灵坛争锋的好友房支持 1v1 和 2v2。
4. **Mayhem coverage.** Quad Clash and Gauntlet accept the hall rule and keep it on rematch. Fixed-rule modes hide the selector. 四象争锋和无尽试炼支持在大厅选择战场规则，再战时保留选择。
5. **Local leaderboards.** Gauntlet stores each hero’s best wave and Quad Clash stores their best placement on the current device. 无尽试炼记录各侠客最高波次，四象争锋记录最佳名次。
6. **Chronicles retry coverage.** After a loss, the chapter dialogue offers Retry and Return. The browser audit checks that Retry starts the same fight and preserves chapter progress. 侠客列传战败后可重试当前章节或返回列传，重试保留原有进度。
7. **Screen isolation gate.** `tools/audits/mode-switch-audit.mjs` now runs in CI. Any new mode should add a row to its `CASES` list so its quit target and leftover overlays are checked.

## Mode Heat

The admin page's play statistics tab (游玩统计) has a 模式热度 table built from the anonymous play statistics. It places every mode in one of four tiers over the last 30 days:

| Tier | Rule | What it means for the roadmap |
| :--- | :--- | :--- |
| 主打 Main | At least 10% of all match starts | Polish first |
| 保留 Keep | Everything else | Keep as it is |
| 候选归档 Archive candidate | Fewer than 20 starts and under 2% of all starts | Candidate for the 更多玩法 drawer in the Phase 2 mode hall |
| 无记录 No data | No starts recorded | Usually a mode the statistics did not count yet |

Before 1.6.0 the Worker dropped match starts for Ink Ball, Altar, Party, Bastion, Grand Melee, Capture The Flag, Quad Clash, Gauntlet and the tournament, so those modes only have data from the 1.6.0 Worker deploy on. Wait for 30 days of data before moving any mode. 模式热度表要等新 Worker 部署后攒满 30 天再用来决定归档。

## Sources

`src/data/10-modes.js`, `src/game/02-combat/08-fighter-01-entity.js`, `src/game/02-combat/08-fighter-02-maps-arena.js`, `src/game/04-modes/22-scrolls.js`, `src/game/04-modes/22-modes-17-command/`, `src/game/05-ui/17-home-02-mode-hall.js`, `src/game/05-ui/21-buttons-01-screen-controls.js`, `src/game/05-ui/22-match-flow.js`, `src/pages/05-account-and-progression.html`.
