# Модуль 03: Системная архитектура VMS

## Зачем Tech Lead

Enterprise VMS — это **не монолит с FFmpeg**. TL проектирует границы сервисов, data flow и точки масштабирования под тысячи камер.

## Ключевые концепции

1. **Recording Server** — ingest + запись + локальный buffer; shard по группам камер
2. **Management Server** — конфигурация, пользователи, распределение настроек
3. **Streaming Gateway** — protocol translation (RTSP → WebRTC/HLS)
4. **Storage Service** — clips, aging, tiered storage
5. **Event / Analytics Bus** — metadata, детекции, ZeroMQ/Kafka/shared memory
6. **RTSP Proxy Pool** — горизонтальное масштабирование live (1–N instances)
7. **Shared-memory pipeline** — exchange pointers, не copy frames (5000+ streams)
8. **ADR** — фиксация решений с alternatives и consequences
9. **Modular monolith vs microservices** — начинать с чётких модулей, split по bottleneck
10. **Capacity model** — cameras × bitrate × retention = storage + network

## Архитектурные решения

| Решение | Варианты | Критерий |
|---------|----------|----------|
| Topology | monolith / modular / microservices | Team size, deploy cadence |
| Connection model | thread-per-connection / reactor | 5000 streams, memory |
| Frame path | copy / shared mem / GPU-resident | Throughput, PCIe |
| API | gRPC internal / REST external | Clients, streaming RPC |
| Discovery | ONVIF WS-Discovery / static config | Network, security |

### Reference architectures

- **Milestone XProtect** — Management + Recording + Failover + Clients
- **NVIDIA VIOS** — Ingress, Sensor Mgmt, Storage, RTSP Server (1–5 replicas)
- **Visylix pattern** — purpose-built C++ engine, async I/O, pointer pipeline

### Anti-patterns

- Thread-per-connection на 5000 RTSP (RAM + scheduler)
- Re-encode every stream for storage и live
- God-service без health boundaries
- Microservices «на старте» без ops maturity

```mermaid
flowchart TB
  subgraph clients [Clients]
    Web[Web Client]
    Mobile[Mobile]
    APIUser[API Integrations]
  end
  subgraph mgmt [Management Tier]
    Mgmt[Management Service]
    Auth[Auth RBAC]
  end
  subgraph record [Recording Tier]
    RS1[Recording Server 1]
    RS2[Recording Server 2]
    FO[Failover Server]
  end
  subgraph stream [Streaming Tier]
    Proxy[RTSP/WebRTC Proxy Pool]
  end
  subgraph storage [Storage Tier]
    Hot[Hot NVMe]
    Warm[Warm HDD]
  end
  Cameras[IP Cameras] --> RS1
  Cameras --> RS2
  RS1 --> Hot
  RS2 --> Hot
  Hot --> Warm
  RS1 -.->|alive| FO
  Mgmt --> RS1
  Mgmt --> RS2
  Web --> Proxy
  Proxy --> RS1
  APIUser --> Mgmt
```

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [Milestone XProtect System Architecture PDF](https://doc.milestonesys.com/sysarch/pdf/2024r1/en-US/MilestoneXProtectVMSproducts_SystemArchitectureDocument_en-US.pdf) | Recording, failover, management |
| [Visylix scalable VMS](https://visylix.com/blog/scalable-video-management-system) | Pointer pipeline vs legacy wrappers |
| [NVIDIA VIOS microservices](https://docs.nvidia.com/vss/3.0.0/vssnext-docs/latest/vios-microservices.html) | Sensor mgmt, storage, RTSP proxy |
| [DesignGurus System Design 2026](https://www.designgurus.io/system-design-interview) | Framework: requirements → API → design → stress |
| [engineering-lead-playbook](https://github.com/khasky/engineering-lead-playbook) | Roadmap shaping, milestones |

Шаблоны: [ADR-template](../../templates/ADR-template.md), [design-review-template](../../templates/design-review-template.md)

## Практика

[Упражнение 03: ADR connection model](../../exercises/per-module/03-architecture.md)

## Чеклист компетенции

- [ ] Нарисовал component diagram VMS с 5+ сервисами
- [ ] Написал ADR thread-per-connection vs event-loop
- [ ] Рассчитал rough capacity (камеры × bitrate)
- [ ] Провёл design review по шаблону

## Вопросы для design review

1. Где single point of failure? Как failover?
2. Как шардировать камеры между recording servers?
3. Горизонтальный scale streaming gateway?
4. Совместимость с существующими ONVIF камерами?
5. Rollout strategy — canary, blue-green?

## Следующий модуль

→ [Модуль 04: Медиа-пайплайн](../04-pipeline/README.md)
