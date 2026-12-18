# Deeper Than daily intelligence — 2026-12-18 (CT, Friday)

- **Routine:** deeper-than-daily-intelligence-report. Collection ran ~4:57–5:02 PM CT (box clock America/Chicago). NFL Week 15 Friday: TNF recap (SF 31 @ LAC 21), final injury reports for Sunday's Week 15 slate, Friday practice report for MNF (NE @ KC), and Saturday pre-lock check (CHI @ BUF tomorrow 7:20 PM CT).
- **League:** yahoo-ff-668216 / Vaqueros team 8. **Playoff status and W15 opponent: still UNKNOWN** (Yahoo not observed).
- **Collection status: PARTIAL. Yahoo FAILED.** Plain public GET (no cookies or credentials, no login) got an HTTP/2 302 to `login.yahoo.com` at **4:57:39 PM CT**. That makes **39+ consecutive daily-run failures** (40+ attempts counting 12/16 W15 waiver reconciliation). See `evidence/daily-2026-12-18/yahoo-access-attempt.txt`. Last successful Yahoo pull: 11/15 ~11:27 AM CT.
- **Not collected from Yahoo (UNKNOWN, NOT zero):** W14 result, standings/playoff status, W15 opponent, W15 waiver results, FAAB (last known $34 on 11/14), rosters/ownership, FA pool.
- **Public sources OK:** ESPN scoreboard + TNF box score + NFL news + NFL injuries feed (`site.api.espn.com`, HTTP 200, ~4:58–5:00 PM CT); X read-only search (`search_posts_all`, start `2026-12-17T23:00Z`, retrieved ~4:59–5:02 PM CT).
- **Window:** since the 2026-12-17 daily (cutoff ~5:08 PM CT, `d02eae6`) through **cutoff ~5:02 PM CT 12/18**.
- **No Yahoo transactions, lineup changes, claims, trades or messages were made or authorized by this routine.**

## Andrew-facing summary
1. **Quinshon Judkins (CLE) is OFFICIALLY RULED OUT for Week 15 @ NYG (concussion).** Confirmed FACT from the Browns' final Friday injury report (`@ScottPetrak` / `@MaryKayCabot` / `@AdamSchefter` 12:21 PM CT; ESPN story `50819938` 1:16 PM CT). **Action:** Bench Judkins before **Sun 12/20 noon CT**. **Woody Marks** (HOU vs JAX) is the internal W/R fallback, with a boosted run-script outlook after Jaguars QB Trevor Lawrence (concussion) was ruled OUT.
2. **Christian McCaffrey (SF) delivered a monster TNF line and finished healthy (SF 31, LAC 21).** Confirmed FACT (ESPN box score): **15 car, 39 rush yds + 7/7 rec, 113 rec yds, 1 rec TD** (**24.7 Half-PPR pts** in Deeper Than scoring). 49ers WRs Mike Evans and Deebo Samuel were banged up, though Kyle Shanahan said Friday neither is expected out long term — still a mild positive for CMC's Week 16/ROS receiving floor.
3. **Top W15 RB waiver adds if Vaqueros are still competing (ownership UNKNOWN — requires Andrew check/approval):**
   - **Raheim Sanders (CLE @ NYG):** Expected lead back alongside Dylan Sampson with Judkins OUT (Mary Kay Cabot / ESPN feed 12:58 PM CT).
   - **Sean Tucker (TB vs NO):** **Bucky Irving (ankle/personal) was officially ruled OUT Friday** (`@AdamSchefter` 10:32 AM CT; ESPN `50819146` 3:01 PM CT), and Todd Bowles gave no return timetable ("make sure the person is all right, and then we'll see where the football player is"). With Kenneth Gainwell on IR, Tucker is slated to start vs New Orleans (TB −6.5).
4. **Patrick Mahomes (KC, knee/hamstring) was a FULL participant again Friday** (Thu FP / Fri FP; Chiefs report via `@ArrowheadPride` 4:38 PM CT / FantasyPros 4:26 PM CT). Neither **Rashee Rice** nor **Josh Downs** is listed. Green light for Rice on MNF vs NE (Mon 12/21 7:15 PM CT, KC −10.5; NE QB Drake Maye remained DNP). Check Saturday's final KC injury report.
5. **Saturday night lock tomorrow — Caleb Williams & Rome Odunze (CHI @ BUF, Sat 12/19 7:20 PM CT, BUF −3):** Both remain clean on Thursday's final injury report; forecast unchanged (**Cloudy, 31°F**). Start both; verify lineup on Yahoo before **Sat 7:20 PM CT**.
6. **Other notable Friday confirmations:**
   - **Jahmyr Gibbs (DET) CLEARED** (no designation for SNF @ MIN); **Isiah Pacheco & Sione Vaki RULED OUT** (closes speculative Pacheco watchlist item).
   - **Tyler Warren (IND TE):** Colts ruled out both backup TEs (Drew Ogletree, Will Mallory) vs TEN — cements Warren's snap share.
   - **Wan'Dale Robinson (NYG WR):** Giants ruled out WR Darnell Mooney (knee) vs CLE — slight target-share floor bump.
   - **Yahoo still blocked (39th+ daily failure):** Sign in to Yahoo in chat when ready so we can verify W15 playoff stakes, opponent, lineup locks, and FA availability.

## Structured item table
| Item | Fact vs Report | What changed & when | Source (pub → retrieved CT) | Affected players & ownership | Implication (W15 / ROS / Keeper) | Response | Deadline (CT) | Confidence |
|---|---|---|---|---|---|---|---|---|
| judkins-out-w15 | **fact** (official final) | Judkins (concussion) ruled OUT @ NYG (2nd straight missed game); Raheim Sanders expected lead back | @ScottPetrak 2133990998145683896, @MaryKayCabot 2133991013484298327, @AdamSchefter 2133991119608504377 (12:21 PM); ESPN 50819938 (1:16 PM) → ~5:00 PM | Judkins (Vaqueros, last known 11/15); Sanders (UNKNOWN) | Bench Judkins; Marks internal fallback; Sanders #1A RB add if competing/FA; keeper unchanged | **act** | Sun 12/20 12:00 PM | high |
| cmc-tnf-final | **fact** (official box) | SF 31–21 LAC: CMC 15-39 rush, 7/7-113-1 rec (24.7 Half-PPR), healthy; Evans/Deebo banged up but not long-term (Shanahan) | ESPN summary 401873124; ESPN 50820622 (3:34 PM) → ~5:00 PM | CMC (Vaqueros, last known 11/15) | Huge W15 head start (assuming started); mild W16 receiving floor tailwind if Evans/Deebo limited | no action | — | high |
| mahomes-fri-fp | **fact** (official Fri report) | Mahomes (knee/hamstring) FULL practice Fri (Thu FP / Fri FP); Rice & Downs unlisted; NE Drake Maye DNP | @ArrowheadPride 2134055832455200864 (4:38 PM); @mwiggins92/FantasyPros 2134052617336553833 (4:26 PM) → ~5:02 PM | Rice, Downs (Vaqueros, last known 11/15); Mahomes (UNKNOWN) | Start Rice MNF; check Sat final report for setback | monitor | Sat final / Sun 12:00 PM | high |
| irving-out-tucker | **fact** (official final) | Bucky Irving (ankle/personal) ruled OUT vs NO; no timetable; Sean Tucker slated to start (Gainwell IR) | @AdamSchefter 2133963625731600543 (10:32 AM); @gregauman 2133974889023390002 (11:17 AM); ESPN 50819146 (3:01 PM) → ~5:00 PM | Irving, Tucker (UNKNOWN) | Tucker #1B/#2 W15 RB add if competing & FA; Irving W16/ROS uncertain | **prepare** | Sun 12/20 12:00 PM | high |
| gibbs-cleared-pacheco-out | **fact** (official final) | Gibbs (ankle) cleared (no designation) for SNF @ MIN; Pacheco & Vaki ruled OUT | @RapSheet 2134029410676138426 (2:53 PM); @rotoworld_fb 2134029022531330317 (2:52 PM); ESPN feed (2:51 PM) → ~5:00 PM | Gibbs, Pacheco (UNKNOWN); LaPorta (Vaqueros) | Close Pacheco W15 watchlist item; Gibbs full go league-wide | no action | — | high |
| sunday-depth-script | **fact** (official final) | JAX Trevor Lawrence (concussion) OUT vs HOU (Ewers starts); IND TEs Ogletree & Mallory OUT; NYG WR Mooney OUT | ESPN injuries feed (9:42 AM – 4:28 PM) → ~4:58 PM | Marks, Collins, Warren, Wan'Dale (Vaqueros, last known 11/15) | Positive run script for Marks (Rain 56°F, HOU −3.5); Warren snap share cemented; slight floor bump for Wan'Dale | monitor | Sun 12/20 12:00 PM | high |
| bears-sat-weather | forecast | CHI @ BUF Sat 7:20 PM CT: Cloudy 31°F, BUF −3 (unchanged); Caleb & Odunze clean | ESPN scoreboard/AccuWeather → ~4:58 PM | Caleb, Odunze (Vaqueros, last known 11/15) | Start both; lock tomorrow night | monitor | Sat 12/19 7:20 PM | moderate |
| yahoo-fail | gap | Yahoo HTTP/2 302 to login (39th+ daily) | box curl 4:57:39 PM | — | Everything Yahoo-side UNKNOWN | **act (you)** | before Sat 7:20 PM / Sun noon locks | — |

## What would change the assessment
- Yahoo shows Vaqueros eliminated with no consolation stakes → W15 FA adds (Sanders / Tucker) become keeper-only decisions.
- Mahomes downgraded on Saturday's final Chiefs report → downgrade Rice/Downs and evaluate Sunday noon pivots.
- Severe Saturday wind/snow shift in Buffalo before 7:20 PM CT → re-evaluate Caleb/Odunze ceiling.
- Surprise Saturday roster elevation or inactive for Marks/Warren/Henry/Collins.

## Gaps
- **Yahoo:** all data UNKNOWN (39th+ daily failure; no credentials used).
- Team official sites not fetched directly; official Friday final reports taken via named beat reporters and official-site citations in ESPN/X.
- Henry (BAL), Collins/Marks (HOU), Warren (IND), Golden (GB), LaPorta (DET), Mendoza/Gay (LV), Wan'Dale Robinson (NYG), Tetairoa McMillan (CAR), RJ Harvey (DEN): no Friday injury entries in ESPN's feed or X searches.
- No NWS direct pull (ESPN/AccuWeather forecasts recorded).
