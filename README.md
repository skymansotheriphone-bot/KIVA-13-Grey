<div align="center">

# 🏐 KIVA 13 GREY
### VOLLEYBALL LIVE • BROADCAST SCOREBUG

![Version](https://img.shields.io/badge/VERSION-11-B91C2C?style=for-the-badge)
![Firebase](https://img.shields.io/badge/FIREBASE-REALTIME_SYNC-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Platform](https://img.shields.io/badge/PRISM-YOUTUBE_LIVE-24272D?style=for-the-badge&logo=youtube)

**Professional broadcast graphics. Real-time scoring. One phone to control it all.**

[Admin Control Panel](https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?v=11&refresh=1) · [Live Overlay](https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?overlay=1&v=11&refresh=1) · [Troubleshooting](#troubleshooting)

</div>

---

## Overview

A browser-based volleyball scoreboard and broadcast graphics system designed for KIVA 13 Grey livestreams. A separate Android phone controls the match while an iPhone running PRISM Live Studio displays the transparent overlay on the YouTube broadcast. Firebase Realtime Database keeps both devices synchronized.

The system is designed to deliver television-style presentation without requiring a dedicated production crew or individual player statistics. Ordinary scoring automatically drives the scoring runs, comeback alerts, timeout history and match momentum report.

## What's new in the latest Version 11

| Upgrade | Description |
| :--- | :--- |
| 🔥 Extended scoring runs | Automatic home-only 5–0, 6–0, 7–0 and longer runs, plus 5–1, 6–1, 8–1 and longer runs allowing one away point. |
| ⏱️ Five-second run graphics | Each qualifying home point starts a fresh five-second display. |
| 💪 Extended comeback alert | COMEBACK! now displays for six seconds. |
| 🔎 Larger broadcast cards | Match Introduction and Upcoming Matches are up to 20% larger, subject to available space. |
| 📐 Adjustable scorebug | Remote 75–175% sizing, left/center/right alignment and automatic edge protection. |
| 👀 Readable timeout history | Enlarged headings, team totals, H/A labels and summary text. |

The original scorebug styling, existing Firebase configuration and Version 11 URL format are retained.

## Contents

- [Scoreboard and match control](#scoreboard-and-match-control)
- [Animated broadcast graphics](#animated-broadcast-graphics)
- [Timeouts and scoring history](#timeouts-and-scoring-history)
- [Match reports and statistics](#match-reports-and-statistics)
- [Additional broadcast graphics](#additional-broadcast-graphics)
- [Size and position](#size-and-position)
- [Setup and operation](#setup-and-operation)
- [Firebase and data storage](#firebase-and-data-storage)
- [Troubleshooting](#troubleshooting)
- [Testing and limitations](#testing-and-limitations)

---

## Scoreboard and match control

| Feature | Details |
| :--- | :--- |
| Live scoring | Add or subtract a point for either team. |
| Team branding | Custom names, colors, logo URLs, optional rankings and win/loss records. |
| Saved team library | Save frequently played teams and assign them to HOME or AWAY. Stored in the controller's browser. |
| Serving indicator | Follows the team awarded a point; manual serving controls are also available. |
| Match formats | Best of three or best of five. |
| Set scoring | Configurable 15-, 21- or 25-point targets, including a separate deciding-set target. |
| Win by two | Automatic set completion when the target is reached with a two-point margin. |
| Match winner | Automatically calculated from sets won. |
| Manual set completion | Advance an unfinished set when necessary; tied sets cannot be manually awarded. |
| Undo | Restore the preceding saved match state (up to 30 snapshots). |
| Reset match | Start a new match while retaining saved upcoming matches and layout settings. |

## Animated broadcast graphics

| Graphic | Nominal duration | Trigger |
| :--- | :---: | :--- |
| **ACE!** | 3 sec | Admin button; adds exactly one HOME point. Red animated artwork. |
| **BLOCK!** | 3 sec | Admin button; adds exactly one HOME point. Brick-wall impact artwork. |
| **RUN!** | 5 sec | Five or more qualifying HOME points, with zero or one AWAY point in the run. |
| **COMEBACK!** | 6 sec | HOME ties the score after trailing by at least five points. |
| **SET POINT** | 3 sec | Either team reaches a potential set-winning point. |
| **MATCH POINT** | 3 sec | Either team reaches a potential match-winning point. |
| **Victory confetti** | ~4.8 sec | HOME wins the match. |

Graphics are separate from the original scoreboard. Play graphics normally appear beside it, or above it when there is insufficient room. Scoring runs and higher-priority match graphics may replace or suppress other animations; durations are nominal, not guaranteed if play resumes or another priority graphic takes over.

### Automatic home-only scoring runs

The run graphic uses the selected HOME team color. No extra button is needed. ACE and BLOCK points count automatically.

`H = Home point` · `A = Away point`

| Rally sequence | Result |
| :--- | :--- |
| `H H H H` | No run graphic |
| `H H H H H` | **5–0 RUN!** |
| `H H H H H H H` | **7–0 RUN!** |
| `H A H H H H` | **5–1 RUN!** |
| `H H H H A H H H H` | **8–1 RUN!** |
| `H H H H H A H` | **6–1 RUN!** on the final home point |
| `A A A A A A` | No run graphic |

- A run can continue beyond ten points.
- Each qualifying HOME point refreshes the five-second timer.
- An AWAY point immediately clears an active run graphic; one away point can still be included in a later qualifying run.
- A second AWAY point discards the older one-away window.
- An uninterrupted run of at least five points takes priority over a one-away run when both qualify.
- Manual point deductions reset the run counters; undo restores saved match state while clearing temporary graphics.
- New sets reset run tracking. Away-only streaks never trigger RUN!

> [!TIP]
> When pressing ACE or BLOCK, do not also press HOME + POINT for the same rally. These buttons already award the point.

## Timeouts and scoring history

- Separate HOME and AWAY timeout controls.
- Configurable zero, one, two or three timeouts per team per set.
- 30-second or 60-second countdown; countdown can also be disabled.
- Manual early cancellation and automatic expiration.
- Timeout accounting preserved when team settings change.
- Active timeout recovery after an overlay refresh.
- **LAST 10 POINTS** automatically appears as part of the enabled timeout graphic for either team.
- Color-coded H/A blocks represent the most recent recorded rallies in the current set.
- If fewer than ten recorded points are available, only those points are displayed.
- Enlarged text improves readability on mobile livestreams.
- No additional statistics entry is required.

## Match reports and statistics

### Set recap

An optional automatic recap appears after a completed set, with a manual replay control. The automatic recap uses a nine-second display window.

### Final scoreboard

Displays the match winner, sets won and completed set scores. The final result is retained until the match is reset, unless another report is selected.

### Animated Match Momentum Chart

A post-match visualization of the point differential across each set. Positive values indicate HOME leading and negative values indicate AWAY leading. Set boundaries and final set scores help viewers follow the story of the match.

The report includes:

- Automatically recorded point-by-point scoring history.
- Team-colored momentum visualization.
- Longest uninterrupted HOME scoring run.
- Total points for both teams and point differential.
- Completed set scores.
- A control to switch between the final scoreboard and the momentum chart.

Start a fresh match when upgrading from older versions if complete rally history is important. The chart can indicate incomplete historical data rather than inventing missing rallies.

## Additional broadcast graphics

### Match Introduction

A manually triggered pre-match presentation with team names, logos, colors, optional rankings, records and match format.

### Upcoming Matches

Enter up to four upcoming opponents, match times and court numbers. Save the schedule and display it on demand during pool play or between matches. The schedule persists through match resets and synchronizes with the shared match state.

Both cards are enlarged by up to 20% relative to their previous layout, with automatic fit limits to avoid clipping. Use the broadcast hide control to dismiss them; scoring also exits the broadcast panel.

## Size and position

| Control | Options |
| :--- | :--- |
| Size | 75–175%, in 5% steps |
| Position | Left, center or right |
| Default | 100%, left |
| Saving | Automatically on slider release or position change; Apply is also available |
| Persistence | Shared through Firebase and retained after reset/undo |

Keep PRISM zoom at **100%** and adjust the scorebug through the admin panel. The requested size is automatically limited by available width and height. The actual size may therefore be less than the selected percentage. Timeout and recap graphics fit with the banner; larger report panels fit independently.

---

## Setup and operation

### 1. Publish on GitHub Pages

1. Keep a backup of the previous working `index.html`.
2. Upload the latest Version 11 HTML as `index.html` to the `KIVA-13-Grey` repository.
3. Ensure GitHub Pages is enabled for the repository and wait for the deployment to complete.
4. Refresh the admin page and PRISM overlay.

### 2. Open the controller and overlay

| Mode | URL |
| :--- | :--- |
| Android admin | [Open admin](https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?v=11&refresh=1) |
| PRISM overlay | [Open broadcast overlay](https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?overlay=1&v=11&refresh=1) |
| Diagnostic mode | [Open debug overlay](https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?overlay=1&v=11&refresh=1&debug=1) |

**Copyable PRISM URL**

```text
https://skymansotheriphone-bot.github.io/KIVA-13-Grey/?overlay=1&v=11&refresh=1
```

Use this as a web overlay in PRISM on the streaming iPhone. Open the admin URL on the separate controller phone and sign in using your existing Firebase email/password account. The broadcast overlay does not require an admin login when the database permits public reads.

### 3. Before each match

- Reset the previous match after saving any desired backup or showing the final reports.
- Assign KIVA to HOME so the home-only graphics work as intended.
- Configure the opponent, match format, set targets and timeout allowances.
- Confirm the admin reports **Synced** and that the overlay responds to scoring.
- Set PRISM zoom to 100% and adjust the scorebug size in the admin panel.
- Save the upcoming match schedule if needed.
- Display the match introduction, then return to normal scoring.

### 4. During and after play

Use the normal point controls, ACE/BLOCK and timeout buttons. Automatic graphics require no extra input. After the match, display the final scoreboard or switch to Match Momentum; show Upcoming Matches as desired.

## Firebase and data storage

```mermaid
flowchart LR
    A[Android admin] -->|Authenticated updates| B[Firebase Realtime Database]
    B -->|Realtime listener| C[iPhone PRISM overlay]
    C --> D[YouTube Live]
```

- Firebase email/password authentication for the controller.
- Shared match state at `volleyball-live/current`.
- Realtime synchronization of scores, settings, schedules and broadcast events.
- Browser-local match caching and same-browser synchronization.
- Browser-local team library (not automatically shared between controllers).
- JSON backup import/export including saved teams.
- Transparent overlay with no admin controls visible.

The existing Firebase project is retained. For new installations, configure your own Firebase web app, enable email/password authentication and set database rules appropriate for your deployment. The overlay must be permitted to read the match state; writes should be restricted to authorized scorekeepers. Never put account passwords or service-account secrets in this public repository. Because the shared state is publicly readable in the existing overlay setup, do not store private information in team or schedule fields.

> [!IMPORTANT]
> Use one active scorekeeper at a time. Different repositories using the same Firebase path share the same match state, not independent matches. Close older controller tabs to avoid conflicting updates.

## Troubleshooting

| Symptom | What to try |
| :--- | :--- |
| Scores are not updating in PRISM | Confirm the admin says Synced. Check the exact repository capitalization, reload both pages and test the overlay in Safari. |
| New graphics or size settings are missing | Increment the cache-busting parameter, e.g. `refresh=2`, on both devices. Confirm GitHub Pages finished publishing. |
| ACE/BLOCK do not show | Test during normal play, outside a timeout or higher-priority graphic. Check the debug overlay. |
| Score cannot be increased | Check whether the match is already FINAL. Reset for a new practice match only when appropriate. |
| Scorebug is cropped or stops enlarging | Use PRISM at 100% zoom and a full-frame browser source. Adjust the admin size slider; safety limits may cap the applied size. |
| Black box with green text | Diagnostic mode is enabled. Remove `&debug=1` from the URL before streaming. |
| Missing older rally history | Start a fresh match or restore a compatible backup. Earlier versions may not contain full rally logs. |
| Firebase login fails | Check credentials, email/password provider, authorized domain and database permissions. |

The debug overlay includes event status, match/set history, and requested/applied size and canvas dimensions. Capture a screenshot while reproducing the problem if further troubleshooting is needed.

## Testing and limitations

The latest update was previously reported as passing **161,491 automated assertions**, including **4,096 twelve-rally sequences** and **180 simulated complete matches**. Those reported checks covered home-only runs, one-away runs, animation durations, resets, undo, score corrections, timeouts, match formats, momentum history and settings persistence. The previous scoring-run implementation only triggered at exactly five consecutive points and did not immediately clear the graphic on an away point; the updated code addresses both behaviors.

These are historical controlled JavaScript simulation results, not a new test run performed for this README. The latest simulation session could not navigate Chromium, and live Firebase/PRISM behavior on real devices was not verified for that particular update. No finite test suite guarantees the absence of bugs. Run a practice match before broadcasting.

## Scope

No kill tracking, individual player statistics, tournament results database, animated roster or scrolling ticker is included in this version. The focus is automatic team-level graphics with minimal operator effort.

---

<div align="center">

**KIVA 13 GREY • VOLLEYBALL LIVE**

*Built for the game. Designed for the fans.*

**Version 11** · GitHub Pages · Firebase · PRISM Live Studio · YouTube Live

</div>
