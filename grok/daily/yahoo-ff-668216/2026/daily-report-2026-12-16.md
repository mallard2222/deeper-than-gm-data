# Deeper Than daily intelligence — 2026-12-16 (CT, Wednesday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~4:57–5:05 PM CT (box clock America/Chicago). NFL Week 15 Wednesday; first official W15 practice reports (most teams held walkthroughs, so many designations are estimates). No games in window.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **Playoff status and W15 opponent: still UNKNOWN** (Yahoo not observed).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public GET (no cookies or credentials, no login) got a 302 to login.yahoo.com at 4:57:30 PM CT. That makes **37+ consecutive daily-run failures** (38+ attempts counting this morning's 8:03 AM CT W15 reconciliation wall). See `evidence/daily-2026-12-16/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** W14 result, standings/playoff status, W15 opponent, W15 waiver results, FAAB (last known $34 on 11/14), rosters/ownership, FA pool.
- **Public sources OK:** ESPN scoreboard + injuries feed (site.api.espn.com, HTTP 200, 4:57:44 PM CT; a dated-range scoreboard query returned 400, default endpoint used); X search (read-only, start 2026-12-15T23:00Z, retrieved ~4:58–5:02 PM CT).
- **Window:** since the 2026-12-15 daily (cutoff ~5:05 PM CT, 87ab769) through **cutoff ~5:05 PM CT 12/16**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Judkins (CLE) did NOT practice Wednesday and is still in concussion protocol.** This is FACT from the official Browns report, via Chris Easterling of the Akron Beacon Journal (ESPN feed 3:22 PM CT) and NFL.com/@AroundTheNFL (4:06 PM CT). Monken (presser relay 11:35 AM CT, REPORT): "it's going to be difficult for a running back if he doesn't practice this week to be able to play, against this defense." **The quarantined ESPN "Questionable" label is NOT validated** (it was a generic feed label, not an upgrade). Lean: **Judkins likely OUT W15 at NYG.** Plan to bench him; Marks is the W/R fallback.
2. **Raheim Sanders' value rises further** as the likely CLE lead back again (24-107-2 in W14). He's still the #1 W15 RB add *if* he's a free agent and the Vaqueros are still competing (ownership UNKNOWN).
3. **CMC: no injury designation** for Thursday @LAC. FACT: SF's final report lists Out: Lenoir; Q: Evans, Greenlaw, Puni, Deebo (Nick Wagoner/ESPN 3:34 PM CT; Maiocco/NBCS). **Start. Locks Thu 12/17 7:15 PM CT** (SF −10.5; SoFi indoor).
4. **Odunze / Caleb: not on the Bears' Tue (estimated) or Wed report.** FACT (Bears beat: Chris Emma 12/15 6:16 PM CT; Hayden Graham 2:33 PM CT). Loveland (CHI TE) DNP, out per Ben Johnson. Sat 7:20 PM CT @BUF (BUF −3). Forecast cloudy, 31°F (AccuWeather via ESPN, 4 days out).
5. **Gibbs (DET, Wet Serapas) limited Wednesday** (estimated, walkthrough) per the Lions' official report. Brad Galli (WXYZ, 3:40 PM CT) says he's expected to play Sunday. **Pacheco stays off the add list.**
6. **Mahomes (Rice/Downs): no new official information.** KC's first practice is Thu. KC also signed K Justin Tucker Wednesday (Garafolo); reason not collected, and there's no Vaqueros exposure (our K is Gay).
7. **No new injury news Wednesday** for Henry, Collins, Marks, T. Warren, Golden, Love, LaPorta, Mendoza, Gay or Wan'Dale Robinson. None appeared in the collected Wed report coverage. That is not confirmation of full participation.

## Actions needed (recommendations only; nothing submitted; each needs your approval)
- **ACT (you): check Yahoo**: playoff status/W15 opponent, W14 result, W15 waiver results, FAAB, and whether Sanders/Bryant are still FA. After the W15 waiver run, FA adds are first-come (exact clear time not verified).
- **PREPARE: W15 add (only if still competing and Sanders is FA; needs your OK):** Raheim Sanders (drop Wan'Dale, per prior plan), then Pat Bryant. **Deadline:** before CLE @NYG Sun 12/20 noon CT. Adding earlier avoids competition.
- **PREPARE: lineup:** CMC start (locks **Thu 12/17 7:15 PM CT**). Caleb/Odunze start (Sat 12/19 7:20 PM CT). **Judkins: plan to bench** unless he practices Thu/Fri (CLE Fri game status decides; lock Sun noon CT). Rice/Downs: Mon 12/21 7:15 PM CT; watch Mahomes Thu–Sat.
- **MONITOR:** Judkins Thu/Fri participation and Fri designation; Mahomes Thu practice; Gibbs Thu/Fri (only matters for Pacheco/league context).

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| judkins-dnp | **fact** (official report) + report (coach) | DNP Wed, still in concussion protocol; Monken: hard to play without practicing | ESPN feed (Easterling) 3:22 PM; @AroundTheNFL 2133322988384817213 4:06 PM; @nflpresserwire_ 2133254641131676133 11:35 AM → ~5:00 PM | Judkins **Vaqueros** | Likely OUT W15; ROS returns once cleared; keeper value unaffected long-term | prepare (bench; Marks fallback) | Fri CLE status; Sun 12/20 noon | high (DNP) / moderate (W15 OUT lean) |
| judkins-quarantine | quarantine resolution | ESPN "Questionable" label (12/15) not validated by team report | as above | Vaqueros | no upgrade | close (not validated) | — | high |
| sanders-up | inference | Sanders likely CLE lead back W15 if Judkins sits | derived from judkins-dnp; W14 24-107-2 (ESPN) | UNKNOWN | W15 RB2/flex; Judkins handcuff; keeper flier | prepare (your OK) | before Sun noon | moderate-high |
| cmc-clear | **fact** (official report) | No designation for Thu @LAC | @nwagoner 2133314725828317251 3:34 PM; @NBCS49ers 2133323329520218122 4:08 PM; ESPN feed (Maiocco) 3:37–3:40 PM → ~5:00 PM | CMC **Vaqueros** | Start; early lock | act (start, already default) | Thu 7:15 PM | high |
| chi-report | **fact** (official report) | Odunze/Caleb not listed Tue/Wed; Loveland DNP | @ChrisEmma1 2132993254975246487 (12/15 6:16 PM); @HGrahamNFL 2133299481424613785 2:33 PM; @JGrossReporter 2133333829159186703 4:49 PM → ~5:00 PM | Odunze, Caleb **Vaqueros** | Start both; Loveland out → minor target bump | no action | Sat 7:20 PM | high |
| gibbs-lp | **fact** (official estimate) + report | LP Wed (walkthrough estimate); expected to play | ESPN feed (Lions X) 3:11 PM; @BradGalli 2133316313535877189 3:40 PM; @DFJSports 2133314086578393573 3:31 PM → ~5:00 PM | Gibbs Wet Serapas (11/10); Pacheco UNKNOWN | Opp. owner keeps RB1; Pacheco low value | no action | Fri DET | moderate-high |
| mahomes-nochange | absence of new info | No official update; KC practices Thu | X search: opinion only; ESPN feed last entry 12/14 → ~5:00 PM | Rice, Downs **Vaqueros** | KC Mon 12/21 vs NE (KC −10.5) | monitor | Thu–Sat KC reports | moderate |
| kc-tucker | fact (transaction) | KC signed K Justin Tucker to active roster | ESPN feed (Garafolo) 3:39 PM → 4:57 PM | n/a | none for Vaqueros | no action | — | high |
| kraft-ir | fact (transaction) | GB placed Kraft on IR | ESPN feed 3:09 PM → 4:57 PM | Good Strongs (11/10) | already season-ending; no change | no action | — | high |
| weather-buf | forecast | CHI@BUF Sat: cloudy 31°F | ESPN scoreboard/AccuWeather → 4:57 PM | Caleb, Odunze | no change yet | monitor (Thu–Fri recheck) | Fri | low-moderate |
| yahoo-fail | gap | Yahoo 302 to login (37th+ daily) | box curl 4:57:30 PM | — | Everything Yahoo-side UNKNOWN | act (you) | before Thu lock ideally | — |

## What would change the assessment
- Yahoo shows Vaqueros eliminated with no consolation stakes → W15 adds become keeper-only decisions.
- Judkins LP/FP Thu–Fri and/or cleared from protocol → back in W15 consideration; Sanders priority drops.
- Mahomes limited/DNP Thu–Fri → downgrade Rice/Downs.
- CMC added to report late (illness) before Thu kickoff → pivot (unlikely).
- Gibbs DNP Thu–Fri → Pacheco back to speculative.

## Gaps
- **Yahoo:** all data UNKNOWN (37th+ daily failure; no credentials used).
- Wednesday reports for DET/CHI and others were walkthrough **estimates**.
- Team official sites not fetched directly; official reports taken via named beat reporters and team X relays.
- Wan'Dale Robinson (NYG), Henry (BAL), Collins/Marks (HOU), Warren (IND), Golden/Love (GB), LaPorta (DET), Mendoza/Gay (LV): no mention in collected Wed coverage. Not proof of full participation.
- No NWS pull (ESPN/AccuWeather forecast recorded; recheck Thu–Fri).
