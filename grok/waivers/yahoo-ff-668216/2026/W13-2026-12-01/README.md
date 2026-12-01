# Deeper Than W13 Tuesday intelligence desk — 2026-12-01 (CT) — PARTIAL (Yahoo auth failed)

- **Run id:** intel-yahoo-ff-668216-2026-W13-2026-12-01-001 · automation `42c782ff-cae1-5af6-a771-a1a964d6d0a0`, fired 2026-12-01T14:00:45Z (8:00:45 AM CT). Collection/analysis ~8:01–8:30 AM CT.
- **League:** yahoo-ff-668216 (Deeper Than), team 8 **Vaqueros**. **NFL week:** W12 complete (MNF CAR 38 @ TB 20 final 11/30). **W13 is upcoming:** Thu 12/3 KC@LAR 7:15 PM CT → Mon 12/7 DAL@SEA 7:15 PM CT. **Byes: BAL, IND, LV, NYJ** (nflverse games.csv; 14 games).
- **Regular season:** W13 and W14 remain; playoffs 4 teams W15–16 (settings 11/10).
- **Status: PARTIAL. Yahoo FAILED** — 302 to login at 8:01:41 AM CT, one request, no retry/login/circumvention. **21st consecutive failure** (seed was refreshed 11/30 5:37 PM CT but the session is still signed out). See `evidence/yahoo-access-attempt.txt`.
  - **Needed:** Andrew signs in to Yahoo in the box browser (then re-run read-only before the waiver run).
- **No Yahoo claims, bids, drops, IR moves, trades, lineup changes or manager contact were made.**

## Not collected from Yahoo (UNKNOWN, not zero)
Current rosters (all 8), starters/bench/IR, Yahoo injury tags, standings/records after W9 (official), W10–W12 official scores, FAAB balances, waiver order, transactions since 11/14 ~5:30 PM CT, FA pool/pagination, pending claims, W13 opponent confirmation, Yahoo projections, settings re-verification.

## Last-known Yahoo state used instead (STALE, labelled)
- **Rosters (all 8 teams):** 11/10 capture + 11/14 transactions (`data/rosters-lastknown-all-teams-with-league-points-W01-W12.csv`, `roster_basis` column). Yahoo IDs stable; nflverse mapping via Yahoo id or name+pos (`gsis_match`).
- **FA pool:** 11/10 list (253 offensive rows after 11/11–11/14 adjustments) — `data/fa-pool-lastknown-with-league-points-W01-W12.csv`; status now UNKNOWN for every row. **Kickers/DEF were not in that FA extract**; `data/kickers-W01-W12-league-points.csv` lists every NFL K with a last-known-rostered flag instead.
- **Standings / FAAB (11/10–11/14):** Vaqueros **3-6** after W9 (6th); FAAB **$34** (11/14). Others (11/11): DUGASM $56, Big Balls $4, Wet Serapas $67, Baby Arm $65, Good Strongs $22, Deepest $92, FFAmuseBouche $69.
- **Record now: UNKNOWN.** W10 computed 141.32 (likely L), W11 and W12 results unknown → somewhere between 3-9 and 5-7 (inference).
- **W13 opponent: Baby Arm** (inferred from the 7-week rotation in `grok/intel/.../league-rules.md`; moderate confidence, unverified).
- **Rules (Yahoo settings 11/10, not re-verified):** 0.5 PPR, 4-pt pass TD, −2 INT/FL; roster QB,QB,WR,WR,RB,RB,TE,W/T,W/R,K,DEF,**BN×9**,IR×1 (8-vs-9 resolved by 11/10 settings.json + roster count = 9); FAB $100, weekly waivers "Game Time – Tuesday", 1-day waiver time, processing observed Wed ~3:42–3:53 AM; trade end **Nov 28 (passed)**; keepers/traded picks **UNKNOWN**.

## Headlines
1. **W13 bye crunch:** Henry (RB), Warren (TE), Mendoza (QB2), Gay (K) all on bye. Bench covers QB/RB/TE/flex, but **there is no second kicker → a K add is the one required move** (drop Wan'Dale Robinson, no 2026 stats since W10). See `RECOMMENDATION.md`.
2. **Proposed W13 lineup (needs Yahoo; bye swaps fall under Andrew's standing start/sit rule but were NOT made by this run):** QB Love + **Caleb** · RB CMC + **Judkins** · WR Collins + Golden · TE **LaPorta** · W/T McMillan · W/R **Odunze** · K (new) · DEF WAS @TEN.
3. **Usage signals (nflverse W12):** Odunze 99% snaps / 20% TS, 23.7 pts; McMillan 87% / 21%; Collins 91% / 21%; CMC 84% snaps (season high); Warren 36% TS (bye now); Rice 72% snaps but 2.9 pts in rain; Worthy 0 again (3 tgt); Downs 30% snaps.
4. **Kaleb Johnson (W12 docs-only rec $3–8):** no execution record; he scored 3.7 (8 car). Hold was right in hindsight. Jacobs listed Questionable (ESPN 12/1); keep $0–2/skip.
5. **Harvey (Vaqueros IR):** eligible to return W13 and "widely expected" to practice (Denver Post via NBC); Coleman is DEN RB1, Dobbins reinstated → low W13 value. If DEN activates him, Yahoo's IR slot can become illegal and block moves until he moves to BN, which needs **another drop** (Worthy first). Watch Wed–Sat.
6. **Opponent (Baby Arm, last-known roster):** Walker FP Monday (KC TNF); Hubbard 25-198-3 TD MNF; Lamar on IR (BAL bye anyway); Dak/Lamb/Aubrey on MNF; J. Love (ARI) IR return unlikely W13.
7. **Market notes (ownership unknown):** Joe Milton 30.7 W12 (PHI QB); Malachi Fields 22.0 (8 tgt); C. Rodriguez Jr. 21.8 (3 TD; Tuten Q); Emmett Johnson 17.6 but Walker back. None is needed by Vaqueros this week.

## Files
- `RECOMMENDATION.md` — K add options, lineup, Harvey contingency, hold alternative, deadlines (CT).
- `learning-loop.md` — 1-week (W12) and ~4-week (W9–W12) review.
- `weekly-package.json` — structured summary + run metadata.
- `data/` — last-known rosters/FA with league points W1–W12, kickers table, DEF points, league-points subset.
- `evidence/` — Yahoo attempt, sources, ESPN injury extract.
- Usage table (repeatable): `grok/intel/yahoo-ff-668216/2026/usage/usage-2026-W01-W12.csv` + `-sources.json` (routes always null — not published).
