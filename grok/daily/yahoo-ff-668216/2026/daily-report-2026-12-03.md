# Deeper Than daily intelligence — 2026-12-03 (CT, Thursday)

- **Routine:** deeper-than-daily-intelligence-report. Fired 4:56 PM America/Chicago; collection ran ~4:58–5:01 PM CT. **NFL Week 13**: TNF **tonight KC@LAR 7:15 PM CT / 5:15 PM PT**; Sunday 12/6; MNF DAL@SEA. Byes: BAL, IND, LV, NYJ.
- **League:** yahoo-ff-668216 / Vaqueros team 8. **W13 opponent: Baby Arm** (inferred from the rotation; not verified on Yahoo).
- **Collection status: PARTIAL. Yahoo FAILED.** 302 to login at 4:58:07 PM CT (seed-built jar; seed still not refreshed since 11/30 5:37 PM CT). One attempt; no login, no retry. **24th+ consecutive Yahoo auth failure on record.** See `evidence/daily-2026-12-03/yahoo-access-attempt.txt`. Last successful Yahoo pull: roster/lineup 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** lineup, FAAB, rosters/ownership, FA pool (incl. kickers), transactions (including whether a K was added or Wan'Dale dropped since 12/02), Yahoo IR/injury tags.
- **Public sources OK:** Thursday official club injury reports (GB, CHI, BUF/NE, DET, CLE, CAR, HOU/PIT, WAS/TEN, DEN Wed column), KC/LAR final TNF report, insiders and beat writers via X API, NWS, ESPN JSON (secondary).
- **Window:** since daily 2026-12-02 (~4:55 PM CT, 42ab227) through ~5:01 PM CT 12/3.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Golden: limited again Thursday (ankle). Keep him in; Rice stays on the bench.** packers.com lists him LP Wed and LP Thu; Schneidman reported the same. The plan was to switch to Rice only if Golden was DNP Thursday. He wasn't.
   - The Rice option ends at **TNF lock, 7:15 PM CT / 5:15 PM PT tonight**. Rice is FP all week with no game status. He has 2 catches for 19 yards in his last game.
   - **If GB rules Golden out on Friday:** move Odunze to WR and put Marks in W/R (Marks is HOU at PIT, SNF). Inference; needs Yahoo.
2. **Harvey: full practice again Thursday, but still not activated.** Gabriel (4:43 PM CT): everyone on Denver's active roster "plus RB RJ Harvey" practiced fully. He isn't on the 53 yet.
   - **The sequence is unchanged:** add the kicker first. Then, once DEN activates him, drop Worthy and move Harvey IR → BN (needs your OK).
   - **W13:** keep Judkins at RB2 (CLE, not on the report). Dobbins cleared waivers and is a free agent. Denver Sunday: snow, 1–3 in.
3. **Kicker add still needed. Ranking unchanged: Bass > Elliott > Stevens > Zvada.**
   - **Bass:** Maye missed practice a second day and was absent Thursday (Kyed/Reiss; official DNP/DNP). Foxborough is still fair: partly sunny, 45°F, light wind.
   - **Stevens:** Nashville still shows thunderstorms (100%) with gusts to 30 mph.
   - **McManus (LAR, dome, TNF)** only works if added **before 5:15 PM PT / 7:15 PM CT tonight**. Bass is still the better choice.
   - **Availability is unknown** because Yahoo is blocked.
4. **Caleb: full practice Thursday, and this one was real** (CHI practiced; Biggs: "everyone else was FULL – including Caleb Williams"). Start him at QB2. Odunze is clean. Chicago Sunday: rain with ENE wind 10–25 mph, a mild downgrade (inference).
5. **No issues for the rest of the planned lineup.** LaPorta, Judkins, McMillan, Collins and Love aren't on the Thursday reports.
   - **CMC:** Purdy "seems good to go" for Sunday (Barrows 3:22 PM CT). Mac Jones is still hobbled.
   - Jacobs (GB, not ours) is expected to play with a glove, so he shares the Packers' touches as usual.
6. **Opponent (Baby Arm, last-known roster):**
   - Kenneth Walker III has no designation for TNF (KC final report: FP x3).
   - Hubbard was FP Thursday.
   - Tee Higgins upgraded to LP, a small minus for Chase.
   - Jeremiyah Love was officially designated, but he's out until after ARI's bye (W15 at the earliest).
   - Net: the opponent is near full strength.
7. **TNF inactives aren't posted yet** (about 5:45 PM CT / 3:45 PM PT). Rice, Downs and Worthy are all healthy on the final KC report. Only Rice matters, and only as the Golden fallback.

## Actions needed (recommendations only, nothing submitted; each needs your approval)
- **ACT (you): sign back in to Yahoo in the box browser.** This is the 24th+ straight failure.
- **ACT (you): $0 FA K add, drop Wan'Dale Robinson, ASAP and before DEN activates Harvey.** Preference: Bass → Elliott → Stevens → Zvada.
  - Hard stops: Bass Sun 3:25 PM CT / 1:25 PM PT; Elliott 3:05 PM CT / 1:05 PM PT; Stevens/Zvada noon CT / 10 AM PT.
  - McManus only before **tonight 7:15 PM CT / 5:15 PM PT**.
- **DECIDE BY 5:15 PM PT / 7:15 PM CT TONIGHT: Golden vs Rice.** Recommendation: **keep Golden** (LP both days, dome at NO, Rattler at QB). No change is needed unless you want to hedge with Rice.
- **PREPARE (needs approval): on Harvey's activation, drop Worthy, then move Harvey IR → BN.** Activation could come any day through Sat (about 3 PM CT / 1 PM PT is the usual deadline; inferred).
- **PREPARE W13 lineup:** QB Love + Caleb · RB CMC + Judkins · WR Collins + Golden · TE LaPorta · W/T McMillan · W/R Odunze · K (new) · DEF WAS. **Lock: Sun noon CT / 10 AM PT.**
- **MONITOR Fri:**
  - GB game status (Golden).
  - DEN activation, and whether Payton signals a role for Harvey.
  - NE official status on Maye.
  - CHI and Nashville wind.

## Material items
| id | type | what / when (CT) | source (pub → retrieved CT) | owners (last-known; Yahoo unverified) | implication (week / ROS / keeper) | response | deadline | conf. |
|---|---|---|---|---|---|---|---|---|
| golden-lp-thu | fact (official) | Golden Ankle LP Wed, LP Thu | packers.com Thu → 4:58 PM; Schneidman via ESPN row 4:00 PM | Golden **Vaqueros WR**; Rice **Vaqueros BN** | not DNP → keep Golden; Fri status may be Q | **no change** (decide by TNF lock) | Thu 7:15 PM CT / 5:15 PM PT | high (facts) / mod (play) |
| harvey-fp-thu | fact (beat via team report) | Harvey FP Thu; not on active roster | Gabriel X 4:43 PM; Z. Stevens 4:44 PM; denverbroncos.com Wed FP → 4:59 PM | Harvey **Vaqueros IR** | activation imminent (inference) → IR illegal → Worthy drop; keeper value up | **prepare** (K first) | ≤ Sat ~3 PM CT | high |
| dobbins-fa | fact | Dobbins cleared waivers, FA | Schefter X 3:08 PM → 4:59 PM | FA (league) | no claim → DEN RB room = Coleman + Harvey | no action | — | high |
| caleb-fp-thu | fact (official, real practice) | Caleb right finger FP/FP | chicagobears.com Thu; Biggs X 2:19 PM → 4:58 PM | Caleb **Vaqueros QB2** | start | no action | Sun noon CT | high |
| purdy-good | report (beat) | Purdy "seems good to go"; Jones hobbled | Barrows X 3:22 PM → 4:59 PM | CMC **Vaqueros**; Purdy DUGASM (11/10) | CMC environment stable | no action | — | moderate |
| maye-dnp2 | fact (DNP) / unverified (OUT) | Maye DNP Thu (2nd day) | buffalobills.com (NE table); Kyed X 1:22 PM; Reiss 4:11 PM → 4:58 PM | Bass (avail. unknown) | supports Bass | feeds K choice | Fri status | high / low (OUT) |
| k-market | analysis | ranking unchanged Bass>Elliott>Stevens>Zvada; McManus TNF-only | NWS; official reports → 4:59 PM | Gay **Vaqueros** (bye) | K slot 0 without add | **act (Andrew)** | ASAP; McManus 5:15 PM PT | moderate |
| kc-tnf-final | fact (official) | Rice FP x3 no designation; Walker FP x3 no designation | chiefs.com final report → 4:58 PM | Rice/Downs/Worthy **Vaqueros BN**; Walker Baby Arm | Rice healthy fallback; opp RB plays | no action | TNF | high |
| weather-sun | forecast (NWS) | Nashville storms 100% gusts 30 (same); Chicago rain ENE 10–25 (wind new); Denver snow 1–3 in; Foxborough fair | api.weather.gov upd 12:21–4:06 PM → 4:59 PM | WAS DEF, Caleb/Odunze, Harvey/Nix | Stevens stays 3rd; CHI passing mild minus | monitor Sat | Sun noon | moderate |
| opp-baby-arm | fact | Hubbard FP Thu; Higgins LP Thu (Chase −); J. Love designated, not before W15 | panthers.com; clevelandbrowns.com (CIN); Garafolo 3:26 PM; Schefter 1:28 PM; ESPN 2:59 PM → 4:59 PM | Baby Arm (11/10 roster) | opp near full strength | monitor | — | high / mod (ownership) |
| league-wire | fact | James Cook illness DNP Thu (BUF; Good Strongs 11/10); Skattebo DNP x2 (Deepest); Nabers DNP x2 heel (Wet Serapas); Montgomery LP x2; DeShon Elliott (PIT S) IR; Luke McCaffrey DNP | buffalobills.com; Schefter 3:04 PM; houstontexans.com; ESPN rows → 4:59 PM | per 11/10 rosters (unverified) | Fri statuses: Ray Davis/Tracy handcuff market for W14 | monitor | — | high |
| yahoo-auth | fact (collection) | 302 login 4:58:07 PM; 24th+ | local | — | blind on K pool/FAAB/lineup | act (re-auth) | before K add | high |

## Would change the assessment
- Golden ruled out or doubtful **before 5:15 PM PT tonight** (unlikely; GB statuses come Friday) → Rice in.
- If he's ruled out Friday → Odunze to WR, Marks to W/R.
- DEN activates Harvey and Payton signals ≥10 touches → consider Harvey over Judkins.
- Yahoo shows Bass rostered → Elliott. Nashville dries out by Sat → Stevens level with Elliott. Chicago wind rises above 25 mph → slight Caleb/Odunze downgrade.
- Yahoo shows a different opponent, a K already added, or Wan'Dale already dropped.

## Not verified / gaps (quarantined)
- See `grok/intel/yahoo-ff-668216/2026/quarantine/2026-12-03-daily-unvalidated.md`.

## Evidence
- `grok/daily/yahoo-ff-668216/2026/evidence/daily-2026-12-03/`: sources.md, yahoo-access-attempt.txt, official-club-reports-raw.txt, nws-forecasts.txt, espn-extract.txt, x-search-extract-1.txt
- `grok/daily/yahoo-ff-668216/2026/batches/batch_20261203T165600_daily-intel.json`
