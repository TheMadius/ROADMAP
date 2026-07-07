# Модуль 06: Надёжность, failover, масштабирование

## Зачем Tech Lead

VMS = **24/7**. Падение recording server = gap в доказательной базе. TL определяет RTO/RPO, hot/cold standby и graceful degradation.

## Ключевые концепции

1. **RTO** — Recovery Time Objective: как быстро восстановить запись
2. **RPO** — Recovery Point Objective: сколько записи можно потерять
3. **Hot standby** — 1:1 failover, config sync, service running, fast takeover
4. **Cold standby** — failover group, старт при failure (~5 s + camera reconnect)
5. **Alive messages** — heartbeat между primary и failover
6. **Merge-back** — при recovery primary забирает записи с failover
7. **Health checks** — stream alive, disk space, decode errors, GPU OOM
8. **Graceful degradation** — drop live preview, keep recording priority
9. **Backpressure** — slow consumer не блокирует ingest
10. **Horizontal scale** — shard cameras; RTSP proxy pool; stateless gateway

## Архитектурные решения

| Mode | RTO | Cost | Use case |
|------|-----|------|----------|
| Hot standby | Seconds | High (idle GPU/disk) | Critical sites |
| Cold standby | 5s + camera connect | Medium | Shared pool |
| Active-active shard | Low | High complexity | Cloud scale |
| No failover | — | Low | Non-critical |

### Failover sequence (hot standby)

```mermaid
sequenceDiagram
  participant Cam as Camera
  participant Primary as Recording Server
  participant FO as Failover Server
  participant Mgmt as Management

  Cam->>Primary: RTSP stream
  Primary->>FO: Alive heartbeat
  Note over Primary: Primary fails
  FO->>FO: Detect timeout
  FO->>Cam: Connect streams
  FO->>Mgmt: Update active server
  Mgmt->>Mgmt: Distribute config to clients
  Note over Primary: Primary recovers
  Primary->>FO: Merge-back recordings
  FO->>Primary: Return to standby
```

### Backpressure policies

| Policy | Когда | Риск |
|--------|-------|------|
| Block producer | Recording priority | Live latency ↑ |
| Drop frames (live) | Preview only | Glitches OK |
| Conflate (latest only) | Analytics metadata | Miss events |
| Shed load (reject viewers) | Gateway overload | UX impact |

### Anti-patterns

- Failover без тестирования merge-back
- Hot standby shared между multiple primaries
- Unbounded retry connect to camera (block thread pool)
- Нет приоритета recording над live

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [Milestone failover explained](https://doc.milestonesys.com/latest/en-us/feature_flags/ff_recordingserverfailover/mc_failoverrecordingserversexplained.htm) | Hot vs cold, merge-back |
| [Dell Milestone architecture](https://infohub.delltechnologies.com/en-us/l/design-guide-flexible-computer-vision-solutions-with-dell-apex-infrastructure/milestone-architecture/) | HA deployment |
| [Bloomberg C++ Guide](https://www.mockexperts.com/blog/how-to-crack-bloomberg-london-technical-interview) | Per-subscriber bounded queues |
| [Visylix scalable VMS](https://visylix.com/blog/scalable-video-management-system) | 5000 streams architecture |

## Практика

[Упражнение 06: Failover + RTO/RPO](../../exercises/per-module/06-reliability.md)

## Чеклист компетенции

- [ ] Определил RTO/RPO для recording
- [ ] Нарисовал sequence diagram failover
- [ ] Выбрал hot vs cold для сценария
- [ ] Описал degradation policy при overload

## Вопросы для design review

1. Что если failover тоже падает?
2. Split-brain при network partition?
3. Camera reconnect storm после failover?
4. Как тестируем failover ежемесячно?
5. Recording gap metrics и alerting?

## Следующий модуль

→ [Модуль 07: Безопасность](../07-security/README.md)
