# Status and roadmap

This note is a snapshot of **The Hardin Civic** (repo: Hardin County Civic Tracker) as of **31 December 2026**. It is based on reading the code and on a local run: PHP 8.3.6, SQLite 3.45.1 with FTS5, migrations applied, the public site and admin exercised, and the OpenStates worker started without an API key.

The last application commits landed on **27 May 2026**. There are no automated tests, no GitHub issues, and no open pull requests. The site is a working local prototype. It is not ready for Kenton and Hardin County residents until the launch items below are done.

---

## How this was verified

1. Copied `.env.example` to `.env` and set local admin secrets.
2. Ran `php migrations/migrate.php`. All eight SQL files applied. A second run reported nothing pending. `--status` showed every file marked applied.
3. Confirmed connection settings from `src/db.php`: `journal_mode=wal`, `foreign_keys=1`, `busy_timeout=5000`.
4. Started `php -S 127.0.0.1:8080 -t public public/index.php`.
5. Hit every public route, the 404 path, `/healthz`, and `/admin`.
6. Signed into admin, created a body and a meeting with three agenda items, and confirmed they appeared on `/meetings` and `/meetings/1`.
7. Submitted a correction, confirmed CSRF rejection, confirmed a 422 on empty fields, and confirmed the sixth allowed-window POST returned 429.
8. Loaded a small fixture of officials and bills (not committed) and confirmed `/bills` search, chamber filters, bill detail, `/representatives`, and sponsored-bill links.
9. Ran `workers/ingest_openstates.py` with no `OPENSTATES_API_KEY`. It exited with `FATAL: OPENSTATES_API_KEY missing from .env`. A live OpenStates pull was not possible in this review.
10. There is no test suite to run. PHP lint and Python bytecode compile both succeeded.

The PHP built-in server does **not** apply `deploy/nginx/civic.conf`. Production-only controls (Tailscale allow-list, Content-Security-Policy, Cloudflare headers) were reviewed in config, not exercised behind nginx.

---

## What works today

### Public site

| Route | Result in the local run |
|---|---|
| `/` | 200. Masthead, three cards, ask box present with textarea and button **disabled**. |
| `/voter-info` | 200. Renders the seeded Hardin County markdown from `content_pages`. |
| `/meetings` | 200. Empty state before data; after admin create, showed the Kenton City Council meeting and agenda-item count. |
| `/meetings/{id}` | 200 for the created meeting; 404 for a missing id. Agenda titles, location, and agenda URL rendered. |
| `/bills` | 200. Empty state with zero bills. With fixture data: list, House filter, FTS search for `school funding` (1 match, HB 10), pagination math. |
| `/bills/{id}` | 200 with fixture data: abstract, versions, linked sponsors, action timeline. 404 for a missing id. |
| `/representatives` | 200. Empty-state copy asks you to run the worker. With fixture data: Senate / House / Other grouping. |
| `/representatives/{slug}` | 200 with fixture data, including sponsored bills linked back to `/bills/{id}`. 404 for an unknown slug. |
| `/submit-correction` | GET 200. Valid POST wrote a `submissions` row with `status='pending'` and a 64-character `ip_hash`. |
| `/healthz` | GET returns plaintext `ok`. |
| unknown path | Typeset 404. |
| `/ask` | 404. The homepage form posts here, but the route does not exist. The controls are disabled, so a normal visitor cannot submit it. |

Timezone handling worked for the meeting form: `2027-01-12T19:00` with `APP_TIMEZONE=America/New_York` displayed as **Jan 12** on `/meetings`. Stored value was Unix epoch `1799798400` (2027-01-13 00:00:00 UTC). See `src/bootstrap.php` and `src/router.php` (`route_admin_meetings_new_post`).

### Admin

- Unauthenticated `GET /admin` redirects to `/admin/login`.
- Wrong password shows “Incorrect password.” and counts against the login rate limit (`X-RateLimit-Limit: 5`).
- Correct password sets `civic_admin` (`Path=/admin`, `HttpOnly`, `SameSite=Strict`) and opens the dashboard.
- Dashboard counts bodies, meetings, upcoming meetings, agenda items, and pending submissions (`src/router.php` `route_admin_dashboard`).
- Bodies: list and create. Seeded bodies from `migrations/0005_seed_bodies.sql` appeared. Creating “Kenton Parks Board” worked.
- Meetings: list and create, including agenda lines inside one transaction (`src/router.php` around the meeting insert).
- Logout is CSRF-protected and clears the cookie.

### Security plumbing that actually fired

- CSRF cookie `civic_csrf` is set on form pages (`src/csrf.php`).
- POST `/submit-correction` with no Origin/Referer → 403 “Origin check failed”.
- POST with a mismatched CSRF cookie → 403 “Session expired”.
- Empty correction fields → 422.
- Public correction limit: 5 per hour per IP. After five counted POSTs, the next returned 429 “Slow down”. A 422 validation failure still consumed a slot, because `rate_limit_guard()` runs before field checks (`src/router.php` `route_submit_correction_post`).
- `submissions.ip_hash` values were SHA-256 hex, not raw IPs (`src/bootstrap.php` `ip_hash()`).
- Prepared statements and `e()` output escaping are used in the handlers and views reviewed.

### Database and migrations

After a fresh migrate, row counts were: 4 jurisdictions, 1 content page, 4 bodies, and zeros for meetings, officials, bills, and worker runs. `_migrations` held 8 rows.

Foreign keys are enforced on the PHP connection: inserting a meeting with `body_id=9999` failed. The SQLite CLI still defaults `PRAGMA foreign_keys` to off, which is normal SQLite behavior and a reminder that every connection must turn FKs on (`src/db.php`, `workers/_db.py`).

FTS5 triggers kept `bills_fts` in sync on insert, update, and delete (`migrations/0007_bills_fts.sql`). Search covers `identifier`, `title`, and `abstract`.

JSON helpers work: `json_extract(metadata, '$.fips')` on Hardin County returned `39065`.

### What the worker can do without a live key

The worker process starts, loads `_db.py`, and refuses to call the API when the key is missing. That is the correct fail-closed behavior. Idempotent ingest, rate limiting, and `worker_runs` auditing are implemented in code (`workers/ingest_openstates.py`, `workers/_db.py`) but were **not** proven against the live OpenStates API in this review.

---

## Stubbed or unfinished

These match the README’s “not built yet” list, plus a few extras found in the run.

| Item | Evidence |
|---|---|
| AI “ask anything” box | Homepage textarea and button are `disabled`. Hint text says xAI wiring is next (`src/views/home.php`). `/ask` is not routed. `ai_calls` exists and is unused (`migrations/0001_init.sql`). `XAI_API_KEY` is empty in `.env.example`. |
| Officials admin | No `/admin/officials` routes. Local officials (sheriff, mayor, council) cannot be entered in the UI. Copy on `/representatives` says they are entered manually (`src/views/representatives.php`). |
| Edit/delete bodies and meetings | Admin is create-and-list only (`src/router.php` admin routes). |
| Agenda item editing | Meeting form hint says items can be edited after creation (`src/views/admin_meeting_form.php`). No such screen exists. |
| Submissions moderation | POSTs land in `submissions`. Dashboard shows the pending count. There is no queue page to approve, reject, or mark spam. |
| AI summaries | Columns exist on `meetings`, `agenda_items`, and `bills`. Nothing writes them. |
| `official_terms` | Table and indexes exist (`migrations/0004_civic_data.sql`). No code reads or writes it. |
| Federal ingest | README roadmap item. No Congress.gov worker. |
| Meeting scraper | README roadmap item. Local meetings exist only if someone types them into admin. |
| Petitions | README says last, and not started. |
| `coming_soon.php` | View exists. `route_coming_soon()` is unused (`src/router.php`). |
| Nightly SQLite backup | Cron comments mention a backup that does not exist (`deploy/nginx/cron/civic.cron`). |
| Automated tests | None in the repo. |

`/bills` and `/representatives` are empty until the OpenStates worker runs with a real key. That is expected, and it means a public launch without ingest would show Statehouse pages with no data.

---

## Bugs, security issues, and risks

Ordered by how much they would hurt a resident or an operator.

### Must fix before residents rely on the site

1. **Wrong Board of Elections phone number.** Seed copy lists `(419) 674-2230` (`migrations/0002_seed_kenton.sql`). The official Hardin County BOE pages list **(419) 674-2211**, Suite 40, One Courthouse Square, Kenton. Publishing the seed number would send voters to the wrong line. Re-check every deadline on that page against current SOS/BOE guidance before launch. The seed also says mailed absentee ballots must be postmarked the day before the election; confirm that sentence against the current Ohio Secretary of State absentee page.

2. **Production CSP will break legislator photos and the image fallback.** `deploy/nginx/civic.conf` sets `img-src 'self' data:` and `script-src 'self'`. Photos come from external `photo_url`s (`src/views/representatives.php`, `src/views/representative_detail.php`). The fallback is an inline `onerror="this.remove()"`. Under that CSP, photos are blocked and the inline handler is blocked. The PHP built-in server does not send this CSP, which is why local review still showed the tags.

3. **Cancelled future meetings disappear.** Upcoming query requires `status IN ('scheduled','live')`. Recent query is `status = 'completed' OR starts_at < cutoff` (`src/router.php` `route_meetings_index`). A cancelled meeting still in the future matches neither list. A local insert of “Cancelled future hearing” did not appear on `/meetings`. Past meetings still marked `scheduled` appear under Recent, which is how the missing “mark completed” workflow currently leaks.

4. **Corrections have nowhere to go.** The form works. Without a moderation UI or even a documented sqlite query habit, resident reports sit in the table. The thanks page says a human will review them (`src/views/submit_correction_thanks.php`).

5. **No backup or restore path.** The database is one file, `data/civic.sqlite`, plus WAL companions. Cron comments mention a nightly backup that was never added. A disk loss on the VPS loses meetings, corrections, and ingest state.

### Data integrity (high value, especially for the database interview)

6. **`officials.openstates_id` is indexed but not UNIQUE** (`migrations/0006_legislation.sql`). The worker looks up by that column (`workers/ingest_openstates.py` `upsert_official`). A duplicate id is allowed: a local insert of two officials with the same `openstates_id` succeeded. Idempotency is a convention in Python, not a constraint in SQL.

7. **The worker comment describes `ON CONFLICT`, but the code does SELECT then INSERT or UPDATE.** Same file, module docstring vs `upsert_official` / `upsert_bill`. That works until two writers race, and it is weaker than a unique constraint plus upsert.

8. **Bill rewrite is not wrapped in a transaction.** `workers/_db.py` sets `isolation_level=None` (autocommit) and says transactions are managed manually. `upsert_bill` deletes actions, sponsorships, and versions, then reinserts them, with no `BEGIN`. A crash mid-bill can leave a bill with missing children. `upsert_bill` also returns `True` every time, so `items_changed` counts bills touched, not bills whose data actually changed.

9. **`UNIQUE (jurisdiction_id, slug)` on officials will collide on identical names.** `slugify()` uses the person’s name only (`workers/ingest_openstates.py`). A second “Jane Doe” in Ohio fails insert. Confirmed locally: second insert raised `UNIQUE constraint failed: officials.jurisdiction_id, officials.slug`. The slug is also not updated if a name later changes.

10. **`route_representative_show` looks up `WHERE slug = ?` only** (`src/router.php`). The unique index is `(jurisdiction_id, slug)`, so SQLite cannot use that index for a slug-only lookup. `EXPLAIN QUERY PLAN` showed `SCAN officials`. Fine at ~132 legislators; sloppy as the table grows. The same slug in two jurisdictions would make `fetch()` return an arbitrary row.

11. **`workers/_db.py` does not set WAL.** It relies on PHP having opened the database first. README order (migrate, then worker) hides this. A worker-first boot on a new file would stay in the default rollback journal.

12. **Date parsing can shift calendar days.** `parse_iso()` strips `Z` and offsets, then uses `time.mktime()`, which interprets the clock as **local** time (`workers/ingest_openstates.py`). On a UTC VPS vs an Eastern laptop, the same OpenStates timestamp can store different epochs.

13. **`last_successful_run()` orders by `finished_at`**, while `idx_runs_worker_task_time` is `(worker, task, started_at DESC)` (`workers/_db.py`, `migrations/0006_legislation.sql`). The lookup works; the sort needs a temp B-tree.

14. **Child rows for sponsorships have no dedicated `bill_id` index.** Lookups by `bill_id` still work because `UNIQUE (bill_id, sponsor_name)` creates an autoindex whose leftmost column is `bill_id` (`migrations/0006_legislation.sql`). Worth knowing so you do not “add a missing index” that already exists.

### Security and deploy nits

15. **Router ignores HTTP `HEAD`.** Every route is registered as `GET` or `POST` (`src/router.php`). `curl -I` / `HEAD /healthz` returned 404. Some uptime checkers send HEAD.

16. **Admin cookie `Secure` flag is weaker than the CSRF cookie.** CSRF treats `CF-Visitor` as HTTPS (`src/csrf.php`). Admin login checks only `HTTPS` and `X-Forwarded-Proto` (`src/admin_auth.php`). Behind Cloudflare Tunnel the origin often sees plain HTTP, so the admin cookie may be issued without `Secure`. Logout always sets `secure => false`.

17. **Client IP headers are trusted as-is.** `ip_hash()` prefers `CF-Connecting-IP`, then `X-Real-IP` (`src/bootstrap.php`). Safe only if the origin is unreachable except through Cloudflare. The documented firewall (SSH only, tunnel outbound) is what makes that true (`README.md` deploy section). The PHP built-in server will honor a forged `CF-Connecting-IP`.

18. **Rate-limit check and insert are separate statements** (`src/ratelimit.php`). Two concurrent requests can both observe `count < max` and both insert. Low risk at this traffic level; real under a burst.

19. **`.env.example` ships `APP_DEBUG=1` and a placeholder `IP_HASH_SECRET`.** Fine for laptops. A production `.env` copied from the example without edits would show exception traces (`src/bootstrap.php`).

20. **Deploy docs point at the wrong cron path.** README and `workers/ingest_openstates.py` say `deploy/cron/civic.cron`. The file is `deploy/nginx/cron/civic.cron`. `workers/README.md` has the same wrong path.

21. **Worker comments disagree with worker code.** Module docstring says 200 ms between requests; `REQUEST_DELAY_SECONDS = 7.0`. `notes.example.md` still says 7 seconds. Free-tier OpenStates is about 10 requests/minute, so 7 seconds is the real policy.

22. **Dead “See all N bills” link.** If an official has more than 25 sponsored bills, the detail page links to `/bills?sponsor={slug}` (`src/views/representative_detail.php`). `route_bills_index` ignores `sponsor`.

23. **Seed body copy is placeholder.** `migrations/0005_seed_bodies.sql` says “verify before relying.” Publishing those meeting-time strings as facts would be a civic error.

24. **SQLite on one VPS is a single point of failure and a single writer.** WAL lets readers proceed during a write (`src/db.php`), which is the right SQLite setup. It is not replication. Disk, file permissions, and backup discipline matter more here than they would on a managed Postgres service.

25. **Content risk.** Voter info, BOE contact data, and meeting times are legal-adjacent facts. The schema can store a `source` and `updated_at`; the public pages need a human owner who re-checks them.

---

## What “live for Kenton and Hardin County” actually requires

Residents need four things that are true and current:

1. How to register, where to vote, and how to contact the Board of Elections.
2. When local bodies meet, and what is on the agenda.
3. Who represents them locally (mayor, council, commissioners, sheriff, and so on), with a working contact path.
4. A way to report an error that a human actually sees.

Ohio House and Senate pages are useful extras. They are not a substitute for local meetings and local officials. The AI box is also not required for launch.

A honest launch bar:

- Domain resolves, HTTPS works, `/healthz` is monitored.
- Voter page facts match the BOE site.
- At least the four seeded bodies have a real upcoming calendar, entered by a person on a schedule.
- Local officials exist as rows and pages.
- Corrections can be read and closed.
- Admin is reachable only over Tailscale.
- Database backups exist and have been restored once as a drill.
- OpenStates ingest is optional for day-one local usefulness, and required before advertising the Bills and Representatives pages.

---

## Prioritized roadmap

Effort is relative size of the change, not a calendar estimate.

| Priority | Work | Effort | SQL / DB showcase | Needed to go live locally |
|---|---|---|---|---|
| 1 | Correct voter-info facts (BOE phone, suite, deadlines) and replace placeholder body meeting times. Add a short “last verified” note. | Small | Light (content lives in `content_pages`) | **Yes** |
| 2 | Deploy: VPS, domain, Cloudflare Tunnel, Tailscale, nginx, php-fpm, `.env` secrets, `APP_DEBUG=0`, file permissions, timezone. Fix the cron path in docs. Make `/healthz` accept GET (and HEAD if you want checker-friendly probes). | Medium | Light | **Yes** |
| 3 | Backups: nightly `sqlite3 .backup` (or `VACUUM INTO`), copy off the VPS, document restore, and restore once. | Small | **Yes** — backup of a WAL database is a real operations topic | **Yes** |
| 4 | Fix production CSP so official photos can load, and replace inline `onerror` with a same-origin script or drop the handler. | Small | No | **Yes**, if representative photos are part of launch |
| 5 | Submissions moderation at `/admin/submissions`: list pending rows, set `approved` / `rejected` / `spam`, store `reviewer_note` and `reviewed_at`. | Medium | **Yes** — status workflow, CHECK constraint, index `idx_subs_status` | **Yes** |
| 6 | Edit and delete meetings, bodies, and agenda items. Fix the meetings list so cancelled future meetings still show, and add a path to mark a meeting completed. | Medium | **Yes** — transactions, FK `ON DELETE CASCADE` from meetings to agenda items | **Yes** |
| 7 | Officials admin for people OpenStates does not cover. Write `officials` and, if you want history, `official_terms`. | Medium | **Yes** — nullable FKs, unique `(jurisdiction_id, slug)`, current vs historical terms | **Yes** |
| 8 | First real OpenStates ingest on the server, then a data-quality pass: `UNIQUE` on `openstates_id`, wrap each bill rewrite in a transaction, switch to `INSERT ... ON CONFLICT`, set WAL in the worker connection, fix slug collisions. | Medium | **Yes** — this is the best single database talking piece in the repo | Needed before advertising Bills / Representatives |
| 9 | Index and query cleanup: look up officials by `(jurisdiction_id, slug)` or add a slug index that matches the query; align `worker_runs` index with `ORDER BY finished_at`; honor or remove `/bills?sponsor=`. | Small | **Yes** — `EXPLAIN QUERY PLAN` practice | No |
| 10 | Local meeting pipeline: a written weekly admin routine first; scraper later. Then, and only then, consider the xAI ask box grounded in rows you trust. | Large | Medium (caching summaries in existing columns, `ai_calls` as a cost log) | Meetings: **yes**. AI: no |

If you only do five things: **1, 2, 3, 5, and 6**. That gets a truthful local site onto the internet with backups and a way to hear from residents. Item 8 is the one to finish before a database interview if you want a live ingest story, not just a schema story.

---

## Deploy checklist

The README describes a Hetzner CX22, Ubuntu 24.04, Cloudflare Tunnel, and Tailscale. That shape still matches the nginx config. Nothing in this repo shows that a server, domain, or tunnel already exists.

### You need

- A VPS (README: Hetzner CX22, Ubuntu 24.04).
- A domain name, DNS on Cloudflare, and a Cloudflare Tunnel hostname pointing at `http://localhost:8080`.
- Tailscale on the VPS and on the admin’s laptop. nginx allows `/admin/` only from localhost and `100.64.0.0/10` (`deploy/nginx/civic.conf`).
- Packages: `nginx`, `php8.3-fpm`, `php8.3-sqlite3`, `python3-venv`, `unattended-upgrades`.
- App checkout at `/var/www/civic` (paths assumed by nginx and cron).
- `data/` owned by `www-data`, writable, not served as static files (web root is `public/`).

### Secrets and keys (never commit)

| Name | Purpose | Where it is read |
|---|---|---|
| `IP_HASH_SECRET` | Salt for hashing visitor IPs | `src/bootstrap.php` |
| `ADMIN_PASSWORD_HASH` | bcrypt hash of the single admin password | `src/admin_auth.php` |
| `ADMIN_COOKIE_SECRET` | HMAC key for the admin session cookie | `src/admin_auth.php` |
| `OPENSTATES_API_KEY` | OpenStates API v3 | `workers/ingest_openstates.py` |
| `XAI_API_KEY` | Future ask box and summaries | unused today |
| `APP_DEBUG=0` | Hide exception traces | `src/bootstrap.php` |
| `APP_TIMEZONE=America/New_York` | Parse `datetime-local` as Eastern | `src/bootstrap.php` |

Generate the admin hash with `php tools/set_admin_password.php`. Generate `IP_HASH_SECRET` and `ADMIN_COOKIE_SECRET` with `openssl rand -hex 32`. Get an OpenStates key from the OpenStates account page. xAI can wait.

### After the process is up

1. `php migrations/migrate.php` as `www-data`.
2. Confirm `/healthz` through the public hostname.
3. Confirm `/admin` is **not** reachable from the public internet, and **is** reachable over Tailscale.
4. Install the cron file from its real path, `deploy/nginx/cron/civic.cron`, after creating `/var/log/civic`.
5. Set the server timezone to `America/New_York` or the 4:00 AM job will fire at the wrong hour (cron comment in that file).
6. Run the worker once by hand and inspect `worker_runs`.
7. Take a backup and restore it to a scratch path before you trust the box.

### Production headers to re-test after nginx is in front

- CSP vs Google Fonts (allowed today) and vs legislator photos (blocked today).
- Admin allow-list.
- Dotfile deny (`location ~ /\.`).
- `HTTP_CF_CONNECTING_IP` passed through to PHP.

---

## Suggested interview framing

You can say, accurately:

> I built a small civic site for Hardin County and Kenton on PHP and SQLite. The schema is migrated, foreign keys and WAL are on, bills are searchable with FTS5, and a Python worker is written to upsert OpenStates data. I can demo the public pages and admin locally. It is not launched. The gaps I would fix before residents use it are verified voter information, a real local meetings calendar, local officials, correction moderation, backups, and a production deploy.

That answer is stronger than claiming the product is finished. The database design is the part that is already interview-ready; the study guide in `docs/DATABASE_STUDY_GUIDE.md` walks through it.
