---
title: Pitwall design, decisions and status
status: current
date: 2026-11-27
source: moved from the 2026 "FRC 2026 Robot" Project doc log-processor-framework.md (last updated Nov 19, 2026); frozen copy in DStewart-88/frc-ai-workspace archive/2026/
---

# Pitwall: design, decisions and status

This is Pitwall's living status doc. Update it in place as work lands; git keeps the history. The sections below "2027 readiness" are as of Nov 19, 2026 (v0.9.0).

## 2027 readiness

What has to change before Pitwall works on the 2027 robot. Sources: `knowledge/control-system.md` and `knowledge/logging.md` in DStewart-88/frc-ai-workspace, which hold the links.

**Log fetch (`pitwall/fetch/robot.py`) assumes a roboRIO:**
- The host search order (10.TE.AM.2 → 172.22.11.2 → roboRIO-<team>-FRC.local → NI IPv6 link-local), the `lvuser` login with a blank password, and the `df -kP /U` command all need Systemcore equivalents. According to the Systemcore alpha testing notes:
  - Login is `systemcore` / `systemcore`.
  - USB addresses are 172.28.0.1 (Windows) and 172.29.0.1 (Linux/Mac).
  - The Wi-Fi access point is 172.30.0.1, and the web interface is at `robot.local`.
- **Log paths:** USB storage mounts at `/U`, `/V`, …, so `LOG_FOLDER = "/U/logs"` may still be right. With no stick, WPILib's DataLogManager writes to `/home/systemcore/logs`. Confirm both on a production unit.
- Keep it read-only on the robot.
- It has still never run against a real robot, roboRIO or Systemcore.

**Robot setup (the code scanner) targets 2026 BaseComp-style Java:**
- WPILib 2027 renames packages (`edu.wpi.first` → `org.wpilib`) and makes constants ALL_CAPS.
- CAN device classes take a `CANPort` enum instead of an integer.
- Systemcore has five CAN buses (`can_s0`–`can_s4`).

  The scanner's motor, CAN ID and bus parsing needs updating once the 2027 robot code exists.

**Log keys:**
- `/DriverStation/*` match keys may move: the DS classes are split into `MatchState`/`RobotState`, and the `FMSInfo` table is renamed `DriverStation`. Practice detection relies on `/DriverStation/MatchTime`, so re-check it.
- `/SystemStats/CANBus/*` becomes per bus.
- `/RealOutputs/LoggedRobot/*` depends on AdvantageKit's 2027 release.

**Game:** replace the 2026 profile's `[[period]]` shifts with the 2027 game's periods at kickoff.

**Power:**
- If the 2027 robot logs a PDH (or another data-capable board), use measured total and per-channel current instead of summing motor supply.
- A logged per-match battery ID (proposed in the logging contract) would unlock battery tracking.

**Reader:**
- `.wpilog` timestamps stay in microseconds, so `pitwall/wpilog.py` should still parse. Validate it on the first Systemcore log.
- There are three copies of a WPILOG reader: this one, `scripts/wpilog_reader.py` in the context repo, and `FRC Logs/nerd-review/wpilog.py`. Settle on one.

**Health module:** make CAN checks per bus. Brownout behavior on Systemcore isn't documented yet.

## Original framework notes (Nov 9–19, 2026)

Full write-up (editable doc): https://claude.ai/artifact/BthzhrZo7uv4fjLwrQX1Lr
Repo: https://github.com/DStewart-88/frc-pitwall (BSD 3-Clause, copyright Doug Stewart). Claude owns the codebase (Doug, Nov 8): Claude may branch, commit, open and merge PRs here without per-change approval, unlike the robot repo.

## Decisions (Doug, Nov 9)
- Build order: the app first (shell, folder watching, profile setup), then add analysis modules into it once the process works.
- **Anyone on the team should be able to run it at an event**; troubleshooting can fall to Doug or another tech-savvy adult. Normal use must be plug-in-logs-and-click simple.
- The team will likely keep last year's code format (BaseComp-style), not the AdvantageKit IO rewrite (that was educational for Doug). The code scanner targets the BaseComp layout.
- **Profiles live in the app instance** (made when a team first runs the app on a computer), not in the robot repo. Using Pitwall must not require a robot code change.
- **Platforms:** Doug develops and tests on his Ubuntu computer. The pit laptop will likely run Windows (the team can make sure Python is on it).
- **Modules:** Pitwall will show many data summaries from the logs; **power is one module**. The battery/brownout-charge estimate belongs inside the power summary, not a separate module (Doug, Nov 9).
- Doug tested the app and the Linux installer (Nov 9): works; made a robot profile with the setup page (same as the hand-made one). Small report/app tweaks parked.
- Learned: closing the browser tab doesn't stop Pitwall (by design: it keeps watching log folders); Quit in the page stops it.
- **Page structure (Doug, Nov 10):** event page = overview of each module's topline → a tab per module → match pages; switching module for the same match must be one click. Chose tabs inside one HTML file per page (option 2) over a file per tab.
- **Multi-team support parked (Nov 11):** focus on Team 88 first; other teams' public code/logs noted in `claude/pitwall-other-teams-testset.md` for later.
- **Project structure (Nov 13):** Pitwall stays in this 2026 project for now; Pitwall's 2027 development will happen in a 2027 robot project. A separate chat will distill this project for 2027. When that project is made, write Pitwall's status/decisions into a `docs/` folder in the frc-pitwall repo and sync the repo there (project docs, chats and project memory don't carry across projects).
- **Event dates (Nov 14):** FMS match days are enough; Doug declined a Blue Alliance lookup as not worth the complexity.
- **Practice (Nov 17):** open-ended practice/drilling stays out of Pitwall (better answered by targeted log analysis with AI). Only practice matches run as matches (DS practice mode, which the team uses) get Pitwall reports, organized by match, by day, and by the stretch between events; same counting rules as events (dead/short runs shouldn't weight averages).
- **Health tab (Nov 19):** device status first, then wear (tread), then CAN utilization and loop timing. No power faults in Health (Power covers them). Inspection due is a small, non-urgent line: a loud warning repeated every match would train people to ignore alerts. Older logs without the health monitor only need CAN/loop.

## Status
- **Phase 1 (PR #1):** CLI power report per match. Python 3.11+, stdlib only.
- **PR #2:** unreportable logs "skipped"; folders accepted.
- **Phase 2 (PR #3, v0.2.0):** `pitwall event` — event report, counting rules (practice, <90% enabled, CAN dropout, <50% of median charge; `--include/--exclude`), one log per match, comparison with the previous event, analysis cache, parallel `-j`.
- **Shifts (PR #4):** profile `[[period]]` (REBUILT shifts), hub active/inactive per alliance shift.
- **App (PR #5, v0.3.0):** `pitwall app`, local web app (127.0.0.1, Host check, per-run token), per-install data folder, events with folder watching, settings, profiles.
- **Robot setup + Linux installer (PR #6):** code scanner for BaseComp-style Java, draft + sample-log matching, setup page, `install-linux.sh`. On 2026 code + BOB Q7: 20/20 motors traced, identical totals to the hand profile.
- **Event report donut (PRs #7, #9, #10):** "Where the charge goes": this event's donut with the previous event as a thin faded inner ring (same order/colors/start), total in the center, table with Ah, share, Change; hover shows both events. aria-label, not `<title>` (avoid the browser's own tooltip).
- **Restart on update (PR #8, v0.4.0):** build id from source files; a launch with a different build restarts the running copy.
- **Windows installer (PR #11, #12), not yet tried on Windows:** `install-windows.bat` → `tools/install_windows.py` makes Start-menu/Desktop shortcuts (`pythonw.exe -m pitwall app`, working folder = checkout, `icon.ico`); `--no-desktop`, `--uninstall`. Windows care: retry report-folder swap, OneDrive Documents, time-limited picker count. Log at `%APPDATA%\Pitwall\pitwall.log`. Since PR #19 it also `pip install --user paramiko`.
- **Charge before the first brownout (PR #13, 9d1c8f0, Nov 9):** in the power module. Per match: Ah used before the first brownout, Ah used after it, lowest-voltage margin over 6.75 V (ANALYSIS_VERSION 4). Event card after the battery chart: bar per match (before navy, after red; no-brownout faded with volts to spare), event median dashed line, summary; comparison row for the median; match brownout tile mentions both. Report version 5.
  - **Why no "charge left" estimate:** Doug asked whether logs can estimate total capacity / charge left. Batteries start charged (12.6–12.9 V rest) and first brown out after only 1.8–5.8 Ah of a ~18 Ah rating: the limit is holding voltage under 250 A peaks, not charge. A model (10 s windows fitting V = E − R·I, excluding brownout ticks; loaded voltage at 240 A starts ~8.8–9.2 V, falls ~0.25–0.3 V/Ah; R ~11–13 mΩ early → 14–18 late, includes wiring) was backtested: predicting each of the 20 fall brownout matches' first brownout from data up to 60%/80% of it ran late by a median 1.5/2.2 Ah, several by 10+ Ah (voltage collapses suddenly near the end). So Pitwall reports measured numbers only.
  - Fall medians: charge before first brownout NERD 4.12 Ah, River Rage 4.74, BOB 4.81 (pooled 20 matches: median 4.7, range 1.8–5.8); after it 1.87 / 1.14 / 0.44 Ah (pooled median 0.95, range 0.1–3.7). No-brownout matches used 4.6–6.1 Ah (River Rage Q12 6.12 Ah with none; NERD Q9 browned at 1.77 Ah with 113 s left) — points to battery differences. **Logging a battery ID per match** would allow per-battery tracking and a real per-battery "charge to brownout" estimate.
- **Scoring module (PR #14, 258e615, v0.5.0, Nov 10):** the second module. Framing doc: https://claude.ai/artifact/AWmX3z2u3LxtRxAA5CZrJL.
  - `pitwall/modules.py` registry: power is the core module (its roll-up is event.py); other modules plug in through summary / roll_up / compare / observations hooks and get their own page section only when the profile sets them up.
  - `pitwall/scoring.py`: the October shot detector, with dips judged against the flywheel's **running level** (median tracking error over the last 1 s, floored at 0) instead of the setpoint. Since April the flywheel runs ~1.4–1.8 rps over its setpoint while feeding, so the setpoint rule counted BOB Q7 as 72 shots instead of ~270. On Newton Q23 the two rules give 253 vs 258. Likely cause: a gain change (most likely kS) — commanded voltage per rps of setpoint is 0.144 in the fall vs 0.136 at Newton, mostly a bigger constant term (fitted 0.8–1.3 V vs 0.36 V). Preferences aren't logged, so this can't be confirmed from logs.
  - Categories: hub / shuttle mid / shuttle full (setpoint ≥ 99.5; `IsFullField` isn't logged). Bursts = shots < 0.6 s apart; BPS while flowing (bursts of 4+) and per trigger second.
  - Match page: tiles, shots per 2 s on the power timeline's axis, shots by period, burst table. Event page: tiles, shots by match, shots-through-each-match strip (5 s bins by time left), by shift, comparison, match table, observations. Profile `[scoring]` section; robot setup picks the keys from the sample log. ANALYSIS_VERSION 5.
  - Doug's decisions (Nov 10): shots (not scored balls) are good enough — season over, no scouting data, FMS fuel can't be split by robot; no video calibration possible for this robot (±25%); dropped the trigger-time breakdown and inactive-shift cards; **shuttle shots broken out separately everywhere**. Unsure whether the shooter gains changed.
  - Fall results (Pitwall counted matches): hub shots per match NERD 196 (median 204), River Rage 158 (165), BOB 200 (212; includes E9 at 46); hub shots per active / inactive shift 46.5/2.8, 33.8/2.1, 49.6/4.4; hub BPS flowing 4.33 / 4.60 / 4.63, per trigger second 3.16 / 3.38 / 3.57; no auto hub shots in River Rage Q7 and BOB Q14.
  - Doug's app profile has the `[scoring]` block (confirmed Nov 14: Scoring tab works).
- **Report tabs (PR #15, a7446dd, v0.5.1, Nov 10):** event and match pages have Overview · Power · Scoring tabs in one file (`pitwall/report/tabs.py`; tab in the address hash, so links, back and reload keep it; no-JS shows all tabs stacked). Match Overview: headline cards, current + battery + shots on one time axis (separate legends, since subsystem and shot colors reuse the palette), things to check. Match links keep the tab you're on; match pages have Previous / Event / Next links that keep the tab.
- **Event Overview charts (PR #16, 2e093dc, v0.5.2, Nov 11):** module headline cards, then charts in place of the match table (compact power donut + shots-by-match bars), "Things to check", other logs. Doug rejected a separate pit-TV page as over-solving. REPORT_VERSION 8.
- **Log fetch (`pitwall/fetch/`; framing doc https://claude.ai/artifact/F2SzcfHrNrAYDJNjDdf7xd). All four build-order steps done Nov 12:**
  - Doug's decisions (Nov 11–12): **read-only on the robot's USB stick** (never move/rename/delete; the team clears it by hand after an event or two); built into the Pitwall app; the pit laptop fetches (leave the DS laptop alone); nudge to clear the stick at 1,000 files; no rclone (Drive push stays manual); his old download tool dropped; `paramiko` OK as the first dependency (SFTP, like AdvantageScope). Step 4 defaults chosen by Claude (Doug said go ahead): prompt lives in the Robot panel; create / add to existing / "not an event" (remembered); creating or adding pulls in the archive's logs for that code.
  - Spare roboRIO 2.0 test (Nov 12): its USB link asks for DHCP instead of sitting at 172.22.11.2, so it was reachable only by IPv6 link-local (found with `ping -6 ff02::1%<iface>`). SFTP as `lvuser` with a blank password lists `/U/logs`; anonymous FTP never answered on IPv4.
  - **Step 1, from a stick (PR #17, 868caf3, v0.6.0):** `pitwall fetch STICK [--archive DIR] [--index-existing]`. Identity from contents (FMS + match fields, enabled time, roboRIO epoch clock after SystemTimeValid; the UTC stamp in the file name as fallback). Index `.pitwall/index.json` (name, size, sha256). Match logs + event-day practice go to the Pitwall event with that code (events learn `code` from their first report); the worker rebuilds when an event's logs folder changes. Checked on the 56 archive logs (4 events), incl. River Rage E16 (blank event name). ~1 s per log to identify.
  - **Archive layout (Doug, Nov 12; PR #18, 895c2e5, v0.6.1):** `--archive` is the folder holding season folders (`2026/`, `2027/`, as on Drive). `<year>/01 events/<date>_<CODE>_<Name>/` (match logs + practice at the event; `boot/`, flat `hoot/`); `<year>/02 practice/<event date>_after_<CODE>_<Name>/<day>/` (practice grouped by the previous event, known when the practice happens, so never renamed; `<year>-01-01_build-season/` before the first event). Doug wanted practice bundled between events but not a chronological mix. Event span = its `01 events` folder date (or first match day) to its last FMS match day, widened by dates set on the Pitwall event. `pitwall fetch --regroup-practice [--yes]` moves existing flat day folders into groups (on his skeleton: Apr 20–24 → after NECMP2, May 11–28 → after NEWTON, Jun 1–4 → after MANOR). His season folder also has `_empty`, `_reorg_plan`, `_unresolved` from the November reorg. Open: whether boot-only logs should go to `_empty` instead of `boot/`.
  - **Steps 2–3, from the robot + Robot panel (PR #19, 9672898, v0.7.0):** `pitwall/fetch/robot.py` finds the rio (10.TE.AM.2 → 172.22.11.2 → roboRIO-<team>-FRC.local → IPv6 link-local with NI prefix `280:2fff:fe` on any link) and reads `/U/logs` over SFTP (lvuser, none/password/keyboard-interactive), read-only; the only command run is `df -kP /U`. Every new file is re-listed for growth (rio clock untrusted). `pitwall/app/robotwatch.py`: presence check every 8 s, listing on appear and every 2 min, auto-fetch only over a wired link (USB, or Ethernet when the laptop's link is wired; never radio) and at most 40 files without a click. Home-page Robot panel: connection, logs waiting, stick files/free space, clear reminder at 1,000, Get logs, From a USB stick…, auto toggle, archive picker, last fetch. CLI `pitwall fetch --robot [ADDR] [--check]`. paramiko optional (`robot` extra; Windows installer installs it; Linux installer only prints `sudo apt install python3-paramiko`; Doug fine with that, Nov 13). `tests/fake_rio.py` stand-in rio records all SFTP requests; tests check reads only. **Not yet run against a real roboRIO.**
  - **Step 4, new event codes + event dates (PR #20, 3ee517e, v0.7.1):** Robot panel prompt per unclaimed code (match logs in the archive no Pitwall event takes): make an event (name from the archive folder, robot, dates from match days), add to an existing event (kept as an extra code in config `codes`; build merges that code's matches instead of skipping them), or not an event (settings `ignored_codes`). Making/adding copies in the archive's match logs + practice from its days and rebuilds at once. Event settings have start/end dates (validated), which widen the archive span.
- **Practice match reports (PR #21, 0b892e8, v0.8.0, Nov 17):** `match.practice_windows`: a DS practice-mode match = auto enable with `/DriverStation/MatchTime` counting down, then teleop within 6 s with the timer still running (the timer reads -1 outside matches, so drilling never matches; no timer key → auto of the game's length). Several per log; each analyzed as its own match (`<log>.pmN.wpilog` parts, ANALYSIS_VERSION 6). One practice report per archive `02 practice/<group>/`, created automatically (profile of the latest event), logs read in place (no copies; boot/hoot skipped). Labels "Oct 27 #1", match table split by day, "Practice average", same counting rules, compared with the latest earlier event (events never compare with practice reports). Home page Practice section. REPORT_VERSION 9. Checked: no false positives in the 22 non-FMS fall event logs; event results unchanged. **Not yet run on real practice-mode logs** (needs e.g. the Oct 20 practice folder, which had two DS practice matches).
  - Idea offered (not decided): a season timeline page (events as markers, practice days between).
- **Health module (PR #22, 7b972aa; PR #23, 5004b6c; v0.9.0, Nov 19):** the third module; event and match pages now have Overview · Power · Scoring · Health tabs. ANALYSIS_VERSION 7, REPORT_VERSION 10. `pitwall/health.py`, `pitwall/report/health_html.py`, profile `[health]` section (the built-in 2026-comp profile has it; robot setup drafts it).
  - Reads the robot's per-check booleans under `/RealOutputs/Health/Faults/*` (skips `Power/`; `CAN/BusErrors`, `CAN/HighUtilization`, `Vision/` count as warnings, the rest as errors), alert text from `/RealOutputs/Alerts/errors|warnings` matched to each check (gives CAN IDs/device names), tread from `/RealOutputs/Usage/Tread/<part>/*`, CAN from `/SystemStats/CANBus/*`, loop from `/RealOutputs/LoggedRobot/FullCycleMS`, `UserCodeMS`, `GCTimeMS` (target 20 ms).
  - Match page: tiles, device list (errors first, time active while enabled, alert text), fault timeline on the match time axis, quiet tread/inspection line, CAN and loop tables, link to Power for power faults. Event page: checks × matches grid, wear table, timing table, comparison with the previous event. Observations: "many-devices" (4+ device errors in one match), "recurring", "device", "loop", "compare-loop", "wear-due" (info level only). Health card on the Overview. Logs from before the health monitor show "no health monitor data" plus CAN/loop.
  - Fall findings: BOB Q2 11 drive devices + gyro reported disconnected the whole match (130 s enabled); River Rage E16 whole drive bus out ~57 s; River Rage Q18 module 1 turn encoder out 155 s; BOB E9 HotTub funnel out 0.2 s. Loop median 24–32 ms with ~90–100% of loops over 20 ms (MABIL1 Q9 worst 4,031 ms). CAN median ~53–64%. Tread ~17.6 km at end of BOB; inspection shows as due in every log because no inspection has been recorded on the robot.
  - Doug's app profile predates the module, so it needs a `[health]` section (copy from `pitwall/profiles/2026-comp.toml`, or redo robot setup) before the tab appears.
- **Fall 2026 run (signed current):** NERD 5.80 Ah/match, 8/10 brownout matches, median 49.3 s left; River Rage 5.83, 7/9, 38.1 s; BOB 5.04, 5/7, 17.8 s. Alliance shifts mean A hub active/inactive: 128/142, 121/159, 117/124. BOB vs River Rage: Drive 3.31 → 2.27 Ah (57% → 45%), Feeder 0.41 → 0.61 Ah.
- **Method correction:** Pitwall subtracts braking current ("signed"); `--abs` reproduces the 2026 hand analyses (~5% higher).
- **Licensing:** tervay/log_reader struct decoder has no license; left out until the author adds one.

## Next
1. Real-data checks (Doug): spare roboRIO `pitwall fetch --robot --check` over USB and Ethernet; a practice folder with DS practice matches (e.g. Oct 20) to check practice detection; add `[health]` to his app profile and look over the Health tab.
2. Try the Windows installer on the pit laptop (Python from python.org; git clone or ZIP).
3. Small app items: team name instead of hard-coded "TJ²" in report headers; edit an existing profile in the app (offer to add a missing module's section); "waiting for logs" event card.
4. More modules: battery tracking needs a per-match battery ID logged; jams and vision are more robot-specific. (Loop timing and CAN health are now in the Health tab.)
- Loose ends: BOB practice log 14-19-55 (10 s enabled, 15 motors "reported disconnected"); FMS teleop-timer delay (Newton) would shift period boundaries a few seconds.
- Open: 2027 PDH; Systemcore log format; bench-measure control-system draw.
