# Database study guide

This guide is a brush-up for talking about **The Hardin Civic** in interviews, including a database technical support role. It uses the schema and queries that actually exist in this repo. Every claim points at a file.

Read `docs/STATUS_AND_ROADMAP.md` for what currently runs. This document is about how the data is designed, how SQLite behaves underneath it, and how the same design would look in PostgreSQL or YugabyteDB.

**How to use it**

1. Apply migrations on a scratch database.
2. Optionally load the fixture in [Appendix A](#appendix-a-study-fixture). The practice-query answers assume a fresh migrate **plus that fixture**, not a live OpenStates dump.
3. Run each practice query yourself. Then cover the answer and explain it out loud.

```bash
php migrations/migrate.php
sqlite3 data/civic.sqlite
```

Then paste [Appendix A](#appendix-a-study-fixture) into the SQLite shell. The fixture is study data, not production data.

---

## 1. What kind of database this is

The application stores everything in one SQLite file, `data/civic.sqlite` (`src/db.php`). SQLite is an **embedded** database: the engine is a library inside the PHP process and inside the Python worker, not a separate server. There is no database username, no TCP port, and no connection pooler.

That choice matches a small civic site on one VPS. It also creates the operational limits you should be ready to name: one machine, one writer at a time, backups are file-and-WAL discipline, and replication is something you add outside SQLite.

Two programs share the file and nothing else (`workers/README.md`):

- PHP, via PDO, for web requests (`src/db.php`).
- Python, via `sqlite3`, for the OpenStates ingest (`workers/_db.py`).

---

## 2. Connection settings you must be able to explain

`src/db.php` opens PDO with:

| Setting | Value | Meaning |
|---|---|---|
| `PDO::ATTR_ERRMODE` | `ERRMODE_EXCEPTION` | Query failures throw, they do not return `false` and continue. |
| `PDO::ATTR_EMULATE_PREPARES` | `false` | Use real prepared statements. Bound values are not pasted into SQL text. |
| `PRAGMA journal_mode = WAL` | WAL | Write-Ahead Logging. Readers can keep reading while a writer appends to the WAL file. |
| `PRAGMA foreign_keys = ON` | on | SQLite ignores foreign keys unless the connection asks. |
| `PRAGMA busy_timeout = 5000` | 5000 ms | If the database is locked, wait up to 5 seconds instead of failing immediately. |

WAL is a **database-level** setting. It persists in the file. Foreign keys and busy timeout are **per connection**. The Python helper sets foreign keys and a busy timeout, and deliberately does **not** set WAL, on the assumption that PHP already did (`workers/_db.py`).

A local check after migrate showed `journal_mode=wal`, `foreign_keys=1`, `busy_timeout=5000` on the PHP connection. The SQLite CLI, which does not run `src/db.php`, still reported `foreign_keys=0`. That difference is a classic SQLite interview point.

`migrations/migrate.php` comments that `PRAGMA journal_mode = WAL` cannot run inside a transaction. The runner wraps each migration file in a transaction, so WAL is set at connect time in `src/db.php`, not inside a `.sql` migration. `README.md` records the same lesson.

When a PHP connection was held open, the directory showed `civic.sqlite`, `civic.sqlite-wal`, and `civic.sqlite-shm`. The `-wal` file is the write-ahead log. The `-shm` file is the shared-memory index of that log. A backup that copies only `civic.sqlite` while a writer is active can miss committed pages that still live in the WAL. Use SQLite’s backup API, `VACUUM INTO`, or a checkpoint-aware copy.

---

## 3. Tables and relationships

Think of the schema as five groups.

### Geography and editorial content

`migrations/0001_init.sql`, seeded by `migrations/0002_seed_kenton.sql`.

**`jurisdictions`** — a place. `kind` is `city`, `county`, `state`, or `federal`. `parent_id` points at another row in the same table, so Kenton → Hardin County → Ohio → United States. That pattern is an **adjacency list**: each row stores its parent, and you walk the tree with a self-join or a recursive CTE.

**`content_pages`** — markdown pages owned by a jurisdiction. `/voter-info` loads the row where jurisdiction slug is `oh-hardin`, page slug is `voter-info`, and `published = 1` (`src/router.php` `route_voter_info`).

**`submissions`** — anonymous correction reports. `payload` is JSON text. `ip_hash` is SHA-256 of IP plus a server secret (`src/bootstrap.php`). `status` is `pending`, `approved`, `rejected`, or `spam`.

**`ai_calls`** — planned log and cache for xAI calls. The table and indexes exist. No current code inserts into it.

### Rate limiting

`migrations/0003_ratelimit.sql`.

**`rate_limit_events`** — one row per counted action. `bucket` is `"action:ip_hash"`, for example `submit_correction:<hash>`. The checker counts rows in a sliding time window (`src/ratelimit.php`). This is an **event table**, not a single counter per IP. You can answer “how many in the last hour?” and “when does the oldest event fall out of the window?”

### Local civic bodies

`migrations/0004_civic_data.sql`, bodies seeded by `migrations/0005_seed_bodies.sql`.

**`bodies`** — city council, county commission, school board, township trustees, and similar. Unique on `(jurisdiction_id, slug)`.

**`meetings`** — one gathering of a body. `starts_at` is Unix epoch. `status` is `scheduled`, `live`, `completed`, or `cancelled`. `ON DELETE CASCADE` from `bodies`: delete a body and its meetings go with it.

**`agenda_items`** — ordered lines on a meeting. Cascade from `meetings`.

**`officials`** — a person. `body_id` is nullable: a state senator is not a council member. `ON DELETE SET NULL` if a body is removed. Unique on `(jurisdiction_id, slug)`.

**`official_terms`** — intended history of who held a seat. Present in the schema, unused by current code.

`migrations/0006_legislation.sql` later adds `openstates_id`, `ocd_id`, `current_district`, and `chamber` to `officials`. `chamber` is `upper` (Senate), `lower` (House), or NULL.

### Legislation

**`bills`** — one Ohio bill or resolution. Natural ingest key is `openstates_id`, which **is** `UNIQUE`. Display id is `identifier` (`HB 10`). `subject` is a JSON array stored as TEXT.

**`bill_actions`** — timeline rows. Many actions per bill. Cascade from `bills`.

**`bill_sponsorships`** — **junction table** (also called an associative table) between bills and officials. Extra columns: `sponsor_name` as printed, and `classification` (`primary` or `cosponsor`). `official_id` is nullable so a name can be stored before the person exists in `officials`. Unique on `(bill_id, sponsor_name)`.

**`bill_versions`** — one row per revision of the bill text (`migrations/0008_bill_versions.sql`). Unique on `(bill_id, note)`.

**`worker_runs`** — audit log. The worker inserts `running`, then updates `success` or `error` (`workers/_db.py` `record_run`). Incremental ingest reads the last successful `finished_at` (`last_successful_run`).

### Search

**`bills_fts`** — FTS5 virtual table, described in [section 7](#7-fts5-virtual-table-and-sync-triggers).

### Relationship sketch

```
jurisdictions ─┬─ content_pages
               ├─ bodies ── meetings ── agenda_items
               ├─ officials ── official_terms
               └─ bills ─┬─ bill_actions
                         ├─ bill_versions
                         └─ bill_sponsorships ── officials
```

`submissions`, `ai_calls`, `rate_limit_events`, and `worker_runs` stand alone. They are operational tables, not part of the civic graph.

---

## 4. Primary keys, foreign keys, and uniqueness

### Primary keys

Every ordinary table uses `id INTEGER PRIMARY KEY` (`migrations/0001_init.sql` and later). In SQLite, `INTEGER PRIMARY KEY` is an alias for the hidden **rowid**. New rows get the next integer unless you supply one. That is close to an autoincrementing surrogate key, with two caveats:

- SQLite may reuse rowids after deletes unless you declare `AUTOINCREMENT`. This schema does **not** use `AUTOINCREMENT`.
- The primary key is local to this file. It is not a globally unique id across databases.

`bills_fts` uses `content_rowid = 'id'`, so the FTS rowid is the same number as `bills.id` (`migrations/0007_bills_fts.sql`).

`_migrations.filename` is a TEXT primary key (`migrations/migrate.php`).

### Foreign keys

Declared with `REFERENCES ... ON DELETE ...`. SQLite enforces them only when `PRAGMA foreign_keys = ON`.

| Child | Parent | ON DELETE | Why |
|---|---|---|---|
| `jurisdictions.parent_id` | `jurisdictions.id` | RESTRICT | Do not delete Ohio while Hardin County still points at it. |
| `content_pages.jurisdiction_id` | `jurisdictions` | CASCADE | A page cannot outlive its place. |
| `bodies.jurisdiction_id` | `jurisdictions` | RESTRICT | Keep the place if bodies still exist. |
| `meetings.body_id` | `bodies` | CASCADE | Meetings belong to a body. |
| `agenda_items.meeting_id` | `meetings` | CASCADE | Agenda lines belong to a meeting. |
| `officials.jurisdiction_id` | `jurisdictions` | RESTRICT | |
| `officials.body_id` | `bodies` | SET NULL | Keep the person if the body row is removed. |
| `official_terms.official_id` | `officials` | CASCADE | |
| `bills.jurisdiction_id` | `jurisdictions` | RESTRICT | |
| `bill_actions.bill_id` | `bills` | CASCADE | |
| `bill_sponsorships.bill_id` | `bills` | CASCADE | |
| `bill_sponsorships.official_id` | `officials` | SET NULL | Keep the printed name if the official row is removed. |
| `bill_versions.bill_id` | `bills` | CASCADE | |

A local insert of a meeting with `body_id = 9999` failed with `FOREIGN KEY constraint failed` on the PHP connection.

### Other uniqueness

| Constraint | Purpose |
|---|---|
| `jurisdictions.slug` UNIQUE | Stable public key: `oh-hardin`. |
| `content_pages (jurisdiction_id, slug)` | One `voter-info` page per place. |
| `bodies (jurisdiction_id, slug)` | One `city-council` per place. |
| `officials (jurisdiction_id, slug)` | URL key for `/representatives/{slug}`. |
| `bills.openstates_id` UNIQUE | Ingest identity for a bill. |
| `bill_sponsorships (bill_id, sponsor_name)` | One printed name per bill. |
| `bill_versions (bill_id, note)` | One “As Introduced” row per bill. |

**Gap:** `officials.openstates_id` has a non-unique index `idx_officials_openstates` (`migrations/0006_legislation.sql`). Two officials can share an OpenStates id. The worker’s “find by openstates_id, else insert” logic assumes uniqueness that the database does not enforce.

CHECK constraints are the other integrity tool here: `kind`, `source`, `status`, and similar columns reject values outside a fixed list (`migrations/0001_init.sql`, `0004_civic_data.sql`, `0006_legislation.sql`).

---

## 5. Indexes and why each one exists

SQLite automatically indexes PRIMARY KEY and UNIQUE constraints (`sqlite_autoindex_*`). The named indexes below are the ones the migrations added on purpose.

| Index | Columns | Query it serves |
|---|---|---|
| `idx_jur_parent` | `jurisdictions(parent_id)` | Children of a place. |
| `idx_jur_kind` | `jurisdictions(kind)` | Filter cities vs counties. |
| `idx_content_pub` | `content_pages(jurisdiction_id, published)` | Published pages for a place. `/voter-info` also filters `slug`. |
| `idx_subs_status` | `submissions(status, created_at)` | Pending queue, oldest or newest first. Dashboard counts `status='pending'`. |
| `idx_ai_purpose` | `ai_calls(purpose, created_at)` | Future cost reports by purpose. Unused today. |
| `idx_ai_prompt_hash` | `ai_calls(prompt_hash)` | Future cache lookup. |
| `idx_ai_ip_recent` | `ai_calls(ip_hash, created_at)` | Future per-IP AI abuse checks. |
| `idx_rl_bucket_time` | `rate_limit_events(bucket, created_at)` | Sliding-window `COUNT(*)` and `MIN(created_at)` (`src/ratelimit.php`). Local `EXPLAIN QUERY PLAN` used this covering index. |
| `idx_rl_created_at` | `rate_limit_events(created_at)` | Opportunistic delete of rows older than 24 hours. |
| `idx_bodies_jur` | `bodies(jurisdiction_id)` | Bodies in a place. |
| `idx_bodies_kind` | `bodies(kind)` | Filter by body type. |
| `idx_meetings_body_time` | `meetings(body_id, starts_at)` | A body’s calendar. |
| `idx_meetings_starts_at` | `meetings(starts_at)` | Sitewide time order. |
| `idx_meetings_status_time` | `meetings(status, starts_at)` | Upcoming list: status plus start time (`src/router.php`). Plan used this index, then a temp B-tree for `ORDER BY` because `status IN ('scheduled','live')` is two values. |
| `idx_agenda_meeting` | `agenda_items(meeting_id, position)` | Agenda in display order. |
| `idx_officials_jur` | `officials(jurisdiction_id)` | Officials in a place. |
| `idx_officials_body` | `officials(body_id)` | Members of a council. |
| `idx_terms_official` | `official_terms(official_id)` | Terms for one person. |
| `idx_terms_starts` | `official_terms(starts_at)` | Terms by start date. |
| `idx_officials_openstates` | `officials(openstates_id)` | Worker lookup. Not unique. |
| `idx_officials_ocd` | `officials(ocd_id)` | Alternate Open Civic Data id. The worker currently stores the same value in both columns. |
| `idx_bills_jur_session` | `bills(jurisdiction_id, session)` | Bills in one General Assembly session. |
| `idx_bills_last_action` | `bills(last_action_at DESC)` | Default `/bills` sort (`src/router.php`). Plan: covering index scan, plus a temp B-tree for the `id DESC` tie-break. |
| `idx_bills_identifier` | `bills(identifier)` | Lookup and prefix filters such as `LIKE 'HB %'`. |
| `idx_actions_bill_time` | `bill_actions(bill_id, acted_on)` | Timeline for one bill. |
| `idx_sponsorships_official` | `bill_sponsorships(official_id)` | “Bills this person sponsored” (`route_representative_show`). |
| `idx_versions_bill_time` | `bill_versions(bill_id, "order", issued_at)` | Versions in legislative order. |
| `idx_runs_worker_task_time` | `worker_runs(worker, task, started_at DESC)` | Recent runs for a task. `last_successful_run()` filters `status='success'` and orders by `finished_at`, so the plan still sorts in a temp B-tree (`workers/_db.py`). |

**Leftmost prefix.** A composite index on `(a, b)` can serve lookups on `a` or on `(a, b)`. It does not serve lookups on `b` alone. `UNIQUE (jurisdiction_id, slug)` on `officials` is used when both columns are in the WHERE clause. `SELECT * FROM officials WHERE slug = ?` scanned the table in a local `EXPLAIN QUERY PLAN`. That is the query `route_representative_show` runs.

**Sponsorships by bill.** There is no index named for `bill_sponsorships(bill_id)`. The unique autoindex on `(bill_id, sponsor_name)` still supports `WHERE bill_id = ?`, because `bill_id` is the leftmost column. Local plan: `SEARCH bill_sponsorships USING INDEX sqlite_autoindex_bill_sponsorships_1 (bill_id=?)`.

**LIKE and indexes.** `identifier LIKE 'HB %'` can use `idx_bills_identifier` because the pattern has a fixed prefix. `LIKE '%funding%'` could not.

---

## 6. Normalization choices

**Normalization** means storing each fact in one place and connecting facts with keys, so updates do not have to hunt through duplicated copies.

### bills, bill_actions, bill_sponsorships, bill_versions

A bill is one row in `bills`: identifier, title, session, abstract, last action time.

The action history is **not** a JSON blob on that row. Each action is a row in `bill_actions`. That is first-normal-form thinking: a bill has a repeating group of actions, so the repeating group becomes its own table. The detail page can `ORDER BY acted_on, "order", id` (`src/router.php` `route_bill_show`).

Sponsors are a **many-to-many** relationship: a bill has many sponsors, and a person sponsors many bills. The junction table is `bill_sponsorships`. Putting sponsor names in a comma-separated `bills.sponsors` column would make “all bills Jane sponsored” a string search, and renaming Jane would miss rows.

`sponsor_name` is stored even when `official_id` is set. That is deliberate duplication of a display string, documented in `migrations/0006_legislation.sql`: the printed name may not match the canonical official name. The official link is the normalized identity; the printed name is source evidence.

Versions are rows, not a JSON column, for the reasons in `migrations/0008_bill_versions.sql`: sort them, summarize one version later, and eventually full-text index bill text as one document per row.

### What is still denormalized, on purpose

- `bills.first_action_at` and `bills.last_action_at` are copied from the action list so the list page can sort without aggregating `bill_actions` on every request (`workers/ingest_openstates.py` `upsert_bill`).
- `meetings.summary` and `bills.summary_md` cache AI text on the parent row (`migrations/0004_civic_data.sql`, `0006_legislation.sql`).
- `jurisdictions.metadata` and `bills.subject` store JSON in TEXT. SQLite can query JSON with `json_extract`, which this SQLite build supports. A fully normalized subject model would be `subjects` plus `bill_subjects`.
- `submissions.payload` is JSON because correction shapes may differ by `kind`.

### official_terms vs current_district

`official_terms` is the normalized history table. `officials.current_district` and `chamber` are current-state columns added for the list page. Today only the current-state columns are written. If you talk about history in an interview, say the table exists and the worker does not fill it yet.

### Pleasant Township parked under the county

`migrations/0005_seed_bodies.sql` attaches Pleasant Township Trustees to Hardin County because `jurisdictions.kind` has no `township` value (`migrations/0001_init.sql` CHECK list). That is a modeling compromise, not a finished geography model.

---

## 7. FTS5 virtual table and sync triggers

**FTS** means full-text search: find rows by words in text, not by exact column equality.

`migrations/0007_bills_fts.sql` creates:

```sql
CREATE VIRTUAL TABLE bills_fts USING fts5 (
    identifier,
    title,
    abstract,
    content       = 'bills',
    content_rowid = 'id',
    tokenize      = 'unicode61 remove_diacritics 2'
);
```

A **virtual table** looks like a table in SQL, but the module behind it implements storage and query. FTS5 builds an inverted index: word → list of rows.

`content = 'bills'` makes this an **external content** table. FTS5 stores the index, and reads column values from `bills` when needed. `content_rowid = 'id'` ties FTS rows to `bills.id`.

`unicode61 remove_diacritics 2` is the tokenizer: split text into words, fold case, and strip accents.

Because the index is separate from `bills`, it can drift unless something updates it. Three triggers do that:

| Trigger | When | Action |
|---|---|---|
| `bills_ai` | AFTER INSERT ON bills | Insert the new identifier, title, abstract into FTS. |
| `bills_ad` | AFTER DELETE ON bills | Issue the FTS5 `'delete'` command for the old row. |
| `bills_au` | AFTER UPDATE ON bills | Delete the old FTS entry, insert the new one. |

The migration then backfills existing bills. Local checks: insert made the bill searchable; changing the title made the new words searchable; delete removed the FTS hit. Search still matches `abstract`, so changing only the title does not drop a hit that the abstract still satisfies.

`/bills?q=...` joins FTS to `bills` (`src/router.php` `route_bills_index`):

```sql
SELECT b.id, b.identifier, b.title, b.session, b.last_action_at
  FROM bills_fts f
  JOIN bills b ON b.id = f.rowid
 WHERE bills_fts MATCH :q
 ORDER BY rank, b.last_action_at DESC
```

`MATCH` is the FTS5 query operator. `rank` is FTS5’s relevance score (more negative is a stronger match in this SQLite build). User text is **not** passed through raw. `bills_sanitize_fts_query()` keeps alphanumeric tokens, quotes each one, and ANDs them, so `AND`, `OR`, `*`, and `:` cannot become FTS operators.

Local run with the study fixture: `q=school funding` returned HB 10 only.

FTS does **not** index `subject`, action text, or bill version documents. Those would be later indexes.

If triggers are ever dropped or a bulk load bypasses them, rebuild with FTS5’s rebuild command. External-content FTS5 is fast and compact, and it trusts the triggers.

---

## 8. Transactions and idempotent upserts in the OpenStates worker

A **transaction** is a group of statements that commit together or roll back together. **Idempotent** means running the same ingest twice leaves the same data as running it once.

### What the PHP app does well

Creating a meeting starts a transaction, inserts the meeting, inserts each agenda line, then commits. On error it rolls back (`src/router.php` `route_admin_meetings_new_post`). A failed agenda insert cannot leave a meeting with half its items.

Each migration file runs in a transaction (`migrations/migrate.php`). A failed file rolls back, including the `_migrations` insert.

### What the worker intends

`workers/ingest_openstates.py` says every API record has a stable `id`, stored as `openstates_id`, and that ingest is insert-or-update. `bills.openstates_id` is UNIQUE, so a true upsert is available:

```sql
INSERT INTO bills (..., openstates_id, ...)
VALUES (..., ?, ...)
ON CONFLICT(openstates_id) DO UPDATE SET
  title = excluded.title,
  ...
```

`ON CONFLICT` is SQLite’s upsert clause. `excluded` is the row you tried to insert.

### What the worker actually does

For officials and bills it `SELECT`s by `openstates_id`. If missing, `INSERT`. If present, `UPDATE`. That is idempotent **when** `openstates_id` uniquely identifies one row. For bills, UNIQUE makes that true. For officials, UNIQUE is missing, so two rows could match and `fetchone()` would update only one.

After the bill row is saved, the worker **deletes** that bill’s actions, sponsorships, and versions, then inserts the current API set. Delete-and-replace is a simple way to stay idempotent when child rows have no stable external id. `bill_versions` uniqueness is `(bill_id, note)` because OpenStates does not give versions their own ids (`migrations/0008_bill_versions.sql`).

Sponsorship insert catches exceptions and ignores duplicate printed names (`UNIQUE (bill_id, sponsor_name)`).

### Transaction gap

`workers/_db.py` sets `isolation_level=None`, which is Python’s autocommit mode, and comments that the worker manages transactions manually. `ingest_openstates.py` never issues `BEGIN`. Each DELETE and INSERT commits alone. If the process dies after `DELETE FROM bill_actions` and before the inserts finish, that bill’s timeline is empty until the next successful ingest of that bill.

A correct pattern:

```sql
BEGIN;
-- update bill
-- delete children
-- insert children
COMMIT;
```

On error, `ROLLBACK`.

`record_run()` uses a separate connection from the task connection. The `worker_runs` row can say `success` only after the task returns. A crash mid-task leaves `running` or, if the exception handler runs, `error`.

`upsert_bill()` returns `True` after every bill, so `items_changed` is “bills processed,” not “bills whose stored values changed.” Officials do compare fields and skip no-op updates (`upsert_official`).

Incremental bills use `updated_since` equal to last success minus one hour, so a clock skew or a run that finished after some API updates still overlaps (`task_bills`). First run looks back 90 days and stops at 400 bills.

---

## 9. SQLite specifics used here

### WAL and locking

Default SQLite journaling writes a rollback journal and locks more aggressively. **WAL** (Write-Ahead Logging) appends changes to `civic.sqlite-wal`. Readers see a snapshot. A writer does not block readers. There is still only **one writer** at a time. The nightly worker and an admin save can collide; `busy_timeout` makes the loser wait (`src/db.php`).

WAL needs the `-wal` and `-shm` files to live on a local filesystem. It is a poor fit for a network share.

Checkpointing copies WAL pages back into the main database. Readers and writers keep going; a long-lived reader can delay checkpoint and let the WAL grow.

### Type affinity

SQLite uses **type affinity**, not rigid column types. A column declared `INTEGER` prefers integers, but it can still store text if the value cannot be converted. A local demo table with `n INTEGER, t TEXT` stored `'42'` as integer 42 in `n`, and stored `42` as text `'42'` in `t`. `typeof()` showed `integer` and `text`.

This schema leans on affinity plus CHECK constraints and application code. PostgreSQL would reject many of those silent conversions.

`published`, `is_remote`, and `elected` are INTEGER 0/1, which is SQLite’s usual stand-in for boolean (`migrations/0001_init.sql`, `0004_civic_data.sql`).

Timestamps are INTEGER Unix epoch, default `unixepoch()` (`migrations/0001_init.sql` comments, `README.md`). Display converts at the edge with PHP `date()` after `APP_TIMEZONE` is set.

### Other SQLite details in this codebase

- `ALTER TABLE ... ADD COLUMN` in `migrations/0006_legislation.sql` is how officials gained OpenStates columns. SQLite’s ALTER support is narrower than PostgreSQL’s.
- `"order"` is quoted because `ORDER` is a SQL keyword (`bill_actions`, `bill_versions`).
- `NULLS LAST` in the bills list query requires SQLite 3.30+ (`src/router.php`). This environment’s SQLite is 3.45.1.
- Foreign keys default off. Every connection must enable them.
- The migration runner uses `PDO::exec()` on whole files. That works here because these files are plain SQL without stored procedures.

---

## 10. The same design in PostgreSQL

If this site moved to PostgreSQL, the **relational model** would stay: same tables, same keys, same junction tables. The dialect and operations would change.

| Topic | This SQLite schema | PostgreSQL |
|---|---|---|
| Server | Embedded file | Separate server, roles, passwords, `pg_hba.conf` |
| Keys | `INTEGER PRIMARY KEY` (rowid) | `GENERATED ALWAYS AS IDENTITY` or `bigserial` / sequences |
| Booleans | INTEGER 0/1 | `BOOLEAN` |
| Time | INTEGER epoch | `TIMESTAMPTZ` |
| JSON | TEXT + `json_extract` | `JSONB` with GIN indexes |
| Upsert | `ON CONFLICT` (available, unused by worker) | `INSERT ... ON CONFLICT` (same idea, richer) |
| FTS | FTS5 virtual table + triggers | `tsvector` column or expression, `GIN` index, `to_tsquery` / `websearch_to_tsquery` |
| Search sync | Triggers on `bills` | Trigger to maintain `tsvector`, or a generated column `GENERATED ALWAYS AS (to_tsvector(...)) STORED` |
| Concurrency | One writer, WAL readers | MVCC: many writers, row-level locks |
| Foreign keys | Opt-in per connection | Always enforced |
| Types | Affinity | Strict types, explicit casts |
| Backup | File + WAL awareness | `pg_dump`, base backups, WAL archiving |
| Replication | Not built in | Streaming replication, logical replication |

PostgreSQL full-text sketch for the same three columns:

```sql
ALTER TABLE bills
  ADD COLUMN search_tsv tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english',
      coalesce(identifier, '') || ' ' ||
      coalesce(title, '') || ' ' ||
      coalesce(abstract, ''))
  ) STORED;

CREATE INDEX idx_bills_search ON bills USING GIN (search_tsv);

SELECT id, identifier, title
  FROM bills
 WHERE search_tsv @@ websearch_to_tsquery('english', 'school funding')
 ORDER BY ts_rank(search_tsv, websearch_to_tsquery('english', 'school funding')) DESC;
```

`english` stemming would treat `funding` and `fund` as related. FTS5 `unicode61` does not stem unless you configure a different tokenizer. That is a real behavior change to mention.

Identity columns replace SQLite’s implicit rowid. Sequences can leave gaps after rollback. Do not treat “id = 10” as “exactly 10 rows exist.”

---

## 11. The same design in YugabyteDB

YugabyteDB’s YSQL API is PostgreSQL-compatible. A support engineer should still separate **SQL compatibility** from **distributed behavior**.

What stays familiar:

- Tables, primary keys, foreign keys, joins, `CHECK`, `UNIQUE`, transactions, `ON CONFLICT`.
- PostgreSQL-style identity or serial columns, with the usual sequence caveats.
- Much of the PostgreSQL catalog and many admin queries.

What changes:

- Data is split into **tablets** and replicated with **Raft**. A commit waits for a quorum of replicas, not a single disk write. Latency and failure modes differ from SQLite and from single-node Postgres.
- Default sharding in YSQL is typically hash sharding on the primary key. A monotonically increasing identity key can concentrate new inserts. For a small civic dataset this may not matter; for a large ingest it is a design conversation (hash vs range, and which key).
- Transactions that touch rows on different tablets are distributed transactions. They work, and they cost more than a single-tablet transaction. Keeping a bill and its actions together is easier when related rows share a locality strategy; Yugabyte has colocation options for small tables.
- There is no `civic.sqlite-wal` to copy. Backups and replication are cluster operations: snapshots, Raft replicas, and restore procedures.
- Full-text search is not FTS5. You would use YSQL’s PostgreSQL-compatible text search where supported, or an external search service. Do not promise FTS5 syntax (`MATCH`, `bills_fts`) on YugabyteDB.
- `PRAGMA` is SQLite. YugabyteDB uses PostgreSQL settings, `yb_` catalog views, and cluster flags.
- SQLite’s “copy the file” mental model becomes “the cluster is the database.” Support work is about nodes, tablets, replication lag, clock skew, and query plans, not about a locked file on one VPS.

A strong interview line:

> This project uses SQLite because one VPS and one writer are enough. The schema is already relational: surrogate keys, foreign keys, junction tables, and a search index kept in sync by triggers. Moving to PostgreSQL would mainly change types, FTS, and operations. Moving to YugabyteDB would keep most of that SQL and add distribution: tablets, Raft replication, and different backup and hotspot behavior.

Do not claim this app has been run on YugabyteDB. It has not.

---

## 12. Practice SQL queries

Answers below assume **fresh migrations plus Appendix A**. Timestamps are Unix epoch integers. `datetime(col, 'unixepoch')` prints UTC.

If your database already has OpenStates rows, counts and ids will differ. The SQL still runs.

### Query 1 — Walk the jurisdiction tree

```sql
SELECT child.kind,
       child.name,
       parent.name AS parent_name
  FROM jurisdictions AS child
  LEFT JOIN jurisdictions AS parent
    ON parent.id = child.parent_id
 ORDER BY CASE child.kind
            WHEN 'federal' THEN 1
            WHEN 'state' THEN 2
            WHEN 'county' THEN 3
            ELSE 4
          END;
```

**Answer**

| kind | name | parent_name |
|---|---|---|
| federal | United States | NULL |
| state | Ohio | United States |
| county | Hardin County | Ohio |
| city | Kenton | Hardin County |

**Why.** `parent_id` is a self-referential foreign key (`migrations/0001_init.sql`). `LEFT JOIN` keeps the federal row, whose parent is NULL. Seed rows come from `migrations/0002_seed_kenton.sql`.

### Query 2 — Bodies and their jurisdictions

```sql
SELECT j.name AS jurisdiction, b.name AS body, b.kind
  FROM bodies AS b
  JOIN jurisdictions AS j ON j.id = b.jurisdiction_id
 ORDER BY j.name, b.name;
```

**Answer** (includes the study-only Parks Board)

| jurisdiction | body | kind |
|---|---|---|
| Hardin County | Hardin County Commissioners | county_commission |
| Hardin County | Pleasant Township Trustees | township_trustees |
| Kenton | Kenton City Council | city_council |
| Kenton | Kenton City Schools Board of Education | school_board |
| Kenton | Kenton Parks Board | parks_rec |

**Why.** Inner join is enough because `bodies.jurisdiction_id` is `NOT NULL`. Pleasant Township sits under the county by seed compromise (`migrations/0005_seed_bodies.sql`).

### Query 3 — Upcoming meetings with agenda counts

```sql
SELECT m.id,
       b.name AS body,
       m.title,
       m.starts_at,
       m.status,
       (SELECT COUNT(*) FROM agenda_items AS ai WHERE ai.meeting_id = m.id) AS item_count
  FROM meetings AS m
  JOIN bodies AS b ON b.id = m.body_id
 WHERE m.status IN ('scheduled', 'live')
 ORDER BY m.starts_at;
```

**Answer**

| id | body | title | starts_at | status | item_count |
|---|---|---|---|---|---|
| 1 | Kenton City Council | Regular Meeting | 1799798400 | scheduled | 3 |

**Why.** The correlated subquery counts children without multiplying meeting rows. The public list uses the same count pattern (`src/router.php` `route_meetings_index`). `1799798400` is 2027-01-12 19:00 America/New_York.

### Query 4 — Bills by most recent action

```sql
SELECT identifier, title, session, last_action_at
  FROM bills
 ORDER BY last_action_at DESC, id DESC;
```

**Answer**

| identifier | title | session | last_action_at |
|---|---|---|---|
| HB 10 | School funding formula update | 136 | 1767225600 |
| SB 20 | Property tax relief for seniors | 136 | 1764547200 |
| HB 11 | Rural library broadband grants | 136 | 1750000000 |
| HR 5 | Honoring county veterans | 136 | 1740787200 |

**Why.** This is the non-search `/bills` sort, minus `NULLS LAST` and `LIMIT` (`src/router.php`). `idx_bills_last_action` exists for that order (`migrations/0006_legislation.sql`).

### Query 5 — Full-text search

```sql
SELECT b.identifier, b.title
  FROM bills_fts AS f
  JOIN bills AS b ON b.id = f.rowid
 WHERE bills_fts MATCH '"school" "funding"'
 ORDER BY rank;
```

**Answer**

| identifier | title |
|---|---|
| HB 10 | School funding formula update |

**Why.** Quoted tokens are phrase queries. Two quoted tokens with a space are AND in FTS5. The PHP sanitizer builds this shape from user input (`bills_sanitize_fts_query` in `src/router.php`).

### Query 6 — Sponsors of one bill, with optional official link

```sql
SELECT bs.classification, bs.sponsor_name, o.slug, o.chamber
  FROM bill_sponsorships AS bs
  JOIN bills AS b ON b.id = bs.bill_id
  LEFT JOIN officials AS o ON o.id = bs.official_id
 WHERE b.identifier = 'HB 10'
 ORDER BY (bs.classification = 'primary') DESC, bs.sponsor_name;
```

**Answer**

| classification | sponsor_name | slug | chamber |
|---|---|---|---|
| primary | John Sample | john-sample | lower |
| cosponsor | Jane Example | jane-example | upper |

**Why.** `LEFT JOIN` keeps a sponsor even when `official_id` is NULL. The detail page uses that pattern (`src/router.php` `route_bill_show`). `(classification = 'primary')` is 1 or 0 in SQLite, so primary sorts first.

### Query 7 — How many bills each official sponsored

```sql
SELECT o.full_name,
       o.chamber,
       COUNT(DISTINCT bs.bill_id) AS bills_sponsored
  FROM officials AS o
  LEFT JOIN bill_sponsorships AS bs ON bs.official_id = o.id
 GROUP BY o.id
 ORDER BY bills_sponsored DESC, o.full_name;
```

**Answer**

| full_name | chamber | bills_sponsored |
|---|---|---|
| John Sample | lower | 3 |
| Jane Example | upper | 2 |
| Alex Sheriff | NULL | 0 |

**Why.** `LEFT JOIN` keeps officials with zero sponsorships. `COUNT(DISTINCT bill_id)` matches the detail-page count query (`src/router.php` `route_representative_show`). `GROUP BY o.id` is the stable key; grouping only by name would merge two people with the same name.

### Query 8 — Sponsors not linked to an official

```sql
SELECT b.identifier, bs.sponsor_name, bs.classification
  FROM bill_sponsorships AS bs
  JOIN bills AS b ON b.id = bs.bill_id
 WHERE bs.official_id IS NULL;
```

**Answer**

| identifier | sponsor_name | classification |
|---|---|---|
| HR 5 | Former Member | primary |

**Why.** The schema allows a NULL `official_id` so ingest can keep a printed name (`migrations/0006_legislation.sql`). This query is the data-quality follow-up: names the worker could not match.

### Query 9 — Action timeline

```sql
SELECT datetime(a.acted_on, 'unixepoch') AS acted_on_utc,
       a.organization,
       a.description,
       a.classification
  FROM bill_actions AS a
  JOIN bills AS b ON b.id = a.bill_id
 WHERE b.identifier = 'HB 10'
 ORDER BY a.acted_on, a."order", a.id;
```

**Answer**

| acted_on_utc | organization | description | classification |
|---|---|---|---|
| 2025-01-01 00:00:00 | Ohio House | Introduced | introduction |
| 2026-01-01 00:00:00 | Ohio House | Referred to Finance | referral |

**Why.** Child table, chronological order, quoted `"order"` because `ORDER` is reserved. Same sort as the bill page (`src/router.php`).

### Query 10 — Bill text versions

```sql
SELECT v."order", v.note, v.media_type, v.url
  FROM bill_versions AS v
  JOIN bills AS b ON b.id = v.bill_id
 WHERE b.identifier = 'HB 10'
 ORDER BY v."order", v.issued_at;
```

**Answer**

| order | note | media_type | url |
|---|---|---|---|
| 0 | As Introduced | application/pdf | https://example.com/hb10-introduced.pdf |
| 1 | As Reported by Committee | application/pdf | https://example.com/hb10-reported.pdf |

**Why.** One row per revision (`migrations/0008_bill_versions.sql`). The worker prefers a PDF link when OpenStates offers several (`workers/ingest_openstates.py`).

### Query 11 — Pending corrections

```sql
SELECT id,
       kind,
       status,
       json_extract(payload, '$.where') AS page,
       created_at
  FROM submissions
 WHERE status = 'pending'
 ORDER BY created_at, id;
```

**Answer**

| id | kind | status | page | created_at |
|---|---|---|---|---|
| 1 | correction | pending | /voter-info | (insert time) |

**Why.** This is the moderation queue the admin UI does not have yet. `idx_subs_status` is `(status, created_at)` (`migrations/0001_init.sql`). `payload` is JSON text written by `route_submit_correction_post`.

### Query 12 — Last successful bills ingest

```sql
SELECT worker, task, finished_at, items_seen, items_changed
  FROM worker_runs
 WHERE worker = 'ingest_openstates'
   AND task = 'oh_bills'
   AND status = 'success'
 ORDER BY finished_at DESC
 LIMIT 1;
```

**Answer**

| worker | task | finished_at | items_seen | items_changed |
|---|---|---|---|---|
| ingest_openstates | oh_bills | 1767200400 | 4 | 4 |

**Why.** This is `last_successful_run()` (`workers/_db.py`). The error row in the fixture must not win. `EXPLAIN QUERY PLAN` can search by `(worker, task)` on `idx_runs_worker_task_time`, then sort by `finished_at` in a temp B-tree.

### Query 13 — Action and version counts per bill

```sql
SELECT b.identifier,
       COUNT(DISTINCT a.id) AS action_count,
       COUNT(DISTINCT v.id) AS version_count
  FROM bills AS b
  LEFT JOIN bill_actions AS a ON a.bill_id = b.id
  LEFT JOIN bill_versions AS v ON v.bill_id = b.id
 GROUP BY b.id
 ORDER BY b.identifier;
```

**Answer**

| identifier | action_count | version_count |
|---|---|---|
| HB 10 | 2 | 2 |
| HB 11 | 2 | 0 |
| HR 5 | 1 | 0 |
| SB 20 | 2 | 1 |

**Why.** Two `LEFT JOIN`s to two child tables multiply rows. `COUNT(DISTINCT ...)` undoes that fan-out. `COUNT(a.id)` without DISTINCT would over-count actions on bills that also have versions. This is a common interview trap.

### Query 14 — House measures by identifier prefix

```sql
SELECT identifier, title
  FROM bills
 WHERE identifier LIKE 'HB %'
    OR identifier LIKE 'HR %'
    OR identifier LIKE 'HJR %'
    OR identifier LIKE 'HCR %'
 ORDER BY identifier;
```

**Answer**

| identifier | title |
|---|---|
| HB 10 | School funding formula update |
| HB 11 | Rural library broadband grants |
| HR 5 | Honoring county veterans |

**Why.** `/bills?filter=house` uses these prefixes (`src/router.php`). Prefix `LIKE` can use `idx_bills_identifier`.

### Query 15 — Officials the API did not provide

```sql
SELECT full_name, title, source, chamber
  FROM officials
 WHERE openstates_id IS NULL
 ORDER BY full_name;
```

**Answer**

| full_name | title | source | chamber |
|---|---|---|---|
| Alex Sheriff | Sheriff | manual | NULL |

**Why.** Local officials are manual rows. `source` records provenance (`migrations/0004_civic_data.sql`). `chamber IS NULL` puts them in “Other Officials” on `/representatives` (`src/router.php`).

### Extra plan checks (run these too)

```sql
EXPLAIN QUERY PLAN
SELECT * FROM officials WHERE slug = 'john-sample';

EXPLAIN QUERY PLAN
SELECT COUNT(*) FROM rate_limit_events
 WHERE bucket = 'submit_correction:abc' AND created_at > 0;

EXPLAIN QUERY PLAN
SELECT b.id
  FROM bills_fts AS f
  JOIN bills AS b ON b.id = f.rowid
 WHERE bills_fts MATCH 'library';
```

Expect a scan for the slug-only officials lookup, a covering search on `idx_rl_bucket_time` for the rate-limit count, and an FTS virtual-table scan joined to `bills` by primary key.

---

## 13. Ten likely interview questions

### 1. Walk me through the schema.

**Strong answer.** Four jurisdictions form a tree from Kenton up to the United States. Local government is bodies, meetings, and agenda items. People live in `officials`. Ohio legislation is `bills` plus child tables for actions, sponsorships, and text versions. Search is an FTS5 index on bills. Operational tables cover corrections, rate limits, AI call logs, and worker runs. I can draw the foreign keys and say which deletes cascade.

### 2. Why split bill actions into their own table?

**Strong answer.** A bill has a variable number of actions. If I stored them as JSON or a delimited string, sorting, filtering “all bills referred this month,” and cascading deletes would be harder. A child table with `bill_id` and `acted_on` is the normalized form. I still cache `last_action_at` on `bills` so the list page can sort without aggregating children on every request. That cache is derived data; the worker recomputes it from the action dates.

### 3. How do you search bills?

**Strong answer.** FTS5 external-content table `bills_fts` indexes identifier, title, and abstract. Triggers on insert, update, and delete keep it aligned with `bills`. The web handler sanitizes user input into quoted tokens, then `MATCH` plus a join on `rowid = bills.id`, ordered by `rank`. I would not pass raw user text into `MATCH`, because FTS5 has its own query language.

### 4. SQLite is a file. How do PHP and the Python worker share it safely?

**Strong answer.** Both open the same path. PHP sets WAL, foreign keys, and a 5 second busy timeout. WAL lets the site keep reading while ingest writes. There is still one writer, so the timeout matters. The worker sets foreign keys too, because that pragma is per connection. I would also set WAL in the worker so a worker-first start cannot skip it. For backups I would not copy the main file alone while WAL is active.

### 5. What does idempotent ingest mean here, and where is it weak?

**Strong answer.** Each OpenStates bill has a stable id stored as `bills.openstates_id`, which is UNIQUE. Re-running ingest updates that row and replaces child actions, sponsors, and versions, so duplicates do not pile up. Weak spots: officials’ `openstates_id` is not UNIQUE; the worker uses select-then-write instead of `ON CONFLICT`; child replacement is not inside one transaction; identical person names collide on `(jurisdiction_id, slug)`.

### 6. How do foreign keys behave in SQLite?

**Strong answer.** I declared them in the migrations, including `ON DELETE CASCADE`, `RESTRICT`, and `SET NULL`. SQLite does not enforce them unless `PRAGMA foreign_keys = ON` on that connection. The app does that in `src/db.php`. A CLI session can insert orphans unless I enable the pragma there too. I verified a bad `body_id` is rejected on the PHP connection.

### 7. Show me an index that matches a real query, and one query that misses its index.

**Strong answer.** Rate limiting counts `WHERE bucket = ? AND created_at > ?`. `idx_rl_bucket_time` is exactly those two columns, and the plan uses it as a covering index. The representative page looks up `WHERE slug = ?`, but the unique index is `(jurisdiction_id, slug)`, so SQLite scans. I would add `jurisdiction_id` to the query or add an index that matches the lookup.

### 8. How would you model this in PostgreSQL?

**Strong answer.** Keep the tables and keys. Change INTEGER epoch to `TIMESTAMPTZ`, 0/1 flags to `BOOLEAN`, JSON text to `JSONB`, and FTS5 to a `tsvector` with a GIN index. Use identity columns. Rely on MVCC instead of a single writer. Keep `ON CONFLICT` upserts, and wrap each bill rewrite in a transaction. Full-text stemming would change which searches match, so I would retest queries.

### 9. How would YugabyteDB change operations, even if the SQL looks like Postgres?

**Strong answer.** YSQL would accept most of the PostgreSQL version of this schema. The cluster would shard tables into tablets and replicate them with Raft. Commits, failover, and backups become cluster concerns. I would watch for hotspots on sequential keys, and for extra latency on transactions that span tablets. FTS5 would not come along; I would use YSQL text search or another search system. I have not deployed this app on YugabyteDB; I am mapping the design, not claiming production experience with their cluster.

### 10. What would you fix first in this database before a public launch?

**Strong answer.** I would not start with the AI box. I would correct published voter facts, add backups and a restore drill, add uniqueness and transactions around ingest, and build the moderation and edit paths the schema already anticipates. Then I would run the worker with a real key and check `worker_runs` plus the unlinked-sponsor query. The schema is ahead of the admin tools. Launch risk is stale facts, missing local data, and a single unreplicated file, more than missing tables.

Answer these in your own words. If you do not remember a column name, say which file you would open. That is how support work actually goes.

---

## 14. Quick file map

| Topic | File |
|---|---|
| Connection pragmas | `src/db.php` |
| Migration runner | `migrations/migrate.php` |
| Core tables | `migrations/0001_init.sql` |
| Seed places and voter page | `migrations/0002_seed_kenton.sql` |
| Rate limit table | `migrations/0003_ratelimit.sql` |
| Bodies, meetings, officials | `migrations/0004_civic_data.sql` |
| Seed bodies | `migrations/0005_seed_bodies.sql` |
| Bills, actions, sponsorships, worker runs | `migrations/0006_legislation.sql` |
| FTS5 and triggers | `migrations/0007_bills_fts.sql` |
| Bill versions | `migrations/0008_bill_versions.sql` |
| Public and admin queries | `src/router.php` |
| Rate-limit SQL | `src/ratelimit.php` |
| Worker DB helper | `workers/_db.py` |
| Ingest and upserts | `workers/ingest_openstates.py` |

---

## Appendix A — Study fixture

Run **after** `php migrations/migrate.php` on a scratch database. This inserts study rows only. It assumes seed jurisdictions and bodies already exist, and that `meetings` / `bills` / `officials` are empty.

```sql
PRAGMA foreign_keys = ON;

INSERT INTO officials (jurisdiction_id, slug, full_name, title, party, current_district, chamber, openstates_id, ocd_id, source)
VALUES
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'jane-example', 'Jane Example', 'Senator', 'R', '12', 'upper', 'ocd-person/jane', 'ocd-person/jane', 'api'),
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'john-sample', 'John Sample', 'Representative', 'D', '85', 'lower', 'ocd-person/john', 'ocd-person/john', 'api'),
 ((SELECT id FROM jurisdictions WHERE slug = 'oh-hardin'), 'local-sheriff', 'Alex Sheriff', 'Sheriff', NULL, NULL, NULL, NULL, NULL, 'manual');

INSERT INTO bodies (jurisdiction_id, slug, name, kind, source)
VALUES ((SELECT id FROM jurisdictions WHERE slug = 'oh-hardin-kenton'), 'parks-board', 'Kenton Parks Board', 'parks_rec', 'manual');

INSERT INTO meetings (body_id, title, starts_at, status, location_name, source)
VALUES ((SELECT id FROM bodies WHERE slug = 'city-council'), 'Regular Meeting', 1799798400, 'scheduled', 'Council Chambers', 'manual');

INSERT INTO agenda_items (meeting_id, position, title)
VALUES
 ((SELECT id FROM meetings WHERE title = 'Regular Meeting'), 1, 'Approval of minutes'),
 ((SELECT id FROM meetings WHERE title = 'Regular Meeting'), 2, 'Ordinance 2026-04: Water rate adjustment'),
 ((SELECT id FROM meetings WHERE title = 'Regular Meeting'), 3, 'Public comment');

INSERT INTO bills (jurisdiction_id, openstates_id, identifier, title, classification, session, subject, abstract, first_action_at, last_action_at, source)
VALUES
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'ocd-bill/hb10', 'HB 10', 'School funding formula update', 'bill', '136', '["Education","Finance"]', 'Revises the school funding formula for public districts.', 1735689600, 1767225600, 'api'),
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'ocd-bill/sb20', 'SB 20', 'Property tax relief for seniors', 'bill', '136', '["Tax"]', 'Creates a homestead exemption expansion.', 1738368000, 1764547200, 'api'),
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'ocd-bill/hr5', 'HR 5', 'Honoring county veterans', 'resolution', '136', '["Veterans"]', NULL, 1740787200, 1740787200, 'api'),
 ((SELECT id FROM jurisdictions WHERE slug = 'oh'), 'ocd-bill/hb11', 'HB 11', 'Rural library broadband grants', 'bill', '136', '["Libraries","Broadband"]', 'Creates grants for rural library broadband.', 1736899200, 1750000000, 'api');

INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1735689600, 'Ohio House', 'Introduced', 'introduction', 1 FROM bills WHERE identifier = 'HB 10';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1767225600, 'Ohio House', 'Referred to Finance', 'referral', 2 FROM bills WHERE identifier = 'HB 10';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1738368000, 'Ohio Senate', 'Introduced', 'introduction', 1 FROM bills WHERE identifier = 'SB 20';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1764547200, 'Ohio Senate', 'Passed Senate', 'passage', 2 FROM bills WHERE identifier = 'SB 20';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1740787200, 'Ohio House', 'Introduced', 'introduction', 1 FROM bills WHERE identifier = 'HR 5';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1736899200, 'Ohio House', 'Introduced', 'introduction', 1 FROM bills WHERE identifier = 'HB 11';
INSERT INTO bill_actions (bill_id, acted_on, organization, description, classification, "order")
SELECT id, 1750000000, 'Ohio House', 'Committee hearing', 'referral', 2 FROM bills WHERE identifier = 'HB 11';

INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, o.id, 'Jane Example', 'primary' FROM bills b, officials o WHERE b.identifier = 'SB 20' AND o.slug = 'jane-example';
INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, o.id, 'John Sample', 'cosponsor' FROM bills b, officials o WHERE b.identifier = 'SB 20' AND o.slug = 'john-sample';
INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, o.id, 'John Sample', 'primary' FROM bills b, officials o WHERE b.identifier = 'HB 10' AND o.slug = 'john-sample';
INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, o.id, 'Jane Example', 'cosponsor' FROM bills b, officials o WHERE b.identifier = 'HB 10' AND o.slug = 'jane-example';
INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, o.id, 'John Sample', 'primary' FROM bills b, officials o WHERE b.identifier = 'HB 11' AND o.slug = 'john-sample';
INSERT INTO bill_sponsorships (bill_id, official_id, sponsor_name, classification)
SELECT b.id, NULL, 'Former Member', 'primary' FROM bills b WHERE b.identifier = 'HR 5';

INSERT INTO bill_versions (bill_id, note, issued_at, url, media_type, "order")
SELECT id, 'As Introduced', 1735689600, 'https://example.com/hb10-introduced.pdf', 'application/pdf', 0 FROM bills WHERE identifier = 'HB 10';
INSERT INTO bill_versions (bill_id, note, issued_at, url, media_type, "order")
SELECT id, 'As Reported by Committee', 1760000000, 'https://example.com/hb10-reported.pdf', 'application/pdf', 1 FROM bills WHERE identifier = 'HB 10';
INSERT INTO bill_versions (bill_id, note, issued_at, url, media_type, "order")
SELECT id, 'As Introduced', 1738368000, 'https://example.com/sb20-introduced.pdf', 'application/pdf', 0 FROM bills WHERE identifier = 'SB 20';

INSERT INTO submissions (kind, payload, ip_hash, status)
VALUES ('correction', '{"what":"Verify the Board of Elections phone number.","where":"/voter-info"}', 'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa', 'pending');

INSERT INTO worker_runs (worker, task, started_at, finished_at, status, items_seen, items_changed)
VALUES
 ('ingest_openstates', 'oh_legislators', 1767200000, 1767200100, 'success', 132, 2),
 ('ingest_openstates', 'oh_bills', 1767200100, 1767200400, 'success', 4, 4),
 ('ingest_openstates', 'oh_bills', 1767300000, 1767300010, 'error', 0, 0);
```

The FTS triggers on `bills` index the four fixture bills automatically. You do not insert into `bills_fts` by hand.
