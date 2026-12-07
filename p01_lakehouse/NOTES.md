# P01 — Football lakehouse: session notes

Newest session at the top. One entry per session (format in CLAUDE.md).

## 2026-12-07
- Built: `notebooks/02_load_tournament.ipynb` fetches all 51 Euro 2024 matches (187,924 events), compares their schemas, stacks them into one table (115 columns), and writes Hive-partitioned Parquet to `data/lakehouse/events/competition_id=55/season_id=282/` (21.3 MB, 2 row groups). DuckDB reads it with one glob; 0 matches are missing (ANTI JOIN against `matches`); goals reconcile with the official total (107 shot goals + 10 own goals = 117); the Golden Boot six (3 goals each) match UEFA's list.
- Concepts learned:
  - Hive partitioning: the partition value lives in the folder name, not in the file; `hive_partitioning = true` brings it back as a column
  - Partition by how the data is queried (competition/season), not by how it arrives (match), to avoid the small-files problem
  - Schema drift: column counts range from 85 to 99 across matches (113 in the union, 70 shared); `pd.concat` aligns columns by name and fills the gaps with NaN
  - Three meanings of NULL: unknown, not applicable, false. StatsBomb flags are True or absent, so NULL means False there, and `NOT flag` silently drops those rows
  - Idempotent writes: pyarrow gives each file a random name, so delete the partition before rewriting it
  - Row groups: 1,454 tiny row groups made the file 50.5 MB (repeated metadata, dictionaries and compression restarting); `min_rows_per_group=100_000` brought it to 21.3 MB
  - Reconciling against a second source of truth: shot goals in periods 1–4 + own goals = official goals; shootouts (period 5) were in the R16 and QFs
  - DuckDB: `GROUP BY ALL`, `ANTI JOIN`, querying a pandas DataFrame by variable name; join on `player_id`, never on names
  - "Compute it, don't scan it" (I guessed 87–99 columns; the real range was 85–99)
- Quiz: 5/5 (multiple choice)
- Open questions:
  - Which nested columns to split (location → x, y) and which to keep nested? (carried over)
  - Which flag columns to fill with False, and how to find them all automatically?
- Next step: write the cleaning step (flags → False, `location` → x/y, sort by `period` + `index`) and turn today's checks (51 matches, goal reconciliation, unique event `id`) into formal data quality checks.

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
