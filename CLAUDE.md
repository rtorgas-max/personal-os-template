# CLAUDE.md — Leader OS

> Operational doc. Auto-loaded Claude Code'ом, читается человеком при первом заходе.
> Primary audience: Claude Code / subagents / future-<Owner>.
> Single companion: [wiki/architecture.md](wiki/architecture.md) — agent-first контракт (форматы файлов, маркеры, state-режимы). Routine-prompt-ы прямо на него ссылаются.
> Хронология: [wiki/CHANGELOG.md](wiki/CHANGELOG.md) — что сделано → ценность.

---

## What this is

Personal OS для <Owner Name> (CPO, <Your Company>). **Wiki = state.** 6 cloud routines (claude.ai) читают MCP-коннекторы и пишут markdown в `wiki/`. Slash commands (`/staff`, `/feedback`, `/what-is`) читают готовые артефакты. Локального cron нет. Anthropic API не используется. Никакой БД (SQLite/Turso удалены).

---

## Что система решает (JTBD)

1. **Войти в день с фокусом** → `daily-brief` 05:00 UTC шлёт DM с 4 секциями (commitments / risks / Slack pulse / Jira Discovery) + архивирует в `wiki/digests/<date>.md`.
2. **Войти в каждую встречу подготовленным** → `pre-meeting-scheduler` 06:00 UTC утром читает Calendar, для каждой встречи через Slack `Schedule message` ставит DM в очередь на `start - 30min`.
3. **Не терять commitments из встреч** → `meetings-ingest` 04:30 UTC из Granola transcripts → sticky `wiki/commitments/live.md` (🔴 Просроченные / ⏳ Открытые / ✅ Недавно закрытые).
4. **Видеть кто из 11 PM застрял на discovery** → `jira-discovery` 04:50 UTC scoring 5-слотов hypothesis-format → `wiki/jira_hypothesis/*.md` + `wiki/pulse/jira.md`.
5. **Поймать риски из 16 R&D кластеров** → `confluence-ingest` 04:40 UTC → `wiki/reports/<slug>.md` + monthly `wiki/risks/<YYYY-MM>.md`.
6. **Slack-сигналы без листания 200 каналов** → `slack-pulse` 04:45 UTC top-10 из 10 always-каналов → `wiki/pulse/slack.md`.
7. **Ad-hoc вопрос «что по X?»** → `/staff <вопрос>` (slash command), читает `wiki/`.
8. **Записать идею в момент** → `/feedback <текст>` → `wiki/feedback_backlog.md`.
9. **Не дать wiki протухнуть** → `wiki-lint` пн 16:00 UTC → `wiki/lint_report.md`.
10. **Помнить что система умеет** → `/what-is` → этот файл + последние записи `CHANGELOG.md`.

---

## 6 producers + 1 lint

| Routine | Cron (UTC) | Connector | Output |
|---|---|---|---|
| `meetings-ingest` | 04:30 | Granola | `commitments/live.md`, `meetings/<date>/<slug>.md`, `people/<slug>.md` (📝) |
| `confluence-ingest` | 04:40 | Atlassian Rovo | `reports/<slug>.md`, `risks/<YYYY-MM>.md` |
| `slack-pulse` | 04:45 | Slack | `pulse/slack.md` |
| `jira-discovery` | 04:50 | Atlassian Rovo | `jira_hypothesis/*.md`, `pulse/jira.md`, `people/<slug>.md` (🎯) |
| `daily-brief` | 05:00 | Slack | DM <Owner> + `digests/<date>.md` |
| `pre-meeting-scheduler` | 06:00 | Calendar+Granola+Slack | `digests/pre-meeting-<date>.md` + scheduled DM-ы |
| `wiki-lint` | пн 16:00 | — | `lint_report.md` |

Source-of-truth для каждой routine = `routines/<name>.md`. Управление через `RemoteTrigger` (list/get/create/update/run).

---

## Layout

```
README.md                 ← стаб «see CLAUDE.md»
CLAUDE.md                 ← этот файл (single operational doc)
config/reports.yaml       ← 16 Confluence-кластеров (CPO scope)
routines/                 ← spec каждой cloud routine (.md)
wiki/                     ← state (markdown only)
.claude/commands/         ← slash commands (/staff, /what-is)
.claude/skills/           ← Claude Code skills
```

**Ноль Python-файлов**, ноль зависимостей, ноль локальных secrets. Pure markdown + YAML + claude.ai routines.

---

## Secrets

**Локально не нужны.** `feedback.py` — pure stdlib, env vars не читает.

MCP-коннекторы (Granola/Slack/Atlassian/Calendar) — claude.ai account-level, OAuth. Routine-level env vars (если нужны — например `SLACK_BOT_TOKEN` для slack-pulse `pins.list`) — в claude.ai routine settings, не в репо.

**Anthropic API key, Jira API token, Turso credentials — не нужны.** Если кто-то их добавляет обратно — анти-паттерн.

---

## Conventions

- **Person slug:** `name.lower().replace(" ", "_")` → `alex_kane`, `kara_sutton`.
- **Cluster slug:** lowercase + underscores → `growth_billing_cluster`, `tax_prep_cluster`.
- **Speaking names everywhere.** Никаких опаковых `c-x7k2`. Идентификатор обязательства = `(заголовок_lowercase, owner, said_at)`.
- **Wiki artifacts carry `Обновлено: YYYY-MM-DD HH:MM`.**
- **Marker contract:** `<!-- BEGIN AUTO: <name> -->` … `<!-- END AUTO: <name> -->`. Routine перезаписывает между маркерами, вне маркеров не трогает ни одного байта.
- **CHANGELOG обязателен** на каждое изменение. Формат: «что сделано → какая ценность».

---

## Принципы

1. **Wiki = state.** Markdown — единственный source of truth для outputs. Никаких внешних БД, JSON state, Turso. Если хочется временный кеш — `/tmp/`, не commit.

2. **Producer ↔ consumer.** Producers (6 cloud routines) пишут в `wiki/`. Consumers (`/staff`, `/feedback`, `/what-is`) читают. Consumer не должен ходить в Slack/Jira/etc на лету — это работа producer-ов.

3. **Slash command — MVP-форма любого нового агента.** Сначала `.claude/commands/<name>.md`, потом routine. Itерировать промпт в markdown дешевле.

4. **Read-only by default, write — explicitly.** Любая routine по умолчанию ничего не пишет в Slack/Jira/Confluence. Write-операции явно маркируются и требуют user approval (`/feedback`) или explicit prompt instruction. Slack MCP write-tools должны быть `Always allow` (см. gotcha #1).

5. **Свежесть и провенанс — часть ответа.** Артефакты `wiki/` содержат дату генерации. Агент при цитировании указывает источник + дату/возраст. Stale > 7 дней → флагуй.

6. **Speaking names — никаких опаковых ID.** Заголовок секции = человеческое название. Идентификатор fuzzy по тайтлу. Без `c-x7k2` / `r-9m4n` в тексте.

7. **Self-check встроен в routine.** Где судишь — дампи raw MCP response, abort на failure, не «фейковый success». Silent fail-ы пойманы один раз — теперь это invariant.

8. **Агенты знают друг о друге.** Каждый routine prompt + `/staff` + `/feedback` имеют routing-секцию «когда делегировать другому». При деприкейте — удаляй ссылки во всех промптах.

9. **CHANGELOG обязателен на каждое изменение.** Routine prompt / config / wiki-формат / cron — всё триггерит запись «что сделано → какая ценность».

---

## Gotchas

1. **Slack MCP write-tools должны быть `Always allow`.** Иначе routine silently fail-ит на `Send message` / `Schedule message` / `Create canvas`. Routine prompt должен дампить raw MCP response для write-вызовов — silent fail иначе диагностируется только пост-фактум.

2. **Granola MCP rate-limits aggressively** (transcripts особенно). 1-3с между вызовами обязательно. `meetings-ingest` cap 15 встреч/прогон.

3. **Atlassian Rovo тоже rate-limits.** 1-2с между MCP-вызовами в `confluence-ingest` и `jira-discovery`.

4. **`config/reports.yaml` — 16 кластеров (CPO scope).** Не расширяй на 42 — <Owner> явно отрезал шум.

5. **`wiki/people.md` (hierarchy tree) — manual.** Routines не пишут. Если поменялся менеджер — <Owner> сам редактирует.

6. **Auto-секции в person card — между маркерами.** Вне маркеров — manual блок <Owner> (`🏢 Контекст`). Routine, который тронет manual блок — баг.

7. **`.mcp.json` (gitignored)** ранее указывал на localhost:8765 (granola_mcp). Сервер удалён — `.mcp.json` можно удалить локально, если есть.

8. **Test/Docs — manual.** Никаких pytest. Routine-промпты тестируются self-check pass'ом и manual review через `Run now` на trigger-е.

---

## Slash commands vs skills

- `/foo` → `.claude/commands/foo.md`. Executes в основном Claude thread, inherits tools.
- Skill → `.claude/skills/foo/SKILL.md`. Auto-loaded on trigger.

«Add a /foo command» = `.claude/commands/foo.md`, **не** `.claude/skills/`.

---

## How to manage routines

Через `RemoteTrigger` tool в Claude Code:

```
RemoteTrigger.list                            # все триггеры
RemoteTrigger.get(trigger_id)                 # детали
RemoteTrigger.update(trigger_id, body={...})  # rewrite prompt / cron
RemoteTrigger.run(trigger_id)                 # manual fire
```

`body` для `update` должен включать full `job_config.ccr` (environment_id, events, session_context). Не включай `parent_tool_use_id`/`session_id`/`uuid` — read-only поля.

См. memory `reference_remotetrigger_api.md` (UUID-ы коннекторов, environment_id, gotchas).

---

## Before you act

- **Adding a new routine?** Принципы #1, #2, #4, #6, #7. Spec → `routines/<name>.md`. Deploy → `RemoteTrigger.create`. CHANGELOG entry в формате «что сделано → ценность».
- **Adding a new tracked PM?** Edit `TRACKED_PMS` в `routines/jira-discovery.md` + redeploy trigger. Создай `wiki/people/<slug>.md` skeleton. Update иерархию в `wiki/people.md`.
- **Adding a new Confluence cluster?** Edit `config/reports.yaml` + `routines/confluence-ingest.md` (cluster list). Redeploy trigger через `RemoteTrigger.update`.
- **Touching `wiki/people.md`?** Только manual hierarchy + ссылки. Auto-секции в person cards — между маркерами.
- **Posting to Jira/Slack mass?** Принцип #4 + gotcha-list. Mass external actions требуют explicit user approval.
- **Done with code/routine changes?** CHANGELOG entry в `wiki/CHANGELOG.md`.

---

_Dense by design. When a gotcha stops biting (root-cause fixed) — delete that entry._
