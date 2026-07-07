# Инструменты

## Build & C++

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| CMake | Build system | 01, 04 |
| vcpkg / Conan | Dependencies | 01, 04 |
| clang-tidy, cppcheck | Static analysis | 01, 09 |
| Compiler Explorer | Exploit codegen | 01 |

## Profiling & Performance

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| perf (Linux) | CPU flame graphs | 01, 08 |
| Intel VTune | Deep CPU profiling | 08 |
| cpp-insights | Unified CPU/GPU timeline | 08 |
| heaptrack / Valgrind | Memory leaks | 01 |
| NVIDIA Nsight | GPU decode/encode | 04 |

## Video & Protocols

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| FFmpeg / ffprobe | Stream analysis, transcode POC | 02, 04 |
| GStreamer (gst-launch) | Pipeline prototyping | 04 |
| VLC | RTSP playback test | 02 |
| Wireshark | RTSP/RTP/ONVIF debug | 02, 07 |
| ONVIF Device Manager | Camera discovery test | 02 |

## Observability stack

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| OpenTelemetry Collector | Metrics/traces pipeline | 08 |
| Prometheus | Metrics storage | 08 |
| Grafana | Dashboards | 08 |
| Jaeger / Tempo | Distributed tracing | 08 |
| Loki | Log aggregation | 08 |

## Load testing

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| Synthetic RTSP (FFmpeg loop) | Many fake streams | 06, 08 |
| MediaMTX + ffmpeg publish | Camera farm simulation | 06 |
| chaos-mesh / kill -9 | Failover test | 06 |

## Design & Docs

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| draw.io / Excalidraw | Architecture diagrams | 03, 10 |
| Mermaid (in markdown) | Diagrams in repo | all |
| ADR tools (adr-tools) | ADR lifecycle | 03, 09 |

## Security

| Инструмент | Назначение | Модули |
|------------|------------|--------|
| nmap | Port scan audit | 07 |
| testssl.sh | TLS cipher audit | 07 |
| OWASP ZAP | API security scan | 07 |

## Рекомендуемый minimal kit для упражнений

```bash
# Linux dev environment
sudo apt install build-essential cmake ffmpeg vlc wireshark
# vcpkg для FastPort-style deps (Windows/Linux)
git clone https://github.com/microsoft/vcpkg
```
