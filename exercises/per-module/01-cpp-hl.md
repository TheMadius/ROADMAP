# Упражнение 01: Ring buffer и backpressure

**Модуль:** [01-cpp-hl](../../docs/01-cpp-hl/README.md)  
**Время:** 8–12 часов  
**Формат:** C++17 код + краткий отчёт

## Задача

Реализуйте два компонента:

### Part A: SPSC ring buffer

- Fixed capacity, power-of-two size
- `push` / `pop` с `std::optional` или error code
- Cache-line alignment для head/tail (избежать false sharing)
- Unit tests: empty, full, wrap-around

### Part B: Bounded MPSC queue с backpressure

- Multiple producers (simulated camera threads), single consumer
- При full queue: policy `Block` или `DropOldest` (выберите и обоснуйте в ADR)
- Consumer имитирует slow disk write (sleep)

### Part C: Benchmark

Сравните с `std::queue` + `std::mutex` на 4 producers × 1M items:

| Implementation | Throughput ops/s | p99 latency (ns) |
|----------------|------------------|------------------|
| SPSC | | |
| MPSC lock-free | | |
| Mutex queue | | |

## Критерии приёмки

- [ ] SPSC проходит tests, no data races (ThreadSanitizer)
- [ ] MPSC backpressure policy документирована
- [ ] Benchmark таблица заполнена
- [ ] Краткий отчёт: когда выбрали бы lock-free vs mutex в VMS ingest

## Подсказки

- [rmind/ringbuf](https://github.com/rmind/ringbuf) — reference MPSC
- Memory ordering: producer release, consumer acquire

## Связанный ADR

Используйте [ADR-template](../../templates/ADR-template.md) для policy backpressure.
