# Модуль 05: Хранение и retention

## Зачем Tech Lead

Видео = **огромный объём данных**. TL определяет retention, tiering и pre-event buffer — ошибка = либо потеря доказательств, либо bankruptcy на дисках.

## Ключевые концепции

1. **Bitrate budgeting** — `storage_GB = cameras × bitrate × seconds / 8 × replication`
2. **Hot tier** — NVMe/SSD, последние 7–30 дней, быстрый playback
3. **Warm tier** — HDD, 30–90 дней
4. **Cold tier** — object storage / tape, compliance archive
5. **Ring buffer (pre-event)** — circular overwrite, последние N секунд в RAM/disk
6. **Event-triggered clip** — motion/AI → extend retention для сегмента
7. **Aging policy** — max age OR max size per camera/account
8. **Segment-based storage** — fMP4/TS chunks 2–10 s для seek и partial delete
9. **Merge-back после failover** — записи с failover server → primary DB
10. **Write strategy** — sequential large writes; избегать small random I/O

## Архитектурные решения

| Policy | Описание | Use case |
|--------|----------|----------|
| Fixed retention | 30 дней rolling | Standard CCTV |
| Event-extended | +90 дней на alarm | Forensics |
| Max storage cap | Purge oldest when full | Multi-tenant SaaS |
| Pre-buffer only | 30 s loop, no archive | AI trigger only |
| Geo-replication | Cross-site copy | DR compliance |

### Пример расчёта

```
2000 cameras × 2 Mbps × 30 days:
  bits = 2000 × 2_000_000 × 30 × 86400 = 1.04e16 bits
  storage ≈ 1.3 PB raw (без сжатия variance, +15% metadata)
  С H.265 и VBR: оценка 0.5–0.8 PB
```

### Anti-patterns

- Один большой MP4 на камеру без segmentation
- Sync write per frame
- Нет quota per tenant → noisy neighbor
- Failover disk full без merge-back policy

```mermaid
flowchart TB
  Ingest[Ingest Stream] --> PreBuf[Pre-Event Ring 30s]
  PreBuf --> SegWriter[Segment Writer 6s chunks]
  SegWriter --> Hot[Hot NVMe 14d]
  Hot -->|aging job| Warm[Warm HDD 90d]
  Warm -->|archive job| Cold[Object Storage 7y]
  Event[AI/Motion Event] -->|extend| SegWriter
```

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [rmind/ringbuf](https://github.com/rmind/ringbuf) | MPSC ring для messaging; applicable to buffer |
| [Ring buffer implementation C](https://sxvyte.medium.com/ring-buffer-and-its-implementation-in-c-bd687e40e903) | Bulk write, wrap-around |
| [Milestone failover merge](https://doc.milestonesys.com/latest/en-us/feature_flags/ff_recordingserverfailover/mc_failoverrecordingserversexplained.htm) | Recordings until merge or disk full |
| [NVIDIA VIOS Storage Service](https://docs.nvidia.com/vss/3.0.0/vssnext-docs/latest/vios-microservices.html) | Clips, aging policies |

## Практика

[Упражнение 05: Storage schema + retention](../../exercises/per-module/05-storage.md)

## Чеклист компетенции

- [ ] Рассчитал storage для N камер × bitrate × days
- [ ] Определил hot/warm/cold policy
- [ ] Спроектировал pre-event buffer
- [ ] Описал purge и event-extension rules

## Вопросы для design review

1. Что удаляем первым при disk 95%?
2. Seek performance — segment size?
3. Encryption at rest?
4. Multi-tenant isolation storage paths?
5. Failover server disk budget?

## Следующий модуль

→ [Модуль 06: Надёжность](../06-reliability/README.md)
