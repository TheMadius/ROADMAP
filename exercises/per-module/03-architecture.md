# Упражнение 03: ADR — модель подключений

**Модуль:** [03-architecture](../../docs/03-architecture/README.md)  
**Время:** 4–6 часов  
**Формат:** ADR + component sketch

## Контекст

Проектируете recording server на **5000 одновременных RTSP потоков** (2 Mbps average). Сервер: 64 GB RAM, 32 cores, 10 Gbps NIC, Linux 6.x.

## Задача

### 1. Напишите ADR

Тема: **thread-per-connection vs event-loop (io_uring/epoll) + worker pools**

Используйте [ADR-template](../../templates/ADR-template.md). Включите:

- Capacity estimate (memory per connection, threads)
- Alternatives:至少 3 варианта
- Decision с обоснованием
- Metrics для валидации (syscall rate, p99, CPU%)

### 2. Component sketch

Mermaid diagram: Net I/O → demux → record path + optional live proxy.

### 3. Stress questions

Ответьте письменно (1 абзац каждый):

- Что при 5100-м потоке?
- Как rolling deploy без mass disconnect?
- Где health check boundary?

## Критерии приёмки

- [ ] ADR status: Proposed или Accepted
- [ ] Числа в capacity estimate (не «много»)
- [ ] Diagram с 4+ компонентами
- [ ] Peer review checklist из [design-review-template](../../templates/design-review-template.md) заполнен

## Референсы

- [Visylix scalable VMS](https://visylix.com/blog/scalable-video-management-system)
- [io_uring vs epoll](https://kernel-internals.org/io_uring/io-uring-vs-epoll/)
