# Project 5 - Mixtape Bug Hunt Submission

## AI Usage

I used AI as a debugging copilot for navigation, tracing, and verification, not as a blind bug finder.

How I used AI during the project:
- Codebase orientation (Milestone 1): I used AI-assisted summaries to map responsibilities across `app.py`, `models.py`, `routes/`, and `services/`, then I manually verified each route-to-service call chain in source.
- Reproduction planning (Milestone 2): I used AI to help structure reproducible checks from narrow tests and controlled in-memory setups so each bug could be triggered before editing code.
- Root-cause investigation (Milestone 3): After locating suspicious functions myself, I used AI to reason through edge conditions and compare similar code paths (for example, the playlist notification path vs. rating path).
- Regression validation: I used AI to suggest focused side-effect checks around each fix (boundary and nearby behavior), then confirmed outcomes by running tests directly.

Where I verified independently or adjusted course:
- Search duplicates (Issue #3) did not reproduce in this environment even with the provided focused test; I did not force a speculative fix and switched to Issue #4 per milestone instructions.
- A broader notification regression attempt surfaced a separate existing defect in `add_to_playlist()` related to `playlist_entries` required fields; I did not bundle that unrelated issue into the rating-notification fix.
- All final bug fixes were validated with executable tests and committed separately.

What AI did not replace:
- I still traced call chains manually in code, reproduced bugs with concrete inputs, made targeted edits, and verified behavior post-fix with test runs.

## Milestone 1: Fork, Setup, and Orientation

### Environment + Branch Checkpoint
- Working branch created: `bugfix/mixtape`
- Dependencies installed from `requirements.txt`
- Database seeded with `python seed_data.py`
- App start command used: `FLASK_APP=app:create_app flask run`
- Verified local response at `http://127.0.0.1:5000` (HTTP response received)

Notes:
- I did not use `python app.py` for startup because the project requires the app factory entrypoint.

## Codebase Map

### Top-level files
- `app.py`
  - Defines the Flask app factory (`create_app`) and initializes SQLAlchemy.
  - Registers all route blueprints:
    - `/songs` -> `routes/songs.py`
    - `/playlists` -> `routes/playlists.py`
    - `/users` -> `routes/users.py`
    - `/feed` -> `routes/feed.py`
  - Creates DB tables on startup with `db.create_all()` inside app context.

- `models.py`
  - Defines all SQLAlchemy models and association tables.
  - Main entities:
    - `User` (profile, streak, friends, notifications)
    - `Song` (shared song metadata)
    - `ListeningEvent` (who listened to what and when)
    - `Rating` (1-5 score, unique per user-song pair)
    - `Playlist` (playlist metadata)
    - `Notification` (user-facing events)
    - `Tag` (song tags)
  - Association tables:
    - `friendships` for user-user relationship
    - `song_tags` for song-tag many-to-many
    - `playlist_entries` for playlist-song links with `position`, `added_by`, `added_at`
  - Most models expose `to_dict()` for JSON responses in routes/services.

- `seed_data.py`
  - Populates a realistic local dataset for manual testing.

- `requirements.txt`
  - Core stack: Flask, Flask-SQLAlchemy, SQLAlchemy, pytest.

### Routes layer
- `routes/songs.py`
  - Search songs, get song detail, rate song, record listening event.
  - Delegates business logic to `search_service`, `notification_service`, `streak_service`.

- `routes/playlists.py`
  - Create playlist, fetch playlist details, fetch ordered songs, add song to playlist.
  - Delegates to `playlist_service` and `notification_service`.

- `routes/users.py`
  - Fetch user profile, streak, notifications, mark notification read.
  - Delegates streak/notification logic to services.

- `routes/feed.py`
  - Exposes friends listening-now feed and full activity feed.
  - Delegates to `feed_service`.

### Services layer (bug hunt focus)
- `services/streak_service.py`
  - Records listening events and updates streak state from date deltas.
  - Related issue: streak resets unexpectedly.

- `services/feed_service.py`
  - Computes recent friends-listening-now and broader activity feed.
  - Related issue: stale users from yesterday appear in listening-now.

- `services/search_service.py`
  - Song search by title/artist with joins to tags.
  - Related issue: duplicate song results.

- `services/notification_service.py`
  - Creates notifications and handles rating + playlist interaction notifications.
  - Related issue: playlist add notifies correctly but rating does not.

- `services/playlist_service.py`
  - Playlist creation and ordered song retrieval.
  - Related issue: last song missing in playlist responses.

### Tests
- `tests/test_streaks.py`
  - Covers streak rules, including same-day behavior and Sunday boundary.
- `tests/test_search.py`
  - Covers duplicate behavior for no-tag, single-tag, and multi-tag songs.
- `tests/test_playlists.py`
  - Covers returning all playlist songs and preserving position order.

Observation:
- Existing tests strongly align with 3 of the 5 open issues (streak/search/playlist).
- There are no provided tests yet for feed recency and rating notifications.

## Data Flow Trace

### Flow A: Add song to playlist -> notification for original sharer
1. Client calls `POST /playlists/<playlist_id>/songs` with `song_id` and `added_by`.
2. `routes/playlists.py:add_song` validates payload and calls `notification_service.add_to_playlist`.
3. `notification_service.add_to_playlist`:
   - Loads `Song`, adder `User`, and `Playlist`.
   - Adds song to playlist if not already present.
   - If adder is not the original song sharer, calls `create_notification`.
4. `create_notification` inserts a `Notification` row and commits.
5. User later retrieves it via `GET /users/<user_id>/notifications` -> `get_notifications`.

### Flow B: User listens to a song -> streak update + feed visibility
1. Client calls `POST /songs/<song_id>/listen` with `user_id`.
2. `routes/songs.py:listen` calls `streak_service.record_listening_event`.
3. `record_listening_event`:
   - Creates `ListeningEvent`.
   - Calls `update_listening_streak`.
   - Commits both changes.
4. Friend requests `GET /feed/<friend_id>/listening-now`.
5. `feed_service.get_friends_listening_now` queries recent `ListeningEvent` rows for friend IDs and returns latest per friend.

## Architecture Patterns I Noticed
- Thin routes, thick services:
  - Routes mostly do input parsing and status-code handling.
  - Business rules are in `services/` (where all listed bugs live).
- ORM-first design:
  - Services query and mutate SQLAlchemy models directly, then serialize with `to_dict()`.
- App factory pattern:
  - `create_app()` supports test config injection, which is used by in-memory sqlite tests.
- Bug locality pattern:
  - README explicitly maps each issue to a service file, making service-level debugging the right first step.

## Five Issues Reviewed + Initial Prioritization

Issues reviewed from README:
1. Listening streak resets unexpectedly (`streak_service.py`)
2. Listening-now feed includes yesterday users (`feed_service.py`)
3. Search duplicates songs (`search_service.py`)
4. Rating notification missing (`notification_service.py`)
5. Last playlist song missing (`playlist_service.py`)

Planned first three to tackle:
1. `playlist_service.py` (issue #5)
2. `streak_service.py` (issue #1)
3. `notification_service.py` (issue #4)

Why this order:
- Issues #5 and #1 already had focused failing tests in `tests/`, enabling fast red/green verification.
- Issue #4 was still a good third choice because it reproduced cleanly in an isolated in-memory scenario and could be covered with a targeted regression test once fixed.

Milestone 2 adjustment:
- I attempted to reproduce issue #3 (`search_service.py`) first using the provided focused test for multi-tag songs, but it passed in this environment.
- Per the milestone instructions, I switched to issue #4 after a genuine reproduction attempt on issue #3.

## Milestone 2: Bug Reproduction Before Fixing

### Issue #5: The last song in a playlist never shows up
- How I reproduced it:
  - Ran the focused test `tests/test_playlists.py::test_playlist_returns_all_songs`.
  - The test fixture creates a playlist containing 5 songs with positions 1 through 5.
  - Calling `get_playlist_songs(playlist_id)` returned only 4 songs.
- Trigger condition:
  - Any playlist with at least one song is vulnerable, but the failure is easiest to see with a 5-song fixture because the returned count becomes 4 instead of 5.
- Observed buggy behavior:
  - Expected `len(songs) == 5`.
  - Actual result was `len(songs) == 4`.

### Issue #1: My listening streak keeps resetting on Sunday
- How I reproduced it:
  - Ran the focused test `tests/test_streaks.py::test_streak_increments_on_sunday`.
  - The test updates the same user's streak twice:
    - Saturday: `2024-06-15 12:00:00 UTC`
    - Sunday: `2024-06-16 12:00:00 UTC`
  - This hits the exact weekend boundary mentioned in the project brief.
- Trigger condition:
  - A user must already have a streak from Saturday, then listen again on Sunday.
- Observed buggy behavior:
  - Expected streak after Sunday listen: `2`.
  - Actual streak after Sunday listen: `1`.

### Issue #4: Rating a friend's shared song does not notify them
- How I reproduced it:
  - Created an in-memory test app and database.
  - Inserted two users: one sharer and one friend.
  - Inserted one song shared by the sharer.
  - Called `rate_song(friend.id, song.id, 5)`.
  - Queried `Notification` rows for the original sharer.
- Trigger condition:
  - One user shares a song and a different user rates that song.
- Observed buggy behavior:
  - The rating is saved successfully.
  - No notification is created for the original sharer.
  - Notification count for the sharer remained `0`.

### Reproduction attempt that did not fail: Issue #3 search duplicates
- I ran `tests/test_search.py::test_search_no_duplicates_multi_tag_song` before switching issues.
- In this environment, that test passed instead of reproducing the duplicate-result bug.
- Because I could not trigger the reported behavior after a genuine attempt, I replaced issue #3 with issue #4 for the next milestone.

## Milestone 1 Checkpoint Status
- Branch created and environment set up: complete
- App runs via required Flask app-factory command: complete
- README and core files reviewed before bug fixing: complete
- Codebase map with file responsibilities + feature data flow: complete
- All five issues reviewed with a rough first-three plan: complete

## Milestone 2 Checkpoint Status
- Three bugs deliberately reproduced before any service-code fix: complete
- Exact reproduction inputs/conditions recorded: complete
- No service code changed yet: complete

## Root Cause Analysis

### Issue #5: The last song in a playlist never shows up
1. Issue number and title
  - Issue #5: The last song in a playlist never shows up
2. How I reproduced it
  - I ran `tests/test_playlists.py::test_playlist_returns_all_songs`.
  - The fixture builds a playlist with 5 songs, then calls `get_playlist_songs(playlist_id)`.
  - The returned list had length 4 instead of 5.
3. How I found the root cause
  - I followed the route-to-service path from the README example: `GET /playlists/<id>/songs` in `routes/playlists.py` calls `get_playlist_songs()` in `services/playlist_service.py`.
  - I compared that service function against the reproducing test in `tests/test_playlists.py`.
  - The key moment was seeing that the SQL query already fetched all ordered songs, but the return line serialized `songs[:-1]`, which explicitly excludes the last element.
4. The root cause
  - The bug was an off-by-one truncation at the end of `get_playlist_songs()`.
  - The database query returned the full ordered playlist, but the final list comprehension sliced with `[:-1]`, which drops the last song every time the playlist is non-empty.
5. Your fix and side-effect check
  - I changed the return statement to serialize the full `songs` list instead of `songs[:-1]`.
  - This is the smallest fix because the query and ordering logic were already correct.
  - I verified side effects by running all playlist tests in `tests/test_playlists.py`:
    - all songs are returned,
    - song order is preserved,
    - empty playlists still return an empty list.

### Issue #1: My listening streak keeps resetting on Sunday
1. Issue number and title
  - Issue #1: My listening streak keeps resetting on Sunday
2. How I reproduced it
  - I ran `tests/test_streaks.py::test_streak_increments_on_sunday`.
  - The test sets one listen on Saturday (`2024-06-15`) and the next on Sunday (`2024-06-16`) for the same user.
  - The streak stayed at `1` instead of increasing to `2`.
3. How I found the root cause
  - I followed the route-to-service path from `POST /songs/<song_id>/listen` in `routes/songs.py` to `record_listening_event()` and then `update_listening_streak()` in `services/streak_service.py`.
  - I compared the Sunday reproduction case against the consecutive-day branch in `update_listening_streak()`.
  - The specific clue was the condition `days_since_last == 1 and today.weekday() != 6`, which means the code refuses to increment on Sundays even when the listen is exactly one day after Saturday.
4. The root cause
  - The streak logic had an unnecessary Sunday-specific guard.
  - After correctly computing that the user listened on a consecutive calendar day, the code still checked `today.weekday() != 6` before incrementing.
  - Since Python returns `6` for Sunday, any Saturday-to-Sunday streak was forced into the reset branch instead of the increment branch.
5. Your fix and side-effect check
  - I removed the `today.weekday() != 6` condition so any consecutive day increments the streak.
  - This fixes the reproduced bug because the actual rule is based on date continuity, not weekday name.
  - I verified side effects by running the full `tests/test_streaks.py` file, which confirmed:
    - new users still start at 1,
    - same-day listens still do not double count,
    - normal consecutive days still increment,
    - skipped days still reset,
    - Saturday to Sunday now increments correctly.

### Issue #4: I got notified when a friend added my song to a playlist but not when they rated it
1. Issue number and title
  - Issue #4: I got notified when a friend added my song to a playlist but not when they rated it
2. How I reproduced it
  - I created an in-memory app/database with two users.
  - One user shared a song.
  - The other user rated that song by calling `rate_song(friend.id, song.id, 5)`.
  - The rating was saved, but querying `Notification` for the original sharer returned zero rows.
3. How I found the root cause
  - I followed the route-to-service path from `POST /songs/<song_id>/rate` in `routes/songs.py` to `rate_song()` in `services/notification_service.py`.
  - Then I compared it to the existing working notification path from `POST /playlists/<playlist_id>/songs` in `routes/playlists.py` to `add_to_playlist()` in the same service file.
  - The specific confirmation was that `add_to_playlist()` calls `create_notification()` after mutating state, while `rate_song()` commits the rating and returns without any notification step.
4. The root cause
  - `rate_song()` persisted the `Rating` record but never created a `Notification` for the original sharer.
  - The route and model wiring were fine; the missing behavior was a missing call to `create_notification()` after a successful rating when the rater is someone other than the sharer.
5. Your fix and side-effect check
  - I added a post-commit notification step in `rate_song()` that creates a `song_rated` notification for the song's sharer when `song.shared_by != user_id`.
  - I kept the fix targeted to the rating path and reused the existing `create_notification()` helper instead of restructuring the module.
  - I verified side effects with a focused `tests/test_notifications.py` file that checks:
    - a friend rating a shared song creates exactly one notification for the sharer,
    - a user rating their own shared song does not notify themselves.
  - While attempting a broader regression check in `add_to_playlist()`, I uncovered a separate existing defect related to required `playlist_entries` fields. I did not fold that unrelated issue into this fix.

## Commit History Screenshot
![Commit history screenshot](images/commit-history-screenshot.png)

## Commit History Screenshot
![Commit history screenshot](images/commit-history-screenshot.png)