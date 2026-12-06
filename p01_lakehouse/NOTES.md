# P01 — Football lakehouse: session notes

Newest session at the top. One entry per session (format in CLAUDE.md).

## 2026-12-06
- Built: `notebooks/01_explore_statsbomb.ipynb` takes one match (Euro 2024 final, match_id 3943043, Spain 2–1 England) from competitions → matches → events → shots, writes the events to `data/explore/events_3943043.parquet` (409 KB, read back as 3304 × 92), and queries it with DuckDB (shots, goals and xG by team).
- Concepts learned:
  - StatsBomb hierarchy: competition+season (one row each) → matches → events (one file per match_id, ~3,300 events)
  - Flattening nested JSON: prefix column families (home_team_*); lists such as managers are lossy when squeezed into one column
  - pandas `object` dtype = lists/dicts left nested (42 of 92 event columns); Parquet keeps them as LIST/STRUCT types
  - `.head()` is a sample and `.shape` is the truth
  - A Shot is any attempt at goal; outcomes are Goal, Saved, Blocked, Off T, Wide, Post, Wayward
  - xG measures chance quality, not the result (Palmer scored from 0.04 xG; Spain 1.79 xG vs England 0.73)
  - Parquet vs JSON: columnar layout, keys stored once, dictionary encoding, compression (~8–10× smaller)
  - DuckDB: in-process SQL, `read_parquet()` straight on files, `COUNT(*) FILTER (WHERE …)`, `.df()`
- Quiz: 4/5. Partial on Q3: penalties *in normal play* count; only shootout kicks (period 5) don't. Partial on Q5: sort by `period` + `timestamp` (the timestamp resets each half) or by StatsBomb's `index`, and event order matters most in P4 (next-event transformer).
- Open questions:
  - Which nested columns to split into real columns (location → x, y) and which to keep nested?
  - How to partition events: by competition/season only, or by match too?
- Next step: loop over all 51 Euro 2024 matches, write events as partitioned Parquet (`competition_id=55/season_id=282/`), and query them all with one DuckDB glob.
