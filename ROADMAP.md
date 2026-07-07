# Roadmap: Tech Lead C++ для высоконагруженного VMS

**Длительность:** 9–12 месяцев при 5–8 ч/нед  
**Аудитория:** Senior C++ → Tech Lead  
**Формат:** самообучение по модулям + практические задания

---

## Обзор фаз

```mermaid
gantt
    title Roadmap обучения
    dateFormat YYYY-MM-DD
    section Foundation
    Модули 00_01_09       :f1, 2026-01-01, 6w
    section Domain
    Модули 02_07          :f2, after f1, 8w
    section Architecture
    Модули 03_04          :f3, after f2, 10w
    section Reliability
    Модули 05_06          :f4, after f3, 8w
    section Production
    Модуль 08             :f5, after f4, 6w
    section Capstone
    Модуль 10             :f6, after f5, 6w
```

| Фаза | Срок | Модули | Результат |
|------|------|--------|-----------|
| 1. Foundation | 4–6 нед | [00](docs/00-intro/README.md), [01](docs/01-cpp-hl/README.md), [09](docs/09-leadership/README.md) | Роль TL + C++ concurrency refresh + базовые лидерские навыки |
| 2. Domain VMS | 6–8 нед | [02](docs/02-domain/README.md), [07](docs/07-security/README.md) | Карта протоколов, threat model, security baseline |
| 3. Core Architecture | 8–10 нед | [03](docs/03-architecture/README.md), [04](docs/04-pipeline/README.md) | ADR, pipeline design, async I/O |
| 4. Data & Reliability | 6–8 нед | [05](docs/05-storage/README.md), [06](docs/06-reliability/README.md) | Storage tiers, failover patterns |
| 5. Production | 4–6 нед | [08](docs/08-observability/README.md) | SLO, observability, load testing |
| 6. Capstone | 4–6 нед | [10](docs/10-capstone/README.md) | Архитектурный документ mini-VMS + peer review |

---

## Фаза 1: Foundation (недели 1–6)

### Неделя 1–2: Роль Tech Lead

- [ ] Прочитать [модуль 00](docs/00-intro/README.md)
- [ ] Написать 1-pager «что я делаю как TL в VMS-команде»
- [ ] Составить список 5 технических рисков текущего/целевого продукта
- [ ] Упражнение: [00-intro](exercises/per-module/00-intro.md)

### Неделя 3–4: C++ high-load refresh

- [ ] Прочитать [модуль 01](docs/01-cpp-hl/README.md)
- [ ] Освежить *C++ Concurrency in Action* (главы 1–5)
- [ ] Упражнение: SPSC ring buffer + bounded MPSC queue
- [ ] Упражнение: [01-cpp-hl](exercises/per-module/01-cpp-hl.md)

### Неделя 5–6: Лидерские навыки (база)

- [ ] Прочитать [модуль 09](docs/09-leadership/README.md)
- [ ] Ознакомиться с [engineering-lead-playbook](https://github.com/khasky/engineering-lead-playbook)
- [ ] Заполнить [ADR-template](templates/ADR-template.md) для одного реального решения
- [ ] Упражнение: [09-leadership](exercises/per-module/09-leadership.md)

**Критерий завершения фазы 1:**
- [ ] Понимаете scope роли TL (30–50% coding)
- [ ] Можете объяснить memory ordering и backpressure на whiteboard
- [ ] Написали минимум 1 ADR

---

## Фаза 2: Domain VMS (недели 7–14)

### Неделя 7–10: Протоколы и домен

- [ ] Прочитать [модуль 02](docs/02-domain/README.md)
- [ ] Изучить ONVIF Profile T, RTSP RFC 2326 (обзорно)
- [ ] Составить таблицу протоколов для 4 сценариев
- [ ] Упражнение: [02-domain](exercises/per-module/02-domain.md)

### Неделя 11–14: Security baseline

- [ ] Прочитать [модуль 07](docs/07-security/README.md)
- [ ] Пройти ONVIF cybersecurity whitepaper
- [ ] Составить hardening checklist для VMS
- [ ] Упражнение: [07-security](exercises/per-module/07-security.md)

**Критерий завершения фазы 2:**
- [ ] Можете выбрать протокол под live/archive/mobile/cascade
- [ ] Есть threat model и security baseline документ

---

## Фаза 3: Core Architecture (недели 15–24)

### Неделя 15–19: Системная архитектура

- [ ] Прочитать [модуль 03](docs/03-architecture/README.md)
- [ ] Изучить Milestone XProtect System Architecture (PDF)
- [ ] Написать ADR: thread-per-connection vs event-loop
- [ ] Упражнение: [03-architecture](exercises/per-module/03-architecture.md)

### Неделя 20–24: Медиа-пайплайн

- [ ] Прочитать [модуль 04](docs/04-pipeline/README.md)
- [ ] Разобрать NVIDIA FFmpeg transcoding guide
- [ ] Нарисовать pipeline diagram с zero-copy path
- [ ] Упражнение: [04-pipeline](exercises/per-module/04-pipeline.md)

**Критерий завершения фазы 3:**
- [ ] Можете спроектировать multi-service VMS с границами компонентов
- [ ] Понимаете GPU-resident decode path (NVDEC)
- [ ] Написали 3+ ADR

---

## Фаза 4: Data & Reliability (недели 25–32)

### Неделя 25–28: Хранение

- [ ] Прочитать [модуль 05](docs/05-storage/README.md)
- [ ] Рассчитать storage capacity для 2000 камер
- [ ] Упражнение: [05-storage](exercises/per-module/05-storage.md)

### Неделя 29–32: Надёжность

- [ ] Прочитать [модуль 06](docs/06-reliability/README.md)
- [ ] Изучить hot/cold standby (Milestone failover)
- [ ] Определить RTO/RPO для записи
- [ ] Упражнение: [06-reliability](exercises/per-module/06-reliability.md)

**Критерий завершения фазы 4:**
- [ ] Спроектировали retention policy и tiered storage
- [ ] Есть sequence diagram failover + merge-back

---

## Фаза 5: Production (недели 33–38)

### Неделя 33–38: Observability

- [ ] Прочитать [модуль 08](docs/08-observability/README.md)
- [ ] Определить 10 golden signals для recording server
- [ ] Набросать dashboard sketch
- [ ] Упражнение: [08-observability](exercises/per-module/08-observability.md)

**Критерий завершения фазы 5:**
- [ ] Определены SLO (live latency, recording gap rate)
- [ ] Есть план load testing с backpressure сценариями

---

## Фаза 6: Capstone (недели 39–44)

- [ ] Прочитать [модуль 10](docs/10-capstone/README.md)
- [ ] Написать «High-Load VMS Server — Architecture v1»
- [ ] Провести mock design review с коллегой
- [ ] Упражнение: [capstone](exercises/capstone/mini-vms-architecture.md)

**Критерий завершения Capstone:**
- [ ] Документ содержит capacity model, component diagram, 5+ ADR
- [ ] Security baseline и observability plan включены
- [ ] 12-month technical roadmap команды

---

## Финальный чеклист готовности Tech Lead

Используйте [module-checklist](templates/module-checklist.md) для self-assessment.

| Компетенция | Уровень (1–5) | Доказательство |
|-------------|---------------|----------------|
| End-to-end VMS architecture | | Capstone doc |
| Протоколы и trade-offs | | Таблица из модуля 02 |
| Zero-copy pipeline design | | ADR + diagram из модуля 04 |
| Storage & retention | | Расчёт из модуля 05 |
| Failover & RTO/RPO | | Sequence diagram из модуля 06 |
| Security baseline | | Checklist из модуля 07 |
| SLO & observability | | Dashboard sketch из модуля 08 |
| ADR & design review | | 5+ ADR в портфолио |
| Mentoring & code review | | Feedback от 2+ peer reviews |

**Целевой уровень:** средний балл ≥ 4 по всем компетенциям.

---

## Рекомендуемые ресурсы по фазам

| Фаза | Книги | Инструменты |
|------|-------|-------------|
| 1 | *C++ Concurrency in Action* | perf, valgrind |
| 2 | ONVIF specs | Wireshark, VLC |
| 3 | *Designing Data-Intensive Applications* | draw.io |
| 4 | Milestone architecture docs | — |
| 5 | OTel docs | Grafana, Prometheus |
| 6 | — | Все вышеперечисленные |

Полный каталог: [resources/](resources/).
