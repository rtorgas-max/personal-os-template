# Leader OS — Architecture (agent-first contract)

> Контракт для агентов. Что куда писать, в каком формате, как читать.
> Менять только при явном решении <Owner> + перепрошивке всех routine-промптов.
> Обновлено: 2026-05-04

---

## Главный принцип

**Wiki = state.** Markdown-файлы в `wiki/` — единственный source of truth. Никаких внешних БД, JSON-state, Turso. Любая запись агента видна в `git diff` и читаема человеком.

Producer-ы — **5 routine-агентов** на claude.ai (cron-расписание). Каждый промпт = логика блока. MCP-connectors = доступ к внешним данным. Python-кода в pipeline нет (тонкие helpers только если нужна детерминированная проверка вроде verify_quotes).

---

## 5 routine-агентов

| # | Routine | Connector | Reads (wiki) | Writes (wiki) | Cron |
|---|---|---|---|---|---|
| 1 | `meetings-ingest` | Granola | `commitments/live.md` (sticky merge), `people/<slug>.md` | `commitments/live.md`, `people/<slug>.md` (📝 секция), `meetings/YYYY-MM-DD/<slug>.md` (summary + commitments only) | daily 04:30 |
| 2 | `confluence-ingest` | Atlassian Rovo (Confluence) | `risks/<currentYYYY-MM>.md` (dedup) | `reports/<cluster>.md`, `clusters/<slug>.md`, `people/<slug>.md` (📑 секция), `risks/<currentYYYY-MM>.md` (append) | daily 04:40 |
| 3 | `slack-pulse` | Slack | — | `pulse/slack.md` (overwrite), `people/<slug>.md` (💬 секция) | daily 04:45 |
| 4 | `jira-discovery` | Atlassian Rovo (Jira) | `jira_hypothesis/scoring_drift.md` (для drift-сравнения) | `jira_hypothesis/*.md`, `pulse/jira.md`, `people/<slug>.md` (🎯 секция) | daily 04:50 |
| 5 | `daily-brief` | Slack | `commitments/live.md`, `pulse/slack.md`, `pulse/jira.md`, `risks/<currentYYYY-MM>.md` | `digests/YYYY-MM-DD.md`, Slack DM | daily 05:00 |

Локально остаётся `pre_meeting_brief.py` cron каждые 10 мин (cheap no-op чаще всего, не имеет смысла переносить в cloud).

---

## Дерево wiki

```
wiki/
├── CHANGELOG.md  architecture.md  index.md
│
├── digests/YYYY-MM-DD.md          ← архив утренних DM (create-once)
│
├── pulse/                          ← live snapshots сегодня (overwrite daily)
│   ├── slack.md                    Block 3 → top-10
│   └── jira.md                     Block 4 → срез гипотез
│
├── risks/YYYY-MM.md                ← monthly accumulator (append within month)
│
├── commitments/
│   └── live.md                     ← sticky state: открытые + недавно закрытые
│
├── people/<slug>.md                ← агрегатор: 4 auto-секции + ручной контекст
├── people.md                       ← hierarchy tree (manual)
│
├── clusters/<slug>.md              ← per-cluster aggregation (Confluence + Jira + Slack)
│
├── initiatives/<slug>.md           ← manual
│
├── meetings/YYYY-MM-DD/<slug>.md   ← summary + commitments per meeting (NO transcripts)
│
├── jira_hypothesis/                ← детальный output Block 4
│   ├── tracker.md  velocity.md  scoring_drift.md  coaching_followups.md
│   └── <pm-slug>.md
│
└── reports/<cluster>.md            ← детальный output Block 2 (Confluence digest)
```

---

## State-режимы

| Файл | Режим | Логика |
|---|---|---|
| `commitments/live.md` | **read-merge-write** | агент читает, парсит секции, добавляет новые / обновляет статусы / переносит между секциями, пишет обратно |
| `risks/YYYY-MM.md` | **append-with-dedup** | агент читает, если risk с тем же заголовком уже есть — пропускает, иначе append |
| `pulse/*.md` | **overwrite** | каждый прогон полностью перезаписывает |
| `people/<slug>.md` (auto-секции) | **overwrite между маркерами** | вне маркеров — manual, не трогать |
| `digests/YYYY-MM-DD.md` | **create-once** | первый прогон дня создаёт, повторные — игнор |
| `meetings/YYYY-MM-DD/<slug>.md` | **create-once** | первый прогон дня создаёт |
| `clusters/<slug>.md`, `reports/<cluster>.md`, `jira_hypothesis/*.md` | **overwrite** | каждый прогон регенерирует целиком |

---

## Формат `commitments/live.md`

Sectional, человеческие имена в заголовках. **Идентификатор = заголовок + автор + дата высказывания.** Никаких опаковых ID типа `c-x7k2`.

```markdown
# Обязательства <Owner> — live

> Регенерируется ежедневно из транскриптов Granola.
> Обновлено: YYYY-MM-DD HH:MM

---

## 🔴 Просроченные (N)

### Доделать N-checklists prototype
**Кто:** <Owner> → Sam Davis · **Сказано:** 2026-04-15 (<Cluster> Sync) · **Срок:** 2026-05-01

> «Ок, я к концу апреля доделаю prototype N-checklists и покажу команде»

---

## ⏳ Открытые (N)

### Подготовить outcomes от PROJ-1234
**Кто:** Sam Davis → <Owner> · **Сказано:** 2026-04-22 (1:1 Sam) · **Срок:** 2026-04-30

> «I'll prepare the outcomes summary from PROJ-1234 by Wednesday next week»

---

## ✅ Недавно закрытые (last 14d, N)

### Review PROJ-5678
**Кто:** <Owner> → Sam Davis · **Закрыто:** 2026-04-13

> «Reviewed in person on 2026-04-13»
```

`/staff` закрывает обязательство по match-у заголовка/цитаты/контекста (LLM-fuzzy, не точное совпадение строки).

---

## Формат `risks/YYYY-MM.md`

```markdown
# Risks & Escalations — May 2026

> Append-only за месяц. Новый файл с 1-го числа.
> Обновлено: YYYY-MM-DD HH:MM

---

## 🚨 Risks

### <Speaking title риска>
**Кластер:** <Cluster Name> · **Источник:** [<page title>](url) · **Появилось:** YYYY-MM-DD

<2-3 предложения о сути. Что блокирует, что нужно от Owner.>

---

## ⚡ Escalations

### <Speaking title эскалации>
**Кластер:** <Cluster Name> · **Owners:** <Owner Name> · **Появилось:** YYYY-MM-DD

<Описание.>
```

`daily-brief` показывает в DM первые ~5-10 entry за last 24h (или с момента предыдущего digest), отслеживая «уже показывали» по соответствию заголовков.

---

## Person card — `people/<slug>.md`

```markdown
# Sam Davis
*Group PM, <Cluster>.* Обновлено: 2026-05-04

## 🏢 Контекст (manual)
[ручной блок <Owner>: manager, email, фокус-темы, заметки 1-1, ...]

<!-- BEGIN AUTO: commitments -->
## 📝 Обязательства

**<Owner> → Sam (N open):**
- 2026-04-15 → Доделать N-checklists prototype → due 2026-05-01 (просрочено)

**Sam → <Owner> (N open):**
- 2026-04-22 → Подготовить outcomes от PROJ-1234 → due 2026-04-30
<!-- END AUTO: commitments -->

<!-- BEGIN AUTO: jira_hypothesis -->
## 🎯 Jira Hypothesis
[как сейчас — таблица с гипотезами + Cycle + scoring]
<!-- END AUTO: jira_hypothesis -->

<!-- BEGIN AUTO: confluence_activity -->
## 📑 Confluence Activity (last 30d)
- 2026-04-22 → [<Cluster> Q2 Review](url) — strategic Q2 priorities
<!-- END AUTO: confluence_activity -->

<!-- BEGIN AUTO: slack_signals -->
## 💬 Slack signals (last 7d)
- 2026-05-01 → conflict в #product-leadership про prioritization checklists
<!-- END AUTO: slack_signals -->
```

**Контракт маркеров:**

- Маркер вида `<!-- BEGIN AUTO: <name> -->` … `<!-- END AUTO: <name> -->`
- Между маркерами — агент перезаписывает целиком
- Вне маркеров — manual, агент **не трогает** ни одного байта
- Если файл новый, агент создаёт скелет (пустой `🏢 Контекст` + все 4 авто-секции с маркерами)
- Имя секции (`commitments`, `jira_hypothesis`, `confluence_activity`, `slack_signals`) — стандарт, не менять

---

## Формат `meetings/YYYY-MM-DD/<slug>.md`

```markdown
# 1:1 Sam Davis
**Дата:** 2026-04-22 14:00-14:30 · **Участники:** <Owner>, Sam Davis

## Summary
[Claude-сгенерированное summary встречи, 5-10 предложений: о чём говорили, какие решения, что осталось открытым]

## Commitments

**<Owner> → Sam:**
- Доделать N-checklists prototype → due 2026-05-01

**Sam → <Owner>:**
- Подготовить outcomes от PROJ-1234 → due 2026-04-30
```

**Только summary + commitments. Без транскрипта** (он живёт в Granola, агент при необходимости тянет через `get_meeting_transcript`).

`<slug>` = lowercase, дефисы вместо пробелов, max 50 символов: `1-1-alex-kane`, `taxprep-sync`, `cpo-staff`.

---

## Daily digest — структура DM

```
☀️ Сегодняшние обязательства
[просроченные + due≤today из commitments/live.md]

🚨 Риски в этом месяце (новые с прошлого digest)
[из risks/<currentYYYY-MM>.md, dedup по заголовку]

📡 Slack pulse — top 10
[прямой dump из pulse/slack.md]

🔬 Jira Discovery — гипотезы сегодня
[из pulse/jira.md]
```

`digests/YYYY-MM-DD.md` — ровно эта же структура в markdown для архива.

---

## Naming conventions

- **Person slug**: `name.lower().replace(" ", "_")` → `alex_kane`, `kara_sutton`
- **Cluster slug**: lowercase, underscores → `tax_prep`, `engineering_cto_summary`, `revenue`
- **Meeting slug**: lowercase, дефисы, до 50 символов, без даты в slug (дата в пути)
- **Risk/commitment identifier**: заголовок секции (человеческое название) + контекстные поля (cluster/person/date)
- **Никаких `c-x7k2` / `r-9m4n` / прочих опаковых кодов** в тексте wiki

---

## Out of scope для agents

Агенты **не пишут в**:

- `.env` / `.env.example` — секреты
- `wiki/architecture.md` — архитектурный contract (только <Owner>). Принципы — в `CLAUDE.md` корня репо.
- `wiki/people.md` (hierarchy) / `wiki/initiatives/` — manual structures
- `wiki/feedback_backlog.md` — пишет только `feedback.py`
- `wiki/log.md` / `wiki/lint_report.md` — пишет только `wiki_lint`

Между маркерами `<!-- BEGIN/END AUTO -->` — переписать без вопросов. Вне — нет.

---

## Turso — deprecated

`Turso` (cloud SQLite через `libsql`) использовалась как state-store для commitments + jira_issues. **С переходом на agent-first → удаляется**. Удаление поблочно:

- ✗ Block 1 (meetings-ingest) → drop `extract_commitments.py` + `lib/commitments_state.py` + `tools/commitments_ingest.py`
- ✗ Block 2 (confluence-ingest) → drop `confluence_reports.py` + `lib/atlassian.py`
- ✗ Block 4 (jira-discovery) → drop `jira_hypothesis_tracker.py` (>1500 LOC)
- Когда все 4 блока агентами → удалить `lib/db.py`, `libsql` из pyproject, `TURSO_*` из env

Granola MCP-сервер `granola_mcp.py` (для local `/staff`) рефакторится на чтение `wiki/commitments/live.md` напрямую вместо Turso queries.

---

## Что менять при добавлении нового pipeline

1. Зафиксировать здесь новую строку в таблице «5 routine-агентов»
2. Описать формат output-файлов (с примером)
3. Если новая person-card auto-секция — добавить маркер в стандарт + спецификацию
4. Запись в `wiki/CHANGELOG.md` + коммит **раньше** запуска routine на cron
