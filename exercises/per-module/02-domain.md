# Упражнение 02: Таблица протоколов VMS

**Модуль:** [02-domain](../../docs/02-domain/README.md)  
**Время:** 4–6 часов  
**Формат:** markdown таблица + краткие выводы

## Задача

Составьте **матрицу протоколов** для четырёх сценариев:

1. **Live monitoring** — оператор в браузере, <1 s latency
2. **Archive playback** — просмотр записи за прошлую неделю, 100+ одновременных users
3. **Mobile remote** — 4G, нестабильная сеть
4. **Platform cascade** — интеграция с upstream гос./корп. платформой (РФ)

### Таблица (заполнить)

| Протокол | Latency | Ingest | Delivery | Scale | Security | Сценарий 1 | Сценарий 2 | Сценарий 3 | Сценарий 4 |
|----------|---------|--------|----------|-------|----------|------------|------------|------------|------------|
| RTSP | | | | | | ✓/✗ | | | |
| ONVIF | | | | | | | | | |
| WebRTC | | | | | | | | | |
| HLS | | | | | | | | | |
| SRT | | | | | | | | | |
| GB28181 | | | | | | | | | |

Для каждого сценария укажите **рекомендуемый стек** (ingest + delivery + management).

## Дополнительно

Нарисуйте diagram **protocol gateway**: RTSP in → WebRTC out для сценария 1.

## Критерии приёмки

- [ ] Все 4 сценария имеют explicit stack recommendation
- [ ] Указаны latency ожидания (цифры)
- [ ] Security notes (TLS, auth) для каждого стека
- [ ] Выводы: 3 trade-offs, которые TL должен объяснить стейкхолдеру

## Источники

- [Streaming protocols 2026](https://visylix.com/blog/streaming-protocols-compared-2026)
- [Converged protocols guide](https://bekiot.com/encyclopedia/video-protocols-of-converged-communication-systems)
