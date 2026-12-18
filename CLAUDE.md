# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

BPM（進捗監視盤）is a Docker-based dashboard that reads parent/child issues from the Backlog project management API and visualizes planned vs. actual progress in real time.

## Running the project

```bash
# First-time setup
cp .env.example .env
# Edit .env with real BACKLOG_SPACE, BACKLOG_API_KEY, BACKLOG_PROJECT_KEY

# Start
docker compose up -d

# Logs
docker compose logs -f backend
docker compose logs -f frontend

# Stop
docker compose down
```

The dashboard is served at `http://localhost:3031`.

### Applying changes

`frontend/html` and `frontend/nginx.conf` are bind-mounted into the frontend container, so a frontend-only change needs no rebuild:

```bash
docker compose restart frontend
```

Backend changes still require `docker compose up -d --build`. Avoid `--build` when nothing under `backend/` changed: on this host the build steps themselves are cached, but exporting the image into the containerd store takes 2–3 minutes (layer export plus the provenance attestation manifest that BuildKit generates by default). `BUILDX_NO_DEFAULT_ATTESTATIONS=1` cuts roughly 50 s off a rebuild.

There is no test suite and no linter configured.

## Environment variables

All variables are loaded from `.env` (never committed). The `.env.example` shows the required keys.

| Variable | Required | Default | Notes |
|---|---|---|---|
| `BACKLOG_SPACE` | Yes | — | e.g. `yourspace.backlog.com` |
| `BACKLOG_API_KEY` | Yes | — | From Backlog personal settings |
| `BACKLOG_PROJECT_KEY` | Yes | — | e.g. `ASPIT` |
| `CACHE_TTL` | No | `60` | Seconds between background snapshot refreshes of `/api/issues` |
| `PROGRESS_FIELD_NAME` | No | `進捗率` | Backlog custom field name for child issue progress |
| `STATUS_FIELD_NAME` | No | `ステータス` | Backlog custom field name for parent issue status |
| `KINTONE_FIELD_NAME` | No | `Kintone番号` | Backlog custom field (text) for the parent's Kintone record number |
| `RANK_FIELD_NAME` | No | `優先順位` | Backlog custom field (numeric) for the parent's rank, used by the gantt project-view sort |

## Architecture

### Request flow

```
Browser → nginx :3031 → /api/* → Flask :5000 → Backlog REST API
                       → /      → static index.html
```

### Backend (`backend/app.py`)

Single-file Flask app with three layers:

1. **Backlog API helpers** (`backlog_get`, `fetch_issues_all`): Raw HTTP calls. `fetch_issues_all` handles Backlog's 100-item pagination by looping with `offset`.

2. **Caching**: Two mechanisms.
   - **`@cached` decorator** (`_cache` dict): project ID, custom fields and field options are cached for 1 hour. Resets on container restart.
   - **Issues snapshot layer** (`refresh_snapshot`, `_snapshot_refresher`): the full Backlog fetch takes ~20s, so it is never done on the request path. A background daemon thread refreshes the snapshot every `CACHE_TTL` seconds; `/api/issues` always returns the in-memory snapshot instantly. The snapshot is also persisted to `issues_snapshot.json` on the `bpm-data` volume and reloaded at startup, so a restart serves the last snapshot immediately instead of blocking ~20s. The backend runs gunicorn with `--workers 1 --threads 4` so the snapshot and refresher live in a single process (multiple workers would split the cache and multiply the fetch).
   - **Local snapshot updates** (`_raw`, `apply_issue_update`, `reflect_issue_change`): mutations must not pay the ~20s fetch, so `_raw` keeps the *inputs* to `build_response` (parent/child raw JSON + custom field ids) in memory. A mutation replaces just the changed issue in `_raw` — using the issue JSON that Backlog's own PATCH response returns — and re-runs `build_response`, which recomputes parent totals and `health` through the same code path as a full fetch (no duplicated aggregation logic). Measured ~65 ms at real project scale (~3 200 issues), vs ~20 s before. `reflect_issue_change` is the shared post-processing for all three mutation endpoints; when `_raw` is empty (before the first fetch after a restart) it falls back to `refresh_snapshot_async()`, which does the full fetch on a background thread instead of blocking the response.
   - **Refresh-in-flight protection** (`_recent_patches`, `_merge_recent_patches`): a full fetch that started *before* a mutation would otherwise republish the pre-mutation value and make the just-entered hours appear to revert for up to `CACHE_TTL`. Mutations record their updated issue JSON in `_recent_patches` (keyed by issue key, TTL 5 min); `refresh_snapshot` re-applies any entry newer than the fetch's start time before publishing.
   - `_raw` is memory-only — only the built snapshot is persisted to disk.

3. **Data transformation** (`_fetch_raw`, `build_response`, `format_issue`, `calc_health`): `_fetch_raw` only fetches and groups (returning `(parents, children_map, field_ids)`); `build_response` is the pure build step, kept separate so local updates can re-run it without any HTTP.
   - **Parent sort fields**: each parent also carries `priority`/`priorityId` (Backlog built-in, 2=高 / 3=中 / 4=低), `rank` (the numeric `優先順位` custom field, `None` if blank), `kintoneNo` (raw `Kintone番号` text, e.g. `s-1479` / `help-15825`) and `created`. The backend does not sort — only `gantt.html`'s project view uses them. `rank_field_id` is the last element of `field_ids`, so the local-update path picks it up automatically.
   - **Parent progress** (`parent_progress_pct`): each parent carries `progress` = the children's progress weighted by `plannedH` (simple average only when every counted child has 0 planned hours). Each child's value comes from `child_progress_pct` — the progress custom field if set, else actual/planned hours, capped at 100 — the same rule `format_issue` uses for `remainingH`. It is computed over the same child subset as the parent's hour totals (開発 parents count only types `01`–`07`, 設計 parents only `32`). Both `gantt.html` (bar fill/label/tooltip) and `index.html` (the parent's 「実」 bar) read it, falling back to actual/planned hours for an old on-disk snapshot without the field. `index.html`'s 「実」 bar turns yellow when progress trails the date-based plan by more than 10 points. Parent `health` is unchanged (still hours-based).
   - **Parent filtering**: issues where `parentIssueId is None`, issue type name is `"00.案件"`, and status is not `"完了"`.
   - **Health logic**: `red` if past due or actual > planned × 1.2; `yellow` if due within 3 days or actual > planned; otherwise `green`. Calculated from the *children's* hours, not the parent's own hours.
   - **Progress extraction** (`extract_custom_value`): the custom field value may be a plain number, a string with a leading number, a `dict` with a `name` key, or a list — all cases are normalised to an integer percentage.
   - `format_issue` includes both `assignee` (name) and `assigneeId` (Backlog user id, `None` if unassigned) — the id is what the frontend's assignee `<select>` matches against, since names can collide.

- **`GET /api/project-users`** (`get_project_users`, cached 1h): `[{"id", "name"}, ...]` from `/projects/:key/users`, used to populate the assignee dropdown in the child detail modal.
- **`GET /api/statuses`** (`get_project_statuses`, cached 1h): `[{"id", "name"}, ...]` from `/projects/:key/statuses`, sorted by `displayOrder` (this project: 1=未対応 / 2=処理中 / 3=処理済み / 4=完了 — fetched rather than hard-coded because Backlog allows per-project custom statuses). Populates the 状態 dropdown in the child detail modal.
- **`PATCH /api/issue/<key>`** also accepts `statusId` (int; rejected with 400 unless it is in `get_project_statuses()`). No `resolutionId` is sent. Children are fetched regardless of status, so a child set to 完了 stays in the snapshot (only *parents* with 完了 are dropped).
- **`PATCH /api/issue/<key>`** also accepts `assigneeId` (int, or `""` to clear to unassigned). Confirmed by live testing against a real issue that Backlog accepts an empty string for `assigneeId` to unassign — this is undocumented in the official API reference. Only child issues get an assignee (or status) editor in the UI; parents don't.

#### SQLite (`worklog.db`, `get_db`)

- **`get_db()` is a `@contextmanager`**: commit on normal exit (a `return` inside the block commits), rollback on exception (`abort()` included; a failing `rollback()` is logged and never masks the original exception), always `close()`. Every connection uses `timeout=SQLITE_TIMEOUT` (15 s) and sets `PRAGMA synchronous=NORMAL` (per-connection, not persisted). `init_db()` sets `journal_mode=WAL` as its first statement (persisted in the file), so readers never block a writer's commit. Before this, `journal_mode=delete` plus an ~8 s unindexed `/api/worklog/search` (polled every 60 s by `worklog-matrix.html`) made commits fail with `database is locked` — see `docs/改修計画書_SQLiteロックエラー対策.md`.
- **Indexes**: `idx_worklog_parent (parent_key, added_at, id)` serves the search's correlated `parent_title` subquery (8 s → ~0.04 s); `idx_worklog_name_day (name, added_at)` serves the fixed-work / maintenance lookups.
- **Date filters are ranges, not `date(added_at) = ?`**: `_day_range(day)` → `added_at >= day AND added_at < next_day`, so the index is usable. This relies on `added_at` always being `YYYY-MM-DDTHH:MM:SS`. `GROUP BY` / `SELECT` still use `date(added_at)`.
- **Worklog add/delete ordering** (`api_worklog_add` / `api_worklog_delete`): `BEGIN IMMEDIATE` → INSERT / soft-delete → `backlog_add_actual_hours()` (Backlog GET + PATCH of `actualHours`) → `commit_after_backlog()` → `reflect_issue_change`. A lock failure therefore happens before Backlog is touched, and a Backlog failure rolls the SQLite change back. The write lock is held across the Backlog round-trip, which also serialises BPM's read-modify-write of `actualHours`. Residual mismatches are logged for reconciliation with key/hours: any PATCH failure that doesn't prove Backlog was untouched (read timeout, dropped connection, 5xx, unparsable response) → `Backlog 反映状態不明`; a SQLite commit failure after a successful PATCH → `Backlog 反映済み・BPM 未保存`. Failures that prove nothing changed (GET failure, `ConnectTimeout`, 4xx, deadline reached before the call) → `Backlog 未反映`.
- **Timeout budget**: nginx `proxy_read_timeout` is 30 s; beyond it the browser sees 504 while the backend still commits, and a retry double-counts. A scalar `requests` timeout bounds connect and each read gap separately, not the whole call, so add/delete instead compute a deadline: lock wait ≤ `SQLITE_TIMEOUT` (15 s), then Backlog GET + PATCH share `_worklog_backlog_deadline(started)` = min(request start + `WORKLOG_DEADLINE` 25 s, lock acquired + `WORKLOG_BACKLOG_BUDGET` 10 s); `_deadline_timeout()` turns the remaining time into a `(connect, read)` tuple per call, and raises `DeadlineExceeded` (→ 503, nothing changed) if under 1 s is left. Keeping the lock hold (≤ 10 s) below every other writer's lock wait (15 s) means one slow Backlog call doesn't make the fixed-work / maintenance / calendar writes fail with `database is locked`. `backlog_get`/`backlog_patch` take a `timeout` argument (default `BACKLOG_TIMEOUT` = 15 s for everything else).
- **API key redaction**: the Backlog key travels in the `apiKey=` query string, so it appears in `requests` exception messages. `_RedactingFormatter` on the root handlers masks it in every log line (tracebacks included), and every `abort(500, description=...)` goes through `_redact(e)`. Use `_redact` for any new error description built from an exception.

### Frontend (`frontend/html/index.html`)

Single HTML file, no build step, no framework. All JS is inline.

- **Polling**: `fetchData()` is called on load and every `POLL_MS` (60 000 ms). Forced refresh (`?t=<timestamp>`) bypasses the browser cache; the backend always returns its warm snapshot.
- **Filter state**: one global `filter` object `{ health, status, assignee, customStatus, childSort, hideDone }`. Every filter change calls `renderTable()` which re-renders from the in-memory `allData` array without re-fetching.
- **Custom status filter**: matches the numeric prefix of `customStatus` — 0–19 → `見積`, 20–29 → `設計`, 30–39 → `正式`, 40–49 → `開発`, 59–60 → `テスト`, 69 → `本番`.
- **Backlog built-in status IDs**: `1`=未対応, `2`=処理中, `3`=処理済み, `4`=完了 — `3` and `4` are both "done" states (`DONE_STATUS_IDS`/`isDoneStatus`); only `4` is Backlog's actual "完了".
- **`isParentDone`**: true if the parent's own status is done, or (failing that) every child's status is done. `filter.hideDone` (chip "✅ 処理済み・完了を隠す", shared with `gantt.html`) hides parents matching `isParentDone` and filters out individual done children from expanded rows — mutually exclusive with `filter.status === 'done'` (picking one clears the other, since together they'd always yield zero rows).
- **Progress bars**: parents show two bars (plan % based on date range, actual % = the parent's `progress`, i.e. children's progress weighted by planned hours); children show one bar (custom progress field if present, else hours ratio).
- **Child detail modal**: the modal itself (HTML injection, open/close/save, embedded `'dw'` worklog panel) now lives in `frontend/html/child-modal.js` / `child-modal.css`, shared with `gantt.html` — see that section below. `index.html` only keeps `findChild(childId)` (looks up `{ child, parent }` in `allData`), passed via `ChildModal.init({ findChild, onDataChanged })` at startup. A child's title opens the modal normally; the table's actual-hours cell opens the same modal with `openChildModal(id, { focusWorklog: true })`, which scrolls to and focuses the worklog hours input. (There used to be a separate standalone `'w'` worklog modal for that cell; it was removed so there is only one worklog entry UI.)
- **Worklog UI prefix**: the worklog panel's element ids and functions still take a `prefix` argument, but `'dw'` (the panel embedded in the child detail modal) is the only one left; `worklogTargetId('dw')` returns `modalChildId`.
- **Worklog date**: entry is by date only (`<input type="date">`, default today) and history/delete-confirm show `YYYY/MM/DD` only (`fmtDate` takes the leading `YYYY-MM-DD` of `added_at` as-is, no `Date` parsing). `POST /api/worklog/<key>` fills a date-only `addedAt` with the current JST time, like the fixed-work endpoint, so `added_at` stays in the same `YYYY-MM-DDTHH:MM:SS` form. Times already stored on older rows are left untouched, just not displayed.

### Shared child detail modal (`frontend/html/child-modal.js` / `child-modal.css`)

Used by both `index.html` and `gantt.html` so the same editable modal (assignee/status/progress/dates/check-status + the `'dw'` worklog panel) doesn't have to be duplicated. Not loaded by `worklog.html`.

- **Contract**: each page calls `ChildModal.init({ findChild, onDataChanged })` once at startup. `findChild(id)` must return `{ child, parent }` (or `null`) by looking up the page's own data — `index.html`'s `allData`, or `gantt.html`'s `findItem()` result adapted to this shape. `onDataChanged()` is awaited after a successful save/worklog change so the caller can refresh its own view (`fetchData(true)` on both pages).
- **DOM injection**: `init()` injects the modal's HTML into `document.body` (`document.getElementById('childModal')` guard prevents double-injection) rather than each page hard-coding it — this is why the HTML block was removed from `index.html`.
- **Global aliases**: `openChildModal`, `closeChildModal`, `saveChildEdits`, `mountWorklogPanel`, `loadWorklogHistory`, `addWorklog`, `deleteWorklog`, `setWorklogMsg`, `worklogTargetId` are attached to `window` so the injected modal's inline `onclick` attributes (and the dynamically generated worklog history rows' delete buttons) keep working without needing to reference a namespaced object. `ChildModal.open(id)` is the same function as `window.openChildModal`.
- After adding/deleting a worklog entry from the `'dw'` panel, `refreshChildModalHours()` patches only the 予定/実績/差分/残工数 spans in the open detail modal (by id: `mPlannedH`/`mActualH`/`mDiffH`/`mRemainingH`) rather than re-rendering the whole modal — a full re-render would wipe out an in-progress progress/date edit the user hasn't saved yet.

### Gantt (`frontend/html/gantt.html`)

Gantt view of the same `/api/issues` payload — no backend involvement, no extra endpoint. Reached from the 「📅 ガント」 header button on `index.html`. Editing (assignee/progress/dates/actual hours) is available via the shared child detail modal (click a child's title); child bars can also be dragged to change dates (below).

- **Drag to change child dates** (`onGanttPointerDown` / `updateDrag` / `saveChildDates`, both views): child bars only (`barCell` adds `.draggable` + `data-id`; parent bars, rolled bars and aggregate bands never). Middle = move both dates (calendar-day delta), left/right `.gbar-handle` = start/due only (clamped so start ≤ due; bars narrower than `DRAG_HANDLE_MIN_W` get no handles, move only). A child with no resolvable period (no dates, or only one) renders `.gtrack.empty-child`, where dragging draws a new range and sets both dates — only reachable with 日付なしを隠す off. Dates snap to whole days in every granularity via `axis.dateAt(x)` (inverse of `xOf`); no weekend/holiday snapping. Moves < `DRAG_THRESHOLD_PX` (4) stay a click, so the bar's `onclick` still opens Backlog; after a real drag `swallowClick` eats that click. Pointer listeners are delegated once on `#ganttRows`, capture is set on the grabbed element itself (capturing on the container would retarget the click and break open-in-Backlog). While `drag` is set, `renderGantt()` only sets `pendingRender` (the 60 s poll would otherwise destroy the grabbed bar); the bar's style and the `#gdragLabel` are updated directly. Esc / pointercancel → `cancelDrag()`, nothing saved. Near the timeline's left/right edge `autoScrollTick` scrolls horizontally. On drop it saves immediately via the existing `PATCH /api/issue/<key>` with only the changed field(s) (no backend change); `pendingDates` holds the optimistic value and `applyPendingDates()` re-applies it after any fetch until the PATCH settles, failure rolls back and shows an error toast, success shows a `#gtoast` with 「元に戻す」 (undo of the last change only, re-PATCHes the previous values — `""` clears dates set from an empty track). No confirmation and no auth, same as the modal.

- **View mode** (`viewMode`, `'project'` | `'assignee'`, key `bpm2-gantt-mode`, chips `📋 案件別` / `👤 担当者別`): `renderGantt()` dispatches to the original parent-hierarchy renderer or to `renderAssigneeGantt()`. Switching modes does not touch the shared `filter` object.
- **Project-view parent order** (`compareParentsByPriority`, applied at the end of `visibleRows()`; no toggle): 優先度 高→中→低 → `rank` ascending (blank last *within* the same priority, so 中(1) sits below 高(blank)) → Kintone番号 via `kintoneSortKey` (numeric part of `s-` numbers first — NFKC-normalised, and bare `1479` / `s1479` count as `s-` too — other prefixes like `help-` next, blank last — numeric, since string compare breaks across digit counts) → `created` oldest first → issue-key number. Missing fields (an old on-disk snapshot right after a backend restart) sort last instead of throwing. Only the project view is affected: the assignee view keeps its earliest-start order and `index.html` keeps the API order. `priorityBadgeHtml` shows a badge (`高`/`低`, plus the rank number, e.g. `高1`) next to the health icon; 中 without a rank — most parents — gets none. The bar tooltip adds 優先度 and Kintone番号 rows for parents.
- **Left-pane badges** (`kintoneLinkHtml` / `customStatusBadgeHtml` / `parentProgressHtml` / `childProgressHtml`): parent rows show, after the title, the Kintone 「k」 link (same look as `index.html`'s `kintoneIcon`, hidden when `kintoneUrl` is empty), a 案件ステータス badge and `実NN%` — the same value and yellow rule (trails the parent's *own* start/due plan by > 10 pt) as `index.html`'s 「実」 bar. The badge maps `customStatus`'s numeric prefix to the six chip labels via `CUSTOM_STATUS_GROUPS` / `customStatusGroup()` (also used by `matchCustomStatus`, so filter and badge share one range table); a value outside the six ranges is shown as-is, and the raw value is the badge's tooltip. Child rows show the Backlog progress field *only* (`—` when blank) — deliberately unlike the bar's `%` label, which falls back to actual/planned hours. In the assignee view, parent-project rows get the k link and status badge but **not** `実NN%` (it's the whole project's progress, not that assignee's share); child rows get the progress label.
- **Assignee view** (`visibleAssigneeGroups()`): flattens every parent's children, filters them (health/status/hideDone/hideUndated on the child itself; the custom-status chip is inherited from the child's *parent*, since children don't carry that field), then groups by `assigneeId` (`null`/missing → `'unassigned'`) and, within each assignee, by parent issue — the view is three levels: **assignee → parent project → child**. Each group carries both `projects` (`[{ key, parent, children }]`, what the renderer walks) and `children` (the flat concatenation, used for the axis, counts and hour totals). Groups are sorted by name (五十音順), unassigned always last; projects within an assignee by their earliest resolvable child start; children within a project by start date (`compareBySchedule`). Rows whose period cannot be resolved sort to the bottom of their level by issue key. An assignee (or project) with zero matching children never produces an empty row. Each grouped child object is a shallow copy of the original with a `.parent` reference attached (tooltip + modal lookup), so it never mutates `allData`. Open/closed state lives in `collapsedGroups` — a single `Set` holding both assignee keys `'a:' + assigneeId` and project keys `'a:<assigneeId>:p:<parentId>'` (the assignee id is part of the project key because the same parent hangs under several assignees, and each must open independently). It is separate from `expanded` (the project-mode parent `Set`) because assignee rows default to *open* while project-mode parents default to *closed*; `setAllExpanded(false)` collapses both levels, leaving only assignee rows.
- **Aggregate band** (`mergeSegments` / `splitByConcurrency` / `bandCell`, assignee view only): assignee and parent-project rows carry a one-lane band summarising their children's periods, so that collapsing everything shows each person's free time as the gaps between bands. `mergeSegments` unions the child ranges, joining two tasks when the next starts by `nextBusinessDay(previous due)` — a Friday→Monday hand-off is *not* a gap, but holidays are (Backlog exposes no holiday calendar). `splitByConcurrency` then sweeps the segment boundaries into sub-blocks carrying `n` (how many children run at once) and the worst health among them; the renderer encodes `n` as both height and opacity (`.gband.lv1/lv2/lv3`, capped at 3) plus a number label when the block is ≥14 px wide. Height, not just shade, because parallel work is the norm here — with shade alone the whole band reads as one flat mass. Bands are not clickable (a block spans several issues); hovering calls `showBandTip`, which reads `bandCache` (row key → `{ label, segs }`, rebuilt on each assignee-view render).
- **Assignee multi-select filter** (`selectedAssignees`, key `bpm2-gantt-assignees`, assignee-view only): array of `assigneeId` numbers plus the literal string `'unassigned'`; empty array means "everyone". Candidates come from the union of `/api/project-users` (fetched once via `loadProjectUsersForFilter()`) and whatever `assigneeId`s actually appear in `allData`, so a user who left the project but still owns issues isn't dropped from the list. This is intentionally independent of the single-select `filter.assignee` dropdown used by project mode and `index.html` — it does not touch `bpm2-filter`, so switching modes or navigating to `index.html` never clobbers the other page's single-select choice.
- **Layout**: one horizontally scrolling container. Each row is a flex pair of a `position: sticky; left: 0` left pane and a track. The time-axis header is `position: sticky; top: 0`. Grid columns, weekend shading and the today line live in a single absolutely positioned `.gantt-bg` layer behind all rows, not per row.
- **Left pane width** (`leftW`, default 560 px, key `bpm2-gantt-leftw`): the width lives in **one place only — the `--left-w` CSS variable** on `.gantt-canvas`; `.gcell-left`, `.gantt-bg` and the sticky year-month label (`calc(var(--left-w) + 7px)`) all read it, so dragging updates a single property and never re-renders rows. A `.left-resizer` handle in the sticky header cell drags it (pointer capture, clamped 260–800 px, double-click resets). `effectiveLeftW()` additionally caps the width at `innerWidth - 320` at paint time so a narrow screen keeps a usable time axis without overwriting the saved value. Column widths (`SCALES.colW` = 28/44/56 px) were trimmed to match, so the visible date span is roughly what it was at 340 px.
- **Time axis** (`buildAxis`): granularity 日 / 週 / 月 switches column width and unit; the range spans all displayed items (padded, snapped to unit boundaries) and always includes today. Accepts a plain array of `{ range, children }` — the assignee view maps its groups to `{ range: null, children: group.children }` since groups have no period of their own. `xOf(date)` maps a date to px — month granularity pro-rates within the month, so column width alone is not enough.
- **Bar period** (`resolveRange`): a child needs both `start` and `due`. A parent falls back to min(child starts) → max(child dues) when its own dates are incomplete, rendered as a thinner "rolled" summary bar. This matters — in the live project only ~5 of 108 parents carry their own dates. (The assignee view never rolls up a period this way: its assignee and project rows use the aggregate band instead, which leaves the gaps visible rather than spanning them.)
- **`hideUndated`** (default on, `bpm2-gantt-hide-undated`): hides rows whose period cannot be resolved. Without it the chart is mostly empty rows. `countUndated()` (used for the chip's `(N)` suffix) counts children only in assignee mode, vs. parents+children in project mode.
- **Bar colour** is health; parents use the backend's `health`, children are judged client-side by `childHealth` (same thresholds as the backend's `calc_health`; `isDoneStatus` children are always green regardless of date). Fill = progress (`item.progress` for both levels — a parent's is the backend's planned-hours-weighted average of its children; a child's falls back to actual/planned hours when the field is blank), thin vertical line = date-based expected progress.
- **Shared state**: the `filter` object and `bpm2-filter` localStorage key are shared with `index.html`, including the `childSort` key this page does not use — it is kept in the object so a round-trip through this page does not drop index.html's setting. Granularity, the undated toggle, the view mode, the assignee multi-select and the left-pane width each use their own separate localStorage keys.

### Monthly Workload (`frontend/html/workload.html`)

Matrix view of monthly allocated workload (man-months or hours) per assignee, calculated from the `/api/issues` snapshot — no backend changes. Reached from the 「📊 月別工数」 header button on any page.

- **Calculation logic** (`countBusinessDays` / `distributeChildHours`):
  - Child issue's `plannedH` is prorated across months using **business days** (Monday–Friday, excluding weekends) within the child's `start` to `due` period.
  - Undated issues (no start & due) or dates falling outside the displayed range are collected in the "日付未設定" (Undated) column.
  - Issues with only `due` or only `start` allocate all hours to that single month.
- **Conversion & units**:
  - Displays in **人月 (man-months)** (2 decimal places) or **時間 (hours)** (1 decimal place).
  - Base hours per man-month selectable: `144h`, `152h`, `160h` (default), `168h`, `176h`, `184h`.
- **Heatmap coloring**:
  - `> 1.0 man-month`: Red (overallocated)
  - `0.8 - 1.0 man-month`: Green (optimal load)
  - `0.1 - 0.7 man-month`: Yellow (capacity available)
  - `0.0 man-month`: Gray (free / no task)
- **Drill-down & editing**:
  - Clicking any cell opens a breakdown popover listing the parent/child issues allocated to that month with their prorated hours.
  - Clicking a child issue title opens the shared `ChildModal` (`child-modal.js`) to edit assignee, dates, progress, or log actual hours. Upon save, the matrix updates immediately.
- **Multi-select assignee filter**:
  - Checkbox dropdown (same as Gantt assignee mode), persisted in localStorage key `bpm2-workload-assignees`.
  - Toggle "👤 0件担当者も表示" allows viewing users with zero allocated tasks in the current range.
- **CSV export**:
  - Exports the current matrix with UTF-8 BOM for Excel compatibility.
- **Work calendar (就業カレンダー)** (`loadCalendar` / `importCalendarCsv` / `baseHoursFor` / `toMM`):
  - Source: TeamSpirit's 勤務表 (company calendar of the 「事務所内勤務者R3～」 work type), exported by hand to `data/calendar/work_calendar_<FY>.csv` (daily: `date, weekday, day_type, is_workday, fixed_hours, name`) plus a `_monthly.csv` reference summary. Only the daily file is importable.
  - 「📅 就業カレンダー取込」 uploads it to `POST /api/calendar/import` (multipart `file` or raw body; UTF-8 BOM or cp932). Required columns `date, is_workday, fixed_hours`; `day_type`/`name` optional, other columns ignored. Rows are upserted by date into the SQLite `work_calendar` table, so dates not in the file are kept — fiscal years can be imported one file at a time. `GET /api/calendar` returns `{ days: {date: {isWorkday, fixedHours, dayType, name}}, months: [{ym, days, workDays, fixedHours}] }`.
  - **Distribution weight**: once imported, a day's weight is its `fixed_hours` (holidays/company holidays 0, the half-day 社員総会 Saturday 4h); days not in the calendar fall back to Mon–Fri 8h. A period whose weight is 0 throughout (e.g. entirely inside 年末年始) is spread by calendar days instead.
  - **1人月基準 = 「就業カレンダー」** (`useCalendarBase`, stored as `'calendar'` in `bpm2-workload-basehours`): each month's man-months divide by that month's calendar total (`baseHoursFor(ym)`), shown as 「所定 Nh」 under the month header. Months without calendar data and the 日付未設定 column use 160h. Because the divisor differs per month, row/column totals in man-months are sums of per-month man-months (`totalMM`), not total hours ÷ a single base.

### Daily Worklog Matrix (`frontend/html/worklog-matrix.html`)

One-month table of actual hours per day, in the layout of the team's Excel 実施工数管理.xlsm. Reached from the 「🗓 日別実績」 header button. No backend changes: it reads the existing `GET /api/worklog/search` with no filters (already grouped by parent × name × day) and filters by month client-side.

- **Data scope**: only hours entered through BPM's worklog (SQLite `worklog` table, which records a date). Hours written directly to Backlog's `actualHours` have no date and never appear here. Rows are keyed by the free-text worklog `name`, not by `assigneeId`.
- **Row order** (`mode`, key `bpm2-daily-mode`): `'project'` (案件 → 担当者, default) or `'assignee'` (担当者 → 案件). `buildView()` builds two levels, outer → inner. The top 集計 block totals the *inner* axis over the whole month, so it is never a copy of the group rows. Projects sort by issue number, names by `localeCompare(…, 'ja')` — for kanji names that is character order, not true 五十音順, since worklog names carry no reading.
- **Fixed categories** (`FIXED_CATEGORIES`, an alias of `FixedModal.CATEGORIES` defined in `fixed-modal.js`): 保守作業 / 管理業務 / 開発環境構築／カリキュラム受講 / 業務改善／品質改善作業 / HATPJ業務 / ASPIT外作業 — work types that have no Backlog issue. Each has a pseudo parent key (`FIX-MAINT`, `FIX-MGMT`, `FIX-EDU`, `FIX-IMPROVE`, `FIX-HATPJ`, `FIX-OTHER`), and a worklog row with that `parent_key` is counted under it. The title always comes from the definition, not from `parent_title`, and there is no Backlog link. In 案件 → 担当者 mode they are always shown right under 集計 (even at 0 h), separated from the Backlog projects by a double rule. In 担当者 → 案件 mode they appear only where there are hours, but still sort ahead of Backlog projects (`compareProjects`). **Entry**: the 「✏️ 固定作業の工数登録」 modal (`openFixedModal` / `saveFixedHours`) registers the five categories other than 保守作業 via `PUT /api/fixed-worklog` (SQLite only, never touches Backlog). 保守作業 (`FIX-MAINT`) is rejected by that endpoint on purpose (it's absent from backend `FIXED_CATEGORIES` and frontend `INPUT_KEYS`) — it is instead imported from a Google Sheet via the 「🔄 保守工数を取得」 button (`worklog-matrix.html` only), described below.
- **保守作業 import from Google Sheet** (`POST /api/fixed-worklog/maintenance-import`, button-triggered only — never polled or scheduled, since the source sheet only ever holds the *current* month and the team decides when to pull a snapshot before month-end): fetches the 「担当者別保守工数」 tab of a public (link-viewable, no auth) Google Sheet as CSV via `{MAINTENANCE_SHEET_ID, MAINTENANCE_SHEET_GID}` env vars (`_fetch_maintenance_csv`) — no Google API credentials needed, just `requests.get` on the sheet's `/export?format=csv&gid=` URL. `_parse_maintenance_csv` reads the sheet's fixed layout (row 0 = year-month + day-of-month headers from column D onward, row 1 = weekday labels, row 2 = an all-people total row skipped because its name column is blank, row 3+ = one row per person: id, free-text name, monthly total, then one hours cell per day) into `(name, date, hours)` entries. Import replaces the existing `FIX-MAINT` rows for every person/day the sheet currently shows and then inserts — but unlike `api_fixed_worklog_put` it **hard-deletes** (the sheet is the source of truth; soft deletes piled up ~29 000 dead rows per year and slowed the search). When the sheet's day columns are contiguous this is a single `DELETE … name IN (…) AND added_at` range; otherwise one range per day — so re-clicking the button mid-month is idempotent and safely overwrites corrections. Names are taken verbatim from the sheet (e.g. `田中(弘)`, or vendor rows like `BP中間`) with no mapping to Backlog assignees or to names used elsewhere in BPM's free-text worklog entry — if the sheet's spelling differs from what someone types elsewhere, they'll appear as two separate rows in the matrix (an accepted tradeoff, consistent with worklog `name` already being unreconciled free text everywhere else in this feature).
- **Fixed-work modal** (`frontend/html/fixed-modal.js` / `fixed-modal.css`, shared by `index.html`, `gantt.html` and `worklog-matrix.html`, each with its own 「✏️ 固定作業の工数登録」 button): `FixedModal.init({ onSaved? })` injects the modal into `document.body` (guarded like `ChildModal`) and exposes `openFixedModal`/`closeFixedModal`/`loadFixedHours`/`saveFixedHours`/`updateFixedTotal` on `window` for the inline handlers. `onSaved(date)` is awaited after a successful save — only `worklog-matrix.html` passes it (jumps to that month and re-fetches); fixed hours don't affect `/api/issues`, so the other pages need no refresh. 担当者 is free text, remembered per browser (`bpm2-fixed-name`), with a datalist from `GET /api/worklog/names` (loaded on each open). 日付 defaults to today; `openFixedModal('YYYY-MM-DD')` opens it on that date instead — `worklog-matrix.html`'s day-number / weekday header cells call it with the clicked day. Hours are 0–24 in 0.25 steps (checked on both sides). Changing name or date calls `GET /api/worklog/search?name=&date=` (a load sequence counter drops stale responses): the five input categories pre-fill the inputs, while 保守作業 (`FIX-MAINT`) and Backlog projects (non-`FIX-*` keys, with a per-project breakdown) are shown read-only below the 固定作業 小計, and 合計 is inputs + those read-only hours — so the user sees that day's whole total before registering. `GET /api/fixed-worklog` still exists but the modal no longer uses it. Registering *replaces* each sent category for that name+date: the old rows are soft-deleted (`deleted_at`), and a new row is inserted only if the value is > 0, so re-registering never double-counts and 0 clears it. Rows are stored with `parent_key = child_key = FIX-*` and `added_at` = the chosen date plus the current time. `/api/worklog/search` returns `parentUrl: ""` for `FIX-*` keys, and `worklog.html` shows a 固定 label instead of a link.
- **Holidays** (`holidaysOf(year)`): Japanese public holidays computed client-side (fixed dates, Happy Monday rules, equinox formulas, 振替休日, 国民の休日). Checked against the Excel's holiday flags for 2026-09.
- **Name multi-select** (`selectedNames`, key `bpm2-daily-names`): candidates are every name in the full worklog history, so they don't change when switching months. Selecting everyone is stored as `[]` (no filter).
- Open/closed state (`collapsed`) is not persisted and is cleared on a mode switch, since group keys mean different things in each mode. CSV export always writes every row, whatever is collapsed.

### nginx (`frontend/nginx.conf`)

Reverse-proxies `/api/` to `http://backend:5000`. Everything else is served from the static root with an SPA fallback, with `Cache-Control: no-cache` so browsers revalidate (ETag → 304) instead of heuristically caching shared scripts like `child-modal.js` across deploys. `/health` returns a plain 200 for infra checks.
