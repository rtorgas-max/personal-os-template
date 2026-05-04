# Routine: pre-meeting-scheduler

> Replaces 144-runs/day pre_meeting_brief polling. Single morning fire → Slack pre-schedules all today's briefs.
> Cron: daily 06:00 UTC. Connectors: **Google Calendar**, **Granola**, **Slack** (read + Schedule message).
> Repo: `<your-github>/<your-repo>`.

---

## Идея

Утром один прогон:

1. Берём сегодняшний календарь <Owner> из Google Calendar MCP
2. Для каждой встречи строим бриф (контекст из commitments/live.md + Granola past meetings + jira_hypothesis)
3. **Slack `Schedule message`** на `meeting_start - 30 min` → DM прилетает за 30 минут до встречи

**Cost:** 1 routine + N Schedule message calls вместо 144 прогонов поллинга.

**Trade-offs:**
- Встречи добавленные/изменённые после 06:00 UTC — пропустим (acceptable; можно потом добавить hourly catch-up).
- Отменённые встречи — бриф всё равно прилетит (минор; user-level cancel).
- DM запланированы заранее — нельзя отменить если встреча отменилась (Slack `chat.deleteScheduledMessage` есть, но MVP не использует).

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```

`today = date -u +%F`. `roman_slack_user_id = <YOUR_SLACK_USER_ID>`.

---

## Шаг 1 — список встреч на сегодня

Google Calendar MCP: список events за `today` (00:00 UTC … 23:59 UTC) для <Owner>. Поля: `start`, `end`, `summary`, `attendees`, `description`, `id`.

**Фильтры (skip):**
- All-day events (нет точного времени)
- События где <Owner> = единственный участник (личное)
- События с `attendees.length < 2`
- События с `attendees.length > 8` (skip-сессии / large all-hands — не нужны брифы)
- События статус `cancelled`
- Cобытия начинающиеся раньше now+10min (уже не успеем; такие skip)

Если 0 встреч → отчёт «no meetings today», exit 0.

---

## Шаг 2 — собрать бриф для каждой встречи

Для каждой встречи (sequentially):

### 2a. Участники

`attendees[].email` → определить кто из них **non-<Owner>**. Резолвить email → имя + slug:
- Если email match с известным slug в `wiki/people/<slug>.md` (берёт frontmatter или header) — использовать
- Иначе использовать `email.split('@')[0].replace('.', '_')` как fallback slug

### 2b. Past meetings (Granola)

Granola MCP `query_granola_meetings` или `list_meetings` с фильтром по participant email — top 3 встречи с этим же составом за last 30d (исключая сегодняшнюю). Для каждой получить только `summary` (НЕ get_meeting_transcript, экономим rate limit). Если есть `wiki/meetings/<date>/<slug>.md` — лучше прочитать оттуда (агент-first).

### 2c. Open commitments

Read `wiki/commitments/live.md`. Filter секции `🔴 Просроченные` + `⏳ Открытые` — взять entries где owner или for_whom = один из участников.

### 2d. Jira hypothesis (optional)

Если кто-то из участников = tracked PM (см. список в `wiki/jira_hypothesis/tracker.md` или TRACKED_PMS из routines/jira-discovery.md), читай `wiki/jira_hypothesis/<slug>.md` — top 3 застрявших гипотезы.

### 2e. Person card context

Для каждого участника читай `wiki/people/<slug>.md` (если есть) — секцию `## 🏢 Контекст (manual)` (manual block <Owner>'а с заметками 1-1 etc).

---

## Шаг 3 — собрать DM-бриф

Slack mrkdwn format:

```
🎯 *Pre-meeting brief — <meeting title>*
*Время:* <HH:MM-HH:MM UTC> · *Участники:* <names without <Owner>>

*🏢 Контекст по людям*
[per participant — 1-2 предложения из 🏢 Контекст secций people cards]

*📜 Прошлые встречи (last 30d)*
- <YYYY-MM-DD> — <meeting title> — <1-line summary>
[max 3]

*📝 Открытые обязательства*
[<Owner> → them / them → <Owner> из live.md, due date]
_(если 0 — `_открытых нет_`)_

*🎯 Jira Hypothesis (если PM)*
- [<TICKET-KEY>] — <summary> — <X> дн. в <stage>, score <total>/5
[max 3]

*💡 Что обсудить (suggestion)*
[1-3 буллета — что <Owner> может поднять, основываясь на signals выше]
```

Если все секции пустые (новый человек, без прошлого) — все равно отправить с заголовком + «новый контакт, без прошлого контекста».

---

## Шаг 4 — Schedule message в Slack

Для каждого собранного брифа:

`post_at = meeting_start_unix - 30*60` (30 минут до встречи).

Если `post_at < now + 60` (встреча уже скоро или прошла окно) → use `post_at = now + 60` (через минуту — все равно полезно).

Slack MCP `Schedule message`:
- channel: `<YOUR_SLACK_USER_ID>`
- text: composed brief
- post_at: unix timestamp

**PRINT raw response каждого Schedule message call** для diagnostics.

Если ответ ошибка — log в отчёт, не abort (продолжай для остальных).

---

## Шаг 5 — архив (optional, для трассировки)

Write `wiki/digests/pre-meeting-<today>.md`:

```markdown
# Pre-meeting briefs — <today>

> Запланировано <N> брифов. Каждый улетит за 30 мин до встречи.

---

## <Meeting 1 title>
**Время:** HH:MM UTC · **Scheduled at:** HH:MM UTC · **Slack scheduled_message_id:** <id>

[brief content]

---

[next meeting]
```

Если 0 встреч — не создавать.

---

## Шаг 6 — commit + push

```bash
git add wiki/digests/pre-meeting-<today>.md
git diff --cached --quiet && echo "no changes" || git commit -m "pre-meeting-scheduler <today>: <N> briefs scheduled" && git push origin main
```

---

## Output (отчёт)

```
Today's meetings: <N> (skipped: <S> all-day/single/large/cancelled)
Briefs composed: <C>
Slack scheduled: <S> (<F> failed: <reasons>)
Archive: wiki/digests/pre-meeting-<today>.md
Commit: <sha> | no changes
```

---

## Constraints

- **No Anthropic API.** Native composition в routine inference.
- **No Python.** No `pre_meeting_brief.py`, no `pre_meeting_brief_agent.py`.
- **DM only to `<YOUR_SLACK_USER_ID>`.**
- **1s между MCP-вызовами** (особенно Granola — rate-limit aggressive).
- **Cap 10 встреч/прогон** (защита от cost spike в случае packed календаря).
- **Don't fetch Granola transcripts** — только meeting metadata + summary из `wiki/meetings/`. Transcripts — слишком дорого.
- **Output Russian** (headers, suggestions). Names — as in source (English, etc.).

---

## Edge cases

- **Не нашлось past meetings:** секция «Прошлые встречи» = `_впервые встречаемся_`.
- **Granola rate-limited:** skip past-meetings секцию, продолжай со встречей.
- **Calendar event без attendees field:** skip встречу (1:1 без записи).
- **Two meetings same time (parallel):** оба бриф'а scheduled — <Owner> сам решит куда идёт.
- **Meeting >30min от now на момент prog'а:** schedule на `start - 30min`. Если ≤30min — schedule на `now+1min`.
- **Cancelled meeting после schedule:** бриф все равно прилетит (MVP). v2: hourly catch-up + delete scheduled.
