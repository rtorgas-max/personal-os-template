# Personal OS — Template

> Self-deploy template для personal OS у CPO / VP / SVP / любого менеджера который хочет агентский context-layer над своими Slack/Jira/Confluence/Granola.
>
> **Всё через cloud routines на claude.ai.** Никакого локального cron, никакой БД, никакого Anthropic API. Wiki в git = state. 7 routine-промптов = вся логика.

## Что получишь

- **Каждое утро в Slack DM** — дайджест: что просрочено, риски за месяц, top-10 Slack-сигналов, top-5 застрявших Jira-гипотез.
- **За 30 минут до каждой встречи** — Slack DM с контекстом (прошлые встречи, открытые обязательства, что обсудить).
- **`/staff <вопрос>` в Claude Code** — ad-hoc chief-of-staff: «что по DDD?», «как у <PM Name> с метриками?», «обязательства на неделе?».

## Quick links

→ **[SETUP.md](SETUP.md)** — пошаговый гайд развёртывания (~2-3 часа).
→ **[CLAUDE.md](CLAUDE.md)** — operational doc: что делает каждая routine, principles, gotchas.
→ **[wiki/architecture.md](wiki/architecture.md)** — agent-first контракт: форматы wiki-файлов, маркеры, state-режимы.
→ **[routines/](routines/)** — 7 routine specs (markdown промпты для claude.ai).

## Стоимость

- **Claude.ai Pro** — $20/мес (все 7 routines умещаются в Pro лимиты)
- **Anthropic API** — $0 (inference внутри claude.ai routine, отдельный API key не нужен)
- Существующие подписки на Granola / Slack / Jira / Confluence — твои.

## Pre-requisites чек-лист

Прежде чем начать, убедись что у тебя есть:

- [ ] **Claude.ai Pro** подписка
- [ ] **GitHub** аккаунт (для приватного репо со state)
- [ ] **Slack workspace** где сидишь как user (для DM-инбокса)
- [ ] **Granola** (опционально, для meeting transcripts) или другой meeting-recorder с MCP
- [ ] **Atlassian Jira + Confluence** (опционально, для hypothesis tracking + reports)
- [ ] **Google Calendar** для pre-meeting scheduler

Если на 4+ из 6 «нет» — этот OS не для тебя без серьёзной адаптации (rewrite routine-промптов под свои источники: Notion вместо Confluence, Asana вместо Jira, etc.).

---

## Origin

Template extracted from a working private personal-OS репо. Sanitized: вся структура + 7 routine-промптов, без личного контента (ни имён, ни email, ни Slack ID, ни TRACKED_PMS).

Issue / PR в этот репо — для вопросов по template-у.
