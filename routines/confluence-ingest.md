# Routine: confluence-ingest

> Block 2 of agent-first Leader OS. Read latest reports from 15 Confluence cluster folders → distil + write wiki state.
> Cron: daily 04:40 UTC (before slack-pulse @ 04:45, jira-discovery @ 04:50, daily-brief @ 05:00).
> Connector: **Atlassian Rovo** (Confluence). Repo: `<your-github>/<your-repo>`.

---

## Цель

Для каждого из 16 кластеров (CPO scope) найти свежий отчёт в Confluence → извлечь функции / сигналы / риски для <Owner> / эскалации → обновить:

1. `wiki/reports/<slug>.md` — per-cluster профайл (overwrite)
2. `wiki/risks/<YYYY-MM>.md` — monthly accumulator (append-with-dedup)
3. (MVP skip) `wiki/clusters/<slug>.md`, `wiki/people/<slug>.md` 📑 секция — позже

---

## 16 кластеров (config/reports.yaml)

> **Замени на свой scope.** Source of truth — `config/reports.yaml`. Список ниже — иллюстративный.

```
<Cluster A>, <Cluster B>, <Cluster C>, ...
```

Пример (CPO-style scope, R&D + Product): `Product Summary, Product Management, Design, Data Analytics, User Research, Bookkeeping Cluster, TaxPrep Cluster, FirmOS Cluster, ...` — 10-20 кластеров оптимально.

`config/reports.yaml` — source of truth. Каждая запись имеет `confluence_folder_id` (где искать страницы), `confluence_space_id`, `owner_name/email`, `template_type`.

Slug: `sub_department.lower().replace(" ", "_").replace("&", "").replace("__", "_")`. Examples: `Growth & Billing Cluster` → `growth_billing_cluster`, `Mobile` → `mobile`, `Product Summary` → `product_summary`.

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```
`today = date -u +%F`. `current_month = date -u +%Y-%m`.

Read `config/reports.yaml` (use Python `yaml` if available, else parse manually — это plain yaml).

---

## Шаг 1 — для каждого кластера найти latest report

Для каждой записи в yaml (sequential, 1с между MCP-вызовами; Atlassian Rovo rate-limits):

  **(a)** Atlassian MCP — найти страницы в `confluence_folder_id`. Tool: `Search pages` or similar. Filter: тип «page», parent = folder_id, sort by `lastModified` desc, limit 5. Если MCP не позволяет filter by parent — fallback: `Search Confluence` с CQL `space="<space_id>" AND parent="<folder_id>" ORDER BY lastModified DESC`.

  **(b)** Из top-5 выбрать latest **report-style** страницу. Эвристика заголовка: содержит дату (YYYY-MM-DD или похоже), или слово "Report"/"Weekly"/"Biweekly" + recent. Если не уверен — выбери страницу с `lastModified` ≥ today-14d. Если ни одной свежей — skip кластер, log в отчёт.

  **(c)** Сравни с `wiki/reports/<slug>.md` (если есть): прочитай первую строку «Last source: <page_id>, <date>». Если совпадает — пропусти кластер (отчёт не обновлялся). Если разный page_id или date — продолжай.

  **(d)** Atlassian MCP `Get page` или `Read page` с page_id. Получи title, body (storage format / ADF / plain), lastModified, author.

---

## Шаг 2 — извлечь содержимое отчёта

Из тела страницы (text content, без форматирования) извлеки 4 секции:

- **Функции** (что делает команда сейчас) — 3-5 буллетов
- **Сигналы** (что меняется, что проблемно) — 3-7 буллетов
- **Риски для <Owner>** (cross-team blockers / стратегические концерны / нужны решения от CPO) — 0-5 буллетов
- **Эскалации** (cross-functional asks, нужно немедленно решить) — 0-3 буллета

**Native extraction** (claude.ai inference, не LLM API call). Не выдумывай — если в отчёте нет «рисков для <Owner>», секция пустая.

---

## Шаг 3 — записать `wiki/reports/<slug>.md`

Перезаписать целиком:

```markdown
# <Cluster Name>

**Owner:** <owner_name> (<owner_email>) · **Department:** <department>
**Last source:** [<page_title>](<page_url>) · обновлено <lastModified> by <author>
**Обработано:** <today>

---

## 🔧 Функции
- <bullet>
[...]

## 📡 Сигналы
- <bullet>
[...]

## 🚨 Риски для <Owner>
- <bullet>
[...]
_(если нет — `_рисков нет_`)_

## ⚡ Эскалации
- <bullet>
[...]
_(если нет — `_эскалаций нет_`)_

---

## История обработки

| Дата | Source page | Обнаружено рисков |
|------|-------------|-------------------|
| <today> | <page_title> (<lastModified>) | <N_risks> |
| <prev> | ... | ... |
```

**История:** Read existing file (если есть), извлеки таблицу истории, добавь today-строку (replace if same date). Limit 30 rows.

---

## Шаг 4 — append risks в `wiki/risks/<YYYY-MM>.md`

Mode: **append-with-dedup**.

  **(a)** Read `wiki/risks/<current_month>.md`. Если файла нет — create skeleton:
  ```markdown
  # Risks & Escalations — <month_human> <YYYY>

  > Append-only за месяц. Новый файл с 1-го числа.
  > Обновлено: <today> HH:MM

  ---

  ## 🚨 Risks

  ## ⚡ Escalations
  ```

  **(b)** Распарси существующие entries (`### <title>` под `## 🚨 Risks` и `## ⚡ Escalations`).

  **(c)** Для каждого риска из шага 2: если `### <title>` уже есть в файле → skip (dedup по точному заголовку). Иначе append в `## 🚨 Risks` секцию:
  ```markdown
  ### <Title риска (1 строка)>
  **Кластер:** <Cluster Name> · **Источник:** [<page_title>](<page_url>) · **Появилось:** <today>

  <2-3 предложения о сути риска. Что блокирует, что нужно от <Owner>.>

  ```

  **(d)** Аналогично для эскалаций — в `## ⚡ Escalations`:
  ```markdown
  ### <Title эскалации>
  **Кластер:** <Cluster Name> · **Owners:** <owner_name> · **Появилось:** <today>

  <Описание.>
  ```

  **(e)** Update `Обновлено:` в header.

---

## Шаг 5 — commit + push

```bash
git add wiki/reports/ wiki/risks/
git diff --cached --quiet && echo "no changes" || git commit -m "confluence-ingest <today>: <N> clusters processed, <R> new risks, <E> escalations" && git push origin main
```

---

## Output (отчёт)

```
Clusters processed: <N>/15 (<X> skipped: no fresh page / not modified)
Pages fetched: <P>
Risks extracted: <R> (<N> new appended)
Escalations: <E> (<NE> new)
Reports written: <RW>
Commit: <sha> | no changes
```

---

## Constraints

- **No Python pipelines.** No `confluence_reports.py`, no Anthropic API call.
- **1-2 sec между Atlassian MCP-вызовами.** Rate limit aggressive.
- **Read-only на Confluence** — никаких write-tools (никаких комментариев, новых страниц).
- **Risks dedup по точному заголовку** — если manual edit в risks файле сделал заголовок чуть другой, появится дубль. OK для MVP.
- **Не трогать legacy `wiki/risks.md`** (single-file) — оставлен как есть, daily-brief auto-fallback переключится на новый `wiki/risks/<month>.md`.
- **Не создавать `wiki/clusters/<slug>.md` или `wiki/people/<slug>.md` 📑 секции** — это v2.
- **16 кластеров — НЕ расширять.** Если кому-то нужен новый — добавить в config/reports.yaml.
- **All output in Russian** (headers, comments). Bullets могут быть на языке источника.

---

## Edge cases

- **Folder пустой / нет recent pages:** skip кластер, log как «no fresh page».
- **Confluence MCP не находит страницу по ID:** retry once, потом skip.
- **lastModified старше 14 дней:** все равно обработай (отчёт может быть редкий, biweekly), но пометь в meta.
- **Body parsing failed (странный формат):** пропустить content-extraction, сохранить только meta + log.
- **`wiki/risks/<month>.md` сломан manual-edit:** abort, не перезаписывай, сообщи в отчёте.
