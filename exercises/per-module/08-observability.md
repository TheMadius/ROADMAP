# Упражнение 08: Golden signals и dashboard

**Модуль:** [08-observability](../../docs/08-observability/README.md)  
**Время:** 4–6 часов  
**Формат:** metrics doc + dashboard sketch + 2 runbooks

## Задача

### 1. Определите 10 golden signals

Таблица:

| Signal | Type | Unit | SLO | Alert condition |
|--------|------|------|-----|-----------------|
| streams_active | Gauge | count | | |
| ... | | | | |

Минимум: 2 latency, 2 saturation, 2 error, 2 business (recording gap, failover).

### 2. Dashboard sketch

ASCII wireframe или описание 4 панелей Grafana:

- Overview (fleet health)
- Per-server drill-down
- Live latency
- Storage & recording gaps

### 3. Runbooks (2)

Используйте формат:

**Alert:** `RecordingGapHigh`  
**Symptoms:** ...  
**Diagnosis steps:** 1, 2, 3  
**Mitigation:** ...  
**Escalation:** ...

Повторите для `DecodeQueueSaturated`.

### 4. (Optional) OTel POC

Псевдокод C++ counter/histogram для `recording_gap_seconds`.

## Критерии приёмки

- [ ] 10 signals с SLO numbers
- [ ] Dashboard panels map to signals
- [ ] Runbooks actionable in < 15 min for on-call
- [ ] Cardinality concern noted for per-stream metrics

## Референсы

- [OTel video streaming](https://oneuptime.com/blog/post/2026-02-06-monitor-video-streaming-backend-opentelemetry/view)
- [postmortem-template](../../templates/postmortem-template.md)
