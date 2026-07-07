# Модуль 08: Observability и performance engineering

## Зачем Tech Lead

Streaming — **stateful long-lived pipeline**, не request/response. Без метрик по stream/queue/decode TL слеп при инцидентах «запись пропала на 2 часа».

## Ключевые концепции

1. **Golden signals** — latency, traffic, errors, saturation (+ recording gaps)
2. **Per-stream health** — connected, fps, bitrate, last_keyframe
3. **Queue depth** — decode, disk write, live subscriber queues
4. **E2E latency** — ingest timestamp → player render (NTP/PTP sync)
5. **OpenTelemetry** — metrics + traces в C++ (counters, histograms, gauges)
6. **Profiling** — perf, VTune, cpp-insights; flame graphs на hot path
7. **SLO** — e.g. 99.9% streams without gap > 5 s / month
8. **Load testing** — synthetic RTSP, camera farm, chaos (kill disk)
9. **Runbooks** — «decode_queue_depth high» → actions
10. **Postmortem** — blameless, action items

## Ключевые метрики VMS

| Метрика | Тип | Alert threshold (пример) |
|---------|-----|--------------------------|
| `streams_active` | Gauge | Drop > 5% за 5 min |
| `recording_gap_seconds` | Histogram | p99 > 10 s |
| `decode_queue_depth` | Gauge | > 80% capacity |
| `disk_usage_percent` | Gauge | > 90% |
| `failover_events_total` | Counter | Any unplanned |
| `live_e2e_latency_ms` | Histogram | p99 > 800 ms |
| `gpu_decoder_utilization` | Gauge | > 95% sustained |
| `rtsp_reconnect_total` | Counter | Spike 10× baseline |
| `segments_write_errors` | Counter | > 0 sustained |
| `api_request_duration` | Histogram | p99 > 500 ms |

```mermaid
flowchart LR
  subgraph signals [Signals]
    M[Metrics OTel]
    T[Traces]
    L[Logs structured]
  end
  subgraph backend [Backend]
    Prom[Prometheus]
    Graf[Grafana]
    Jaeger[Jaeger]
  end
  subgraph actions [Actions]
    Alert[Alertmanager]
    Runbook[Runbooks]
    PM[Postmortem]
  end
  M --> Prom --> Graf
  T --> Jaeger
  Prom --> Alert --> Runbook
  Alert --> PM
```

## Архитектурные решения

| Решение | Trade-off |
|---------|-----------|
| Per-stream metrics | Cardinality vs debuggability |
| Trace per segment | Overhead vs drill-down |
| SEI timestamp in H.264 | Frame-perfect sync cost |
| Sampling 1% traces | Cost vs coverage in prod |

### Anti-patterns

- Только HTTP 200 metrics на streaming API
- Нет alert на recording gap
- Profiling только в dev
- Logs без correlation_id / stream_id

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [OTel metrics C++](https://oneuptime.com/blog/post/2026-02-06-opentelemetry-metrics-collection-cpp-applications/view) | Counters, histograms, periodic export |
| [OTel video streaming backend](https://oneuptime.com/blog/post/2026-02-06-monitor-video-streaming-backend-opentelemetry/view) | Stateful pipeline monitoring |
| [OTel E2E live latency](https://oneuptime.com/blog/post/2026-02-06-monitor-live-streaming-end-to-end-latency-opentelemetry/view) | Ingest stamp → player |
| [cpp-insights](https://github.com/geb0598/cpp-insights) | CPU/GPU profiling, flame graph |
| [MediaPipe GraphProfiler](https://github.com/google-ai-edge/mediapipe/blob/e14840d7/mediapipe/framework/profiler/graph_profiler.h) | Per-calculator latency |

Инструменты: [resources/tools.md](../../resources/tools.md)  
Шаблон: [postmortem-template](../../templates/postmortem-template.md)

## Практика

[Упражнение 08: Golden signals + dashboard](../../exercises/per-module/08-observability.md)

## Чеклист компетенции

- [ ] Определил 10 golden signals
- [ ] Набросал Grafana dashboard sketch
- [ ] SLO для recording gap и live latency
- [ ] Runbook для top-3 alerts

## Вопросы для design review

1. Cardinality budget для per-stream metrics?
2. Как коррелируем trace ingest → playback?
3. Load test: сколько synthetic streams?
4. NTP vs PTP для latency measurement?
5. Feature flag to disable instrumentation overhead?

## Следующий модуль

→ [Модуль 09: Лидерство](../09-leadership/README.md)
