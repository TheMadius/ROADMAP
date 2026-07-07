# Упражнение 05: Storage schema и retention

**Модуль:** [05-storage](../../docs/05-storage/README.md)  
**Время:** 4–6 часов  
**Формат:** расчёты + schema + policy doc

## Входные данные

- 2000 камер
- 2 Mbps average (H.264), 20% H.265 @ 1.2 Mbps blended → **effective ~1.8 Mbps avg**
- Retention: 30 days standard, 90 days on motion/AI event
- 5% cameras generate 2 events/day requiring extension

## Задача

### 1. Capacity calculation

Покажите формулы и итог в TB/PB для:
- Raw 30-day storage
- Event extension overhead (+10% estimate — validate assumption)
- Hot (14d NVMe) vs warm (16d HDD) split

### 2. Storage schema

Опишите:
- Segment size (seconds)
- File naming convention
- Index/metadata DB (tables: camera_id, segment_start, path, event_flag)
- Pre-event ring buffer (seconds, storage type)

### 3. Aging policy

Pseudocode или bullet rules для purge job.

## Критерии приёмки

- [ ] Math shown step-by-step
- [ ] Hot/warm tier sizes in TB
- [ ] Schema supports seek by timestamp < 2 s
- [ ] Event extension rules unambiguous
- [ ] Disk full behavior defined (what evicts first)

## Шаблон расчёта

```
Total bits = N_cam × bitrate × 86400 × retention_days
Total TB = bits / 8 / 1e12
```
