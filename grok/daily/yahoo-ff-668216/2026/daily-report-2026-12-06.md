# Deeper Than daily intelligence — 2026-12-06 (CT, Sunday)

- **Routine:** deeper-than-daily-intelligence-report. Fired ~5:02 PM America/Chicago (3:02 PM PT); collection ran ~5:03–5:07 PM CT. **NFL Week 13 game day** (ESPN scoreboard `week.number = 13`; the dispatch called it "Week 14", but repo and ESPN both say W13). Early games final; at 5:04 PM CT: MIA@DEN 3rd Q (DEN 27-3), PHI@ARI 3rd Q (PHI 28-20), CAR@MIN halftime (MIN 20-0), BUF@NE halftime (NE 20-10). SNF HOU@PIT 7:20 PM CT; MNF DAL@SEA. Byes: BAL, IND, LV, NYJ.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W13 opponent: Baby Arm** (inferred from the rotation; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** 302 to login at 5:03:23 PM CT / 3:03:23 PM PT (seed-built jar; seed still not refreshed since 11/30 5:37 PM CT). One attempt; no login, no retry. **27th+ consecutive Yahoo auth failure on record.** See `evidence/daily-2026-12-06/yahoo-access-attempt.txt`. Last successful Yahoo pull: roster/lineup 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** actual W13 lineup, live matchup score, fantasy points, FAAB, rosters/ownership, FA pool, transactions (**whether the Worthy drop / Harvey IR→BN / K add happened is UNKNOWN**), Yahoo injury tags.
- **Public sources OK:** ESPN JSON scoreboard/box/play-by-play (secondary, stats), ESPN NFL Nation articles, official team X accounts and insiders/beat writers via X API. NWS not re-fetched (games final/underway).
- **Window:** since daily 2026-12-05 (~5:02 PM CT, f3e75e7) through ~5:07 PM CT 12/6. Late-game stats are **in progress as of 5:03–5:04 PM CT**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Golden played and produced; brief ankle scare.** He was active (fact: box score). GB ruled him **questionable to return (ankle)** at 2:46 PM CT, and ESPN play-by-play shows him **back in at ~2:51 PM CT** (Q4 6:55). Final: **6-136-1 on 9 targets**; GB won 33-20. Watch Wednesday's GB report for the ankle.
2. **Our early slate was strong (ESPN box, final; Yahoo points UNKNOWN):**
   - Love 19/31, 344 yds, 3 TD, 1 INT. Caleb 17/34, 234 yds, 3 TD, 0 INT (rain).
   - CMC 15-95 rushing, 5-43-1 receiving. Purdy played (SF removed his Q Sat night) and threw 4 TD.
   - Judkins 12-57 + 2-27. Odunze 5-129-2. LaPorta 3-23 (7 targets).
   - **WAS DEF:** allowed 27 to TEN (Ward 83-yd TD on the first play). Expect poor-to-negative points.
3. **Still in progress at 5:04 PM CT:**
   - McMillan 1-17 at half (CAR trails 0-20 at MIN).
   - **Harvey** (activated, active; official DEN inactives didn't include him): 3-16 rushing (an 18-yd run) and 3-16 receiving through the 3rd quarter. Coleman had 10-51 and led the backfield. That's a timeshare, not a takeover. On our BN unless you moved him.
   - **Collins:** SNF at PIT (7:20 PM CT). Not on the injury report; HOU inactives come ~5:50 PM CT, after this report.
4. **Kickers (only matters if a K was added; UNKNOWN):** Bass 1/1 FG (49) + 1 XP at half. Elliott 4 XP, 0 FG in the 3rd Q. Stevens final 2/2 FG (49) + 2 XP. **Correction:** Zvada kicked for **NYG** (1/1 FG, 2/3 XP), not in Nashville. Earlier reports had him grouped with Stevens there.
5. **Opponent (Baby Arm, last-known roster):**
   - **Higgins was a late scratch** (hamstring) after warming up. Chase went 12-172 on 23 targets.
   - Burrow 306 yds, 0 TD, 1 INT, sacked 5 times. Hubbard 7-30 at half. Jefferson 7-165-1 at half. Kincaid 2-26 at half. Diggs 3-30. Allgeier (box shows ARI) 21-99-1 in the 3rd Q.
   - Still to play: Metcalf (SNF), Dak/Lamb/Darnold (MNF). Walker played TNF. Lamar/Andrews/Tucker on bye.
6. **League injuries for W14 waivers:**
   - **Jayden Daniels:** left ankle, out after 6 plays. X-rays negative, tests Monday, walking boot. Mariota finished. Downgrade for Stevens/WAS offense if he misses time.
   - **Penix:** throwing shoulder, MRI. Dalton starts if he's out.
   - **Gibbs:** ankle, carted but cleared; likely OK.
   - **Sewell:** MCL sprain. **Schwesinger:** season over (IDP only).
   - **Pat Bryant** (DEN WR): 7-101-2 in progress, a possible pickup. Ownership UNKNOWN.

## Actions needed (recommendations only, nothing submitted; each needs your approval)
- **ACT (you): sign back in to Yahoo in the box browser.** This is the 27th+ straight failure. I can't see whether yesterday's moves went through, the score, or the FA pool.
- **Tonight, if not done:** Collins (SNF 7:20 PM CT / 5:20 PM PT) is our last unlocked starter, and no change is needed. Harvey stays BN.
- **PREPARE W14 waivers** (W13 waivers process Wed 12/9, ~3:40 AM CT by past pattern; not verified). Once Yahoo is visible, re-check:
  - Was Worthy dropped / Harvey moved IR→BN / a K added? If not, the IR fix is still required.
  - **K need for W14:** Gay is back from bye, so a streaming K may be droppable or unnecessary. That's your call.
  - QB/WR depth candidates if available: Pat Bryant (DEN WR). Mariota only if Daniels is ruled out.
- **MONITOR:** Golden's ankle (GB Wed report); Daniels tests Mon; Harvey snap share (DEN, Mon); Gibbs Mon.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| golden-played | fact (official + box) | Active; ankle Q-to-return 2:46 PM, returned ~2:51 PM; final 6-136-1 (9 tgt) | @packers 2:46 PM; ESPN box/PBP → 5:03 PM | Golden **Vaqueros WR** | W13 delivered; ankle to monitor for W14 | monitor | GB Wed report | high |
| vaq-early-box | fact (ESPN box, final) | Love 344/3/1; Caleb 234/3/0; CMC 95 rush + 5-43-1; Judkins 84 scrimmage; Odunze 5-129-2; LaPorta 3-23; WAS DEF allowed 27 | ESPN JSON → 5:03 PM | Vaqueros starters (planned lineup; actual Yahoo lineup UNKNOWN) | strong W13 base; DEF a liability | no action | — | high (stats) / low (lineup) |
| harvey-active | fact (beat + box, in progress) | Active; 3-16 rush, 3-16 rec through Q3; Coleman 10-51 leads | Gabriel X 1:31 / 3:52 / 4:30 PM; ESPN box → 5:03 PM | Harvey **Vaqueros** (IR or BN UNKNOWN); Coleman Baby Arm | timeshare; ROS flex-only for now; keeper value intact | monitor | — | moderate |
| purdy-played | fact (team via ESPN) | Q removed Sat ~7 PM ET; 25/34, 308, 4 TD | ESPN 50697464 Sat 7:29 PM → 5:05 PM | Purdy DUGASM; CMC Vaqueros | CMC usage normal | no action | — | high |
| k-results | fact (box) + correction | Bass 1 FG + 1 XP (half); Elliott 4 XP (Q3); Stevens 2/2 FG + 2 XP final; Zvada = NYG (1/1, 2/3 XP) | ESPN box → 5:03 PM | Ks availability/ownership UNKNOWN | W13 K pts depend on unknown add; W14 Gay returns | prepare (W14 K) | W14 waivers | high (stats) |
| collins-snf | fact | HOU@PIT 7:20 PM CT; no injury designation | ESPN scoreboard → 5:04 PM | Collins **Vaqueros WR** | last starter | no action | HOU inactives ~5:50 PM CT (next report) | high |
| opp-baby-arm | fact (official/ESPN) + box | Higgins late scratch; Chase 12-172; Burrow 306/0/1; Jefferson 7-165-1 (half); Allgeier 21-99-1 (Q3, ARI) | ESPN 50703237 12:19 PM; ESPN box → 5:03 PM | Baby Arm (inferred, 11/10 roster) | Higgins miss helps us slightly; Dak/Lamb/Darnold MNF, Metcalf SNF | no action | — | high (facts) / mod (ownership) |
| daniels-ankle | fact (official + ESPN) | Out after 6 plays; X-rays neg; tests Mon; boot | @Commanders 12:16 PM; Garafolo 1:37 PM; ESPN 5:03 PM → 5:05 PM | league; owner UNKNOWN | WAS O/Stevens ↓ if out; Mariota streamer | monitor | Mon tests / W14 waivers | high (injury) / low (duration) |
| league-inj | fact (insider/ESPN) | Penix shoulder MRI (Dalton); Gibbs ankle likely OK; Sewell MCL; Schwesinger season-ending; Trotter concussion; Keon Coleman healthy scratch | Schefter/Garafolo/RapSheet X 12:28–3:49 PM; ESPN → 5:05 PM | league; UNKNOWN | waiver ripple (ATL QB, DET RB health) | monitor | W14 waivers | high |
| fa-candidates | inference | Pat Bryant DEN 7-101-2 (in progress); Mariota (cond.) | ESPN box; Gabriel X 4:53 PM → 5:05 PM | ownership UNKNOWN | possible W14 adds | prepare | W14 waivers (~Wed 3:40 AM CT, inferred) | low–moderate |

## What would change the assessment
- Yahoo re-auth showing yesterday's IR fix/K add did not happen → IR fix is still required before any W14 claim.
- GB listing Golden DNP/limited Wed → W14 WR plan changes.
- Daniels MRI showing a multi-week injury → Mariota becomes relevant; Stevens downgrade.
- Late-game in-game injuries after 5:04 PM CT, or SNF/MNF outcomes, belong to the next report.

## Gaps
- Yahoo: all data UNKNOWN (27th+ failure). W13 matchup score not computed (Yahoo scoring/lineup unverified).
- Late games still in progress at retrieval. HOU inactives not yet posted. No post-game Golden or Harvey quotes found.
- Allgeier on ARI per ESPN box. When or how that happened isn't documented in the repo (not researched this run).
- Zvada team correction: earlier K notes grouped Zvada with Nashville. ESPN box shows he kicks for NYG.
