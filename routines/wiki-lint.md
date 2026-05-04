# Routine: wiki-lint

> Weekly health-check wiki state. Native checks (no Python), Slack DM alert if issues.
> Cron: Mon 16:00 UTC. Connector: **Slack** (Send message). Repo: `<your-github>/<your-repo>`.

---

## Цель

Раз в неделю просканировать `wiki/` на признаки гниения → перезаписать `wiki/lint_report.md` → если issues > 0, прислать Slack DM <Owner>'у с компактным summary.

**State mode:** overwrite (полный перезапись каждый прогон).

---

## Шаг 0 — bootstrap

```bash
git pull --ff-only
date -u +%F
```
`today = date -u +%F`. `roman_slack_user_id = <YOUR_SLACK_USER_ID>`.

---

## Шаг 1 — checks

### 1a. Stale manual pages

Glob по `wiki/people/*.md`, `wiki/clusters/*.md`, `wiki/initiatives/*.md`. Для каждого файла:
- Найти строку `Обновлено: YYYY-MM-DD` (header или manual блок).
- Если возраст > 30 дней → flag как **stale**.
- Person cards: проверять только manual часть (`## 🏢 Контекст`). Auto-секции между маркерами — обновляются routines, age irrelevant.

### 1b. Broken cross-links

Grep `\[([^\]]+)\]\(([^)]+\.md[^)]*)\)` по `wiki/**/*.md`. Для каждого link target:
- Игнорировать external URLs (`https://`, `http://`).
- Resolve relative path от location файла-источника.
- Если файл не существует → flag как **broken_link**: `<source.md>:<line> → <target>`.

### 1c. Orphan pages

Glob всех `wiki/**/*.md`. Для каждого:
- Grep по `CLAUDE.md`, `wiki/architecture.md`, `wiki/index.md`, `wiki/README.md` (если есть) — упомянут ли filename.
- Если ни в одном index-файле не упомянут → flag как **orphan**.
- **Исключения:** auto-generated файлы (`wiki/digests/*.md`, `wiki/meetings/<date>/*.md`, `wiki/risks/<YYYY-MM>.md`, `wiki/jira_hypothesis/<slug>.md`, `wiki/reports/<slug>.md`, `wiki/pulse/*.md`, `wiki/people/<slug>.md`, `wiki/commitments/live.md`) — они expected, не считай orphans.

### 1d. Marker integrity

Grep `<!-- BEGIN AUTO: ([a-z_]+) -->` и `<!-- END AUTO: ([a-z_]+) -->` по `wiki/people/**/*.md`. Для каждого файла:
- Каждый BEGIN должен иметь matching END с тем же name.
- Каждый END должен иметь matching BEGIN.
- Mismatches → flag как **marker_broken**: `<file>: BEGIN <name> без END` или `END <name> без BEGIN`.

---

## Шаг 2 — write `wiki/lint_report.md`

Перезаписать целиком:

```markdown
# Wiki Lint Report — <today>

> Health-check wiki/. Регенерируется еженедельно (Mon 16:00 UTC).
> Обновлено: <today> HH:MM UTC

---

## Summary

- Stale manual pages: <N>
- Broken cross-links: <M>
- Orphan pages: <K>
- Marker integrity issues: <O>

**Total issues: <total>**

---

## 🕸 Stale (>30d) — N

- `<file>` — Обновлено <date> (<age> дней)
[...]
_(если 0 — `_свежо_`)_

## 🔗 Broken cross-links — M

- `<source.md>:<line>` → `<target>`
[...]
_(если 0 — `_всё валидно_`)_

## 🏝 Orphan pages — K

- `<file>` — не упомянут ни в CLAUDE.md, ни в architecture.md, ни в wiki/index.md
[...]
_(если 0 — `_нет orphans_`)_

## 🚨 Marker integrity — O

- `<file>`: <error>
[...]
_(если 0 — `_все маркеры в порядке_`)_
```

---

## Шаг 3 — Slack DM (только если issues > 0)

Если `total > 0`:

Slack MCP `Send message`:
- channel: `<YOUR_SLACK_USER_ID>`
- text:
  ```
  🧹 *Wiki lint — <today>*

  Найдено issues: <total>
  • Stale: <N>
  • Broken links: <M>
  • Orphans: <K>
  • Marker issues: <O>

  Полный отчёт: <https://github.com/<your-github>/<your-repo>/blob/main/wiki/lint_report.md|wiki/lint_report.md>
  ```

**PRINT raw response от `Send message`** для diagnostics.

Если `total = 0` — DM не шли (нет шума).

---

## Шаг 4 — commit + push

```bash
git add wiki/lint_report.md
git diff --cached --quiet && echo "no changes" || git commit -m "wiki-lint <today>: <total> issues" && git push origin main
```

---

## Output (отчёт)

```
Stale: <N>
Broken links: <M>
Orphans: <K>
Marker issues: <O>
Total: <total>
DM sent: yes/no
Commit: <sha> | no changes
```

---

## Constraints

- **No Python.** Все checks через Bash (`date`, `find`, `wc`) + Read/Glob/Grep tools.
- **Read-only на wiki/** (кроме `lint_report.md`). Не трогай ничего другого.
- **Slack DM только если issues > 0.** Молчание = всё хорошо.
- **All output Russian** (headers, descriptions).
