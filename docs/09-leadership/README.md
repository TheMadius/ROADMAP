# Модуль 09: Лидерские навыки Tech Lead

## Зачем Tech Lead

Техническая экспертиза без **лидерства** = bottleneck в одном человеке. TL создаёт leverage: команда принимает хорошие решения без постоянной эскалации.

## Ключевые концепции

1. **Code review as force multiplier** — teach, не gatekeep
2. **Design review process** — doc за 24–48 ч, решения в ADR
3. **Mentoring vs coaching** — advice vs questions для self-discovery
4. **Technical roadmap** — milestones, dependencies, spikes для unknowns
5. **Delegation** — meaningful ownership, не только «мелкие тикеты»
6. **Facilitation** — 60 min review с action items; standup 15 min
7. **Technical debt management** — visible, prioritized, не бесконечный backlog
8. **Cross-team communication** — concise, decision-oriented
9. **Hiring bar** — concurrency + system design для VMS candidates
10. **Escalation early** — scope/risk/ownership unclear

## Процессы

### Design review (TL ведёт)

1. Автор публикует design doc (problem, constraints, alternatives, risks)
2. Async comments 24–48 ч
3. Sync meeting — только unresolved issues
4. Решения → ADR + action items

### Code review (TL задаёт стандарт)

| Хорошо | Плохо |
|--------|-------|
| «Рассмотри SPSC здесь из-за single consumer» | «Wrong» |
| Ссылка на ADR/pattern | Taste wars |
| Praise good design | Только негатив |
| Blocker vs nit distinction | 100 nits, 0 priorities |

### Roadmap shaping

- Decomposition в milestones (не «сделать VMS»)
- Dependency map (storage до playback API)
- Risk register (ONVIF compat, GPU driver)
- Spikes с timebox (io_uring POC 1 нед)

## Архитектурные решения (процессные)

| Artifact | Когда | Владелец |
|----------|-------|----------|
| ADR | Значимое tech decision | Author + TL sign-off |
| Design doc | Новый компонент / scale change | Feature owner |
| Runbook | После incident или до prod | On-call rotation |
| Postmortem | P1/P2 | TL facilitates |
| Tech radar | Quarterly | TL + team |

### Anti-patterns

- TL единственный reviewer на всё
- ADR после реализации (retroactive theatre)
- Roadmap без risk buffer
- Mentoring = «сделай как я сказал»

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [engineering-lead-playbook](https://github.com/khasky/engineering-lead-playbook) | Code review, roadmap, mentoring |
| [Tech Lead Skills Checklist](https://techlead.education/blog/tech-lead-skills-checklist.html) | 27 competencies, facilitation |
| [How to Become a Tech Lead](https://rockstardeveloperuniversity.com/how-to-become-tech-lead/) | Multiplier, phases transition |
| [ArchMan Tech Leads](https://archman.dev/docs/architecture-governance-and-organization/roles/tech-leads-and-principal-engineers) | Delegate authority, async review |

Шаблоны: [design-review-template](../../templates/design-review-template.md), [ADR-template](../../templates/ADR-template.md)

## Практика

[Упражнение 09: Mock design review + 3 ADR](../../exercises/per-module/09-leadership.md)

## Чеклист компетенции

- [ ] Провёл design review по шаблону
- [ ] Code review comment обучающий, не только критика
- [ ] Roadmap на квартал с risks и spikes
- [ ] Различаю mentoring и coaching

## Вопросы для self-reflection

1. Где я bottleneck вместо multiplier?
2. Какие решения команда может принимать без меня?
3. Сколько ADR написала команда vs только я?
4. Как измеряю рост инженеров за 6 месяцев?

## Следующий модуль

→ [Модуль 10: Capstone](../10-capstone/README.md)
