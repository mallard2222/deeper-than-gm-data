# Deeper Than daily intelligence — 2026-12-02 (CT, Wednesday)

- **Routine:** deeper-than-daily-intelligence-report (fired ~4:55 PM America/Chicago; collection ~4:55–5:10 PM CT). **NFL Week 13**: TNF **Thu 12/3 KC@LAR 7:15 PM CT**; Sunday 12/6; MNF DAL@SEA. Byes: BAL, IND, LV, NYJ.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W13 opponent: Baby Arm** (inferred from the 7-week rotation; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** 302 to login at 4:55:56 PM CT (seed-built jar; seed not refreshed since 11/30 5:37 PM CT; 57 yahoo cookies). One attempt; no login, no retry. **23rd+ consecutive Yahoo auth failure on record.** See `evidence/daily-2026-12-02/yahoo-access-attempt.txt`. Last successful Yahoo pull: roster/lineup 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** lineup, FAAB, outcome of Wed ~3:40 AM CT waiver processing, rosters/ownership, FA pool (incl. kickers), transactions, Yahoo IR/injury tags.
- **Public sources OK:** nfl.com official league injury report + official club injury-report pages (CHI, GB, DET, CLE, CAR, BUF/NE, NYG, TEN); insiders/beat writers via X API; NWS (api.weather.gov); ESPN JSON (secondary).
- **Window:** since daily 2026-12-01 (~5:05 PM CT, e0908f3) through ~5:10 PM CT 12/2. Deduped against the 12/01 daily and this morning's W13 waiver reconciliation (e260bd5).
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Last-known Vaqueros roster (repo, not current Yahoo)
QB Love (GB), Mendoza (LV, bye) · RB Henry (BAL, bye), McCaffrey (SF) · WR Collins (HOU), Golden (GB) · TE Warren (IND, bye) · W/T McMillan (CAR) · W/R Marks or Judkins (unknown) · BN Rice (KC), C. Williams (CHI), LaPorta (DET), Downs (KC), Judkins/Marks, Nix (DEN), Odunze (CHI), Wan'Dale Robinson (NYG, season over), Worthy (KC) · IR Harvey (DEN) · K Gay (LV, bye) · DEF WAS. FAAB $34 (unverified since 11/14). No K claim on record; nothing verified from the Wed processing.

## Andrew-facing summary
1. **Harvey is coming back, and that changes the order of moves.** DEN designated **RJ Harvey** to return from IR (Schefter 4:51 PM CT). He was a **full participant** Wednesday (Gabriel: "on a good track to return Sunday vs. Miami"). Denver also **waived J.K. Dobbins** (official 4:19 PM CT). He isn't on the 53-man roster yet.
   - **Once DEN activates him, his Yahoo IR slot will probably become illegal.** Yahoo normally blocks adds and drops until that's fixed (Yahoo behavior; inference, not verified here).
   - **So the kicker add should come first.** Then, when he's activated, drop **Worthy** to move Harvey to the bench.
   - **W13 start:** keep **Judkins at RB2** unless Payton signals real work for Harvey on Fri. Coleman stays the lead back, and it's Harvey's first game back. Denver forecast: snow showers, 36°F.
2. **Kicker add still needed. New ranking: Bass > Elliott > Stevens > Zvada.**
   - **Bass (BUF @NE, 3:25 PM CT):** NE QB **Drake Maye DNP (fibula)** on the official report. Foxborough NWS: partly sunny, 46°F, light NE wind. He's now the top choice (inference).
   - **Elliott (PHI @ARI, 3:05 PM CT, roof):** ESPN reports ARI is proceeding as if Kedon Slovis starts.
   - **Stevens (WAS @TEN, noon):** downgraded. NWS Nashville Sunday: **thunderstorms, 100% chance, gusts to 30 mph.**
   - **Zvada:** listed with a "right heel" injury but practiced fully.
   - **McManus (TNF):** only works if added before Thu 7:15 PM CT.
   - **Availability is still unknown** because Yahoo is blocked.
3. **Caleb (QB2) is fine but has a new item.** The Bears' estimated report lists **right finger, full participation**; the abdomen bruise is off the report. CHI didn't actually practice Wednesday, so this is an estimate. Start Caleb. Switch to Nix only if he's limited or out Thu/Fri.
4. **Golden: limited (ankle)** on the official GB report. Thursday's GB report (afternoon, before TNF) decides it. If he's **DNP Thursday**, use **Rice** (FP all week) before **Thu 7:15 PM CT**. Otherwise keep Golden (@NO, dome; Rattler at QB for NO).
5. **No issues for the rest of the planned lineup.** **LaPorta, Judkins, Odunze, McMillan, Collins and Love aren't on their teams' reports.** **CMC** isn't reported hurt. Purdy returned **limited** (ankle) and Mac Jones is also limited (ankle), per Shanahan. Texans RB Montgomery is limited (foot), a minor note for Marks.
6. **Opponent (Baby Arm, last-known roster):**
   - Walker is **off the KC report** and plays Thu.
   - Hubbard was DNP for **rest** (walk-through estimate). Not a concern.
   - Jefferson LP; Diggs DNP; Kincaid FP; Tee Higgins DNP (small bump for Chase).
   - Jeremiyah Love's practice window opened, but he won't play before W15.
   - Dobbins' release helps Coleman (their bench), but Harvey's return offsets it.
7. **Weather (NWS, Sunday):**
   - Chicago: rain, 53°F (Caleb/Odunze).
   - Cleveland: rain likely after 1 PM ET (Judkins).
   - Pittsburgh SNF: rain (Collins/Marks).
   - Nashville: storms (WAS DEF/Stevens).
   - Denver: snow showers (Nix/Harvey).
   - None of this changes a start. It does change the kicker ranking.

## Actions needed (recommendations only, nothing submitted; each needs your approval)
- **ACT (you): sign back in to Yahoo in the box browser.** This is the 23rd+ straight failure. Without it I can't see free kickers, last night's processing, FAAB or the lineup.
- **ACT (you): $0 free-agent K add, drop Wan'Dale Robinson. Do it as soon as possible, preferably before DEN activates Harvey** (that could happen any day through Sat; Saturday 4 PM CT / 2 PM PT is the usual roster deadline, inferred).
  - Preference: **Bass** → Elliott → Stevens → Zvada.
  - Hard stop is the chosen K's kickoff: Bass Sun 3:25 PM CT / 1:25 PM PT; Elliott 3:05 PM CT / 1:05 PM PT; Stevens/Zvada noon CT / 10 AM PT. McManus only before Thu 7:15 PM CT / 5:15 PM PT.
- **PREPARE (you; needs approval): when Harvey is activated, drop Worthy and move Harvey IR → BN.** Needed so the roster stays legal for the rest of the season and W14.
- **PREPARE (W13 lineup; bye swaps fall under your standing start/sit rule but need Yahoo):** QB Love + **Caleb** · RB CMC + **Judkins** · WR Collins + Golden · TE **LaPorta** · W/T McMillan · W/R **Odunze** · K (new) · DEF WAS. **Lock: Sun 12/6 noon CT / 10 AM PT.**
  - **Rice decision by Thu 7:15 PM CT / 5:15 PM PT.** Use him only if Golden is DNP Thursday.
- **MONITOR:**
  - **Thu:** GB (Golden), CHI (Caleb's first real practice), SF (Purdy), DEN (Harvey activation), KC/LAR inactives ~5:45 PM CT.
  - **Fri:** game designations; Payton on Harvey's role.
  - **Sat:** NWS for Nashville/Chicago.
- **No action:** CMC, LaPorta, Judkins, Odunze, McMillan, Collins, Love (all clean) · WAS DEF (keep despite the rain) · Henry/Warren/Mendoza/Gay (bye).

## Material items
| id | type | what / when (CT) | source (pub → retrieved) | owners (last-known) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| harvey-designated | fact (team move via insider) + official practice | DEN designated Harvey for return 4:51 PM; FP Wed; Dobbins waived 4:19 PM | Schefter X 4:51 PM; Gabriel X 4:54 PM; Pelissero 4:19 PM; ESPN 2:26 PM → ~5:02 PM | Harvey **Vaqueros IR**; Coleman Baby Arm BN | Yahoo IR may turn illegal on activation → blocks moves; ROS RB depth +; keeper option (cheap young RB, cost unknown) | **prepare** (K first; then drop Worthy on activation) | activation any day ≤ Sat ~4 PM CT | high |
| k-market | analysis on official reports + NWS | Bass > Elliott > Stevens > Zvada (Maye DNP; Nashville storms; Zvada heel FP) | nfl.com/club pages; NWS; ESPN → ~5:08 PM | Gay **Vaqueros** (bye); K availability unknown | K slot = 0 without add | **act (Andrew + Yahoo)** | ASAP; hard stop K kickoff | moderate |
| caleb-finger | fact (official estimated report) | Right finger, est. FP; abdomen gone | chicagobears.com; Cronin X 4:00 PM → ~5:05 PM | Caleb **Vaqueros BN→QB2** | start Caleb | monitor Thu/Fri | Sun noon | high / mod |
| golden-lp | fact (official report) | Golden ankle LP; Watson LP; Jacobs LP | packers.com → ~5:05 PM | Golden **Vaqueros WR** | slight risk; Rice fallback locks Thu | monitor (Thu report) | Thu 7:15 PM | high |
| purdy-lp | fact (HC via insiders) | Purdy returned LP; Mac Jones LP (ankle) | Rapoport X 1:25 PM; Barrows 4:48 PM → ~5:00 PM | CMC **Vaqueros** | QB quality; CMC unaffected W13 | no action | — | high |
| vaqueros-clean | fact (official reports) | LaPorta, Judkins, Odunze, McMillan, Collins, Love not listed | DET/CLE/CHI/CAR/GB pages; Wexler X 4:56 PM → ~5:05 PM | **Vaqueros** | plan holds | no action | Sun noon | high |
| maye-dnp | fact (DNP) / unverified (OUT) | NE QB Maye DNP fibula | Reiss X 4:03 PM; buffalobills.com → ~5:06 PM | Bass (avail. unknown) | BUF scoring env + (inference) | feeds K choice | — | high / low (OUT) |
| nashville-storms | forecast (NWS) | Sun storms 100%, gusts 30 mph | api.weather.gov OHX (upd. 12:31 PM CT) → ~5:08 PM | WAS DEF **Vaqueros**; Stevens | Stevens downgrade; DEF neutral-to-plus | monitor | Sun noon | moderate |
| opp-baby-arm | fact | Walker off report; Hubbard rest DNP; Jefferson LP; Diggs DNP; Kincaid FP; Higgins DNP; J. Love not before W15 | nfl.com; panthers.com; Pelissero 12:12 PM; Rapoport 1:33 PM → ~5:03 PM | Baby Arm (11/10 roster) | opponent near full strength | monitor | — | high (facts) / mod (ownership) |
| shough-few-weeks | fact (HC via insider) | Moore: "a few weeks", no IR yet | Rapoport X 3:27 PM → ~5:00 PM | Love/Golden opp QB | Rattler W13 unchanged | no action | — | high |
| league-wire | fact | Dobbins waived; Gainwell IR (Irving +); Goedert out W13; Legette IR/Brooks active; Pacheco window; Tuten DNP; Mullens SEA; Najee Harris LAC workout | insider X 12:07–4:22 PM → ~5:00 PM | unknown (Yahoo) | W14 market only | monitor | — | high |
| yahoo-auth | fact (collection) | 302 login 4:55:56 PM; 23rd+ | local | — | blind on K pool/FAAB/lineup | act (re-auth) | before K add | high |

## Would change the assessment
- Thursday: GB lists Golden DNP → Rice into the lineup before 7:15 PM CT. CHI lists Caleb limited or out → Nix.
- DEN activates Harvey and Payton signals a real share (≥10 touches) → consider Harvey over Judkins (Judkins: rain in CLE, Shedeur at QB).
- Yahoo shows Bass rostered → Elliott. NWS dries out Nashville by Sat → Stevens back level with Elliott.
- Yahoo shows a different opponent, a K already added, or Wan'Dale already dropped.
- Maye officially ruled out Friday → strengthens Bass (and BUF's scoring environment).

## Not verified / gaps (quarantined)
- See `grok/intel/yahoo-ff-668216/2026/quarantine/2026-12-02-daily-unvalidated.md`.

## Evidence
- `grok/daily/yahoo-ff-668216/2026/evidence/daily-2026-12-02/`: sources.md, yahoo-access-attempt.txt, nfl-com-injury-report-w13-raw.txt, official-club-reports-raw.txt, nws-forecasts.txt, espn-extract.txt, x-search-extract-1.txt
- `grok/daily/yahoo-ff-668216/2026/batches/batch_20261202T165500_daily-intel.json` (structured changes)
