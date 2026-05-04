# Setup — Personal OS Template

> Пошаговый гайд развёртывания. Время: ~2-3 часа активной работы.
> Финальный результат: ежеутренний Slack DM-дайджест, pre-meeting briefs за 30 мин до встреч, on-demand `/staff` chief-of-staff.

## Архитектура (1 картинка)

```
Источники данных                Producers (cloud)              Output
─────────────────                ──────────────────              ──────
Granola (transcripts)   ───┐
Slack (channels, DMs)   ───┤   ┌─────────────────────┐    wiki/*.md (markdown)
Jira / Confluence       ───┼──▶│ 7 routines на       │───▶ + Slack DM <Owner>
Google Calendar         ───┘   │ claude.ai (cron)    │       (через Slack MCP)
                               │ MCP-коннекторы      │
                               └─────────────────────┘
```

**Никакого Anthropic API**, никакого локального cron, никакой БД. Wiki в git-репо = state. 7 routine-промптов на claude.ai = вся логика. Управление — через UI claude.ai → Routines.

---

## Шаг 1 — GitHub репо (5 мин)

1. Создай **приватный** репо `<your-github>/personal-os` (можно любое имя).
2. Форкни этот template ИЛИ склонь и push в свой репо:
   ```bash
   git clone https://github.com/rtorgas-max/personal-os-template.git personal-os
   cd personal-os
   git remote set-url origin https://github.com/<your-github>/personal-os.git
   git push -u origin main
   ```
3. Дай claude.ai routine **write-доступ** к репо: позже при создании routine укажешь URL и поставишь `allow_unrestricted_git_push: true` (через UI это галочка «Allow agent to push»).

---

## Шаг 2 — Claude.ai Connectors (5 мин)

В claude.ai → Settings → **Connectors** подключи (OAuth):

- **Granola** — для встреч-транскриптов (если используешь Granola)
- **Slack** — для DM-инбокса + пульса каналов
- **Atlassian Rovo** — для Jira + Confluence (если используешь Atlassian)
- **Google Calendar** — для pre-meeting scheduler

### ⚠️ Важно: Slack write-tools

В Slack connector → tool permissions поставь **«Always allow»** для:
- `Send message`
- `Schedule message`
- `Create canvas` (если используешь)

**Если оставишь «Needs approval» — routines в фоне фейлятся silently** (DM просто не приходит, агент при этом рапортует «Sent»). Это самый частый gotcha.

---

## Шаг 3 — Кастомизация (1 час)

Глобальный поиск и замена по всему репо. Используй любой редактор (VS Code: `Cmd+Shift+H`).

| Найти | Заменить |
|---|---|
| `<YOUR_SLACK_USER_ID>` | Твой Slack user_id (Slack profile → More → Copy member ID, формат `U02...`) |
| `<owner-email@example.com>` | Твой email |
| `<Owner Name>` | Твоё полное имя |
| `<Owner>` | Твоё имя или «я» |
| `<your-github>/<your-repo>` | Твой github слаг (например `john-doe/personal-os`) |
| `<your-org>.atlassian.net` | Твой Jira/Confluence URL prefix |
| `<your-org>.slack.com` | Твой Slack workspace URL |
| `<your-org>.com` | Твой email-домен |
| `<Your Company>` | Название компании |

### Кастомизация под зону ответственности

- **`config/reports.yaml.example` → `config/reports.yaml`** — список Confluence-кластеров. Открой example-файл, скопируй структуру, заполни 8-15 кластеров своей зоны (folder_id берётся из URL Confluence-папки).
- **`wiki/slack_channels.md.example` → `wiki/slack_channels.md`** — allowlist каналов. 8-12 каналов в секции «постоянно» — то что routine читает каждое утро.
- **`routines/jira-discovery.md` → `TRACKED_PMS`** — состав твоей команды (full names как в Jira). Если discovery не в Jira — пропусти эту routine целиком.
- **`wiki/people.md`** — иерархия команды (manual).

---

## Шаг 4 — Развернуть routines (30 мин)

В claude.ai → Customize → **Routines** → New для каждой из 7 routines.

Для каждой:
1. **Name** = имя routine (например `meetings-ingest`)
2. **Schedule (cron, UTC)** = из таблицы ниже
3. **Source** = `https://github.com/<your-github>/personal-os` + ✅ Allow agent to push
4. **MCP connectors** = укажи нужные (Granola/Slack/Atlassian/Calendar)
5. **Prompt** = paste содержимое `routines/<name>.md` (целиком, включая шапку)
6. **Save** → **Run now** (smoke test, 1-3 мин)

| # | Routine | Cron (UTC) | Connectors |
|---|---|---|---|
| 1 | `meetings-ingest` | `30 4 * * *` | Granola |
| 2 | `confluence-ingest` | `40 4 * * *` | Atlassian Rovo |
| 3 | `slack-pulse` | `45 4 * * *` | Slack |
| 4 | `jira-discovery` | `50 4 * * *` | Atlassian Rovo |
| 5 | `daily-brief` | `0 5 * * *` | Slack |
| 6 | `pre-meeting-scheduler` | `0 6 * * *` | Calendar + Granola + Slack |
| 7 | `wiki-lint` | `0 16 * * 1` | Slack |

Порядок важен: producer-ы (1-4) пишут wiki → composer (5) читает их → scheduler (6) использует календарь и архив meetings.

**Если что-то не запускается:** открой routine session log в claude.ai → смотри raw response от первого MCP-вызова. Самые частые причины:
- Slack write-tool на «Needs approval» (см. шаг 2)
- MCP-коннектор не привязан на уровне routine (account-level подключения не наследуются автоматом — иногда нужно явно прицепить в routine settings)
- Repo write-permission не дан routine

---

## Шаг 5 — Первые person cards (30 мин)

1. Открой `wiki/people.md` — заполни иерархию (manual).
2. Для 5-10 ключевых людей (manager, peers, ваши direct reports) создай `wiki/people/<slug>.md`:
   ```markdown
   # <Full Name>
   *<role>.* Обновлено: YYYY-MM-DD

   ## 🏢 Контекст (manual)
   - **Менеджер:** ...
   - **Кластер:** ...
   - **Email:** ...
   - **Фокус-темы:** ...
   - **Заметки 1:1:** ...
   ```
3. Routines сами добавят 4 auto-секции (📝 commitments, 🎯 jira_hypothesis, 📑 confluence_activity, 💬 slack_signals) на следующем прогоне между маркерами `<!-- BEGIN AUTO: ... -->`.

Для остальных attendees из встреч skeleton'ы создаст `meetings-ingest` автоматически на первом прогоне.

---

## Шаг 6 — Verify (15 мин)

Завтра утром (после 05:00 UTC):
- [ ] Slack DM от Slack-бота с дайджестом приехал?
- [ ] `wiki/digests/<today>.md` появился в репо?
- [ ] `wiki/commitments/live.md` обновлён?
- [ ] `wiki/pulse/slack.md` свежий?

Если что-то не прилетело — проверь session log соответствующей routine на claude.ai.

За 30 мин до первой встречи дня — pre-meeting brief должен прилететь в DM.

---

## Что меняется per-person

| Секция | Что подменить |
|---|---|
| Имя / email / Slack user_id | очевидно |
| TRACKED_PMS (jira-discovery) | твой состав команды |
| Confluence-кластеры | твоя зона ответственности |
| Slack каналы «always» | 8-12 каналов где сидят критичные сигналы |
| Hypothesis format | если discovery не в Jira — переписать routine под свой источник |
| Cron-времена | под свой timezone и режим работы |

---

## Anti-patterns (что НЕ делать)

- ❌ **Локальный cron + Python-скрипты.** Это путь, с которого template съехал. Болит maintain, ломается на API rate limits, deps протухают. Routines на claude.ai дешевле и надёжнее.
- ❌ **БД (SQLite/Turso/Postgres) для state.** Markdown в git делает то же самое лучше: версионируется, читается человеком, диффится в git history.
- ❌ **Опаковые ID** (`c-x7k2`, `r-9m4n`) — заголовок секции = человеческое название. Идентификатор fuzzy по тексту.
- ❌ **>20 каналов / >20 кластеров.** Шум доминирует над сигналом. Жёстко режь scope под свою зону. Лучше 10 always-каналов + 15 кластеров чем 30+30.
- ❌ **Slack write-tools на «Needs approval».** Routines в фоне не имеют интерактивного approval, DM просто не приходит.
- ❌ **Anthropic API key в env.** Не нужен. Вся inference внутри claude.ai routine.

---

## Quickstart MVP (если 2-3 часа нет)

Возьми только 1 routine — `daily-brief`. Это утренний DM-композитор, который читает то что есть в `wiki/`. Если у тебя нет Granola/Jira/Confluence — он просто покажет пустые секции, но рабочий каркас уже будет.

**Минимум:** 1 routine + 1 connector (Slack) + 1 файл (`wiki/commitments/live.md` который ты заполняешь руками или из любого источника). Setup ~30 мин. Дальше добавляешь producer-ы по одному.

---

## Полная архитектура

→ **[CLAUDE.md](CLAUDE.md)** — operational doc: что делает каждая routine, principles, gotchas
→ **[wiki/architecture.md](wiki/architecture.md)** — форматы файлов (`commitments/live.md`, `risks/<month>.md`, person cards с маркерами, etc.)
→ **[routines/](routines/)** — 7 спеков
→ Вопросы — issue в этом репо.
