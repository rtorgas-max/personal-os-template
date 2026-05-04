# People — иерархия команды

> Manual hierarchy. Routines сюда **не пишут**. Обновляй когда меняется состав / манагеры.
> Per-person детали — в `wiki/people/<slug>.md` (auto-секции от routines + manual `🏢 Контекст`).

## Owner

- **<Owner Name>** ([slug](people/<owner-slug>.md)) — <role>, <company>

## Direct reports

- [Person 1](people/person_1.md) — <role>
  - [Sub-report A](people/sub_report_a.md)
  - [Sub-report B](people/sub_report_b.md)
- [Person 2](people/person_2.md) — <role>

## Peers

- [Peer 1](people/peer_1.md) — <role>, peer C-level

## Stakeholders

- [Stakeholder 1](people/stakeholder_1.md) — <role>, упоминается в weekly reports

---

_Slug-правило: `name.lower().replace(" ", "_")` → `alex_kane`, `kara_sutton`._
