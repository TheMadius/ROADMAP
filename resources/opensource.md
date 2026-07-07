# Open Source — референсные проекты

Проекты для изучения архитектурных паттернов. **Не копировать слепо** — многие не C++ или не enterprise-scale.

## C++ / Performance

| Проект | URL | Что изучить |
|--------|-----|-------------|
| FastPort | https://github.com/boinred/FastPort | IOCP, C++20 modules, high-throughput TCP |
| hmbdc | https://github.com/hmbdc-dev/hmbdc | Lock-free messaging, shared memory IPC |
| rmind/ringbuf | https://github.com/rmind/ringbuf | MPSC ring buffer, message boundaries |
| latency-ring | https://github.com/cale-cmd/latency-ring | SPSC lock-free, benchmarks |

## RTSP / Streaming

| Проект | URL | Что изучить |
|--------|-----|-------------|
| Live555 | http://www.live555.com/liveMedia/ | RTSP/RTP reference implementation (C++) |
| SRS | https://github.com/ossrs/srs | RTMP/HLS/WebRTC/GB28181 gateway |
| MediaMTX | https://github.com/bluenviron/mediamtx | Ready-to-use RTSP/RTMP/HLS/WebRTC server |

## VMS / NVR (архитектура, не всегда C++)

| Проект | URL | Что изучить |
|--------|-----|-------------|
| Shinobi | https://github.com/ShinobiCCTV/Shinobi | Process-per-camera, FFmpeg pipeline |
| Agent DVR (iSpy) | https://www.ispyconnect.com/ | Integrations, GPU raw stream |
| DeepStream Multi-Stream | https://github.com/wjli699/DeepStream-Multi-Stream-Video-Intelligence-Pipeline | C++17, TensorRT, ZeroMQ events |

## GPU / Video pipeline

| Проект | URL | Что изучить |
|--------|-----|-------------|
| gst-nvmm-cpp | https://github.com/PavelGuzenfeld/gst-nvmm-cpp | Jetson NVMM zero-copy |
| FFmpeg | https://github.com/FFmpeg/FFmpeg | libavcodec nvdec.c, hwaccel |
| Camera_Capture | https://github.com/jyotiprajapati98/Camera_Capture | V4L2 mmap, dual-branch C++17 |

## Observability

| Проект | URL | Что изучить |
|--------|-----|-------------|
| cpp-insights | https://github.com/geb0598/cpp-insights | Profiling framework |
| opentelemetry-cpp | https://github.com/open-telemetry/opentelemetry-cpp | Metrics/traces SDK |

## Как изучать

1. Clone → read README + architecture docs
2. Trace one stream path (ingest → output)
3. Сравнить с вашим capstone — что взять, что не подходит для 5000 streams
