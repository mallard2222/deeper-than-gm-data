# Deeper Than daily intelligence — 2026-11-30 (CT, Monday — MNF night)

- **Routine:** deeper-than-daily-intelligence-report (fired 5:03 PM America/Chicago; collection ~5:04–5:50 PM CT, incl. MNF inactives). **NFL Week 12** is final except **CAR@TB MNF tonight 7:15 PM CT** (ESPN `week.number = 12`). The run request called the upcoming week "Week 14"; by the repo and the ESPN feed, the upcoming week is **NFL/fantasy Week 13** (same off-by-one as 11/29). W13 opens **Thu 12/3 KC@LAR 7:15 PM CT**.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W12 opponent: FFAmuseBouche** (inferred). **W13 opponent: Baby Arm** (inferred from the 7-week rotation in league-rules.md; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** 302 to login at 5:04:57 PM CT (jar built from the seed, seed mtime 5:03 PM CT today, 57 yahoo cookies). One attempt; no login, no retry. **20th consecutive Yahoo auth failure on record.** See `evidence/daily-2026-11-30/yahoo-access-attempt.txt`.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** actual W12 lineup (incl. W/R Judkins vs Marks) and W12 score, FAAB, pending claims, waiver order and exact W13 claim deadline, rosters/ownership, FA pool (incl. kickers), transactions, trade status.
- **Public sources OK:** ESPN box-score/schedule/injury JSON (secondary); insiders via X API (Schefter, Rapoport, Pelissero, Fowler, Garafolo, Demovsky); team sites (colts.com, packers.com, jaguars.com); ESPN, SF Chronicle, PFT, Packers Wire, CBS/RotoWire, NBC, NFL.com roundup.
- **Window:** since daily 2026-11-29 (~5:01 PM CT, 3788c3f) through ~5:50 PM CT 11/30. Deduped against 11/29; syndicated repeats collapsed to the original.
- **Points below are computed by me from ESPN box scores using league scoring (league-settings.txt). They are not Yahoo scores.**
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Last-known Vaqueros roster (repo, not current Yahoo)
QB Love (GB), Mendoza (LV) · RB Henry (BAL), McCaffrey (SF) · WR Collins (HOU), Golden (GB) · TE Warren (IND) · W/T McMillan (CAR) · W/R Marks (HOU) or Judkins (CLE) (unknown) · BN Rice (KC), C. Williams (CHI), LaPorta (DET), Downs (KC), Judkins/Marks, Nix (DEN), Odunze (CHI), Wan'Dale Robinson (NYG, season over), Worthy (KC) · IR Harvey (DEN) · K Gay (LV) · DEF WAS. FAAB $34 (unverified since 11/14).

## Andrew-facing summary
1. **Sunday finals (box scores, secondary; computed points):**
   - **McCaffrey:** 13-55 rushing, 5-26 receiving with a 9-yard TD catch (~16.6). SF won 20-17 with Mac Jones. No injury.
   - **WAS DEF:** 4 INT, 1 sack, 2 fumble recoveries incl. a 24-yard fumble-return TD, 17 allowed (~23). WAS won 27-17.
   - **Mendoza:** 11/15, 174, 1 TD, 0 INT, 8-10 rushing (~12.0). LV won 16-13. **Bowers was officially inactive** (as trended).
   - **Gay:** 3/3 FG (54, 38, 43) + 1 XP (~13).
   - **Judkins:** 12-42 rushing, 2-24 receiving (~7.6), a hair better than Marks's ~6.8. Which one was in W/R is still unknown (Yahoo).
2. **McMillan (MNF W/T, tonight 7:15 PM CT): ACTIVE.** He's not on the official Panthers inactive list (panthers.com, Darin Gantt, posted "06:48 PM" ≈ 5:48 PM CT). CAR inactives: King (QB3), M. Wilson, Okereke, Hecht, P. Jones, Edwards. TB weather fine (69°F, 7 mph gusts; ESPN/AccuWeather 43% precip). No fallback (all other WR/TE have played). CAR RB Jonathon Brooks stays on IR (out tonight).
3. **NEW — Week 13 bye crunch (high priority).** ESPN's W13 schedule lists **BAL, IND, LV and NYJ on bye**. That takes out **Henry (RB), Warren (TE), Mendoza (QB2) and Gay (K)**. Downs is on KC now, so he is not on bye.
   - **QB2:** Caleb Williams (CHI vs JAX, Sun noon) or Nix (DEN vs MIA, 3:05 PM). Both on the bench. Lean Caleb (inference: 345/2 TD on Thanksgiving; Nix had 2 INT + fumble in W12).
   - **RB2:** Judkins (CLE vs CIN, noon) or Marks (HOU @PIT, SNF). The other can go in W/R, or use Odunze/Rice there.
   - **TE:** LaPorta (DET @ATL, noon, dome) replaces Warren.
   - **K: we have no other kicker.** That needs a K pickup, and the obvious drop is **Wan'Dale Robinson (season over)**. Needs your OK plus working Yahoo. Timing: league waivers are "Game Time – Tuesday", so either a Tue-night claim (likely due Tue 12/1 night, inferred) or a free-agent add after waivers process Wed morning, before the chosen K's kickoff. Which kickers are free is unknown without Yahoo. Tucker (KC, Thu 7:15 PM CT @LAR, dome) is one name; his job is framed as a one-week "reset" for Butker (secondary reports, quarantined).
   - **DEF:** WAS @TEN (1-10) — good matchup, keep.
4. **Judkins outlook: Browns QB Deshaun Watson is out for the season** (Browns official via Pelissero/Schefter, 12:55 PM CT): fractured tibial plateau plus ligament damage. **HC Monken named Shedeur Sanders QB1**, with no veteran expected (Fowler). **Inference:** a weaker CLE offense, so fewer scoring chances for Judkins, but the backfield role itself doesn't change. Raheim Sanders remains RB3; Jaleel McLaughlin was claimed by LAC.
5. **Golden (WR): ankle "not concerned"** — LaFleur Monday (Demovsky 3:18 PM CT; Packers Wire). He hurt it on GB's last Wednesday possession. First GB injury report is Wed. Christian Watson is still in the concussion protocol. If Watson sits, slightly more targets for Golden (inference).
6. **McCaffrey ROS: Purdy has "a chance" to practice Wednesday** (Shanahan Monday: "It'll get back to 100%", but "not sure yet"). Positive for SF's offense if he plays W13 @NYG. Not guaranteed.
7. **W13 opponent Baby Arm (last-known roster from 11/10, may have changed):**
   - **Kenneth Walker** practiced in full Monday (KC report; Schefter 3:48 PM CT). Likely back Thu.
   - **Jeremiyah Love** (IR) is expected to practice Thursday; NBC is pessimistic he plays W13.
   - **Darnold** stays SEA's starter (Macdonald), MNF 12/7. Dak, Lamb and Aubrey are also MNF 12/7. That's a late swing for them.
   - **Chase:** Higgins isn't expected to practice Wed, which means more Chase volume. **Hubbard:** Brooks is out tonight. **Lamar:** BAL bye. **Boston:** OUT W12, and his QB is now Shedeur.
8. **Waivers / league-wide (ownership unknown):**
   - **Kaleb Johnson down again:** LaFleur says Jacobs could play W13; Thursday's padded practice is the test. Keep Kaleb at $0–2 at most, or skip.
   - **Emmett Johnson down:** Walker is back to full. Last-known owner: Good Strongs.
   - **Chris Rodriguez Jr.:** Coen gave no Tuten timeline Monday (foot/ankle). He stays a TD-dependent add. Only worth it if Tuten is ruled out later in the week. We have bigger needs (K).
   - **Antonio Williams (WAS WR):** meniscus surgery, "a few weeks" (Rapoport). Remove him from the add list.
   - **Malik Washington (MIA):** torn ACL, out for the year.
   - **NFL free agents (not fantasy-relevant yet):** Jauan Jennings waived by MIN; Tua cleared waivers; Daniel Jones signed to ATL's practice squad.
   - **Will Anderson Jr.:** expected back this week (Ryans). That's a mild negative for anyone facing HOU.

## Actions needed (recommendations only, nothing submitted; each needs your approval)
- **ACT (you): re-sign in to Yahoo in the box browser.** This is the 20th straight failure. Without it I can't see FAAB, free-agent kickers, the claim deadline, or your lineup.
- **ACT (you, by Tue 12/1 night if you want a waiver claim; otherwise a free-agent add Wed–Sun): add a kicker for W13 and drop Wan'Dale Robinson.** Gay is on bye. I'll shortlist free-agent kickers once Yahoo works. If Tucker is the pick, the lock is Thu 7:15 PM CT.
- **PREPARE (W13 lineup, by Sun 12/6 noon CT; KC players lock Thu 7:15 PM CT):** QB2 Caleb (lean) over Nix · TE LaPorta · RB2 Judkins or Marks · W/R the other (or Odunze/Rice) · Henry/Warren/Mendoza/Gay to bench. These are bye swaps. I can make them when Yahoo works, or you can.
- **MONITOR:**
  - **Wed:** first injury reports (Golden; Jacobs; Purdy practice; Tuten).
  - **Thu:** Jacobs padded practice; J. Love; KC kicker.
- **No action:** CMC, Collins, Henry (bye), WAS DEF, Love.

## Material items
| id | type | what / when (CT) | source (pub → retrieved) | owners (last-known) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| w12-finals | fact (box score, secondary) | CMC 13-55 + 5-26-1 TD; WAS DEF 4 INT/1 sk/2 FR/1 TD/17 PA; Mendoza 174-1-0; Gay 3/3 (54,38,43); Judkins 12-42 + 2-24 | ESPN summary JSON → ~5:05 PM | **Vaqueros** | W12 banked (~16.6/~23/~12.0/~13/~7.6 computed) | no action | — | high (stats) / mod (pts calc) |
| bowers-inactive | fact (official inactives, relayed) | Bowers inactive 11/29 5:53 PM; Boston OUT | Rapoport/Schefter/Fowler X → ~5:06 PM | Mendoza **Vaqueros** (indirect) | resolved; Mendoza still ~12 | none | — | high |
| mcmillan-mnf | fact (official inactives) | **ACTIVE**: not on CAR inactive list (~5:48 PM CT); TB S Winfield inactive | panthers.com "06:48 PM" → ~5:50 PM; @BuccaneersComms 5:45 PM CT → ~5:47 PM | **Vaqueros W/T** | plays tonight 7:15 PM CT | no action | — | high |
| w13-byes | fact (schedule feed) | BAL, IND, LV, NYJ bye W13 | ESPN scoreboard week=13 → ~5:07 PM; colts.com 11/29 | **Henry, Warren, Mendoza, Gay** | need QB2/RB2/TE/K fills; K has no roster fill | **act (K add) / prepare (lineup)** | K: Tue 12/1 night claim or Wed–Sun FA; lineup Sun noon (KC Thu 7:15) | high |
| watson-out | fact (team) + depth fact (HC) | Watson season-ending surgery 12:55 PM; Shedeur QB1 1:03 PM | Pelissero/Schefter/Rapoport; Monken via Schefter/Garafolo/Fowler → ~5:06 PM | Judkins **Vaqueros**; Boston (Baby Arm last-known) | CLE offense downgrade (inference); Judkins role intact | monitor | W13 lineup | high (fact) / low-mod (impact) |
| golden-ankle | fact (HC quote) | LaFleur: "not concerned" (Golden ankle) 3:18 PM | Demovsky X; Packers Wire 3:43 PM → ~5:11 PM | **Vaqueros WR** | start W13 @NO (dome) barring Wed report | monitor | Wed GB report | moderate-high |
| purdy-practice | fact (HC quote) | "chance" to practice Wed; "not sure yet" | ESPN Wagoner 4:54 PM ET; SF Chronicle; PFT → ~5:10 PM | CMC **Vaqueros** | ROS positive if returns | monitor | Wed practice | moderate |
| jacobs-w13 | fact (HC quote) | "potential" to play; Thu padded practice test | packers.com; Packers Wire; NBC (Demovsky) → ~5:11 PM | unknown (FFAmuseBouche last-known) | Kaleb Johnson value down | no claim / $0–2 max | Tue night | moderate |
| walker-fp | fact (team practice report) | Walker FULL Mon (KC TNF) | Schefter 3:48 PM; NFL.com roundup → ~5:12 PM | Baby Arm (W13 opp, last-known) | opp RB1 likely back; E. Johnson value down | monitor | Thu 7:15 PM CT | high |
| j-love-ari | fact (HC plan via Weinfuss) | Practice Thu, rest Wed; window can open | CBS/RotoWire 5:13 PM ET; NBC → ~5:10 PM | Baby Arm IR (last-known) | opp W13 return unlikely (analysis) | monitor | Thu | moderate |
| k-tucker | fact (HC, 11/29) + framing (secondary) | Tucker kicks Thu @LAR; "reset" for Butker | Schefter 11/29 11:54 AM; aggregators → ~5:15 PM | unknown | one-week K option | prepare | Thu 7:15 PM CT | high (Thu) / low (beyond) |
| c-rodriguez | fact (no timeline) | Coen: Tuten missed W12; no timeline | jaguars.com Mon → ~5:14 PM | unknown | TD-dependent; conditional add | monitor | Tue night | moderate |
| a-williams | report (Rapoport) | Meniscus surgery, few weeks; ACL intact (Fowler) | X 11:59 AM / 12:03 PM → ~5:08 PM | unknown | remove from add list | no action | — | moderate-high |
| league-moves | fact | M. Washington ACL (MIA); Jennings waived; Tua FA; D. Jones ATL PS; Darnold stays SEA starter; W. Anderson expected back | X originals 11:05 AM–5:05 PM → ~5:08 PM | unknown | depth/market only | monitor | — | high |
| yahoo-auth | fact (collection) | 302 login 5:04 PM; 20th straight | local | — | blind on FAAB/claims/FA K/lineup | act (Andrew re-auth) | Tue 12/1 night (claims) | high |

## MNF inactives (CAR@TB) — captured ~5:50 PM CT
- **Panthers (official, panthers.com "Week 12 Inactives at Tampa Bay", Darin Gantt, "06:48 PM" page time):** QB Haynes King (emergency 3rd QB), CB Marco Wilson, LB Bobby Okereke, C Sam Hecht, OLB Pat Jones, DT TeRah Edwards. **McMillan not listed → active.** TE Ja'Tavion Sanders up (5 TEs active).
- **Buccaneers (official, @BuccaneersComms 5:45 PM CT):** LB SirVocea Dennis, QB Easton Stick (3QB), S Antoine Winfield Jr., G Keegan, G Schrauth, DL Capehart. Winfield out is a mild plus for CAR passing (inference).

## Would change the assessment
- McMillan in-game injury tonight → nothing can be done for W12; would reopen W13 W/T (Odunze/Rice/Worthy/Downs).
- Yahoo shows a different W13 opponent, a roster/K already changed, or Gay not on our roster.
- Golden or LaPorta on Wed/Thu reports as DNP → W/R and TE fills get thinner (Odunze/Rice/Worthy; no other TE known).
- Purdy ruled out again → CMC stays in a Mac Jones offense (ROS neutral).
- Tuten ruled out W13 → C. Rodriguez Jr. becomes a reasonable cheap RB add (only if a drop besides Wan'Dale exists, since Wan'Dale goes for the K).

## Not verified / gaps (quarantined)
- See `grok/intel/yahoo-ff-668216/2026/quarantine/2026-11-30-daily-unvalidated.md`.

## Evidence
- `grok/daily/yahoo-ff-668216/2026/evidence/daily-2026-11-30/`: sources.md, yahoo-access-attempt.txt, espn-boxscore-extract.txt, official-reports-extract.txt, x-search-extract-1.txt
- `grok/daily/yahoo-ff-668216/2026/batches/batch_20261130T170300_daily-intel.json`
