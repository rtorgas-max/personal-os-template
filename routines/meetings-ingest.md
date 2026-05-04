# Routine: meetings-ingest

> Block 1 of agent-first Leader OS. Pulls yesterday's Granola meetings → writes wiki state.
> Cron: daily 04:30. Connector: **Granola** (read-only).
> Repo: `<your-github>/<your-repo>`. Working dir: cloned repo root.

---

## Цель

За один прогон обработать вчерашние встречи <Owner> из Granola и обновить wiki:

1. `wiki/meetings/YYYY-MM-DD/<slug>.md` — summary + commitments каждой встречи (create-once)
2. `wiki/commitments/live.md` — sticky merge: новые открытые, закрытые, просроченные
3. `wiki/people/<slug>.md` — между маркерами `📝 Обязательства` (overwrite секции)

**Не пишет:** транскрипты (живут в Granola), ничего в `data/`, никакой базы данных.

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
ls wiki/commitments/ wiki/meetings/ wiki/people/
date -u +"%Y-%m-%d"
```

`yesterday = today - 1` (UTC). Например, если сегодня 2026-05-04, то yesterday = 2026-05-03.

---

## Шаг 1 — список встреч за вчера

Granola MCP: `list_meetings` с фильтром по дате (yesterday).

**Фильтры (skip):**
- встречи без транскрипта (`has_transcript=false`)
- встречи длиной <5 минут (вряд ли обязательства)
- если файл `wiki/meetings/<yesterday>/<slug>.md` уже существует → этот meeting обработан, skip

Если 0 встреч → пишем CHANGELOG-комментарий, выходим.

---

## Шаг 2 — для каждой встречи

### 2a. Slug
```
slug = title.lower().replace(spaces, "-").strip_punctuation()
slug = slug[:50]  # max 50 символов
```
Примеры: `1-1-alex-kane`, `taxprep-sync`, `cpo-staff`.

### 2b. Транскрипт
Granola MCP: `get_meeting_transcript(meeting_id)`.
**Rate limit:** между вызовами пауза 3 сек. При HTTP 429 — ждать 30 сек, retry. Максимум 15 встреч за прогон (защита от cost-spike).

### 2c. Summary
5-10 предложений: о чём говорили, какие решения, что осталось открытым. **Без транскрипта.** Никакого voice-print, just facts.

### 2d. Commitments

Извлечь обязательства, формат каждого:
```
{
  "title": "Доделать N-checklists prototype",       # speaking name, не код
  "owner": "Sam Davis",                             # full name
  "for_whom": "<Owner>",                              # full name
  "said_at": "2026-05-03",                          # дата встречи
  "meeting": "1:1 Sam Davis",                       # meeting title
  "due": "2026-05-15" | null,                       # ISO date или null
  "quote": "ок, я к концу мая доделаю prototype"    # точная цитата из транскрипта
}
```

**Правила извлечения:**
- Только **явные** обязательства: «I will / я сделаю / к среде сделаем». Не «было бы хорошо», не «может быть».
- **Quote verification:** если цитата не находится в транскрипте дословно (50%+ token overlap) — пропустить commitment.
- Owner / for_whom — только реальные имена участников встречи. Никаких «команда», «мы».
- <Owner> → других + другие → <Owner>. Обязательства между третьими лицами — игнор.

### 2e. Запись `wiki/meetings/<yesterday>/<slug>.md`

```markdown
# <meeting title>
**Дата:** YYYY-MM-DD HH:MM-HH:MM · **Участники:** <full names>

## Summary
<5-10 предложений>

## Commitments

**<Owner> → <person>:**
- <title> → due YYYY-MM-DD (или «без срока»)

**<person> → <Owner>:**
- <title> → due YYYY-MM-DD
```

Если commitments нет — секция «## Commitments\n\n_(нет явных обязательств)_».

---

## Шаг 3 — merge в `wiki/commitments/live.md`

### 3a. Чтение
```
read wiki/commitments/live.md
```
Если файла нет — создать скелет (см. ниже). Если есть — распарсить 3 секции.

### 3b. Структура файла (sectional)

```markdown
# Обязательства <Owner> — live

> Регенерируется ежедневно из транскриптов Granola.
> Обновлено: YYYY-MM-DD HH:MM

---

## 🔴 Просроченные (N)

### <speaking title>
**Кто:** <owner> → <for_whom> · **Сказано:** YYYY-MM-DD (<meeting>) · **Срок:** YYYY-MM-DD

> «<quote>»

---

## ⏳ Открытые (N)

[аналогично]

---

## ✅ Недавно закрытые (last 14d, N)

### <title>
**Кто:** <owner> → <for_whom> · **Закрыто:** YYYY-MM-DD

> «<quote>»
```

### 3c. Идентификатор обязательства

`identifier = (title_lowercase, owner, said_at)`. Match по этому tuple — fuzzy на title (LLM judgment, не строгое совпадение строки).

### 3d. Логика merge

Для каждого нового commitment из шага 2d:
- Если совпадает с существующим (любая секция) → skip (уже трекается)
- Иначе → добавить в `## ⏳ Открытые`

Для каждого существующего открытого:
- Если `due < yesterday` и не в «просроченных» → переместить в `🔴 Просроченные`
- Если в новых meeting summary видим явное закрытие («сделано», «closed», «reviewed in person») → переместить в `✅ Недавно закрытые`, добавить **Закрыто:** дата

Для `✅ Недавно закрытые`:
- Если `closed_at < today - 14d` → удалить полностью (out of window)

### 3e. Запись
Перезаписать `wiki/commitments/live.md`. Обновить счётчики `(N)` в заголовках секций. Обновить `Обновлено:` строку.

---

## Шаг 4 — обновить person-cards

Итерируем объединение:

- **Каждый non-<Owner> attendee** обработанных в Шаге 2 встреч с `@<your-org>.com` email (внешние домены типа `@gmail.com` — пропустить).
- **Каждый человек, у кого появились/изменились обязательства** (<Owner> side или their side).

Цель: чтобы у любого сотрудника, с которым <Owner> встречался, был профайл-skeleton — даже если obligations пусто. Это нужно для on-demand `/staff` запросов («что по X?»).

### 4a. Slug

- Если Granola отдаёт реальное `FirstName LastName` display → `name.lower().replace(" ", "_")` → `arsen_duztapanyan`, `kara_sutton`.
- Если Granola отдаёт только email-handle display (например `Aduztapanyan`, `Ngoldberg`) → slug = email handle lowercased → `aduztapanyan.md`, `ngoldberg.md`. Display name в файле = `<First-letter>. <CapitalizedHandle>` (например `# N. Goldberg`). Поле `## 🏢 Контекст (manual)` остаётся `_(заполняется <Owner>)_` чтобы он позже подменил slug + название на каноничные.

### 4b. Файл
`wiki/people/<slug>.md`.

**Случай 1 — файла нет:** создать полный скелет (см. ниже).

**Случай 2 — файл есть, маркеры `<!-- BEGIN AUTO: commitments -->` есть:** перезаписать только между маркерами (шаг 4c).

**Случай 3 — файл есть, но маркеров commitments нет:** append в конец файла блок:
```markdown

<!-- BEGIN AUTO: commitments -->
## 📝 Обязательства
<!-- END AUTO: commitments -->
```
Затем записать содержимое между маркерами (шаг 4c). **Существующие manual `## Обязательства` секции не трогаем** — они остаются для <Owner> как ручные заметки до тех пор, пока он сам не удалит.

**Скелет (для Случая 1):**

```markdown
# <Full Name>
*<role>.* Обновлено: YYYY-MM-DD

## 🏢 Контекст (manual)
_(заполняется <Owner>)_

<!-- BEGIN AUTO: commitments -->
## 📝 Обязательства
<!-- END AUTO: commitments -->

<!-- BEGIN AUTO: jira_hypothesis -->
## 🎯 Jira Hypothesis
<!-- END AUTO: jira_hypothesis -->

<!-- BEGIN AUTO: confluence_activity -->
## 📑 Confluence Activity (last 30d)
<!-- END AUTO: confluence_activity -->

<!-- BEGIN AUTO: slack_signals -->
## 💬 Slack signals (last 7d)
<!-- END AUTO: slack_signals -->
```

### 4c. Между маркерами `<!-- BEGIN AUTO: commitments -->` и `<!-- END AUTO: commitments -->`

Перезаписать содержимое целиком на:

```markdown
## 📝 Обязательства

**<Owner> → <name> (<N> open):**
- YYYY-MM-DD → <title> → due YYYY-MM-DD<sup> (просрочено)</sup>

**<name> → <Owner> (<N> open):**
- YYYY-MM-DD → <title> → due YYYY-MM-DD
```

Если 0 открытых с обеих сторон — оставить пустую секцию `## 📝 Обязательства\n\n_(открытых нет)_`.

**Контракт маркеров:**
- Между `<!-- BEGIN AUTO: commitments -->` и `<!-- END AUTO: commitments -->` — переписать целиком
- Вне маркеров — **не трогать ни одного байта**
- Другие auto-секции (`jira_hypothesis`, `confluence_activity`, `slack_signals`) — другие routine, не трогать

---

## Шаг 5 — мини-QA перед commit

Прогнать чек-лист по всем тронутым файлам. Любой фейл → НЕ коммитить, log в Output `QA failed: <check> — <details>`, abort (изменения остаются в working tree, <Owner> разберётся вручную).

1. **`commitments/live.md` parsable:** все 3 секции на месте (`## 🔴 Просроченные`, `## ⏳ Открытые`, `## ✅ Недавно закрытые`), счётчики `(N)` в заголовках, строка `Обновлено:` обновлена. Сломанная структура → фейл (см. edge case про manual edit ниже).
2. **Owner / for_whom — реальные имена:** в новых commitments не должно быть строк «команда», «мы», «team», «we», `<name>` (буквальный плейсхолдер), пустых имён. <Owner> должен фигурировать как «<Owner>».
3. **Маркеры person-cards целы:** для каждого тронутого `wiki/people/<slug>.md` — пара `<!-- BEGIN AUTO: commitments -->` ... `<!-- END AUTO: commitments -->` существует, не дублирована, не пересекается с другими auto-секциями (`jira_hypothesis`, `confluence_activity`, `slack_signals`).
4. **Quote verification compliance:** в Output должно быть `quotes_verified: M/M` (все commitments прошли), либо `M/N` с явным списком пропущенных meetings. Если `M < N` без логирования — фейл (значит quote-verify не отработал).

---

## Шаг 6 — commit + push

```bash
git add wiki/commitments/live.md wiki/meetings/<yesterday>/ wiki/people/*.md
git commit -m "meetings-ingest <yesterday>: N meetings, M new commitments, K closed"
git push origin main
```

Если `git diff --cached --quiet` (нет изменений) — skip commit, выйти с сообщением «no changes».

---

## Output (что вывести в результате routine)

```
Meetings: <N> processed (<X> skipped: no transcript / already done)
New commitments: <M>
Closed: <K>
Newly overdue: <O>
Persons updated: <P> (of which <Q> new profile skeletons)
Commit: <sha> | "no changes"
```

---

## Ошибки и edge cases

- **Granola rate limit (429):** wait 30s, retry. Если 3 фейла подряд — abort, оставить partial commit, запостить warning.
- **Транскрипт пустой / <100 слов:** skip встречу, в meetings/-файле write «_(транскрипт недоступен)_».
- **Quote verification failed для всех commitments встречи:** записать meeting summary, но без commitments секции. Не блочить.
- **Невозможно распарсить `commitments/live.md` (manual edit сломал секции):** abort с понятным сообщением, **не перезаписывать**.

---

## Что НЕ делать

- Не писать в `wiki/people.md` (hierarchy, manual)
- Не писать в `wiki/architecture.md` / `CLAUDE.md` (контракты, manual)
- Не вызывать Anthropic API напрямую — только claude.ai inference внутри routine
- Не трогать `data/`, `lib/`, `*.py` файлы — это legacy, удаляются
- Не выдумывать commitments которых нет в транскрипте (zero-shot фантазии)
