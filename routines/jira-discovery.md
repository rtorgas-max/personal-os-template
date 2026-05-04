# Routine: jira-discovery

> Block 4 of agent-first Leader OS. Score PM hypotheses → write tracker + per-PM cards + daily pulse.
> Cron: daily 04:50 UTC. Connector: **Atlassian Rovo** (Jira read).
> Repo: `<your-github>/<your-repo>`.

---

## Цель

Для 11 трекаемых PM-ов вытянуть активные гипотезы из Jira → оценить каждую по hypothesis-format (5 слотов = score 0-5) → обновить wiki:

- `wiki/jira_hypothesis/<slug>.md` — детальная карточка PM
- `wiki/jira_hypothesis/tracker.md` — сводка
- `wiki/pulse/jira.md` — top-5 застрявших для daily-brief Section 4
- `wiki/people/<slug>.md` — 🎯 секция между маркерами

**Никаких Anthropic API, никакого Python.** Scoring делается агентом нативно (claude.ai inference).

---

## TRACKED_PMS

> **Замени на свой состав команды.** Это full names как они в Jira (assignee).

```
<First Last>, <First Last>, <First Last>, ...
```

Пример: `Sam Davis, Jordan Lee, Taylor Brown, ...` (10-15 человек обычно — больше = шум, меньше = можно вручную).

Slug: `name.lower().replace(' ', '_')` → `arsen_duztapanyan`, `kate_yanke`, etc.

---

## Hypothesis format (эталон для scoring)

```
We want [SEGMENT] to start / more often / be able to [EXPECTED_BEHAVIOR]
at the moment of [BUSINESS_PROCESS], instead of [CURRENT_BEHAVIOR],
which will lead to growth in [METRIC].
```

5 слотов = 5 баллов:
- **SEGMENT** — конкретная группа (не «users», не «firms»)
- **EXPECTED_BEHAVIOR** — режим start / more often / be able to
- **BUSINESS_PROCESS** — конкретный шаг воронки (не вся воронка)
- **CURRENT_BEHAVIOR** — что ломается сейчас + почему friction
- **METRIC** — один измеримый индикатор

Score 0 если слот absent или абстрактный («users», «engagement растёт»). Score 1 только если КОНКРЕТИКА.

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```

---

## Шаг 1 — fetch hypotheses (sequential, 1с между MCP-вызовами)

Stages:
- **Active** (учитываем): `Problem Validation`, `Solution Validation`, `Delivery Preparation`, `Ready for Delivery`, `In Delivery`, `Prepare for Beta`, `Beta`, `Beta testing`, `Prepare for Release`, `Released`, `Post-Release Analysis`, `Post release analysis`
- **Done** (только counter): `Готово`, `ГОТОВО`

Для каждого PM из `TRACKED_PMS`:

  **(a)** Atlassian MCP `Search with JQL`:
  ```
  project = TX AND status IN ("Problem Validation","Solution Validation","Delivery Preparation","Ready for Delivery","In Delivery","Prepare for Beta","Beta","Beta testing","Prepare for Release","Released","Post-Release Analysis","Post release analysis") AND assignee = "<PM Name>" ORDER BY created ASC
  ```
  fields: `summary,status,priority,created,updated,description,issuetype,assignee`. maxResults 50.

  **(b)** Done count:
  ```
  project = TX AND status IN ("Готово","ГОТОВО") AND assignee = "<PM Name>"
  ```
  Только `total`, maxResults 0.

  **(c)** Для каждого active issue: `Get issue` с `expand=changelog`. Из `changelog.histories[]` извлечь status-transitions (`field == "status"` → `from`, `to`, `at`). Если MCP не возвращает changelog — fallback к `Get transitions` (может вернуть пусто; тогда Cycle = «—»).

---

## Шаг 2 — score each hypothesis (native inference)

Для каждой active гипотезы:

Возьми `summary` + `description` (text из ADF, не raw ADF). Применяй scoring rules:

```json
{
  "total": 0-5,
  "slots": {
    "SEGMENT":           {"score": 0|1, "comment": "..."},
    "EXPECTED_BEHAVIOR": {"score": 0|1, "comment": "..."},
    "BUSINESS_PROCESS":  {"score": 0|1, "comment": "..."},
    "CURRENT_BEHAVIOR":  {"score": 0|1, "comment": "..."},
    "METRIC":            {"score": 0|1, "comment": "..."}
  },
  "hypothesis_text": null | "<extracted phrase>",
  "rewrite_suggestion": null | "<one-sentence improvement if total < 4>"
}
```

**Правила:**
- score=1 только если слот КОНКРЕТЕН.
- Не завышай. Total = sum of slots (не «примерно 3»).
- rewrite_suggestion: один связный sentence в формате выше, если total < 4. Иначе null.

**Пример (total=1):**
```
summary="Improve onboarding"
description="Users drop off during signup."
→
{
  "total": 1,
  "slots": {
    "SEGMENT": {"score": 0, "comment": "«Users» — абстракция"},
    "EXPECTED_BEHAVIOR": {"score": 1, "comment": ""},
    "BUSINESS_PROCESS": {"score": 0, "comment": "«signup» — вся воронка"},
    "CURRENT_BEHAVIOR": {"score": 0, "comment": "«drop off» — нет причины friction"},
    "METRIC": {"score": 0, "comment": "не указана"}
  },
  "rewrite_suggestion": "We want firms with <5 employees to start completing firm-profile at post-signup, instead of dropping off due to unclear required fields, which will lead to growth in Day-1 activation rate."
}
```

---

## Шаг 3 — compute Cycle time

Per issue:
- **В стадии:** дни с момента последней transition в текущий status. Если нет transitions → дни с `created`.
- **С начала:** дни с `created`.
- **Cycle:** дни в текущем status; если status — Solution Validation/далее — добавить пометку `[from SV]` если переход из Solution Validation был зафиксирован.
- **Status emoji:** ⏳ если в стадии > 14 дней, иначе пусто.

Score color:
- 🔴 0-2 (нужен coaching)
- 🟠 3
- 🟡 4
- 🟢 5

---

## Шаг 4 — write `wiki/jira_hypothesis/<slug>.md` (per PM)

Шаблон:

```markdown
# <Full Name> — Hypothesis Tracker

Обновлено: <today>

| В работе | Post analysis | Released | Done (all time) | Avg score | Avg дней до релиза |
|---------|--------------|---------|----------------|-----------|-------------------|
| **<N_active>** | **<N_post_analysis>** | **<N_released>** | **<done_count>** | <color> <avg>/5 | — |

> ⚠️ **<N> гипотез параллельно в активной работе** (показать если N≥5)

## 🔄 В работе (<N>)

### [<TICKET-KEY>](https://<your-org>.atlassian.net/browse/<TICKET-KEY>) — <stage>
**<summary>** | В стадии: <X> дн. | С начала: <Y> дн. | Cycle: <Z> дн. ⏳ | Format: <color> <total>/5

- <✅|❌> 👤 SEGMENT <— comment if ❌>
- <✅|❌> 🎯 EXPECTED_BEHAVIOR <— comment>
- <✅|❌> 🔄 BUSINESS_PROCESS <— comment>
- <✅|❌> ⚠️ CURRENT_BEHAVIOR <— comment>
- <✅|❌> 📊 METRIC <— comment>

**💡 Предлагаемая формулировка:** (только если total < 4)
> <rewrite_suggestion>

[next issue]

## 🔍 Post release analysis (<N>)

[same shape, status=Released]

---

## История (тренд)
| Дата | В работе | Post analysis | Released | Done | Avg score |
|------|---------|--------------|---------|------|-----------|
| <today> | <N_active> | <N_pa> | <N_rel> | <done> | <avg> |
```

**История:** прочитай существующий файл (если есть), извлеки таблицу истории, добавь сегодняшнюю строку (с дедупом — если та же дата уже есть, перезапиши). Если файла нет — таблица = только today.

---

## Шаг 5 — write `wiki/jira_hypothesis/tracker.md`

```markdown
# Hypothesis Tracker — <today>

## Сводка по PM

| PM | В работе | Post analysis | Done (all time) | Avg score |
|----|---------|--------------|----------------|-----------|
| [<Name>](<slug>.md) | <N> | <N> | <done> | <color> <avg>/5 |
[... все 11 PM ...]

## 📋 Все гипотезы в работе

| Гипотеза | PM | Стадия | В стадии | С начала | Cycle | Score |
|----------|----|--------|----------|---------|-------|-------|
| [<summary trunc 50ch>](<url>) | <PM> | <stage> | <X> дн. | <Y> дн. | <Z> дн. ⏳ | <color> <total>/5 |
[... отсортировано по «В стадии» desc ...]

## 🔥 Top stuck (>14d in stage, score < 3)

[те же поля, отсортировано по «В стадии» desc]
```

---

## Шаг 6 — write `wiki/pulse/jira.md` (NEW — для daily-brief)

```markdown
# Jira Discovery Pulse — <today>

> Top сигналов из 11 PM trackers. Регенерируется ежедневно.
> Источник: Atlassian Rovo MCP. Обновлено: <today> HH:MM UTC

---

## 🔥 Top 5 stuck

[первые 5 из tracker.md «🔥 Top stuck» секции, формат списком]

- [<TICKET-KEY>](url) (PM Name) — <summary trunc 60ch> — **<X> дн.** в <stage>, score <total>/5

## ⚠️ Новые без формы (score 0, < 7 дн)

[issues со score=0 и «С начала» < 7 дней — new hypotheses без formulation]

- [<TICKET-KEY>](url) (PM) — <summary>
```

Если нет stuck/new — секция `_нет_`.

---

## Шаг 7 — update `wiki/people/<slug>.md` 🎯 секции

Для каждого из 11 трекаемых PM:

  **(a)** Файл `wiki/people/<slug>.md`. Если нет → пропустить (Block 1 спецификация person card создаётся при появлении commitments; здесь сами не создаём, только обновляем существующее).

  **(b)** Найти маркеры `<!-- BEGIN AUTO: jira_hypothesis -->` и `<!-- END AUTO: jira_hypothesis -->`. Если нет — append в конец:
  ```markdown

  <!-- BEGIN AUTO: jira_hypothesis -->
  ## 🎯 Jira Hypothesis
  <!-- END AUTO: jira_hypothesis -->
  ```

  **(c)** Между маркерами перезаписать:
  ```markdown
  ## 🎯 Jira Hypothesis

  → [Полный tracker](../jira_hypothesis/<slug>.md)

  **<N> в работе, avg score <color> <avg>/5** · обновлено <today>

  Top 3 застрявших (>14 дн):
  - [<TICKET-KEY>](url) — <summary trunc 50> — <X> дн. в <stage>, <color> <total>/5
  ```

  Если у PM 0 active hypotheses → между маркерами `## 🎯 Jira Hypothesis\n\n_(нет активных гипотез)_`.

  **Контракт маркеров:** между маркерами — перезапись целиком. Вне — не трогать ни одного байта.

---

## Шаг 8 — commit + push

```bash
git add wiki/jira_hypothesis/ wiki/pulse/jira.md wiki/people/
git diff --cached --quiet && echo "no changes" || git commit -m "jira-discovery <today>: <N> PMs, <H> hypotheses scored" && git push origin main
```

---

## Output (отчёт)

```
PMs processed: <N>/11 (errors: <K>)
Hypotheses fetched: <H_total> (active <H_a>, post-analysis <H_pa>)
Scored: <S> (avg total: <X>/5)
Top stuck (>14d, score<3): <T>
New without form (<7d, score=0): <NW>
Person cards updated: <P>/11
Commit: <sha> | no changes
```

---

## Constraints

- **No Python.** Scoring native (claude.ai inference). Никаких --prefetched, никаких uv run.
- **No Anthropic API.**
- **Сохрани историю** в per-PM файлах (читай старую таблицу, добавляй today-строку).
- **Не post-ить coaching comments автоматом.** Если score < 3 + stuck > 14d — в Jira **не пиши**, оставь только в tracker.md (<Owner> сам решит когда coach-нуть).
- **Не трогать** `wiki/jira_hypothesis/scoring_drift.md`, `velocity.md`, `coaching_followups.md` — это legacy от Python-tracker, MVP routine их не обновляет (можно удалить позже).
- **1с между MCP-вызовами.** Atlassian Rovo agрессивно rate-лимитит.
- **Не трогать** `data/hypothesis_snapshots/` — JSON snapshots из старого tracker, больше не нужны.

---

## Edge cases

- **PM без active hypotheses:** в tracker.md показать `0/0/0/<done>/0`, в person card 🎯 секции — `_нет активных_`. Per-PM файл всё равно перезаписать (с пустыми секциями).
- **Issue без description:** scoring по summary only, низкий score ожидаем.
- **JQL вернул error:** retry once; если опять — пропустить PM, отметить в отчёте.
- **Get issue changelog недоступен:** Cycle = «—» для этой issue.
- **Description в ADF:** извлеки plain text из ADF doc. Если структура странная — `str(description)` и обрежь до 800 символов.
