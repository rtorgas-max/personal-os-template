# <Owner> OS — Wiki Index

| Page | Описание |
|---|---|
| [../CLAUDE.md](../CLAUDE.md) | Что система делает, 6 routines, principles, gotchas (single operational doc) |
| [architecture.md](architecture.md) | Agent-first контракт: форматы файлов, маркеры, state-режимы |
| [CHANGELOG.md](CHANGELOG.md) | Хронология изменений (новые сверху) |
| [people.md](people.md) | Иерархия команды (manual) |

## Auto-generated (производят routines)

| Path | Producer | Mode |
|---|---|---|
| `commitments/live.md` | meetings-ingest | sticky |
| `meetings/<date>/<slug>.md` | meetings-ingest | create-once |
| `reports/<slug>.md` | confluence-ingest | overwrite |
| `risks/<YYYY-MM>.md` | confluence-ingest | append-with-dedup |
| `pulse/slack.md` | slack-pulse | overwrite |
| `pulse/jira.md` | jira-discovery | overwrite |
| `jira_hypothesis/*.md` | jira-discovery | overwrite |
| `digests/<date>.md` | daily-brief | create-once |
| `digests/pre-meeting-<date>.md` | pre-meeting-scheduler | create-once |
| `people/<slug>.md` (auto-секции) | meetings-ingest + jira-discovery | overwrite между маркерами |
| `lint_report.md` | wiki-lint | overwrite weekly |
