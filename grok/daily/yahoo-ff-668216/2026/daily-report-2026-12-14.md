# Deeper Than daily intelligence — 2026-12-14 (CT, Monday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~5:01–5:06 PM CT (box clock America/Chicago). **NFL Week 14 Monday** (MNF PIT @ JAX kicks 7:15 PM CT, after cutoff; no known Vaqueros exposure).
- **League:** yahoo-ff-668216 / Vaqueros team 8. **Playoff status and W15 opponent: UNKNOWN** (see "Playoff picture" below; Yahoo not observed).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public fetch (no cookies or credentials, no login) got a 302 to login.yahoo.com at 5:01:20 PM CT. That makes **35+ consecutive Yahoo failures**. See `evidence/daily-2026-12-14/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** W14 final matchup score/result, the W14 lineup that actually locked, standings/playoff seeding, W15 opponent, W14 waiver results (incl. Pat Bryant), FAAB (last known $34 on 11/14), rosters/ownership, FA pool.
- **Public sources OK:** ESPN scoreboard, game summaries and injuries feed (site.api.espn.com via box curl, HTTP 200, retrieved 5:01–5:03 PM CT); NWS (api.weather.gov, ~5:03 PM CT); X posts from insiders, beat writers and team-adjacent accounts (read-only, ~5:02–5:05 PM CT).
- **Window:** since the 2026-12-13 daily (cutoff ~5:08 PM CT, 5911c53) through **cutoff ~5:06 PM CT 12/14**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **SNF finished: Golden 4-94-2 TD (6 targets), Love 25/35, 282 yds, 3 TD, 0 INT plus a 1-yd rushing TD** — GB lost 37-40 to BUF. No injury news on either afterward (ESPN feed: Active). Late finals: **CMC 16-69 rushing, 3-37 receiving** (SF W 27-12); **Gay 4/5 FG (38, 37, 34, 54; missed 49)**; **Mendoza 17/33, 211, 0 TD/0 INT, 5 sacks**, pulled late in the 41-18 blowout for O'Connell (garbage time, not an injury). WAS DEF final: allowed 19, 1 sack, 1 INT, 0 fumble recoveries. **W14 Vaqueros fantasy total and result: UNKNOWN** (lineup unobserved; points not computed).
2. **Judkins still in concussion protocol** (Browns HC Todd Monken, Monday ~1:09–1:13 PM CT; multiple beat writers, ESPN feed "Out"). Raheim Sanders went 24-107-2 in his place. Plan W15 (at NYG, Sun noon) **without Judkins unless he clears**; Marks again the W/R fallback.
3. **Mahomes hamstring: expects to play W15** (RapSheet via ESPN feed 7:47 AM CT; Rotoworld 8:08 AM CT; Reid "doing good" relayed ~3:00 PM CT). KC next practices **Thursday** (MNF vs NE 12/21). Rice/Downs: low-moderate risk; monitor Thu–Sat KC reports.
4. **Odunze: no new news.** ESPN feed Active; no mention in Monday Bears injury roundups (which were about Bush, Carlson, Loveland, Lewis, Swift). **Note: CHI plays SATURDAY 12/19 7:20 PM CT @ BUF** → Caleb and Odunze lock Saturday night.
5. **Packers TE Tucker Kraft: MCL tear, season-ending surgery expected** (LaFleur Monday; Ryan Wood/USA Today via ESPN feed 3:25 PM CT). Last-known owner Good Strongs (11/10). Mild target bump for Golden (inference).
6. **Detroit RBs:** Campbell Monday — Gibbs (ankle) "could miss some practice", goal is Sunday night at MIN; **Vaki cleared on ribs but back in concussion protocol**. Pacheco (15-57, 1-20 in debut) is the W15 beneficiary if Gibbs is limited. Pacheco/Vaki Deeper Than owners UNKNOWN (neither on the 11/10 last-known rosters).
7. **Waiver market:** Pat Bryant is a consensus top-5 W15 add (multiple fantasy outlets); Raheim Sanders is the top RB add while Judkins is out (and is Judkins's direct handcuff). Sanders was not on any 11/10 last-known roster; current ownership UNKNOWN.
8. **Opponent DUGASM (W14, inferred):** Kyren 6-35 (0 targets); Corum 11-93, 1-18 (Corum is Big Balls, last-known). W14 result UNKNOWN.

## Playoff picture (UNKNOWN — inference only)
- League settings: 4-team playoff, Weeks 15–16, no reseeding (league-rules.md).
- Last verified standings (Yahoo, after W9): **Vaqueros 3-6, 6th of 8**; DUGASM 8-1; Big Balls, Wet Serapas, Baby Arm 6-3. W10 computed 141.32, "likely L" (open-questions 11/24). W11–W14 results never observed.
- Inference: max possible 8-6 (7-7 if W10 was a loss); at least one 6-3 team would have had to finish 2-3 or worse. **Playoff qualification is unlikely but NOT confirmed. W15 opponent (or consolation pairing): UNKNOWN.** Recommendations below assume the W15 lineup still matters (playoff or consolation) until Yahoo says otherwise.

## Actions needed (recommendations only; nothing submitted; each needs your approval)
- **ACT (you): check Yahoo** — standings/playoff status and W15 opponent, W14 result, W14 waiver results (Bryant), FAAB. **Deadline:** before W15 waivers process (**Tue 12/15, Game Time Tuesday**; 1-day waiver time per settings).
- **PREPARE — W15 waivers (only if still competing and the player is FA; needs your OK):**
  1. **Raheim Sanders (CLE RB)** — Judkins handcuff; RB2/flex if Judkins misses W15 (at NYG). Drop candidate: Wan'Dale (season over).
  2. **Pat Bryant (DEN WR)** — W15 at LV; drop Wan'Dale or Worthy if roster still carries them. Can't add both without two drops; Sanders > Bryant this week given the Judkins hole (moderate confidence).
  3. Pacheco — speculative only; Gibbs likely plays (Campbell targets MIN).
- **PREPARE — W15 lineup timing:** **CMC locks Thu 12/17 7:15 PM CT (@LAC)**; **Caleb/Odunze lock Sat 12/19 7:20 PM CT (@BUF; NWS: chance snow showers, 30s, light wind)**; Judkins decision by Sun noon CT (Browns Wed–Fri reports).
- **MONITOR:** Judkins protocol (Wed CLE report); Mahomes Thursday practice; Odunze on the Bears' first W15 report; Gibbs/Vaki Wed DET report.
- **No action:** everyone else.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| w14-late-lines | fact (stats, secondary) | Golden 4-94-2; Love 282/3 TD + rush TD; CMC 16-69, 3-37; Gay 4/5 FG; Mendoza 211/0/0 | ESPN summaries 401873122/401873120/401873118 → 5:01 PM | Vaqueros | W14 result unknown (no Yahoo) | no action | — | high (stats) |
| golden-healthy | fact (absence of news) | No postgame injury; ESPN feed Active (blurb 11:00 PM 12/13) | ESPN injuries feed → 5:02 PM | Golden **Vaqueros** | W15 vs MIA (Sun noon) start-caliber; keeper value up | no action | — | moderate |
| judkins-protocol | fact (HC presser via beat) | Monken Mon: still in concussion protocol; rotation decided after he clears | ScottPetrak 2132553662236860739 (1:09 PM); DanielOyefusi 2132554038495318331 (1:11 PM); ESPN feed (Petrak) 1:26 PM → 5:05 PM | Judkins **Vaqueros** | W15 at NYG doubtful until cleared; Sanders may keep early-down role after (risk ROS/keeper) | prepare (Marks W/R; Sanders add) | Sun 12/20 noon; waivers Tue 12/15 | high |
| sanders-breakout | fact (stats) + analysis | Raheim Sanders 24-107-2 (51% snaps per secondary); Sampson 10-45, 6-56 | ESPN summary 401873110 (12/13 pull); NickCastillo 2132472833359974544 (7:48 AM) → 5:05 PM | UNKNOWN (not on 11/10 rosters) | Judkins handcuff; W15 RB2/flex if Judkins out | prepare (claim if FA; your OK) | Tue 12/15 | moderate |
| mahomes-expects | report (insider + coach relay) | Expects to play W15; Reid "doing good"; KC practices Thu | ESPN feed (RapSheet) 7:47 AM; rotoworld_fb 2132477773008588821 (8:08 AM); SocialSportsHQ 2132581519910744094 (3:00 PM) → 5:04 PM | Rice, Downs **Vaqueros** | Low-moderate W15 risk to KC passing | monitor | Thu–Sat KC reports | moderate |
| odunze-quiet | absence of news | No Monday injury mention; ESPN Active | ESPN feed; Rickyross_gg Bears bulletin 2132557339710382580 (1:24 PM) → 5:05 PM | Odunze **Vaqueros** | Sat @BUF; low risk | monitor | first CHI W15 report | moderate |
| kraft-mcl | fact (HC via reporter) | MCL tear, season-ending surgery expected | ESPN feed (Ryan Wood, USA Today) 3:25 PM; camezeir 2132587409963430176 (3:23 PM) → 5:05 PM | Kraft Good Strongs (11/10) | Golden/Love slight target gain; GS loses TE | no action | — | high |
| det-rbs | fact (HC presser via beat) | Gibbs ankle may limit practice, target MIN; Vaki rib OK but concussion protocol | DCitySportsNews 2132555476244250705 (1:17 PM); nflpresserwire_ 2132558596819104177 (1:29 PM); ESPN feed (Bianchi) 1:16 PM → 5:05 PM | Gibbs Wet Serapas (11/10); Pacheco/Vaki UNKNOWN | Pacheco W15 flex only if Gibbs sits | monitor / speculative | Tue 12/15 | moderate |
| bryant-market | report (fantasy consensus) | Top-5 W15 add across outlets | SundayEdgeFF 2132610743564439914 (4:56 PM); SundayTilt 2132532320821268811 (11:45 AM) → 5:05 PM | UNKNOWN (watchlist) | W15 at LV; likely gets claimed elsewhere | prepare (your OK) | Tue 12/15 | moderate |
| mendoza-pulled | fact (beat) | Pulled late in blowout for O'Connell (~5:49 PM 12/13); not injury | AdamHillLVRJ 2132261545224868048; BradJamesRadio 2132261757557338270 → 5:05 PM | Mendoza **Vaqueros** (bench) | No start change reported; fans calling for AOC = noise | no action | — | moderate |
| was-def | fact (stats) | WAS DEF allowed 19, 1 sack, 1 INT (W14) | ESPN 401873113 → 5:01 PM | WAS **Vaqueros** | W15 vs ATL home | no action | — | high |
| playoff-status | gap + inference | Playoff qualification/W15 opponent unknown; likely eliminated by math from 3-6 | league-rules.md; W12 RECOMMENDATION.md | — | Determines whether W15 moves matter | act (you check) | Tue 12/15 | low |
| yahoo-fail | gap | Yahoo 302 to login (35th+) | box curl 5:01:20 PM | — | Everything Yahoo-side UNKNOWN | act (you check) | Tue 12/15 | — |

## What would change the assessment
- Yahoo shows Vaqueros eliminated with no consolation stakes → W15 adds become keeper-only decisions (Sanders/Bryant 2027 value vs cost; keeper rules still unknown).
- Judkins clears protocol midweek → Sanders priority drops; Judkins back in flex mix (rotation risk per Monken).
- Mahomes limited/DNP Thursday–Friday → downgrade Rice/Downs.
- Yahoo shows Sanders or Bryant rostered → drop those ideas.

## Gaps
- **Yahoo:** all data UNKNOWN (35th+ failure; no credentials used).
- **No official team injury reports exist yet for W15** (first ones Tue/Wed); Monday statuses come from coach pressers relayed by beat writers.
- **Fantasy points not computed;** W14 result unknown.
- **MNF PIT @ JAX** after cutoff (no known Vaqueros exposure).
