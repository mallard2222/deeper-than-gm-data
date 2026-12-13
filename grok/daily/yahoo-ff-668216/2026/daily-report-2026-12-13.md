# Deeper Than daily intelligence — 2026-12-13 (CT, Sunday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~5:01–5:08 PM CT (box clock America/Chicago). **NFL Week 14 Sunday** (game day).
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W14 opponent: DUGASM** (inferred from the rotation in `league-rules.md`; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public fetch (no cookies or credentials) got a 302 to login.yahoo.com at 5:01 PM CT. That makes **34+ consecutive Yahoo failures**. See `evidence/daily-2026-12-13/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** live matchup score, actual lineup (including whether Judkins went to bench and Marks to W/R), W14 waiver results, Pat Bryant's status, FAAB (last known $34 on 11/14), rosters and ownership, FA pool.
- **Public sources OK:** ESPN scoreboard and game summaries (site.api.espn.com via box curl, HTTP 200; retrieved 5:01–5:03 PM CT; secondary stat source), and X posts from insiders, team accounts and beat writers (read-only).
- **Window:** since the 2026-12-12 daily (~5:02 PM CT, df5f949) through **cutoff ~5:08 PM CT 12/13**. SNF BUF @ GB (7:20 PM CT; Love, Golden) and MNF PIT @ JAX come **after** the cutoff. LAR @ SF and LAC @ LV were still in the 3rd quarter at collection.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Early and late Vaqueros lines (ESPN, unofficial; fantasy points not computed, since Yahoo scoring wasn't observed):**
   - Caleb 13/25, 222 yds, 2 TD, 1 INT, plus 5-20 rushing (CHI W 29-23).
   - Odunze 4-63 on 6 targets. He limped off in the 2nd half and came back.
   - Nix 24/37, 314 yds, 1 TD, 1 INT (DEN W 24-22). Harvey 2-15 rushing and 7-66 receiving on 7 targets.
   - Henry 15-26-1 TD (BAL L 32-33).
   - Marks 13-40 rushing and 3-15 receiving. Collins 7-83 on 9 targets. HOU lost 19-22 in OT at WSH, so the **WAS DEF allowed 19 in a win**; DEF sacks and turnovers weren't pulled.
   - McMillan 5-71-1 (CAR 52-35). Warren 3-34 (IND 27-0).
   - Rice 3-25 and Downs 2-17 (KC L 20-30, in rain). LaPorta 3-28.
   - **In progress at cutoff:** CMC 9-41 rushing and 3-37 receiving in the 3rd (SF 17-6). Gay (LV) 3/3 FG for 9 pts in the 3rd. Mendoza 13/25, 137 yds.
   - **SNF tonight:** Love and Golden.
2. **Golden: no new official news.** He has no official designation. Unofficial aggregators list him "probable (ankle)". Packers inactives come out ~6:50 PM CT, after this report. Odunze locked at noon, so no pivot is possible.
3. **Odunze (Vaqueros): in-game ankle/leg scare.** MidwayHQ reported at 2:20 PM CT that he limped off, took a knee, and was back in. A postgame report (Devan_Kaney, 3:35 PM CT) says he "feels fine". There's no official injury news. **Monitor** Wednesday's Bears report.
4. **Mahomes hamstring:** RapSheet (2:46 PM CT) saw him grabbing his left hamstring. Postgame, he reportedly said he'll be ready next week (secondary relay, nflpresserwire_). This matters for **Rice and Downs** in W15 (KC vs NE, Monday 12/21). **Monitor** KC's report starting Wednesday or Thursday.
5. **League waiver note: Pacheco's value is up.** Gibbs was inactive (ankle; Schefter, Garafolo and Rapoport ~10:31 AM). Vaki was ruled out mid-game (ribs/neck; RapSheet 2:57 PM). Pacheco went 15-57 rushing and 1-20 receiving in his debut. Pacheco's Deeper Than owner is **UNKNOWN**. Week 15 waivers are Tuesday night.
6. **Pat Bryant (watchlist, Yahoo status UNKNOWN):** 4-79-1 on 6 targets. That supports the Bryant-for-Wan'Dale idea if he's still a FA.
7. **Opponent DUGASM (inferred): Kyren Williams** had only 4-31 into the 3rd while Corum led the work, and Corum limped at one point (fan reports only). Kyren is playing through a toe injury (secondary reports).

## Actions needed (recommendations only; nothing submitted; each needs your approval)
- **ACT (you): check Yahoo.** That's the 34th+ failed pull. Confirm the live score, the W14 lineup that actually locked (was Marks in W/R?), W14 waiver results including Bryant, and FAAB. **Deadline:** before W15 waivers process (Tue night, Game Time Tuesday).
- **PREPARE — W15 waivers:** Pat Bryant (if FA) for Wan'Dale. Pacheco (if FA) is a speculative RB add, depending on Gibbs and Vaki updates. **Deadline:** Tue 12/15 claim deadline. Needs your OK.
- **MONITOR:** Golden at SNF (inactives ~6:50 PM CT). Odunze, Mahomes and Gibbs/Vaki on midweek injury reports (Wed 12/16).
- **No action:** everyone else.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| w14-early-lines | fact (stats, secondary) | Vaqueros box-score lines listed above; early games final; SF/LV in progress | ESPN summary API → 5:02 PM | Vaqueros | Matchup outcome unknown (no Yahoo) | no action | — | high (stats) |
| odunze-scare | report (beat/fan) | Limped off, then returned (~2:20 PM); postgame "feels fine" | MidwayHQ 2132209089761644591 (2:20 PM); Devan_Kaney 2132227836345782437 (3:35 PM) → 5:05 PM | Odunze **Vaqueros** | W15 risk low-moderate | monitor | Wed 12/16 report | moderate |
| mahomes-hammy | fact (insider observation) + report | Grabbed his left hamstring after a run; postgame "I'll be ready to go by next week" (secondary relay) | RapSheet 2132215611174621259 (2:46 PM); nflpresserwire_ 2132245416939048990 (4:44 PM) → 5:05 PM | Rice, Downs **Vaqueros** | W15 KC passing risk if Mahomes is limited | monitor | Wed–Fri KC reports | moderate |
| gibbs-inactive | fact (official via insiders) | Gibbs inactive (ankle) | Pelissero 9:04 AM; Schefter/Garafolo/RapSheet 10:31–10:32 AM → 5:04 PM | Gibbs Wet Serapas (11/10) | League RB value shift | no action (league) | — | high |
| vaki-out | fact (official via insider) | Vaki questionable to return (2:08 PM), then OUT (ribs/neck) (2:57 PM) | Schefter 2132205995543634117; RapSheet 2132218375350989179 → 5:04 PM | Vaki UNKNOWN | Pacheco is DET's lead back if both miss W15 | prepare (Pacheco if FA) | Tue 12/15 waivers | moderate |
| pacheco-debut | fact (stats) | 15-57 rushing and 1-20 receiving; 69% of snaps after Vaki's injury (daverichard, secondary) | ESPN → 5:02 PM; daverichard 2132227818557976823 | UNKNOWN | W15 RB2/flex if Gibbs and Vaki sit | prepare | Tue 12/15 | moderate |
| bryant-w14 | fact (stats) | Pat Bryant 4-79-1 (6 targets) | ESPN → 5:02 PM | UNKNOWN (watchlist) | Supports the W15 add over Wan'Dale (season over) | prepare | Tue 12/15 | moderate |
| kyren-light | fact (stats, partial) + rumor | Kyren 4-31 into the 3rd; Corum-led; fans report Corum limped | ESPN → 5:02 PM; fan posts (quarantined) | DUGASM (11/10) | Opponent RB output low so far | no action | — | moderate |
| golden-sunday | absence of official news + aggregator | No GB news; aggregators say "probable (ankle)" | freeplays 2132136005587091831; packers_access 2132104536676323701 → 5:04 PM | Golden **Vaqueros** | Already locked in at the noon decision point | no action | — | moderate |
| yahoo-fail | gap | Yahoo 302 to login (34th+) | box curl 5:01 PM | — | Lineup, score, waivers, FAAB all unknown | act (you check) | before Tue waivers | — |

## What would change the assessment
- Golden ruled inactive at ~6:50 PM CT → zero from that slot (no pivot possible). That would be news for the next report.
- An official Bears injury designation for Odunze, or a KC Mahomes limitation midweek → W15 lineup planning.
- Gibbs and/or Vaki ruled out for W15 → raise Pacheco's priority if he's a FA.
- Yahoo shows Bryant or Pacheco is rostered → drop those ideas.

## Gaps
- **Yahoo:** all data UNKNOWN (34th+ failure; no credentials used).
- **No official team injury pages were pulled** (Sunday; there are no practice reports). Statuses come from insider posts.
- **Fantasy points weren't computed;** league scoring is half-PPR, but kicker and DEF scoring details weren't applied.
- **SNF, MNF, and the ends of SF/LAR and LAC/LV** fall after the cutoff.
