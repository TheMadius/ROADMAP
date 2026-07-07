# Модуль 10: Capstone — архитектура mini-VMS

## Зачем Tech Lead

Capstone — **портфолио-доказательство**: вы можете спроектировать high-load VMS end-to-end и защитить решения перед peer review.

## Итоговый deliverable

Документ **«High-Load VMS Server — Architecture v1»** (~15–25 страниц markdown) включающий:

### 1. Executive summary (1 стр)
- Целевая нагрузка (камеры, bitrate, users)
- Ключевые non-functional requirements

### 2. Capacity model
- Формулы storage, network, GPU decode slots
- Таблица sizing для 500 / 2000 / 5000 камер

### 3. Component diagram
- Management, Recording, Streaming, Storage, Failover
- Mermaid или draw.io export

### 4. Data flow
- Ingest → record → live → events
- Zero-copy path highlighted

### 5. Architecture Decision Records (минимум 5)

Рекомендуемые темы ADR:
1. I/O model (epoll vs io_uring)
2. Connection threading model
3. Live delivery protocol (WebRTC vs HLS)
4. Failover strategy (hot vs cold)
5. Storage segmentation format
6. (опционально) Messaging bus для events

### 6. Security baseline
- Network diagram с VLAN
- TLS/RBAC checklist
- ONVIF Profile T

### 7. Observability plan
- 10 golden signals
- SLO definitions
- Dashboard wireframe
- Top-3 runbooks

### 8. Reliability
- RTO/RPO
- Failover sequence diagram
- Degradation policy

### 9. 12-month technical roadmap
- Quarters, milestones, dependencies
- Risks и spikes

### 10. Open questions / future work

## Референсы для сравнения

| Система | Что взять |
|---------|-----------|
| Milestone XProtect | Failover, management/recording split |
| NVIDIA VIOS | Microservices, RTSP proxy pool |
| Visylix | Pointer pipeline, multi-protocol |
| DeepStream | Analytics branch, ZeroMQ events |

## Критерии оценки (peer review)

| Критерий | Вес |
|----------|-----|
| Capacity math корректен | 15% |
| Trade-offs в ADR явные | 20% |
| Zero-copy / performance awareness | 15% |
| Security не afterthought | 15% |
| Observability + SLO | 15% |
| Roadmap реалистичен | 10% |
| Clarity of diagrams | 10% |

**Pass:** ≥ 70% с нулём critical gaps (security, data loss).

## Практика

[Capstone exercise: mini-VMS architecture](../../exercises/capstone/mini-vms-architecture.md)

## Чеклист готовности Tech Lead

После capstone заполните [module-checklist](../../templates/module-checklist.md).

- [ ] Документ завершён и прошёл peer review
- [ ] 5+ ADR в портфолио
- [ ] Средний балл чеклиста ≥ 4
- [ ] Mock interview: защита архитектуры 45 min

## Поздравляем

Завершение capstone = готовность к роли Tech Lead C++ в команде высоконагруженного VMS. Продолжайте вести ADR в production и обновлять методичку по мере появления новых паттернов (C++26, ONVIF updates, WebRTC trends).
