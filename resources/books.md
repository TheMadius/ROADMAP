# Книги — приоритет чтения

Рекомендуемый порядок для Senior C++ → Tech Lead VMS.

## Tier 1 — обязательно

| Книга | Автор | Фокус | Модули |
|-------|-------|-------|--------|
| *C++ Concurrency in Action* (2nd ed.) | Anthony Williams | Threads, atomics, memory model, C++17 | 01 |
| *Designing Data-Intensive Applications* | Martin Kleppmann | Distributed systems, storage, messaging | 03, 05, 06 |

## Tier 2 — сильно рекомендуется

| Книга | Автор | Фокус | Модули |
|-------|-------|-------|--------|
| *Concurrency with Modern C++* | Rainer Grimm | C++11–20, coroutines, примеры | 01 |
| *Modern C++ Concurrency for High-Performance Systems* | Maximilian Freitag | Low-latency, coroutines, thread pools | 01, 04 |
| *Software Architecture in Practice* (4th ed.) | Bass, Clements, Kazman | ATAM, quality attributes | 03, 09 |

## Tier 3 — по мере необходимости

| Книга | Автор | Фокус | Модули |
|-------|-------|-------|--------|
| *Effective Modern C++* | Scott Meyers | C++11/14 idioms | 01 |
| *Asynchronous Programming with C++* | Reguera-Salgado, Rufes | Boost.Asio, coroutines | 01, 04 |
| *Site Reliability Engineering* | Google | SLO, observability, postmortem | 08 |
| *Security Engineering* | Ross Anderson | Threat modeling | 07 |

## Домен видео (справочно)

| Ресурс | Тип | Примечание |
|--------|-----|------------|
| FFmpeg Documentation | Online | [ffmpeg.org/documentation.html](https://ffmpeg.org/documentation.html) |
| GStreamer Application Development Manual | Online | [gstreamer.freedesktop.org](https://gstreamer.freedesktop.org/documentation/) |
| NVIDIA Video Codec SDK | Online | NVDEC/NVENC integration |

## Как читать

- **Модуль 01:** Williams главы 1–5, затем 6–10 по мере review lock-free кода
- **Модуль 03:** Kleppmann главы 1–6 (reliability, partitioning)
- **Модуль 08:** SRE книга главы 2–4 (SLI/SLO), 15 (postmortem)
