# Routine: daily-brief

> Block 5 of agent-first Leader OS. Composes morning DM from wiki state + sends to <Owner>.
> Cron: daily 05:00 UTC. Connector: **Slack** (Send message, Read).
> Repo: `<your-github>/<your-repo>`.

---

## Цель

Каждое утро в 05:00 UTC собрать дайджест из 4 секций → отправить в Slack DM <Owner> → заархивировать в `wiki/digests/<today>.md`.

**Никаких Anthropic API**, никакого Python. Routine читает уже подготовленный wiki state (от Block 1-4), форматирует, шлёт.

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```

`today = date -u +%F`. `roman_slack_user_id = <YOUR_SLACK_USER_ID>`. `current_month = date -u +%Y-%m`.

Если `wiki/digests/<today>.md` уже существует → запуск был сегодня, **выйти без действий** (create-once режим).

---

## Шаг 1 — собрать секции

### 1a. ☀️ Сегодняшние обязательства

Read `wiki/commitments/live.md`. Извлечь:
- Все из `## 🔴 Просроченные` (без лимита)
- Из `## ⏳ Открытые` те, у которых `**Срок:** YYYY-MM-DD` ≤ today (включая «без срока» — пропустить)

Каждое: `<title> (<owner> → <for_whom>, due YYYY-MM-DD)`. Если 0 → секция: `_открытых на сегодня нет_`.

### 1b. 🚨 Риски в этом месяце

**Источник в порядке приоритета:**
1. `wiki/risks/<current_month>.md` (новый формат, Block 2)
2. `wiki/risks.md` (legacy, fallback)

Из последнего digest (`wiki/digests/<previous>.md` — самый свежий до today) собрать список заголовков рисков уже показанных. Из текущего файла рисков взять те, **чьи заголовки не показывались** (dedup по `### <title>`). Лимит 5-10.

Если файла рисков нет — пропустить секцию полностью.

### 1c. 📡 Slack pulse — top 10

**Источник:**
1. `wiki/pulse/slack.md` (Block 3, MVP)
2. `wiki/slack_pulse.md` (legacy, fallback)

Прямой dump первых 10 entries (или сколько есть). Если файла нет — секция: `_Slack pulse не готов (Block 3 ещё не мигрирован)_`.

### 1d. 🔬 Jira Discovery — гипотезы сегодня

**Источник:**
1. `wiki/pulse/jira.md` (Block 4, MVP)
2. `wiki/jira_hypothesis/tracker.md` (fallback) — взять секцию «🔥 Top stuck» или «Today» если есть

Если ничего нет — секция: `_Jira Discovery не готов_`.

---

## Шаг 2 — собрать DM

```
☀️ Daily Brief — <today>

*1. Обязательства на сегодня*
[1a]

*2. 🚨 Риски в этом месяце (новые)*
[1b или skip если пусто]

*3. 📡 Slack pulse — top 10*
[1c]

*4. 🔬 Jira Discovery*
[1d]

—
wiki: <https://github.com/<your-github>/<your-repo>/tree/main/wiki>
```

Формат — Slack mrkdwn (звёздочки для bold, `<url|text>` для ссылок). Ограничение длины DM: ~40k символов, обычно влезает легко.

---

## Шаг 3 — мини-QA перед отправкой DM

Прогнать чек-лист по собранному тексту из шага 2. Любой фейл → НЕ отправлять DM, лог в Output `QA failed: <check> — <details>`, выйти (архив тоже не пишем — иначе завтра подумаем что digest был).

1. **Заголовок = today (UTC):** первая строка содержит `<today>` в формате `YYYY-MM-DD` ровно от `date -u +%F`. Ошибка date — фейл.
2. **Recipient = <Owner>:** target channel в шаге 4 ниже = `<YOUR_SLACK_USER_ID>` (хардкод), никаких других user_id / каналов.
3. **Не все 4 секции пустые одновременно:** если все 4 показывают «нет / не готов / пусто» — заменить весь body на `_Спокойное утро — нет hot items._` (см. edge case ниже). Это не фейл, а explicit branch.
4. **Slack pulse секция содержит permalinks** (если pulse файл существовал и не «спокойный день»): хотя бы один `https://<your-org>.slack.com/archives/` в секции 3. Если pulse есть, но permalinks нет — фейл (форматирование сломалось).

---

## Шаг 4 — отправить DM

Slack MCP: `Send message`
- channel: `<YOUR_SLACK_USER_ID>` (<Owner>'s user ID — Slack резолвит в DM)
- text: содержимое из шага 2

Если ошибка — log error в отчёт, продолжить (digest всё равно архивируем).

---

## Шаг 5 — архив

Write `wiki/digests/<today>.md`:

```markdown
# Daily Digest <today>

> Отправлен в Slack DM <Owner> в <HH:MM> UTC.

---

## ☀️ Обязательства на сегодня
[1a]

## 🚨 Риски в этом месяце
[1b или _нет новых_]

## 📡 Slack pulse — top 10
[1c]

## 🔬 Jira Discovery
[1d]
```

---

## Шаг 6 — commit + push

```bash
git add wiki/digests/<today>.md
git diff --cached --quiet && echo "no changes" || git commit -m "daily-brief <today>" && git push origin main
```

---

## Output (отчёт)

```
QA: pass | failed:<check> | branch:quiet_morning
DM sent: yes/no (<error if no>)
Digest archived: wiki/digests/<today>.md | aborted (QA)
Sections:
  - obligations: <N today / M overdue>
  - risks: <K shown / R total in month>
  - slack: <S items>
  - jira: <J items>
Commit: <sha> | no changes | aborted (QA)
```

---

## Edge cases

- **Все 4 секции пустые:** всё равно отправь DM с «Спокойное утро — нет hot items» + архивируй.
- **Slack MCP не вернул success:** не блочить, архив всё равно создать. Пометить в отчёте.
- **`commitments/live.md` сломан:** пропустить секцию 1a, продолжить остальные.

---

## Что НЕ делать

- Не вызывать Anthropic API — только claude.ai inference.
- Не пере­запускать если digest сегодня уже есть (create-once).
- Не редактировать `wiki/commitments/live.md` или другие producer-файлы — это consumer.
- Не отправлять DM в каналы кроме `<YOUR_SLACK_USER_ID>` (<Owner>'s DM).
