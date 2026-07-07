# Модуль 02: Домен видеонаблюдения и протоколы

## Зачем Tech Lead

Неправильный выбор протокола = **лишняя latency**, **несовместимость камер**, **дыры в security**. TL выбирает стек под сценарий и объясняет trade-offs стейкхолдерам.

## Ключевые концепции

1. **VMS pipeline** — ingest → decode → record → live/playback → events/analytics → API
2. **RTSP** — lingua franca IP-камер; 1–3 s latency; TCP/UDP; RFC 2326
3. **RTP/RTCP** — транспорт медиа поверх RTSP; jitter buffer
4. **ONVIF** — не транспорт, а **интероперабельность**: discovery, PTZ, profiles
5. **ONVIF Profile T** — замена Profile S; TLS, современная auth (2024+)
6. **WebRTC** — sub-500 ms; browser-native; ICE/STUN/TURN; ingest через gateway
7. **HLS / LL-HLS** — playback, CDN scale; секунды–десятки секунд latency
8. **SRT** — надёжная доставка по плохим каналам (cellular, satellite)
9. **GB/T 28181** — SIP-based; каскадирование платформ (РФ, гос. проекты)
10. **Кодеки** — H.264/H.265; hardware decode (NVDEC); не re-encode без нужды

## Архитектурные решения

| Сценарий | Рекомендуемый стек | Latency |
|----------|-------------------|---------|
| Live monitoring (browser) | RTSP ingest → WebRTC out | <500 ms |
| Archive playback | Stored MP4/fMP4 → HLS | 2–10 s OK |
| Mobile remote | WebRTC или HLS adaptive | Зависит от сети |
| Camera → server (LAN) | RTSP / ONVIF stream URI | 1–3 s |
| Platform cascade (РФ) | GB28181 | Средняя |
| Edge backhaul | SRT | Низкая + FEC |

### Anti-patterns

- Прямой доступ клиентов к камерам (минуя VMS)
- Re-encode всех потоков «на всякий случай»
- Profile S username token в новых системах
- Один протокол для live и archive без gateway

```mermaid
flowchart LR
  Cam[IP Camera] -->|RTSP/RTP| Ingest[Ingest Server]
  Cam -->|ONVIF| Disc[Discovery Config]
  Ingest -->|transcode optional| GW[Protocol Gateway]
  GW -->|WebRTC| Browser[Live View]
  GW -->|HLS| Playback[Archive Player]
  Ingest -->|GB28181 SIP| Cascade[Upstream Platform]
```

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [Converged video protocols guide](https://bekiot.com/encyclopedia/video-protocols-of-converged-communication-systems) | RTSP, ONVIF, WebRTC, SRT, GB28181 в одной системе |
| [RTSP vs ONVIF — SecuriThings](https://securithings.com/camera-vulnerability/onvif-vs-rtsp/) | Разные роли: stream vs management |
| [Streaming protocols 2026 — Visylix](https://visylix.com/blog/streaming-protocols-compared-2026) | Сравнение latency, scale |
| [ONVIF Profile T vs S](https://www.securitysystemsnews.com/article/onvif-ending-support-for-profile-s-recommends-profile-t) | Миграция security |
| [GB28181 overview (CN)](https://jishuzhan.net/article/1948695431231352834) | SIP, каскад, open SDK |
| Live555, SRS | Open implementations |

Спецификации: [resources/specs.md](../../resources/specs.md)

## Практика

[Упражнение 02: Таблица протоколов](../../exercises/per-module/02-domain.md)

## Чеклист компетенции

- [ ] Объясняю разницу RTSP и ONVIF новому инженеру
- [ ] Выбираю протокол для live / archive / mobile / cascade
- [ ] Знаю, когда нужен protocol gateway (RTSP → WebRTC)
- [ ] Понимаю роль GB28181 в РФ-проектах

## Вопросы для design review

1. Сколько hop'ов от камеры до браузера?
2. Нужен ли transcode или passthrough bitstream?
3. Какие камеры поддерживают целевой ONVIF profile?
4. NAT traversal для WebRTC — STUN/TURN budget?
5. Fallback при недоступности preferred protocol?

## Следующий модуль

→ [Модуль 03: Системная архитектура VMS](../03-architecture/README.md)
