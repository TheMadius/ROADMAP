# Модуль 00: Роль Tech Lead в VMS-команде

## Зачем Tech Lead

Tech Lead в команде высоконагруженного VMS — это не «самый сильный программист», а человек, который:

- Задаёт **техническое направление** (архитектура ingest → storage → delivery)
- **Снижает неопределённость** для команды (ADR, design review, явные trade-offs)
- **Умножает** output команды через code review и mentoring
- Балансирует **delivery** и **качество** под реальные ограничения (тысячи потоков, 24/7, failover)

Типичное распределение времени: **30–50% coding**, остальное — архитектура, review, планирование, эскалация рисков.

## Ключевые концепции

1. **Scope одной команды** — 5–15 инженеров, один домен (recording server, streaming gateway, storage)
2. **Architectural judgment** — умение сказать «нет» overdesign и «да» spikes при неизвестности
3. **Multiplier effect** — рост команды важнее личного LOC
4. **Delivery clarity** — milestones, dependencies, риски видны заранее
5. **Calm under ambiguity** — VMS: камеры падают, диски заполняются, сеть деградирует
6. **Domain fluency** — понимание RTSP/ONVIF, retention, live latency без делегирования «на потом»
7. **Written artifacts** — ADR, design docs, runbooks масштабируются лучше устных договорённостей

## Архитектурные решения (зона ответственности TL)

| Решение | Участие TL |
|---------|------------|
| Выбор I/O модели (epoll vs io_uring) | Финальное ADR |
| Границы микросервисов VMS | Design review |
| Протокол live view (WebRTC vs HLS) | Trade-off doc |
| Failover strategy | RTO/RPO согласование с ops |
| Security baseline | Checklist + review |

### Anti-patterns роли TL

- **Hero coding** — писать критичный модуль один, без передачи контекста
- **Architecture theatre** — диаграммы без решений и метрик
- **Review как gatekeeping** — блокировать без обучающего feedback
- **Игнорирование домена** — generic backend patterns без учёта video pipeline

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [Tech Lead Skills Checklist — 27 competencies](https://techlead.education/blog/tech-lead-skills-checklist.html) | Три домена: Technical, Leadership, Business |
| [ArchMan — Tech Leads & Principal Engineers](https://archman.dev/docs/architecture-governance-and-organization/roles/tech-leads-and-principal-engineers) | Scope команды, 30–50% code, делегирование |
| [engineering-lead-playbook](https://github.com/khasky/engineering-lead-playbook) | Практики: ADR, roadmap, code review |
| [DevLevelUp — Technical Lead](https://devlevel.app/roles/technical-lead) | Матрица навыков по уровням |
| [How to Become a Tech Lead](https://rockstardeveloperuniversity.com/how-to-become-tech-lead/) | Переход Senior → TL, multiplier |

Полный каталог: [resources/articles.md](../../resources/articles.md)

## Практика

[Упражнение 00: 1-pager роли TL](../../exercises/per-module/00-intro.md)

## Чеклист компетенции

- [ ] Могу описать зону ответственности TL vs Senior vs Principal
- [ ] Знаю, сколько % времени отдаю coding vs leadership
- [ ] Составил список 5 технических рисков VMS-продукта
- [ ] Написал 1-pager «что я делаю как TL»

## Вопросы для design review

1. Кто владелец решения после review — команда или TL?
2. Какие unknowns требуют spike до commit на архитектуру?
3. Как это решение влияет на RTO записи при падении сервера?
4. Есть ли security implication (доступ к камерам, API)?
5. Как измерим успех через 3 месяца?

## Следующий модуль

→ [Модуль 01: C++ для high-load](../01-cpp-hl/README.md)
