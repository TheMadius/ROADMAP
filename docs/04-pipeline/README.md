# Модуль 04: Медиа-пайплайн C++ (FFmpeg/GStreamer, zero-copy)

## Зачем Tech Lead

Каждая лишняя **CPU↔GPU↔disk** копия на 2000 потоках = сотни Gbps PCIe и падение FPS. TL проектирует pipeline, где кадры остаются в GPU memory до записи или inference.

## Ключевые концепции

1. **Ingest** — RTSP demux → compressed bitstream (H.264/H.265 NAL units)
2. **Passthrough record** — писать bitstream без decode (если контейнер позволяет)
3. **NVDEC** — hardware decode; `-hwaccel cuda -hwaccel_output_format cuda`
4. **NVENC** — hardware encode только при transcode (избегать)
5. **FFmpeg vs GStreamer** — FFmpeg CLI/libav для batch; GStreamer graphs для runtime pipeline
6. **NVMM (Jetson)** — `video/x-raw(memory:NVMM)` zero-copy на Tegra
7. **Dual-branch** — один capture → AI branch + recorder branch (fork после demux)
8. **Pre-event buffer** — ring buffer 30 s до события
9. **Process isolation** — crash одного stream не валит весь сервер (отдельный worker)
10. **IPC** — shared memory / hmbdc / ZeroMQ для metadata events

## Архитектурные решения

| Этап | Zero-copy подход | Copy допустим когда |
|------|------------------|---------------------|
| Network → demux | io_uring recv | Legacy stack |
| Demux → decode | GPU bitstream buffer | SW decode only |
| Decode → analytics | CUDA surfaces | CPU OpenCV |
| Decode → encode | GPU→GPU NVENC | Нет GPU |
| Frame → disk | mmap / direct IO | Small deployments |

### Anti-patterns

- Decode → system memory → encode на каждом stream
- FFmpeg subprocess per camera без resource limits (Shinobi anti-pattern at scale)
- GPU decode + CPU analytics без pinned memory
- Один глобальный mutex на AVFormatContext

```mermaid
flowchart LR
  RTSP[RTSP Ingest] --> Demux[Demux NAL]
  Demux -->|passthrough| Record[Recorder fMP4]
  Demux -->|bitstream| NVDEC[NVDEC CUDA]
  NVDEC -->|GPU frames| Ring[Ring Buffer]
  Ring --> Live[WebRTC Proxy]
  Ring --> AI[Analytics SGIE]
  AI -->|JSON events| ZMQ[ZeroMQ/Kafka]
```

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [NVIDIA FFmpeg Transcoding Guide](https://developer.nvidia.com/blog/nvidia-ffmpeg-transcoding-guide/) | hwaccel cuda, frames on GPU |
| [FFmpeg NVIDIA docs](https://docs.nvidia.com/video-technologies/video-codec-sdk/13.1/ffmpeg-with-nvidia-gpu/index.html) | NVDEC/NVENC, CUVID vs hwaccel |
| [gst-nvmm-cpp](https://github.com/PavelGuzenfeld/gst-nvmm-cpp) | Jetson zero-copy NVMM |
| [DeepStream Multi-Stream Pipeline](https://github.com/wjli699/DeepStream-Multi-Stream-Video-Intelligence-Pipeline) | Detection, tracking, ZeroMQ |
| [Camera_Capture C++17](https://github.com/jyotiprajapati98/Camera_Capture) | V4L2 mmap, dual-branch |
| [hmbdc](https://github.com/hmbdc-dev/hmbdc) | Low-latency C++ messaging |

Open source: [resources/opensource.md](../../resources/opensource.md)

## Практика

[Упражнение 04: Pipeline diagram](../../exercises/per-module/04-pipeline.md)

## Чеклист компетенции

- [ ] Объясняю путь кадра без лишних копий
- [ ] Знаю флаги FFmpeg для GPU-resident decode
- [ ] Спроектировал dual-branch ingest
- [ ] Определил format record (fMP4, TS, raw ES)

## Вопросы для design review

1. Сколько раз frame копируется от камеры до диска?
2. Нужен ли transcode для live или passthrough?
3. GPU memory budget на N потоков?
4. Fallback на SW decode при GPU OOM?
5. Order of pipeline elements (DeepStream: tracker order critical)

## Следующий модуль

→ [Модуль 05: Хранение](../05-storage/README.md)
