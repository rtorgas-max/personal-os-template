# Routine: slack-pulse

> Block 3 of agent-first Leader OS. Read tracked Slack channels → top-10 signals → `wiki/pulse/slack.md`.
> Cron: daily 04:45 UTC (before daily-brief at 05:00). Connector: **Slack** (read).
> Repo: `<your-github>/<your-repo>`.

---

## Цель

Каждое утро собрать срез из 10 «always» Slack-каналов (см. `wiki/slack_channels.md`) → выделить top-10 сигналов за последние 24 часа → перезаписать `wiki/pulse/slack.md`. Daily-brief (Block 5) читает этот файл в секцию 3.

**State mode:** overwrite (полный перезапись каждый прогон).

---

## Что считается «сигналом»

Включай:
- 🔴 **Decision pending** — обсуждение без owner / без deadline
- ⚠️ **Conflict** — споры между командами/PM-ами без resolution
- 🎯 **Mention <Owner>** — `@<Owner>` или прямой вопрос <Owner>-у
- 🚨 **Blocker** — кто-то сказал «blocked», «can't proceed», «нужна помощь»
- ⏰ **Deadline at risk** — обсуждение что не успеваем
- 📊 **Critical incident** (in `#critical`, `#mon-production`, `#bugs`) — production issue

Исключай:
- Casual chat, мемы, congrats
- Resolved threads (есть явное «done», «merged», «shipped»)
- Single-message без обсуждения (если не mention <Owner>)

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```
`today = date -u +%F`. `yesterday = today - 1`.

---

## Шаг 1 — список каналов

Read `wiki/slack_channels.md`. Под секцией `## Мониторить постоянно (каждый прогон)` извлечь имена каналов из строк `### ##<name>` (двойной `##` — артефакт парсера, реально канал = `<name>` без префикса).

Каналы (10): `critical`, `design_team`, `product_team`, `analytics_general`, `product_research`, `research_results_and_insights`, `area_ai`, `area_growth`, `analytics_team`, `product_research_team`.

---

## Шаг 2 — собрать сообщения

Для каждого канала из шага 1 (sequentially, 1с между MCP-вызовами):

  **(a)** Slack MCP `Search channels` с query = имя канала → получить `channel_id` (формат `Cxxxxx`). Cache mapping в памяти.

  **(b) Pinned messages (curated highlights).** Slack Web API `pins.list` через `curl -H "Authorization: Bearer $SLACK_BOT_TOKEN" "https://slack.com/api/pins.list?channel=<channel_id>"`. Каждое запиннутое сообщение, у которого `created` ≥ today-7d (свежее) ИЛИ `message.ts` ≥ today-7d → автоматом тег `pinned=true`, score = 3 (запиннено = курировано человеком). Если `$SLACK_BOT_TOKEN` пуст — skip enrichment, log в отчёт.

  **(c)** Slack MCP `Read channel messages` с `channel_id` и фильтром по времени `last 24h` (или 48h если канал тихий). Limit 100 messages.

  **(d)** Группировать по threads (root + replies). Один thread = один потенциальный сигнал. Если thread root уже встретился в шаге (b) с `pinned=true` — слить, сохранить score 3.

---

## Шаг 3 — классификация

Для каждого thread определи:
- **Signal score** (0-3): 0=noise, 1=worth glancing, 2=worth attention, 3=must-read for <Owner>
- **Type:** `decision_pending | conflict | mention_roman | blocker | deadline_risk | critical_incident | pinned`
- **Status:** `unresolved | resolved | resolved_in_thread`

**Pinned override:** thread с `pinned=true` (из шага 2b) → score = 3 без переоценки, type = `pinned` (если другой не очевиден).

**Отбор top-10:**
- Сначала **Must-read** = все threads со score 3 (decisions для <Owner> + pinned + critical incidents).
- Затем **FYI** = добор до 10 из score 1-2 (свежее > старее как tie-breaker).
- Score 0 (noise) — никогда не включать, даже ради круглой цифры.
- Если score-3 уже >10 — включить все, FYI пустой, итог >10 (не урезать важное).

---

## Шаг 4 — резолв имён

Собрать `unique_user_ids` из всех threads top-10 (root + replies). Для каждого:
- Если `<YOUR_SLACK_USER_ID>` → подставить «<Owner>» (хардкод, без вызова).
- Иначе → Slack MCP `slack_read_user_profile(user_id=<U_ID>)`. Кэшировать в памяти на прогон (1 вызов на ID, повторы — из кэша).
- Из ответа взять `real_name` или `display_name` (приоритет real_name). Если оба пусты или вызов упал → подставить `<U_ID>` как fallback и log в Output.

TODO в шапку файла больше не пишем — режим: либо имя резолвится, либо честно остаётся `<U_ID>`.

---

## Шаг 5 — формат `wiki/pulse/slack.md`

Перезаписать целиком:

```markdown
# Slack Pulse — <today>

> Срез сигналов из 10 always-каналов за последние 24 часа.
> Регенерируется ежедневно. Источник: Slack MCP + `pins.list`.
> Обновлено: <today> HH:MM UTC

---

## 🔥 Must-read (<N>)

### <Краткий заголовок сигнала, 5-10 слов> [Score 3 · type]
- **Канал:** #<name>
- **Кто:** <Full Name>, <Full Name>
- **Что:** <2-3 предложения о сути обсуждения, без воды>
- **Действие:** <что <Owner> может сделать — 1 строка, или «monitor» если просто наблюдать>
- **Permalink:** <https://<your-org>.slack.com/archives/<channel_id>/p<ts>>

### <следующий must-read>
[аналогично]

---

## 👀 FYI (<M>)

### <Заголовок> [Score 2 · type]
- **Канал:** #<name>
- **Кто:** <Full Name>
- **Что:** <1-2 предложения>
- **Permalink:** <url>
```

**Правила секций:**
- **Must-read** = все score 3. Если их 0 — секция: `_Сегодня без must-read._`
- **FYI** = score 1-2, добор до общего total = 10 (если есть). Если общий total ≥ 10 за счёт must-read — FYI можно пустить.
- **Если total = 0** → весь файл = «# Slack Pulse — <today>\n\n_Спокойный день. Сигналов выше score 1 не найдено._\n».
- **Никогда не включать score 0** ради круглой цифры (см. шаг 3).

---

## Шаг 6 — мини-QA перед commit

Перед `git add` прогнать чек-лист по сгенерённому `wiki/pulse/slack.md`. Любой фейл → НЕ коммитить, log в Output `QA failed: <check> — <details>`, abort (старый файл остаётся нетронут).

1. **<Owner> as «<Owner>»:** grep по тексту — `<YOUR_SLACK_USER_ID>` не должен встречаться нигде. <Owner> всегда подписан как «<Owner>».
2. **Permalinks валидны:** каждая строка `**Permalink:**` начинается с `https://<your-org>.slack.com/archives/C` и содержит `/p<digits>`. Битый permalink (нет `ts`, не та доменная зона) — фейл.
3. **Score-инфляция:** если в Must-read >7 entries и FYI пуст — sanity-check (вероятно ложно высокие score). Не abort, но добавить в Output warning `score_inflation_suspected`.
4. **Структура:** оба заголовка `## 🔥 Must-read` и `## 👀 FYI` присутствуют (либо явный «спокойный день» fallback на весь файл).

---

## Шаг 7 — commit + push

```bash
git add wiki/pulse/slack.md
git diff --cached --quiet && echo "no changes" || git commit -m "slack-pulse <today>: <N> signals" && git push origin main
```

---

## Output

```
Channels read: <N>/10 (<X> errored)
Threads scanned: <T>
Pinned fetched: <P> across <C> channels
Names resolved: <R>/<U> (cache hits: <H>)
Signals: must-read=<M>, fyi=<F>, total=<T>
QA: pass | failed:<check> | warn:<warning>
Commit: <sha> | no changes | aborted (QA)
```

---

## Ошибки и edge cases

- **Канал не найден через Search channels:** skip, продолжи.
- **Read channel messages вернул 0:** канал тихий, skip.
- **Permission error на канале:** skip, log в отчёт.
- **Все каналы errored:** abort с понятным сообщением, не перезаписывай существующий `pulse/slack.md`.

---

## Что НЕ делать

- Не читать каналы вне allowlist (10 «always»).
- Не писать в `wiki/people/<slug>.md` (💬 секция) — это будет в v2 routine, пока MVP.
- Не вызывать Anthropic API.
- Не slow loops без rate limit (1с между MCP вызовами).
- Не кешировать messages между прогонами — каждый раз свежий read.
