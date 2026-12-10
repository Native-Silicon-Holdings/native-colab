# Retired

Native Colab is retired and the repository is archived. Do not build on it.

## Why

Omni is the single Native ecosystem app. Its core organisations, `X-Org-Id` access checks, Threads, Notify and planned Native Mail Service replace what this prototype tried to do. Native Colab carried its own users and organisations tables, which Omni is designed to remove, and most of its routers were never finished (see the TODOs in `backend/app/main.py`, `gdpr.py` and `notification_service.py`).

## Where the ideas went

| Native Colab module | Now |
|---|---|
| Chat and channels | Omni Threads and messages |
| Notifications | Omni Notify (inbox and push) |
| Email | Native Mail Service (`silver-octo-happiness`) |
| Time tracking | Native Books time entries |
| Signatures | Not planned. If e-signing is built, `backend/app/db/models/signature.py` has the audit-trail model |
| Projects and tasks | Possible future Omni app. Reference models: `backend/app/db/models/project.py` (projects, boards, tasks, dependencies) and `backend/app/db/models/time_entry.py` |
| Whiteboards, calls | Not planned |

## Reference

The repository stays readable after archiving. The default branch is `claude/company-collaboration-platform-011CV1kWFDWNtGjj8oDRKvti`.
