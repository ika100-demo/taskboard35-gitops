---
spec_id: 001-persistent-tasks-in-postgres-viewed-and
title: Persistent tasks in Postgres, viewed and created in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres, viewed and created in the web UI

## Problem

The Task API keeps tasks in its memory, so every restart or redeploy empties the board and each running instance has its own tasks; nobody can rely on what they recorded. Tasks can only be seen and created by calling the API directly, and the freshly created website shows nothing of the board. This feature keeps tasks in a Postgres database that belongs to the system, so they survive restarts and are the same for every instance, and lets people see and create tasks in the web UI.

## Stories

As a client of the Task API, I want tasks I created to still be there after the service restarts or is redeployed, and to see the same tasks whichever instance answers, so that the board can be relied on.
**Repos:** taskboard35-gitops, taskboard35-api

As a person using the taskboard, I want to open the web UI and see all tasks with their due dates, so that I know what is on the board without calling an API.
**Repos:** taskboard35-web, taskboard35-api

As a person using the taskboard, I want to create a task with a title and an optional due date in the web UI, and be told clearly when that fails, so that I can add to the board myself.
**Repos:** taskboard35-web, taskboard35-api

## Acceptance criteria

- **AC-001.1** Given tasks were created with `POST /tasks`, when the Task API is restarted or redeployed, then `GET /tasks` returns the same tasks with the same `id`, `title` and `due_date`, oldest first, and the next created task gets an `id` greater than every earlier one.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one request, then every following `GET /tasks`, whichever instance answers it, contains that task.
- **AC-001.3** Given the database is unreachable, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with an error body saying the task store is unavailable, no task is created, and the service's readiness check reports not ready; when the database is reachable again, both requests succeed again without a restart of the service.
- **AC-001.4** Given tasks exist, when a person opens the start page of the web UI without signing in, then it lists every task, oldest first, each with its title and its due date as `YYYY-MM-DD` or the text "No due date"; given no task exists, the page shows "No tasks yet".
- **AC-001.5** Given the start page of the web UI, opened without signing in, when a person enters the title "Buy milk" and the due date 2026-12-24 in the create form (the due date field may be left empty) and submits it, then the task appears at the end of the list on the page, the form is emptied, and `GET /tasks` of the Task API contains the task with the same title and due date.
- **AC-001.6** Given the create form, when a person submits a title that is empty, only whitespace or longer than 200 characters, or a due date that is not a valid calendar date, then a message next to the offending field explains the problem, the entered values stay in the form, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error (including `503` from AC-001.3 or `409` when the limit of 1000 tasks is reached), when a person opens the start page or submits the create form, then the page shows a readable message ("Tasks could not be loaded. Please try again later." when loading, or the reason, such as "The task limit of 1000 is reached.", when creating), keeps the entered values, and shows no error trace.

## Non-goals

- Updating, completing or deleting tasks, in the API or the web UI.
- Further task fields, filtering, sorting options or pagination.
- User accounts and per-user task lists.
- Authentication and access control: anyone who can reach the web UI or the Task API may see and create tasks, without signing in, in every environment; access control follows in a later spec.
- Database backups, restore and point-in-time recovery; they follow in a later spec.
- Promoting the system to staging or prod; this spec does not keep it out of them, but the components run in dev today.
- Live updates of the list when someone else creates a task (a reload shows them).

## Assumptions

- **A1** The task model, endpoints, validation rules (`title` 1 to 200 characters with a non-whitespace character, `due_date` as `YYYY-MM-DD` or null), status codes and the limit of 1000 tasks from the Task API stay unchanged; only where tasks are kept changes (other option: lift or raise the limit now that memory no longer bounds it; affects AC-001.1, AC-001.7).
- **A2** Tasks held in memory at the moment the database version is deployed are not carried over; the board starts empty once, as on any redeploy today (other option: export and import them; affects AC-001.1).
- **A3** The database is a Postgres database run inside the system's own cluster per environment, with no paid external service (other option: a managed cloud database; affects AC-001.1 to AC-001.3).
- **A4** An unreachable database answers `503` and makes the service not ready, instead of falling back to memory (other option: keep serving from memory; affects AC-001.3).
- **A5** The web UI shows the board on its start page, list and create form on one page, oldest task first, due dates as `YYYY-MM-DD` (other option: separate create page, newest first, localized date format; affects AC-001.4, AC-001.5).
- **A6** The web UI checks title and due date before sending and also shows the Task API's `422` field errors next to the field (other option: rely only on the API's check; affects AC-001.6).
- **A7** Message wordings are in English as written in the criteria (other option: other wording or language; affects AC-001.4, AC-001.6, AC-001.7).
- **A8** A person's browser needs only the web UI's address; the Task API need not be reachable from the browser (other option: the browser calls the Task API directly; affects AC-001.4, AC-001.5).

## Open questions

- ~~With tasks now kept permanently, anyone who can reach the web UI may see and create tasks without signing in, in every environment it is deployed to (as already decided for the Task API); is that acceptable for this spec? (suggested: yes, no authentication for now, access control in a later spec; affects AC-001.4, AC-001.5)~~ Answered 2026-12-04: yes, no sign-in for now in every environment; access control in a later spec. Folded into AC-001.4 and AC-001.5 (no sign-in needed) and Non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-04 created
- 2026-12-04 priority P1 proposed: P1: normal bug or feature
- 2026-12-04 amended: access question answered (no sign-in for now, every environment); authentication and access control added as non-goal, AC-001.4 and AC-001.5 clarified (no sign-in needed)
- 2026-12-04 approved
- 2026-12-04 building
- 2026-12-04 done
