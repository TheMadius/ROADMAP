# Методичка: Tech Lead C++ для высоконагруженного VMS

Учебный курс для **Senior C++ разработчика**, переходящего в роль **Tech Lead** команды сервера видеонаблюдения (Video Management System, VMS).

## Для кого

- Уже владеете современным C++ (C++17/20), многопоточностью, Linux/Windows
- Нужно освоить домен видеонаблюдения, high-load архитектуру и лидерские компетенции
- Целевая система: сервер с тысячами параллельных RTSP/ONVIF потоков, 24/7 запись, live view, failover

## Как пользоваться

1. Начните с [ROADMAP.md](ROADMAP.md) — план на 9–12 месяцев (5–8 ч/нед)
2. Проходите модули в `docs/` по порядку или по фазам roadmap
3. Для каждого модуля: читайте README → изучайте ссылки из `resources/` → выполняйте упражнение из `exercises/`
4. Используйте шаблоны из `templates/` для ADR, design review, postmortem
5. Завершите [Capstone](docs/10-capstone/README.md) — архитектурный документ mini-VMS

## Структура репозитория

```
ПО/
├── README.md              ← вы здесь
├── ROADMAP.md             ← маршрут обучения
├── docs/                  ← 11 модулей (00–10)
├── resources/             ← книги, статьи, спецификации, open source, инструменты
├── templates/             ← ADR, design review, чеклисты
└── exercises/             ← практические задания
```

## Модули

| № | Модуль | Тема |
|---|--------|------|
| 00 | [intro](docs/00-intro/README.md) | Роль Tech Lead в VMS-команде |
| 01 | [cpp-hl](docs/01-cpp-hl/README.md) | C++ для high-load |
| 02 | [domain](docs/02-domain/README.md) | Домен видеонаблюдения и протоколы |
| 03 | [architecture](docs/03-architecture/README.md) | Системная архитектура VMS |
| 04 | [pipeline](docs/04-pipeline/README.md) | Медиа-пайплайн, zero-copy, GPU |
| 05 | [storage](docs/05-storage/README.md) | Хранение и retention |
| 06 | [reliability](docs/06-reliability/README.md) | Надёжность, failover, масштабирование |
| 07 | [security](docs/07-security/README.md) | Безопасность и hardening |
| 08 | [observability](docs/08-observability/README.md) | Observability и performance |
| 09 | [leadership](docs/09-leadership/README.md) | Лидерские навыки Tech Lead |
| 10 | [capstone](docs/10-capstone/README.md) | Итоговый проект |

## Шаблон единого модуля

Каждый модуль содержит:

1. **Зачем Tech Lead** — бизнес и техническая ценность
2. **Ключевые концепции** — тезисы для быстрого ознакомления
3. **Архитектурные решения** — trade-offs и anti-patterns
4. **Что изучить** — курируемые ссылки
5. **Практика** — ссылка на упражнение
6. **Чеклист компетенции** — self-assessment
7. **Вопросы для design review**

## Критерии готовности

После прохождения курса вы должны уметь:

- Нарисовать end-to-end VMS architecture и обосновать каждый компонент
- Выбирать стек протоколов под сценарий (live / archive / mobile / cascade)
- Проектировать pipeline без избыточных копий (NVDEC/NVENC path)
- Определять SLO, метрики, runbooks; проводить load test
- Вести ADR, design review, code review как обучающий процесс
- Иметь security baseline для VMS (TLS, RBAC, network isolation)
- Декомпозировать technical roadmap на milestones с рисками

## Язык материалов

Основной текст — **русский**. Первоисточники — преимущественно **английский** (со summary в каждом модуле).
