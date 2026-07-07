# Capstone: High-Load VMS Server — Architecture v1

**Модуль:** [10-capstone](../../docs/10-capstone/README.md)  
**Время:** 20–40 часов  
**Формат:** markdown document + peer review

## Целевая система

Спроектируйте VMS recording + live platform:

| Parameter | Value |
|-----------|-------|
| Cameras | 2000 (scale path to 5000) |
| Bitrate | 2 Mbps avg H.264 |
| Retention | 30 days |
| Live users | 100 concurrent WebRTC |
| AI | 10% cameras, GPU inference |
| Availability | 99.9% recording (no gap > 30 s) |
| Deploy | Linux, on-prem + optional cloud DR |

## Deliverable structure

Создайте файл `docs/10-capstone/your-architecture-v1.md` (или отдельный repo) со разделами:

1. Executive summary
2. Capacity model (500 / 2000 / 5000 cameras table)
3. Component diagram
4. Data flow (zero-copy highlighted)
5. **5+ ADR** (см. [ADR-template](../../templates/ADR-template.md))
6. Security baseline
7. Observability plan (10 signals, SLO, dashboard sketch)
8. Reliability (RTO/RPO, failover diagram)
9. 12-month technical roadmap (quarterly)
10. Open questions

## Peer review

Найдите reviewer (коллега / mentor). Заполните критерии из [модуля 10](../../docs/10-capstone/README.md).

| Критерий | Score /10 | Comments |
|----------|-----------|----------|
| Capacity math | | |
| ADR trade-offs | | |
| Zero-copy awareness | | |
| Security | | |
| Observability | | |
| Roadmap | | |
| Clarity | | |

**Pass threshold:** ≥ 70/100, no zero on Security or Reliability.

## После capstone

1. Заполните [module-checklist](../../templates/module-checklist.md)
2. Обновите [ROADMAP.md](../../ROADMAP.md) — отметьте все фазы complete
3. (Optional) 45-min mock defense: whiteboard end-to-end architecture

## Референсы для сравнения

- [Milestone XProtect Architecture PDF](https://doc.milestonesys.com/sysarch/pdf/2024r1/en-US/MilestoneXProtectVMSproducts_SystemArchitectureDocument_en-US.pdf)
- [NVIDIA VIOS](https://docs.nvidia.com/vss/3.0.0/vssnext-docs/latest/vios-microservices.html)
- [Visylix scalable VMS](https://visylix.com/blog/scalable-video-management-system)

## Подсказка: минимальные ADR topics

1. io_uring vs epoll for ingest
2. Passthrough record vs transcode
3. WebRTC gateway architecture
4. Hot standby failover
5. fMP4 segment size vs seek latency
