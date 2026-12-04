---
plan_id: 001-persistent-tasks-in-postgres-viewed-and
spec: 001-persistent-tasks-in-postgres-viewed-and
feature: Persistent tasks in Postgres, viewed and created in the web UI
gitops_app: ika100-demo/taskboard35-gitops
status: draft
repos:
  - id: taskboard35-gitops
    shape: gitops-app
    summary: Postgres for the Task API, 2 API instances in dev, web UI wired to the API
    acs: [AC-001.1, AC-001.2, AC-001.4, AC-001.5]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard35-api}
      - {replicas: 2, component: taskboard35-api, instance: dev}
      - {env: {API_URL: 'http://taskboard35-api'}, component: taskboard35-web}
    depends_on: []
    done: false
  - id: taskboard35-api
    shape: service-python
    summary: Keep tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3]
    criteria:
      - "Given tasks were created with `POST /tasks`, when the service process is stopped and started again against the same database (`DATABASE_URL`), then `GET /tasks` returns `200` with the same tasks with the same `id`, `title` and `due_date`, oldest first, and the next `POST /tasks` returns an `id` greater than every earlier one (system AC-001.1) (replaces AC-001.6)"
      - "Given an empty database, when two instances of the service start at the same time against it, then both report ready on `GET /ready` and `GET /tasks` on each returns `200` with `[]` (system AC-001.1)"
      - "Given two instances of the service connected to the same database, when a task is created with `POST /tasks` on one, then every following `GET /tasks` on either instance contains it with the same `id`, `title` and `due_date` (system AC-001.2)"
      - "Given two instances connected to the same database and 999 stored tasks, when several valid `POST /tasks` are sent to both instances at once, then exactly one answers `201`, the others answer `409` with `{\"detail\": \"Task limit of 1000 reached\"}`, and `GET /tasks` returns 1000 tasks (system AC-001.2)"
      - "Given the database is unreachable, when a client sends `GET /tasks` or `POST /tasks`, then the response arrives within 5 seconds with status `503` and body `{\"detail\": \"Task store unavailable\"}`, no task is stored, `GET /ready` answers `503` within 1 second, and `GET /health` still answers `200` (system AC-001.3)"
      - "Given the database was unreachable and is reachable again, when a client sends `GET /tasks` and a valid `POST /tasks`, then within 10 seconds they answer `200` and `201` and `GET /ready` answers `200`, without a restart of the service process (system AC-001.3)"
      - "Given the deployed dev instance with 2 replicas, when the smoke test creates a task titled `smoke-<uuid>` and then sends `GET /tasks` 10 times, then every response contains that task (system AC-001.2)"
    arguments: |
      Supersedes the in-memory store of spec 001-create-and-list-tasks-in-memory: its AC-001.6 is replaced (see the
      criterion marked `replaces`), and its non-goal "Persistent storage (a database)" no longer holds; remove it in
      that spec. All other criteria of that spec (422 rules, 409 limit, response shapes) stay active and unchanged.
      Connection settings come from the environment the platform sets for `uses: [postgres]` (`DATABASE_URL`, plus the
      PG* variables); read nothing else. No data migration from memory (system A2).
    depends_on: []
    done: false
  - id: taskboard35-web
    shape: web-nextjs
    summary: Task board on the start page (list and create form)
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given the Task API at `API_URL` answers `GET /tasks` with tasks, when a person opens the start page `/` without signing in, then it lists every task in the order the API returns (oldest first), each with its title and its due date as `YYYY-MM-DD` or the text \"No due date\"; given the API answers `[]`, the page shows \"No tasks yet\" (system AC-001.4)"
      - "Given the start page, when a person enters the title \"Buy milk\" and the due date 2026-12-24 (or leaves the due date empty) and submits, then the web server sends `POST /tasks` to `API_URL` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` (or `\"due_date\": null`), and on `201` the task appears at the end of the list and the form is emptied (system AC-001.5)"
      - "Given the start page in a browser, when it loads the list and submits the form, then the browser sends requests only to the web UI's own origin and none to the Task API's address (system AC-001.4, AC-001.5)"
      - "Given the create form, when a person submits a title that is missing, empty, only whitespace or longer than 200 characters, or a due date that is not a valid calendar date `YYYY-MM-DD`, then a message next to that field explains the problem, the entered values stay in the form, and no `POST /tasks` is sent (system AC-001.6)"
      - "Given the Task API answers `POST /tasks` with `422` and a `detail` list, when the form is submitted, then each item's `msg` is shown next to the field named by the last element of its `loc` (`title` or `due_date`) and the entered values stay in the form (system AC-001.6)"
      - "Given the Task API is unreachable, answers after more than 5 seconds, or answers `GET /tasks` with any status other than `200`, when a person opens the start page, then the page shows \"Tasks could not be loaded. Please try again later.\" and no error trace (system AC-001.7)"
      - "Given the form was submitted, when the Task API answers `409` the page shows \"The task limit of 1000 is reached.\", when it answers `503` it shows \"The task store is unavailable. Please try again later.\", and when it is unreachable, answers after more than 5 seconds or answers a status the contract does not list it shows \"The task could not be created. Please try again later.\"; in each case the entered values stay in the form and no error trace is shown (system AC-001.7)"
      - "Given the deployed dev instance, when the smoke test opens the start page, then it shows either a task list or \"No tasks yet\"; and when the writing smoke test creates a task titled `smoke-<uuid>` through the form, then it appears in the list (system AC-001.4, AC-001.5)"
    arguments: |
      Fresh template: replace the template's start page content with the board. Read the API's base URL from the
      server-side variable `API_URL` (default `http://localhost:8080` for local runs; document it in docs/env-vars.md);
      never a `NEXT_PUBLIC_*` variable. Load and create on the server (Server Component plus a Server Action or an
      own route handler), so the browser never needs the API (system A8). `/api/ready` does not depend on the API, so
      the page can show its error message when the API is down.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard35-api
    overlay: dev
    apply_after: taskboard35-api
    note: the Postgres version of the API runs only once the gitops entry (postgres, uses, 2 replicas) is applied, which happens before merge
  - service: taskboard35-web
    overlay: dev
    apply_after: merge_of_all
    note: the board needs the Postgres-backed API pinned first, otherwise it lists the in-memory tasks of each replica
---

## taskboard35-gitops — Postgres for the Task API, 2 API instances in dev, web UI wired to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.5 · **Depends on:** []

The system declares no database yet. The entry adds the `postgres` resource (in-cluster CloudNativePG, system A3),
gives `taskboard35-api` `uses: [postgres]` (so it gets `DATABASE_URL` and the PG* variables from the Secret
`taskboard35-postgres-app`), sets 2 replicas for the API in dev, the one environment the components run in, so that
AC-001.2 is checked against the deployed system, and sets `API_URL` for `taskboard35-web` to the API's in-namespace
Service (`http://taskboard35-api`, port 80 to 8080), so the browser only needs the web UI (system A8, AC-001.4,
AC-001.5). Both components are already exposed in dev; no exposure change. It is applied before the component PRs
merge, so the new API image finds its database on first start.

## taskboard35-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

The API replaces its in-memory `TaskStore` with a Postgres-backed store; endpoints, validation and status codes of
its spec 001 stay as they are (system A1), only the storage changes, plus the new `503` and a readiness check that
looks at the database. It owns persistence across restarts (AC-001.1), one shared board for all instances including
the 1000 limit across instances (AC-001.2), and the behaviour when the database is down and back (AC-001.3).
Decisions the repo's design takes over:

- The service creates its table on startup if it is missing, safely when two instances start at once (one
  transaction under a Postgres advisory lock); `id` comes from a database identity column, so ids keep increasing
  across restarts and instances; the list is ordered by `id`.
- The 1000 limit is checked and the row inserted in one transaction under a lock, so concurrent creates on two
  instances cannot pass 1000.
- Connections come from a pool that drops broken connections and reconnects on the next request, so a database that
  comes back needs no restart.
- This supersedes AC-001.6 and the "Persistent storage" non-goal of `docs/specs/001-create-and-list-tasks-in-memory`.

Note on AC-001.3 in the deployed system: when the database is down, every API pod is not ready and leaves the
Service, so a caller through the Service or the gateway may see a refused connection or the gateway's own `503`
instead of the API's body. The API's `503` body is checked against the service itself (in-process tests and a
not-ready pod); the web UI treats both cases alike (see Errors).

## taskboard35-web — Task board on the start page (list and create form)

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The fresh template gets the board on its start page: the list (AC-001.4), the create form (AC-001.5), the field
checks before sending plus the API's `422` field errors shown at the field (AC-001.6, system A6) and the readable
messages when the API fails (AC-001.7). It talks to the API only from its server, over `API_URL` (system A8). It
needs no `depends_on`: the contract below is complete, and the web tests stub the API.

## Contract

The Task API (`taskboard35-api`) is the provider; the web UI (`taskboard35-web`) calls it from its server over
`API_URL` (in the cluster `http://taskboard35-api`). No authentication on any endpoint (non-goal). JSON bodies,
`Content-Type: application/json`.

### `GET /tasks`

- `200` JSON array of `{"id": int, "title": str, "due_date": str | null}`: every task, ordered by `id` ascending
  (oldest first), no pagination. `due_date` is `YYYY-MM-DD` or `null`.
- `503` `{"detail": "Task store unavailable"}` when the database cannot be reached.

### `POST /tasks`

Request: `{"title": str, "due_date": str | null}`; `due_date` may be absent; other fields are ignored.

- `201` the created task `{"id": int, "title": str, "due_date": str | null}`; `title` and `due_date` exactly as sent.
- `422` validation error, FastAPI format (see Errors); `loc` is `["body", "title"]` or `["body", "due_date"]`.
- `409` `{"detail": "Task limit of 1000 reached"}` when 1000 tasks exist; nothing is stored.
- `503` `{"detail": "Task store unavailable"}` when the database cannot be reached; nothing is stored.

### `GET /ready`, `GET /health` (platform probes, not called by the web UI)

- `/ready`: `200` `{"status": "ready"}` when a database check succeeds, `503` `{"status": "not ready"}` otherwise.
- `/health`: `200` `{"status": "ok"}` while the process runs, independent of the database.

### Rules

```yaml
rules:
  - id: missing
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard35-api
    consumers: [taskboard35-web]
  - id: string_too_short
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard35-api
    consumers: [taskboard35-web]
  - id: string_too_long
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard35-api
    consumers: [taskboard35-web]
```

The rule ids are the FastAPI/pydantic error `type` values the API already answers for these violations, so the
provider's existing `422` body satisfies the contract without a change.

Prose rules no tool checks (both sides implement them):

- `title` must contain at least one non-whitespace character; the API answers `422` with `loc` `["body", "title"]`
  (`type` `value_error`). The web UI checks it before sending.
- `due_date` is absent, `null`, or a string `YYYY-MM-DD` that is a real calendar date (past dates allowed); anything
  else answers `422` with `loc` `["body", "due_date"]`. The web UI sends an empty date field as `null` and checks the
  date before sending.
- `title` is sent exactly as entered, without trimming.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be created. Please try again later."
```

`loc` is a path such as `["body", "title"]`; the field is its last element (a consumer also accepts a plain string
`"title"`). The web UI shows each item's `msg` next to that field.

Other statuses on `POST /tasks`: `409` shows "The task limit of 1000 is reached." at the form; `503` shows "The task
store is unavailable. Please try again later." at the form. Any status the contract does not list, a body that is
not the documented JSON, a refused connection, or a timeout shows the `unlisted` message at the form; the entered
values stay in the form in every case.

On `GET /tasks`, any answer other than `200` with a JSON array (including `503`, a refused connection, the gateway's
`503` when no API instance is ready, or a timeout) shows "Tasks could not be loaded. Please try again later." in
place of the list. No error trace or stack is ever rendered; the web server logs the cause.

### Timeouts

- Web server to API, `GET /tasks`: 5 seconds, no retry; then the load message above.
- Web server to API, `POST /tasks`: 5 seconds, no automatic retry (a retry could create the task twice); then the
  `unlisted` message, values kept.
- API to Postgres: connect timeout 2 seconds and statement timeout 2 seconds, so a request with the database down
  answers `503` within 5 seconds, before the web UI gives up.
- `GET /ready`: its database check is bounded so it answers within 1 second (the probe's timeout).
- When the database comes back, the pool reconnects on the next request; requests and `/ready` succeed again within
  10 seconds without a restart.
- When the API is down or not ready, the web UI stays ready itself and keeps serving the page with the messages
  above.

## gitops-app PR

The entry PR (before the component PRs merge) declares `postgres`, adds `uses: [postgres]` and 2 dev replicas to
`taskboard35-api`, and sets `API_URL` on `taskboard35-web`; `devbox run render` regenerates the dev overlays and the
`addons/dev/postgres` cluster. Pins: `taskboard35-api` in dev after its PR merges, `taskboard35-web` in dev after
both merge. Staging and prod are not touched (non-goal). After Argo reconciles, verify: the CloudNativePG cluster
`taskboard35-postgres` is healthy in the dev namespace; both API pods are ready and have `DATABASE_URL` set; the API
smoke test (create, then 10 lists across the replicas) passes; deleting one API pod keeps the created tasks; the web
UI start page at `taskboard35-web.taskboard35-dev.localhost` lists the tasks and creates one.
