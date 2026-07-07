# Упражнение 04: Pipeline diagram (zero-copy)

**Модуль:** [04-pipeline](../../docs/04-pipeline/README.md)  
**Время:** 6–8 часов  
**Формат:** diagram + narrative + optional FFmpeg POC

## Задача

Спроектируйте pipeline для:

- **2000 RTSP H.264** ingest
- **Passthrough record** (bitstream, no re-encode)
- **Live view** для 50 operators (WebRTC, sub-500 ms)
- **AI branch** для 200 cameras (GPU inference, metadata events)

### Deliverables

1. **Mermaid flowchart** с пометкой copy vs zero-copy на каждом ребре
2. **Narrative** (1–2 стр): GPU memory budget, thread model
3. **(Optional) POC:** FFmpeg one-liner или short C++ snippet с `-hwaccel cuda -hwaccel_output_format cuda`

### Таблица copy count

| Path | Copies camera→disk | Copies camera→live | Copies camera→AI |
|------|-------------------|-------------------|------------------|
| Your design | | | |

Цель: minimize copies; justify each unavoidable copy.

## Критерии приёмки

- [ ] Diagram покрывает record + live + AI
- [ ] Copy table заполнена
- [ ] Fallback path при GPU OOM описан
- [ ] Event bus choice (ZeroMQ/Kafka/shm) с trade-off

## Референсы

- [NVIDIA FFmpeg guide](https://developer.nvidia.com/blog/nvidia-ffmpeg-transcoding-guide/)
- [DeepStream pipeline](https://github.com/wjli699/DeepStream-Multi-Stream-Video-Intelligence-Pipeline)
