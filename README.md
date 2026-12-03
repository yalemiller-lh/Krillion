# Krillion Scoreboard

Daily Krillion scores from our group chat, from puzzle #76 (Sep 29) to #141 (Dec 3, 2026), turned into a dashboard: rankings, a calendar of daily winners, score trends, head-to-head win rates, weekday patterns, and stats on the 7-emoji rows.

**View it:** https://yalemiller-lh.github.io/Krillion/

## Files

| File | What it is |
|---|---|
| `index.html` | The dashboard, served by GitHub Pages. It also works if you download it and open it in a browser (it loads the d3 charting library from the internet). |
| `data/krillion_scores.csv` | One row per player per puzzle: score, the 7-emoji row, a count of each emoji, and notes. A blank score means no post that day. |
| `data/krillion_scores.json` | The same data as JSON. The dashboard has a copy built in. |
| `src/claude-dashboard.html` | The page as it runs in the Claude dashboard, where it was built. It relies on that dashboard's `dash` runtime, so it doesn't open on its own; `index.html` wraps it with a small stand-in. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Where the data came from

- Read from a screen recording of the group chat on Dec 3, 2026, and checked by eye against the video.
- Only posts starting with "Krillion #" count. Other games in the chat (Noillirk, DailyOrbs, Connections, Spelling Bee) are left out.
- Nobody posted from Sep 30 to Oct 3 (#77 to #80). The recording starts partway through Sep 29, so #76 may be incomplete.
- #141: Yale's and Max's scores were added by hand after the recording.
- Max typed his #131 score, so it has no emoji row.
- Two joke posts (Uzair's #101 and Audrey's #111) are left out. Both also posted a real score that day.

## Definitions

- **Daily win:** the top score on a day when at least two people posted. Ties count as a win for everyone tied.
- **Longest streak:** daily wins in a row, skipping days with fewer than two players.
- **Head to head:** how often the row player beat the column player on days both played; ties count as a win for both.
- **Symmetric day:** the 7-emoji row reads the same forwards and backwards.
- **Squid or better:** 🦑, 🏮 or 🌟. **Bubbles or blank:** 🫧 or ⬛.
- **Points per emoji:** 🌟 100, 🏮 85, 🦑 60, 🐟 30, 🤡 15, 🫧 10, ⬛ 0. Worked out from the scores; they add up to every recorded score exactly.
