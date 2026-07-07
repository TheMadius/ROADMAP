# Модуль 01: C++ для high-load

## Зачем Tech Lead

VMS-сервер на 2000+ потоков упирается в **syscall budget**, **lock contention**, **PCIe copies** и **p99 latency**. TL должен:

- Выбирать concurrency model осознанно (не «threads everywhere»)
- Требовать benchmarks при изменении hot path
- Понимать memory ordering при code review lock-free кода
- Разделять I/O threads и compute threads

## Ключевые концепции

1. **C++ memory model** — acquire/release, не полагаться на `volatile`
2. **SPSC / MPSC / MPMC queues** — SPSC fastest; MPSC для fan-in от камер
3. **Ring buffer** — fixed-size, overwrite или backpressure; power-of-two sizing
4. **Backpressure** — bounded queue + drop/conflate/slow-down producer
5. **io_uring vs epoll** — batch submit/completion; SQPOLL для ultra-low latency
6. **IOCP (Windows)** — completion ports, Zero-Byte Recv, scatter/gather
7. **Work-stealing thread pool** — для CPU-bound decode/analytics
8. **Cache line alignment** — false sharing при counters на потоках
9. **RAII + unique_ptr** — ownership в pipeline; избегать shared_ptr на hot path
10. **Coroutines (C++20)** — async gRPC/client wrappers без callback hell

## Архитектурные решения

| Решение | Варианты | Критерий |
|---------|----------|----------|
| I/O | epoll / io_uring / IOCP | Kernel version, p99, syscall rate |
| Queue | mutex / lock-free SPSC / MPSC | Producers count, latency budget |
| Threading | per-stream / pool | Memory per connection, context switches |
| Backpressure | block / drop / conflate | Live vs recording priority |

### Anti-patterns

- Mutex на каждый frame в pipeline
- Unbounded queues → OOM при медленном disk
- `std::async` для тысяч потоков
- Lock-free без memory ordering comments → subtle bugs

```mermaid
flowchart TB
  subgraph net [Net I/O]
    Epoll[epoll/io_uring/IOCP]
  end
  subgraph queues [Bounded Queues]
    SPSC[SPSC per subscriber]
    MPSC[MPSC ingest]
  end
  subgraph workers [Worker Pools]
    IO[IO pool]
    CPU[Decode/CPU pool]
  end
  Epoll --> MPSC --> CPU
  CPU --> SPSC
```

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| *C++ Concurrency in Action* (Williams) | Стандарт по C++17 threads, atomics, memory model |
| *Concurrency with Modern C++* (Grimm) | C++11–20, coroutines, практические примеры |
| [io_uring vs epoll](https://kernel-internals.org/io-uring/io-uring-vs-epoll/) | Batch I/O, zero-copy send, SQPOLL |
| [rmind/ringbuf](https://github.com/rmind/ringbuf) | Lock-free MPSC ring buffer, C11 |
| [FastPort IOCP](https://github.com/boinred/FastPort) | C++20 Windows async networking |
| [Bloomberg C++ Interview Guide](https://www.mockexperts.com/blog/how-to-crack-bloomberg-london-technical-interview) | Bounded queues, work-stealing, backpressure |

Книги: [resources/books.md](../../resources/books.md)

## Практика

[Упражнение 01: Ring buffer + backpressure](../../exercises/per-module/01-cpp-hl.md)

## Чеклист компетенции

- [ ] Объясняю difference acquire/release на whiteboard
- [ ] Реализовал SPSC ring buffer с тестами
- [ ] Понимаю, когда io_uring лучше epoll для VMS ingest
- [ ] Могу спроектировать bounded queue с backpressure policy

## Вопросы для design review

1. Сколько syscalls на frame на hot path?
2. Что происходит при заполнении очереди — drop live или pause record?
3. Есть ли false sharing в per-stream counters?
4. Как профилируем p99, не только average?
5. Graceful shutdown: как drain queues?

## Следующий модуль

→ [Модуль 02: Домен VMS](../02-domain/README.md)
