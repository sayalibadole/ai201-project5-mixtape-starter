# Mixtape — Codebase Overview

Mixtape is a small Flask + SQLAlchemy social music app. Friends share songs, rate
them, build collaborative playlists, and track daily listening streaks. This
document walks through the main files, traces one feature end-to-end, and notes
the patterns the app follows.

---

## Main Files and What Each One Does

### Top level

| File | Responsibility |
|------|----------------|
| `app.py` | Flask **application factory** (`create_app`). Configures the SQLAlchemy engine (SQLite by default via `DATABASE_URL`), initializes `db`, registers the four route blueprints under their URL prefixes, and calls `db.create_all()`. |
| `models.py` | All **SQLAlchemy models** and the association tables. Defines the full data model: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus the `friendships`, `song_tags`, and `playlist_entries` join tables. Every model has a `to_dict()` for JSON serialization. |
| `seed_data.py` | Populates the database with test users, songs, ratings, listening events, and playlists so the endpoints have something to return. |
| `requirements.txt` | Dependencies (Flask, Flask-SQLAlchemy, pytest). |

### `routes/` — HTTP layer (thin)

Each file is a Flask blueprint. Routes parse the request, validate that required
fields are present, call into a service, and translate `ValueError` into a JSON
error response. They contain almost no business logic.

| File | Prefix | Endpoints |
|------|--------|-----------|
| `routes/songs.py` | `/songs` | `GET /search`, `GET /<id>`, `POST /<id>/rate`, `POST /<id>/listen` |
| `routes/playlists.py` | `/playlists` | `POST /`, `GET /<id>`, `GET /<id>/songs`, `POST /<id>/songs` |
| `routes/users.py` | `/users` | `GET /<id>`, `GET /<id>/streak`, `GET /<id>/notifications`, `POST /notifications/<id>/read` |
| `routes/feed.py` | `/feed` | `GET /<id>/listening-now`, `GET /<id>/activity` |

### `services/` — business logic (where the real work lives)

| File | Responsibility |
|------|----------------|
| `services/streak_service.py` | Records listening events and updates a user's consecutive-day listening streak. |
| `services/feed_service.py` | Builds the "Friends Listening Now" feed (recent, deduped per friend) and the general activity feed. |
| `services/search_service.py` | Case-insensitive song search across title/artist, plus single-song lookup. |
| `services/notification_service.py` | Creates and retrieves notifications; also owns the "rate a song" and "add song to playlist" actions that generate notifications. |
| `services/playlist_service.py` | Creates playlists and returns their songs in position order. |

### `tests/`

`test_streaks.py`, `test_search.py`, `test_playlists.py` — pytest coverage for the
service layer.

---

## Data Flow: Adding a Song to a Playlist → Notification

This is the clearest example of how one user's action produces a notification for
another. When a friend adds your shared song to a playlist, you get notified.

```
Client
  │  POST /playlists/<playlist_id>/songs
  │  { "song_id": "...", "added_by": "..." }
  ▼
routes/playlists.py  →  add_song()
  │  • reads song_id + added_by from JSON body
  │  • returns 400 if either is missing
  │  • calls add_to_playlist(playlist_id, song_id, added_by)
  ▼
services/notification_service.py  →  add_to_playlist()
  │  1. load the Song   (ValueError if missing)
  │  2. load the adder User (ValueError if missing)
  │  3. load the Playlist (ValueError if missing)
  │  4. append the song to playlist.songs (if not already present) and commit
  │  5. if song.shared_by != added_by:
  │        create_notification(
  │            user_id = song.shared_by,               ← the original sharer
  │            notification_type = "song_added_to_playlist",
  │            body = "<adder> added your song '<title>' to '<playlist>'."
  │        )
  ▼
services/notification_service.py  →  create_notification()
  │  • builds a Notification row and commits it
  ▼
Later: the sharer polls
     GET /users/<sharer_id>/notifications
  →  routes/users.py → get_notifications() → returns the stored notification
```

Key points:

- The **route is thin**: it only validates input and delegates.
- The **notification is a side effect** of the playlist action, created inside the
  same service call rather than by a separate event system.
- The sharer is looked up via `song.shared_by`, and a notification is only created
  when the adder is *not* the sharer (you don't notify yourself).
- Delivery is **pull-based**: notifications are persisted rows that the recipient
  fetches later; there is no push/websocket layer.

> Note: `notification_service.py` also owns `rate_song()`, which the README frames
> as the parallel case ("a friend rated your song"). It follows the same
> route → service shape, saving the rating in the same layer that would create the
> corresponding notification.

---

## Patterns in How the App Is Organized

1. **Layered architecture: routes → services → models.**
   Routes handle HTTP concerns only (parsing, validation, status codes). Services
   hold business logic and own the database session (`add`/`commit`). Models are
   plain data + `to_dict()`. To understand any endpoint, follow it into its
   service — that's where behavior is decided.

2. **App factory + blueprints.**
   `create_app()` builds and configures the app; each route file is a blueprint
   registered under a URL prefix. This keeps configuration in one place and makes
   the app testable with an in-memory/alternate database via the `config` override.

3. **Errors flow up as `ValueError`.**
   Services raise `ValueError` for "not found" / invalid-input cases; every route
   wraps the call in `try/except ValueError` and maps it to a 400 or 404 JSON
   response. Errors are never returned as data from the service layer.

4. **Consistent JSON serialization via `to_dict()`.**
   Every model defines `to_dict()`, and services return lists/dicts of these rather
   than ORM objects. Routes just `jsonify` the result, often wrapping list
   responses as `{"results"/"songs"/"feed"/"notifications": [...], "count": N}`.

5. **UUID string primary keys and UTC timestamps.**
   Every entity uses a `String(36)` UUID PK (`generate_uuid`) and stores timestamps
   as timezone-aware UTC (`datetime.now(timezone.utc)`), so IDs are opaque and
   time comparisons are consistent across the streak and feed logic.

6. **Many-to-many via explicit association tables.**
   Friendships, song tags, and playlist membership are modeled with join tables.
   `playlist_entries` carries extra columns (`position`, `added_by`, `added_at`),
   which is why playlist songs are queried through the join and ordered by
   `position` rather than read straight off the relationship.

7. **Side-effecting actions live beside the notification logic.**
   Rather than a generic event bus, actions that should notify someone
   (`add_to_playlist`, `rate_song`) live inside `notification_service.py`, so the
   triggering action and the notification it produces are in one place.

---

# Root Cause Analysis

I reproduced all five reported issues before changing any code, then fixed each with
a minimal, root-cause-targeted change in the relevant `services/` file. Every entry
below records: **how I reproduced it**, **how I found the root cause**, **the root
cause** in plain terms, and **the fix + side-effect check**.

Bugs #1, #3, and #5 are also exercised by the existing tests in `tests/` (they were
the three failing tests before the fixes); #2 and #4 I drove through their services
directly. Everything ran against the project's own venv (`pytest 9.x`,
SQLAlchemy 2.0) using a throwaway seeded database.

---

## Issue #1 — Listening streak resets on Sunday

**How I reproduced it.**
Seeded one user with `listening_streak = 12` and `last_listened_at` set to a
**Saturday** (`2024-06-15`, `weekday() == 5`), then called
`update_listening_streak(user, sunday)` where `sunday = 2024-06-16` (`weekday() == 6`),
i.e. the very next calendar day.
- **Expected:** streak → 13 (consecutive day). **Actual:** streak → **1**.
- **Control:** the exact same one-day gap on Monday→Tuesday correctly produced
  **13**, confirming the reset was specific to Sundays.
`tests/test_streaks.py::test_streak_increments_on_sunday` also failed with
`assert 1 == 2`.

**How I found the root cause.**
The report said "both times it was a Sunday," so I traced the `/songs/<id>/listen`
route → `record_listening_event()` → `update_listening_streak()` in
`services/streak_service.py`. Reading the branch that decides "did they listen on a
consecutive day," I saw the increment condition on line 73:
`days_since_last == 1 and today.weekday() != 6`. The `days_since_last == 1` part is
exactly the consecutive-day case that *should* increment — so the `and ... != 6`
clause was the only thing that could send a legitimate consecutive day into the
reset branch. That was the moment it was clearly the cause, not just suspicious:
`weekday()` returns 6 for Sunday, so the guard is false precisely when today is
Sunday, dropping through to `else: streak = 1`.

**The root cause.**
`datetime.weekday()` numbers Monday=0 … Sunday=6. The increment branch required
`today.weekday() != 6`, so whenever the listen being recorded fell on a Sunday, the
"listened yesterday → increment" case was skipped and control fell into the `else`
that resets the streak to 1 — even though the user had listened the day before.
There is no legitimate reason for a consecutive-day increment to depend on the day
of week; the clause was spurious.

**My fix and side-effect check.**
Removed the `and today.weekday() != 6` clause so the branch is simply
`elif days_since_last == 1:` — any single-day gap increments regardless of weekday.
One-line change in `streak_service.py`. I re-checked the other streak paths on both
sides of the boundary: new user with no history → 1; same-day second listen → no
change; genuine skipped day (including one that *lands* on a Sunday) → still resets
to 1; Sat→Sun and Sun→Mon → both increment. Full `tests/test_streaks.py` passes.

---

## Issue #2 — "Friends Listening Now" shows people from yesterday

**How I reproduced it.**
Created `nova` with friend `darius` and one `ListeningEvent` for darius timestamped
**10 hours ago** (standing in for "played it at 11pm last night, viewing at ~9am").
Called `get_friends_listening_now(nova.id)`.
- **Expected:** empty — darius hasn't listened *today*. **Actual:** feed returned
  darius "listening now," because 10h is still < 24h.

**How I found the root cause.**
Traced `/feed/<id>/listening-now` → `get_friends_listening_now()` in
`services/feed_service.py`. The function computes `cutoff` and filters
`ListeningEvent.listened_at >= cutoff`, so the cutoff *is* the "recent" definition.
Line 32 read `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` with
`RECENT_THRESHOLD = timedelta(hours=24)`. That made it certain: the window is
anchored to "now minus 24 hours," a sliding window, rather than to the start of the
current day. An 11pm event stays inside that window until 11pm the following day —
precisely nova's "hangs around until the same time the next morning."

**The root cause.**
"Listening *now*" was implemented as a rolling 24-hour lookback instead of a
calendar-day boundary. Because the cutoff slides continuously with the clock, any
listen from the previous evening remains "recent" well into the next morning. The
feature's intent ("what friends played *today*") requires a fixed daily boundary,
not a fixed-duration window.

**My fix and side-effect check.**
Changed the cutoff to the start of the current UTC day —
`datetime.now(timezone.utc).replace(hour=0, minute=0, second=0, microsecond=0)` —
and removed the now-unused `RECENT_THRESHOLD` constant and the stale `timedelta`
import. Everything downstream (the dedup-per-friend loop, ordering) is unchanged.
Boundary checks: a listen 5 minutes ago → shows; a listen just after midnight today
→ shows; a listen one minute *before* midnight (i.e. yesterday) → excluded; the
original 10h-ago-crossing-midnight case → excluded. I also confirmed
`get_activity_feed()` in the same file is intentionally *not* recency-filtered (its
docstring says so) and left it alone.

---

## Issue #3 — Same song appears multiple times in search

**How I reproduced it (with an important nuance).**
Seeded *Crown Heights Anthem* with **3 tags** (`rap`, `hip-hop`, `boom bap`) and
searched `"Anthem"`.
- Through the service as written, `search_songs("Anthem")` returned **1 row**, not
  3, and `tests/test_search.py::test_search_no_duplicates_multi_tag_song` *passed*
  despite its comment predicting 3.
- Running the **same join at the SQL level** (`select(Song.id).outerjoin(song_tags)…`)
  returned **3 rows** — one per tag. So the duplication is real in the query but
  currently hidden by SQLAlchemy's legacy `Query` API, which auto-uniquifies full
  ORM entities via the identity map.

**How I found the root cause.**
I opened `services/search_service.py` and read the query in `search_songs()`. The
`WHERE` clause only references `Song.title` and `Song.artist`; nothing in the filter
or the return value (`[song.to_dict() for song in results]`) needs the
`song_tags` table — `to_dict()` reads tags through the `Song.tags` relationship, not
through the query's join. That made the `outerjoin(song_tags, …)` on line 27 both
unnecessary *and* the exact source of the fan-out: a join to a many-to-many table
produces one output row per (song, tag) pair. Counting — 3 tags → 3 rows — matched
simone's "showed up three times," and 0- or 1-tag songs producing a single row
matched "other songs only show up once."

**The root cause.**
`search_songs()` joins `Song` to the `song_tags` association table even though the
search neither filters nor selects on tags. That join multiplies each song by its
tag count. The symptom is masked today only because the legacy `Query` object
collapses duplicate entities; the defect would surface the instant the code moved to
`select().scalars()` without `.unique()`, selected columns instead of entities, or
added a second joined collection.

**My fix and side-effect check.**
Removed the `.outerjoin(song_tags, …)` from the query (and the now-unused `Tag`,
`song_tags` imports), leaving a plain `Song` filter on title/artist. This eliminates
the fan-out at its source rather than papering over it with `.distinct()`. Checks:
a 3-tag song now appears exactly once; a song with **no** tags still appears (an
inner join would have dropped it — I verified a 0-tag "Anthem of Silence" is still
returned); and `tags` is still fully populated in each result (3 tags) because
`to_dict()` uses the relationship. All `tests/test_search.py` pass.

---

## Issue #4 — Rating a song produces no notification

**How I reproduced it.**
`aaliya` shares a song; `kenji` calls `rate_song(kenji.id, song.id, 5)`. Checked
`get_notifications(aaliya.id)` before and after.
- **Before:** 0 notifications. **After rating:** the `Rating` row is persisted
  (`score == 5`) but aaliya still has **0 notifications**.
- **Mechanism check:** calling `create_notification(aaliya.id, …)` directly then
  yielded 1, proving the notification machinery works — the rating path simply
  never invokes it.

**How I found the root cause.**
The report gave the contrast for free: playlist-adds notify, ratings don't, and both
live in `services/notification_service.py`. I read the two functions side by side.
`add_to_playlist()` ends with an `if song.shared_by != added_by_user_id:` block that
calls `create_notification(...)`. `rate_song()` has the same shape up to
`db.session.commit()` — it even loads `song` and `rater` — but then just
`return rating` with no notification call at all. Seeing the working sibling
function made it unambiguous: the notification step wasn't broken, it was absent.

**The root cause.**
`rate_song()` persists the `Rating` and returns, but never creates a notification
for the song's sharer. There is no bug in *how* a notification is made — the step is
simply missing from the rating flow, unlike the parallel `add_to_playlist()` path.

**My fix and side-effect check.**
After the commit in `rate_song()`, added the same guarded notification the playlist
path uses: when `song.shared_by != user_id`, call `create_notification(...)` with
type `song_rated` and a message naming the rater, song, and score. Checks: a rating
by another user now produces exactly one `song_rated` notification for the sharer;
a user rating *their own* song produces none (the `shared_by != user_id` guard,
matching how `add_to_playlist` avoids self-notifications). The rating save itself,
the "already rated → update score" branch, and the 1–5 validation are untouched.
Full `tests/` suite passes.

> **Aside (separate latent bug noticed while reproducing #4, not fixed here):**
> `add_to_playlist()` adds the song via `playlist.songs.append(song)`, which inserts
> into `playlist_entries` without the `NOT NULL` `position` / `added_by` columns —
> for a genuinely new song it raises
> `IntegrityError: NOT NULL constraint failed: playlist_entries.position`. The
> pre-seeded playlist-add notification in `seed_data.py` is inserted directly, which
> is why that path *looks* healthy. Out of scope for the five reported issues, but
> flagged.

---

## Issue #5 — Last song in a playlist never shows up

**How I reproduced it.**
Built a playlist with **7** entries (positions 1–7) and called
`get_playlist_songs(playlist.id)`.
- **Expected:** 7 songs including `Track 7`. **Actual:** **6** songs —
  `Track 1…Track 6`; `Track 7` (highest `position`, i.e. most recently added) was
  dropped. `tests/test_playlists.py::test_playlist_returns_all_songs` and
  `::test_playlist_returns_songs_in_order` both failed.

**How I found the root cause.**
Traced `/playlists/<id>/songs` → `get_playlist_songs()` in
`services/playlist_service.py`. The query is correct — it joins `playlist_entries`,
filters by playlist, and orders by `position ASC`. The tell was the very last line:
`return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the final
element of an already-correctly-ordered list, and "final by `position ASC`" is
exactly "highest position = most recently added." That matched darius's report
precisely: always the newest song missing, and adding another song un-hides the
previous one (it's no longer last) while hiding the new one.

**The root cause.**
The list comprehension slices the ordered result with `songs[:-1]`, discarding the
last element. Since results are sorted by ascending position, the dropped element is
always the most recently added song. Nothing else about the retrieval is wrong — the
slice is an off-by-one that silently truncates one row.

**My fix and side-effect check.**
Changed `songs[:-1]` to `songs` so all rows are returned. One-token change in
`playlist_service.py`. Boundary checks on both sides: a 7-song playlist now returns
all 7 in position order; a **single-song** playlist now returns that 1 song (it
previously returned `[]` — the most visible edge of the off-by-one); and an empty
playlist still returns `[]` (`[]` sliced or not is `[]`), so
`test_empty_playlist_returns_empty_list` still passes. Full `tests/test_playlists.py`
passes.

---

## Verification summary

- `pytest tests/` — **13 passed** (was 3 failed / 10 passed before the fixes).
- A standalone boundary harness exercised each fix on both sides of its boundary
  (see the per-issue "side-effect check" notes above); all checks passed.
- Each fix is a minimal, root-cause-targeted change confined to a single service
  file; no routes, models, or unrelated logic were restructured.

---

## Commit history

Each bug fix is its own conventional commit on the `bugfix/mixtape` branch, on top
of a pristine starter baseline, with the root-cause docs committed separately:

```
0f4ffc7 (HEAD -> bugfix/mixtape) docs: add codebase overview and root cause analysis
2d83eaf fix: return the last song in a playlist
c53df20 fix: notify the sharer when their song is rated
1923821 fix: stop search fanning out songs by their tag count
a432ee9 fix: scope Friends Listening Now to the current day
30569b0 fix: increment listening streak on consecutive Sundays
b950c88 (main) chore: initial mixtape starter repo
```
