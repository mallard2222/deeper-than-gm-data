# Deeper Than daily intelligence — 2026-11-29 (CT, Sunday game day)

- **Routine:** deeper-than-daily-intelligence-report (collection ~5:01–5:10 PM America/Chicago). **NFL Week 12** (ESPN scoreboard `week.number = 12`; the run request said "Week 13", but the repo and the feed both say Week 12). Noon and 3:25 PM games are underway or final. **LV@CLE SNF 7:20 PM CT** (not started). **CAR@TB MNF Mon 11/30 7:15 PM CT.**
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W12 opponent: FFAmuseBouche** (inferred, not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** 302 to login at 5:01:31 PM CT (jar built from the seed, seed mtime 8:34 AM CT today, 57 yahoo cookies). One attempt; no login, no retry. **19th consecutive Yahoo auth failure on record.** See `evidence/daily-2026-11-29/yahoo-access-attempt.txt`.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** actual W12 lineup (including whether W/R is Judkins or Marks), live W12 score vs opponent, rosters/ownership, FAAB, pending claims, waiver order, FA pool, transactions, trade status.
- **Public sources OK:** ESPN box-score/injury JSON (secondary), insiders via X API (Schefter, Rapoport, Pelissero, Yates, Fowler, Garafolo), CBS/RotoWire, FantasyPros, Raiders Wire, NFL.com, panthers.com, NWS.
- **Window:** since daily 2026-11-28 (~5:05 PM CT, bc4cae3) through ~5:10 PM CT 11/29. Deduped against 11/28; syndicated repeats collapsed to the original.
- **Points below are computed by me from ESPN box scores using league half-PPR. They are not Yahoo scores.**
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Last-known Vaqueros roster (repo, not current Yahoo)
QB Love, Mendoza · RB Henry, McCaffrey · WR Collins, Golden · TE Warren · W/T McMillan · W/R Marks (11/28 lean: Judkins) · BN Rice, C. Williams, LaPorta, Downs, Judkins, Nix, Odunze, Wan'Dale Robinson, Worthy · IR Harvey · K Gay · DEF WAS. FAAB $34 (unverified since 11/14).

## Andrew-facing summary
1. **Noon results: everyone played, no in-game injuries. Box scores below (secondary source).**
   - **Henry:** 20-83 rushing, 1-3 receiving (~9.1). HOU won 26-23 in OT.
   - **Collins:** 6-102 on 8 targets (~13.2).
   - **Marks:** 7-13 rushing, 4-35 receiving on 7 targets (~6.8). **Montgomery:** 13-35, 2-14. This confirms the committee: Montgomery got the early downs, Marks the passing downs.
   - **Warren:** 6-63 on 9 targets (~9.3), with Anthony Richardson starting at QB for IND.
   - No injury entries for any of our players in the play-by-play or ESPN injury lists.
   - **Inference:** if W/R is still open (Marks wasn't locked at noon), Judkins tonight was the right side of yesterday's lean. Marks's ~6.8 is the bar Judkins needs to clear. Yahoo can't confirm which one is actually in the slot.
2. **CMC (in progress):** 6-34 rushing, 3-11 receiving at halftime (snapshot). SEA leads 17-3 and Mac Jones is 6/14 for 36. **Inference:** the game script is turning against SF; CMC's receiving role partly offsets that. No injury.
3. **WAS DEF (in progress):** 3 interceptions of Josh Johnson, 7 points allowed, 0 sacks (snapshot early 3Q, tied 7-7). Strong so far. Burks (WAS WR) was carted off with a hip injury; that doesn't affect DEF scoring.
4. **SNF LV@CLE (Mendoza QB2, Gay K, Judkins W/R-or-BN): Bowers trending OUT.**
   - **Report:** Rapoport, 9:46 AM CT (GameDay video, text via CBS/RotoWire): Bowers "unlikely" to play; he'll warm up and see. Schefter, 10:57 AM CT: "signs point to him not playing... the guess right now is a no-go" (he called it a guess).
   - **Official:** still Questionable. Official inactives come ~5:50 PM CT, after this report.
   - Browns WR Denzel Boston (quad, Q) is a "long shot" (Schefter).
   - **Inference:** a mild downgrade for Mendoza (Mayer and Bech are the targets), and a slight lean toward the run for both teams. Boston being out tilts CLE further toward Judkins.
   - **Weather (NWS, updated 2:01 PM CT):** 45–46°F, light rain 98–99% PoP, SE/S 8–9 mph. Light rain was observed at the lakefront at 4:40 PM CT. Unchanged from yesterday except 2–3°F colder. A mild negative for passing and kicking.
   - **No lineup alternative exists:** Love's game is done (QB), and no other K is known without Yahoo.
5. **McMillan (MNF W/T): no change, still no designation.** No Sunday reporting. TB weather is benign (66–67°F, 3 mph, ≤10% PoP). His Monday inactive (~5:45 PM CT Mon) still has **no fallback**: every bench WR/TE has already played, so Warren is no longer an option.
6. **League-wide (ownership unknown, Yahoo down):**
   - **Purdy** likely to return W13 at NYG (Schefter, report; "mid-ankle sprain"). Positive for CMC's ROS outlook.
   - **Jacobs** likely back next week vs NO (Rapoport, report). Affects the opponent (FFAmuseBouche) and lowers Kaleb Johnson's value.
   - **Chiefs switch kickers:** Justin Tucker kicks Thu vs LAR instead of Butker (HC Reid, official statement). Butker's fantasy value is now ~0; Tucker is a K add candidate if a K is needed.
   - **Chris Rodriguez Jr. (JAX):** 3 rushing TDs (12-38) with Tuten out. TD-dependent; possible W13 waiver interest.
   - **Anthony Richardson started for IND.** One game: Warren 9 targets, J. Taylor 21-133-2.
   - **In-game injuries:** Will Anderson Jr. (HOU) eye, OUT, hospital eval; Bateman stinger plus concussion eval; Brenton Strange (JAX TE) concussion eval; Ollie Gordon II knee; Shough shoulder (returned); Charbonnet shoulder (returned); Burks hip (carted); David Bailey (NYJ) knee MRI. Tee Higgins was inactive.
   - **Aiyuk "impressed" in practice** (Rapoport video): WAS W13 watch, quarantined.

## Actions needed (recommendations only, nothing submitted; each needs your approval)
- **ACT (you): re-sign in to Yahoo in the box browser.** This is the 19th straight failure. I can't confirm your lineup, the live score, FAAB, claims or waiver order ahead of the Wed W13 waivers.
- **CHECK (you, before 7:20 PM CT tonight):** in Yahoo, confirm W/R holds the player you intended. If Marks was locked at noon, nothing more to do. If W/R is Judkins, he starts unless he's on the ~5:50 PM CT inactive list (he isn't expected to be; no designation). Mendoza and Gay stay in.
- **MONITOR:**
  - **~5:50 PM CT:** SNF inactives (Bowers, Boston; confirm Judkins/Mendoza/Gay active).
  - **Mon ~5:45 PM CT:** McMillan (no fallback).
- **PREPARE (W13 waivers, ~Wed 12/2; deadline TBD on Yahoo):**
  - Re-rank RB adds: Kaleb Johnson down (Jacobs back); Chris Rodriguez Jr. (TD spike); Emmett Johnson (Walker).
  - K: Tucker, only if Gay's outlook changes.
  - Don't bid anything until Yahoo access shows FAAB and ownership.
- **No action:** Henry, Collins, Marks, Warren (games final), Love, Golden, Caleb, LaPorta, Odunze, Rice, Downs, Worthy, Nix (games done).

## Material items
| id | type | what / when (CT) | source (pub → retrieved) | owners (last-known) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| noon-results | fact (box score, secondary) | Henry 20-83/1-3; Collins 6-102; Marks 7-13/4-35 (7 tgt); Warren 6-63 (9 tgt); no injuries | ESPN summary JSON live → ~5:02 PM | **Vaqueros** | W12 points banked (~9.1/13.2/6.8/9.3 computed); Marks pass-down role confirmed | no action | — | high (stats) / mod (pts calc) |
| marks-committee | fact + inference | Montgomery 13 car vs Marks 7 car + 7 tgt | ESPN box → ~5:02 PM | **Vaqueros** | ROS: Marks = low-end flex while Montgomery healthy | monitor | W13 lineup | moderate |
| cmc-live | fact (snapshot) | 6-34 + 3-11 at half; SF trails 17-3 | ESPN → ~5:04 PM | **Vaqueros RB** | negative script; no injury | none | — | moderate |
| was-def-live | fact (snapshot) | 3 INT, 7 allowed, 0 sacks (3Q) | ESPN → ~5:04 PM | **Vaqueros DEF** | strong game so far | none | — | moderate |
| bowers-trending-out | report (Rapoport 9:46 AM; Schefter 10:57 AM "guess") | Unlikely to play; official Q | CBS 10:58 AM ET; Raiders Wire 10:19 AM PT → ~5:06 PM | Mendoza **Vaqueros QB2** (Bowers owner unknown) | mild QB2 downgrade; slight run tilt (Judkins neutral+) | monitor | inactives ~5:50 PM CT | moderate-high |
| boston-longshot | report (Schefter) | CLE WR Boston "long shot" (quad, Q) | Raiders Wire transcript → ~5:06 PM | Judkins **Vaqueros** (indirect) | CLE run tilt | monitor | ~5:50 PM CT | moderate |
| cle-weather | fact (NWS forecast + obs) | Light rain 98–99%, 45–46°F, SE/S 8–9 mph; rain observed 4:40 PM | NWS CLE upd. 2:01 PM CT → ~5:03 PM | Mendoza, Gay, Judkins | mild pass/kick negative | none (no alternatives) | 7:20 PM CT | high (rain) |
| mcmillan-nochange | fact (official, 11/28) | No designation; no new news | panthers.com 11/28 → ~5:07 PM | **Vaqueros W/T** | starts MNF; no fallback | monitor | Mon ~5:45 PM CT | high (status) |
| tb-weather | fact (NWS) | 66–67°F, 3 mph, ≤10% PoP | NWS TBW upd. 12:57 PM CT → ~5:03 PM | McMillan | benign | none | — | high |
| purdy-w13 | report (Schefter 9:55 AM) | Likely returns W13 @NYG ("not certain") | X → ~5:03 PM | CMC **Vaqueros** | ROS QB upgrade for SF | monitor | W13 | moderate |
| jacobs-return | report (Rapoport 10:18 AM) | Likely back next week vs NO | X → ~5:03 PM | opp (FFAmuseBouche, inferred) | Kaleb Johnson value down; opp W13 RB back | monitor | W13 waivers Wed | moderate |
| kc-kicker | fact (HC statement) | Tucker kicks Thu over Butker | Schefter/Rapoport 11:54 AM → ~5:03 PM | owners unknown | Butker ~0; Tucker K add | monitor | W13 waivers / Thu lock | high |
| c-rodriguez | fact (box) | 12-38-3 TD (Tuten out) | ESPN → ~5:03 PM | unknown | TD spike; waiver interest | monitor | Wed waivers | high (stats) / low (ROS) |
| richardson-ind | fact (start) + report | Richardson started; Warren 9 tgt | Rapoport/Fowler 11:42–11:48 AM; ESPN | Warren **Vaqueros TE** | one-game sample; neutral-to-positive | monitor | W13 | moderate |
| ingame-injuries | fact (insiders) | Anderson eye OUT/hospital; Bateman, Strange concussion evals; O. Gordon knee; Burks hip; Bailey MRI; Charbonnet/Shough returned | Schefter/Rapoport 12:32–4:15 PM → ~5:03 PM | owners unknown | league depth hits | monitor | W13 | high (event) / low (severity) |
| yahoo-auth | fact (collection) | 302 login 5:01 PM; 19th straight | local | — | blind on lineup/score/waivers/FAAB | act (Andrew re-auth) | before 7:20 PM CT tonight (lineup check) / Wed waivers | high |

## Would change the assessment
- Judkins, Mendoza or Gay unexpectedly inactive at ~5:50 PM CT → no unlocked replacements are known: every bench player has already played, and no other QB or K is on the roster. That slot would score zero. Only a Yahoo FA pickup could cover it, and that needs your approval and Yahoo access.
- Bowers active → Mendoza's downgrade is erased.
- McMillan inactive Monday → a zero at W/T; nothing can be done.
- Yahoo showing a different lineup or opponent, or a W/R slot that's already locked.

## Not verified / gaps (quarantined)
- See `grok/intel/yahoo-ff-668216/2026/quarantine/2026-11-29-daily-unvalidated.md`.

## Evidence
- `grok/daily/yahoo-ff-668216/2026/evidence/daily-2026-11-29/`: sources.md, yahoo-access-attempt.txt, espn-boxscore-extract.txt, official-reports-extract.txt, x-search-extract-1.txt, weather-nws-extract.txt
- `grok/daily/yahoo-ff-668216/2026/batches/batch_20261129T170100_daily-intel.json`
