# Deeper Than daily intelligence — 2026-12-15 (CT, Tuesday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~4:55–5:05 PM CT (box clock America/Chicago). NFL Week 15 Tuesday; no games since MNF.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **Playoff status and W15 opponent: still UNKNOWN** (Yahoo not observed).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public GET (no cookies or credentials, no login) got a 302 to login.yahoo.com at 4:55:54 PM CT. That makes **36+ consecutive failures**. See `evidence/daily-2026-12-15/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT. (Andrew's Yahoo sign-in in chat is still pending as of this run.)
- **Not collected from Yahoo (UNKNOWN, NOT zero):** W14 result, standings/playoff status, W15 opponent, W14/W15 waiver results, FAAB (last known $34 on 11/14), rosters/ownership, FA pool.
- **Public sources OK:** ESPN scoreboard + injuries feed (site.api.espn.com, HTTP 200, ~4:55 PM CT); X search (read-only, start 2026-12-14T23:00Z, retrieved ~4:57–5:00 PM CT).
- **Window:** since the 2026-12-14 daily (cutoff ~5:06 PM CT, a0e3375) through **cutoff ~5:05 PM CT 12/15**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Gibbs (DET) expected back W15.** Dan Campbell (Tue, via Justin Rogers/DetroitFootball.net; ESPN feed 8:21 AM CT; 97.1 The Ticket relay) said the "early plan" is for Gibbs (ankle) to return Sunday night at MIN. That **downgrades Pacheco** as a speculative add. Gibbs's last-known owner is Wet Serapas (11/10).
2. **Judkins: no new official news.** The last confirmed status is still Monday's (Monken: in concussion protocol). ESPN's feed label went from Out to "Questionable" at 6:03 AM CT with no comment or source, so it's **quarantined, not a confirmed upgrade**. Browns' first W15 report is Wed. Plan W15 (at NYG, Sun noon) without him unless he clears; Marks is the W/R fallback.
3. **Raheim Sanders is now the consensus #1 W15 RB add** (many fantasy outlets Tue; one cites ~6–9% rostered elsewhere; Deeper Than ownership UNKNOWN). One outlet suggests 15–20% FAAB. Pat Bryant is still on most top-add lists.
4. **Mahomes (Rice/Downs): no new information** beyond Monday ("expects to play"). KC plays **Monday 12/21** vs NE, so Rice/Downs lock Monday night. KC practices from Thursday.
5. **MNF:** JAX 27, PIT 9 (final). No known Vaqueros exposure.
6. **Odunze, Golden, CMC, Caleb, Love, Henry, LaPorta, Collins, Marks, T. Warren, Mendoza, Gay:** no new injury news Tuesday.

## Actions needed (recommendations only; nothing submitted; each needs your approval)
- **ACT (you): check Yahoo**: playoff status/W15 opponent, W14 result, waiver results and FAAB. **Deadline: W15 waivers process around tonight/Wednesday** (Game Time Tuesday, 1-day waiver time per settings; exact processing time not verified). If Yahoo sign-in finishes in chat, the next run can verify all of this.
- **PREPARE — W15 claim (only if still competing and FA; needs your OK):** Raheim Sanders (drop Wan'Dale) remains #1, then Pat Bryant. **Drop Pacheco from consideration** (Gibbs is expected back).
- **PREPARE — lineup locks:** CMC Thu 12/17 7:15 PM CT; Caleb/Odunze Sat 12/19 7:20 PM CT; Judkins decision by Sun 12/20 noon CT; Rice/Downs Mon 12/21.
- **MONITOR:** Judkins on Wed CLE report; Gibbs Wed DET report; Mahomes Thu practice; Odunze on CHI's first W15 report.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| gibbs-return | report (HC via beat reporter) | Campbell Tue: "early plan" is Gibbs back this week (ankle) | ESPN injuries feed (Justin Rogers, DetroitFootball.net) 8:21 AM; vikingzfanpage 2132890429364592743 (11:28 AM, 97.1 radio relay); TruckingViking 2132882593771299176 ("hopeful") → ~5:00 PM | Gibbs Wet Serapas (11/10); Pacheco UNKNOWN | Pacheco loses W15 flex appeal; Gibbs owner gets RB1 back | no action (drop Pacheco idea) | Wed DET report | moderate-high |
| judkins-label | **quarantined signal** | ESPN feed status Out→"Questionable", no comment (6:03 AM) | ESPN injuries feed → 4:55 PM | Judkins **Vaqueros** | Not an official designation; no source; last confirmed = in protocol (Mon) | monitor | Wed CLE report; Sun noon | low |
| sanders-consensus | report (fantasy consensus) | Sanders #1 W15 RB add across outlets; FAAB suggestions 6–20% | MatchupModel 2132862788150133244 (9:38 AM); FantasyChalkHQ 2132883435785945191 (11:00 AM); ChevStats 2132967405953704319 (4:33 PM) → ~5:00 PM | UNKNOWN | Judkins handcuff; W15 RB2/flex if Judkins out | prepare (your OK) | W15 waiver run | moderate |
| mahomes-nochange | absence of new info | No new official update since Mon "expects to play" | ESPN feed (RapSheet, Mon 7:47 AM); X search Tue: opinion only → ~5:00 PM | Rice, Downs **Vaqueros** | KC Mon 12/21 vs NE; low-moderate risk | monitor | Thu–Sat KC reports | moderate |
| mnf-final | fact (score) | JAX 27, PIT 9 | ESPN scoreboard 401873123 → 4:55 PM | no known Vaqueros | none | no action | — | high |
| yahoo-fail | gap | Yahoo 302 to login (36th+) | box curl 4:55:54 PM | — | Everything Yahoo-side UNKNOWN | act (you) | W15 waivers | — |

## What would change the assessment
- Yahoo shows Vaqueros eliminated with no consolation stakes → W15 adds become keeper-only decisions.
- Browns list Judkins as a limited/full participant Wed, or he clears protocol → Sanders priority drops.
- Gibbs DNP Wed–Thu → Pacheco back to speculative.
- Mahomes limited/DNP Thu–Fri → downgrade Rice/Downs.

## Gaps
- **Yahoo:** all data UNKNOWN (36th+ failure; no credentials used).
- **No official W15 injury reports yet** (first ones Wed). Tuesday statuses come from coach comments relayed by reporters.
- No NWS pull this run (no new weather-sensitive decision; Sat BUF forecast from 12/14 still stands until Thu–Fri recheck).
