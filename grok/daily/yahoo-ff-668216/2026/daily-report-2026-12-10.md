# Deeper Than daily intelligence — 2026-12-10 (CT, Thursday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~5:04–5:12 PM CT (box clock America/Chicago). **NFL Week 14**, Thursday practice reports. TNF MIN @ NE tonight 7:15 PM CT (inactives ~5:45 PM CT — **not yet out at cutoff**).
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W14 opponent: DUGASM** (inferred from the 7-week rotation, `league-rules.md`; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public fetch (no cookies/credentials) → 302 to login at 5:04 PM CT. **31st+ consecutive Yahoo failure.** See `evidence/daily-2026-12-10/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** W14 waiver results (processed ~Wed 12/9 3:40 AM CT, inferred), Pat Bryant's status, FAAB (last known $34, 11/14), rosters/ownership, FA pool, lineup, W13 result, transactions (IR fix / Worthy drop / K add / Wan'Dale drop still unverified).
- **Public sources OK:** official **team-site injury reports** (Wed + Thu participation, 14 team pages), team/beat/insider X posts (read-only), ESPN JSON (secondary). **NFL.com league page still showed Wednesday data** for most teams at 5:05–5:06 PM CT, so it was not used for Thursday. ESPN core injuries API failed (connection closed); summary endpoints worked.
- **Window:** since daily 2026-12-09 (~5:03 PM CT, 18ff425) through **cutoff ~5:12 PM CT 12/10**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Judkins (CLE RB): DNP again Thursday (concussion).** Official Browns report DNP/DNP (4:36 PM CT). He hasn't cleared protocol. **Bench him; Marks in W/R** (unchanged, now higher confidence). Friday game status will likely be Out/Doubtful (inference).
2. **Golden (GB WR): LIMITED again Thursday** (packers.com LP/LP; by_JBH 4:00 PM; Demovsky: Banks was the *only* change from Wed). A real practice this time, not a walkthrough.
   - Last week he was LP all week + Questionable and played (6-136-1). LaFleur said Wed he's "doing fine."
   - **Updated rule:** start Golden if Friday is LP or FP with no setback news, even if Questionable. **Switch to Odunze (CHI @MIA noon) before noon Sunday only if** Friday is DNP, Doubtful, or a beat reports a setback. SNF inactives come too late to pivot (Vaqueros' noon players lock first).
   - A "Golden upgraded to full Thursday" post (DynastyAngleFF) is wrong — quarantined.
3. **CMC: FULL Thursday** (49ers.com: Wed DNP = rest, Thu FP). Start @ LAR 3:25 PM CT. Clear.
4. **Woody Marks: healthy, not on HOU report** (Texans PR 3:28 PM; Wilson lists). Lead back @WAS. Secondary data: 18.8 touches/80 yds per game in 4 full games without Montgomery (fantasy 8.4–12.5) — solid floor, modest ceiling. **Tank Dell returned LP** (trending to play) — small target-share hit to Collins.
5. **Everyone else clean on Thursday official reports:** Caleb (not listed — start QB2), Rice FP/FP, DEN entire 53 FP (Harvey, Nix, Pat Bryant), Love, Odunze, Collins, Downs, McMillan, Warren, LaPorta, Henry, **Gay** and Mendoza (LV not listed). WAS QB Daniels FP (no effect on our WAS DEF beyond game script).
6. **DUGASM (inferred, rosters last-known 11/10):** **Kyren Williams dressed and stretching**, "back at practice" (Grosbard 3:34 PM; Duarte 3:47 PM). LAR's official Thursday participation not posted at cutoff. Penix: Grade 2 AC, targeting W18 (Rapoport). Kelce/Purdy/Bijan not listed; Pickens bye. Opponent slightly less weakened than Wed.
7. **League:** Gibbs DNP 2nd day (Schefter) — trending toward sitting (inference); Pacheco FP x2 still IR-designated → Vaki/Pacheco interest up. Deebo LP; Skattebo/Nabers LP; Burrow/Higgins FP; Pitts DNP Thu; Tyrique Stevenson → MIA; DEN waived Lil'Jordan Humphrey (trivial bump for Pat Bryant's depth role).
8. **W14 waiver outcome still UNKNOWN.** No Pat Bryant claim on record as submitted/approved.

## Actions needed (recommendations only; nothing submitted; each needs your approval)
- **ACT (you): check Yahoo** (31st+ failure): W14 waiver results incl. Pat Bryant, IR fix / Worthy drop, FAAB, lineup legality. **Deadline:** before Sun 12/13 noon CT lock.
- **PREPARE — W/R: Marks; Judkins to bench.** Judkins DNP x2 in protocol. **Deadline:** Sun noon CT (CLE/HOU/DEN all noon). **Confidence:** high (Judkins can't be trusted) / moderate (Marks output).
  - Your standing start/sit rule covers this swap once Judkins is officially **OUT** (healthy same-class bench option exists); this routine still makes no Yahoo changes.
- **PREPARE — Golden:** start unless Fri DNP/Doubtful/setback; else Odunze before noon. **Deadline:** Fri GB report (~3–4 PM CT) / Sun noon CT. **Confidence:** moderate.
- **PREPARE (if FA) — Pat Bryant** FA add, drop Wan'Dale (season over). DEN all FP; depth/flex only. **Deadline:** before Sun noon CT. Needs your OK + Yahoo availability.
- **MONITOR:** Fri reports (GB Golden, CLE Judkins game status, LAR Kyren), Gibbs (league), Sat/Sun weather (KC@CIN, ATL@CLE rain).
- **No action:** Caleb (QB2), Love, CMC, Henry, Warren, Collins, McMillan, Rice, Downs, LaPorta, Odunze, Nix, Gay, WAS DEF vs HOU.
- **TNF MIN @ NE:** no last-known Vaqueros players; inactives not out at cutoff. No action.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| judkins-dnp2 | fact (official) | CLE Thu report: Judkins (concussion) DNP, 2nd straight | Browns 4:36 PM; Cabot 4:34 PM; Petrak 4:33 PM; clevelandbrowns.com → 5:08 PM | Judkins **Vaqueros** | W14 very likely out/unstartable; ROS ok if cleared next week; keeper no change | prepare (bench; Marks W/R) | Sun noon CT | high |
| golden-lp2 | fact (official) | GB Thu report: Golden (ankle) LP; only change on report = Banks | packers.com → 5:08 PM; by_JBH 4:00 PM; Demovsky 3:54 PM | Golden **Vaqueros** | Likely Q Friday; precedent W13 Q→played; SNF no pivot | prepare (start unless Fri DNP/Doubtful/setback) | Fri report / Sun noon CT | moderate |
| cmc-fp | fact (official) | SF Thu: CMC FP (Wed DNP rest) | 49ers.com → 5:08 PM; Inman (Mercury News) 6:45 AM | CMC **Vaqueros** | Start @LAR | no action | — | high |
| hou-report | fact (official + beat) | HOU Thu: Dell, Hunter LP; Marks/Collins not listed | TexansPR 3:28 PM; AaronWilson 3:29–3:31 PM → 5:06 PM | Marks, Collins **Vaqueros** | Marks lead RB confirmed healthy; Dell return mildly dilutes Collins | prepare (start Marks, Collins) | Sun noon CT | high (health) / mod (role) |
| clean-reports | fact (official) | Caleb not listed (CHI); Rice FP/FP; DEN all 53 FP; Gay, Mendoza, Warren, LaPorta, Henry, McMillan, Downs not listed | team sites → 5:08–5:09 PM; BearsPR 2:34 PM; Gabriel 4:13 PM | Vaqueros; Bryant UNKNOWN | No new risks | no action | — | high |
| w14-waivers | gap (Yahoo) | W14 processing outcome not observed | Yahoo 302 → 5:04 PM | Vaqueros; Bryant UNKNOWN | Roster can't be confirmed | **act** (you check Yahoo) | before Sun noon CT | — |
| kyren-practice | report (beat) | Kyren dressed/stretching, back at practice Thu; official participation not yet posted | Grosbard 3:34 PM; Duarte 3:47 PM → 5:06 PM | DUGASM (11/10) | Opp RB more likely to play; Corum still leads (secondary) | no action | — | moderate |
| penix-ac | report (player via insider) | Penix: Grade 2 AC, believes he can play W18 | RapSheet 2:46 PM → 5:05 PM | Bijan DUGASM; Penix owner UNKNOWN | Dalton through W17; no fantasy value change | no action | — | high |
| gibbs-dnp2 | fact (official) | Gibbs DNP Wed/Thu; Pacheco FP/FP (IR-designated) | detroitlions.com → 5:09 PM; Schefter 1:51 PM | Gibbs Wet Serapas (11/10); Pacheco/Vaki UNKNOWN | League RB ripple | monitor | Fri DET | moderate |
| league-misc | fact | Daniels FP; Deebo LP; Skattebo/Nabers LP; Burrow/Higgins FP; Pitts DNP Thu; Stevenson → MIA; DEN waived Humphrey | Schefter/Rapoport/Garafolo 3:04–4:33 PM; team sites | various/UNKNOWN | Minor | no action | — | high |
| w14-weather | forecast (ESPN/AccuWeather, 3 days out) | KC@CIN rain 46°; ATL@CLE rain 48°; BUF@GB 32° clouds; CHI@MIA 81° cloudy; HOU@WSH 55°; DEN@NYJ 54° sunny; LAR@SF 56°; DET, LV domes | ESPN scoreboard → 5:05 PM | Rice/Downs (KC), Judkins (CLE) | Rain mild minus for KC passing | monitor | Sat forecast | low |

## What would change the assessment
- Yahoo shows Marks isn't on the roster / lineup already set differently → re-plan W/R (Harvey next).
- Judkins full practice Fri + cleared protocol (unlikely after DNP x2) → Judkins vs Marks becomes close.
- Golden DNP Fri, Doubtful, or setback report → Odunze before noon. Golden FP Fri → no designation, start with confidence.
- LAR lists Kyren FP Fri → DUGASM at full RB strength.

## Gaps
- **Yahoo:** all data UNKNOWN (31st+ failure; no credentials used per dispatch).
- **Thursday official participation not yet posted** at cutoff for LAR (Kyren), and HOU/DEN tables weren't populated (beat/team posts used instead).
- **NFL.com league page lagged** (Wednesday data). **ESPN core injuries API** failed this run.
- **TNF inactives** not out at cutoff.
- **Rosters/opponent** inferred from 11/10 data; Montgomery's Deeper Than owner still unknown.
