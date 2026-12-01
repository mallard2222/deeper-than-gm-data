# Sources — W13 desk 2026-12-01 (all times CT)

| source | what | published | retrieved (CT) | status | role |
|---|---|---|---|---|---|
| Yahoo team 8 page | league state | — | 08:01:41 | **FAILED 302 login** | primary (unavailable) |
| nflverse `stats_player_week_2026.csv` | W1–W12 player stats incl. MNF CAR@TB | release asset (see usage sources json) | 08:02:00 | 200, W12 = 32 teams | primary public stats |
| nflverse `snap_counts_2026.csv` (PFR) | snaps W1–W12 | release asset | 08:02:01 | 200 | primary |
| nflverse `play_by_play_2026.csv.gz` | red-zone W1–W12 | release asset | 08:02:02 | 200, W12 pbp complete | primary |
| nflverse `games.csv` | W12 finals, W13 schedule/byes (BAL, IND, LV, NYJ) | release asset | 08:02:03 | 200 | primary |
| nflverse `stats_team_week_2026.csv` | DEF scoring (approx) | release asset | ~08:02 | 200 | primary (DEF approx) |
| ESPN injuries JSON | status + RotoWire-style blurbs | per row (UTC, in extract) | 08:02:59 | 200 | secondary |
| NBC Sports (Gabriel/Denver Post relay) | Harvey "widely expected" to practice when eligible | 2026-11-30 | ~08:04 | web search | secondary |
| Broncos Wire (Heath) | Harvey eligible W13; Dobbins reinstated; Coleman RB1 | 2026-11-30 / 2026-12-01 07:01 CT | ~08:04 | web search | secondary |
| Repo: daily 2026-11-30 (21400e4) | MNF inactives, W13 byes, Watson/Shedeur, Golden ankle, Purdy, Jacobs, Tucker | 2026-11-30 | reused | — | **prior Grok output, not independent evidence** |

League points computed with `grok/tools/league_points.py` (league scoring from Yahoo settings 11/10; validated 143/144 vs Yahoo W9). They are **not Yahoo-official**. DEF points are an approximation (opponent final score).
