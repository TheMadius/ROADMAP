# Спецификации и стандарты

## Сетевые протоколы

| Спецификация | Ссылка | Описание |
|--------------|--------|----------|
| RFC 2326 — RTSP | https://www.rfc-editor.org/rfc/rfc2326 | Real Time Streaming Protocol |
| RFC 3550 — RTP | https://www.rfc-editor.org/rfc/rfc3550 | Real-time Transport Protocol |
| RFC 8825–8829 — WebRTC | https://datatracker.ietf.org/wg/rtcweb/documents/ | WebRTC suite |
| HLS (Apple) | https://developer.apple.com/documentation/http-live-streaming | HTTP Live Streaming |
| SRT | https://github.com/Haivision/srt/blob/master/docs/README.md | Secure Reliable Transport |

## ONVIF

| Документ | Ссылка |
|----------|--------|
| ONVIF Core Specification | https://www.onvif.org/specs/core/ONVIF-Core-Specification.pdf |
| ONVIF Security Baseline | https://www.onvif.org/specs/srv/security/ONVIF-SecurityBaseline-Spec.pdf |
| Profile T Specification | https://www.onvif.org/profiles/specifications/ |
| Cybersecurity Whitepaper | https://www.onvif.org/profiles/whitepapers/onvif-recommendations-for-cybersecurity-best-practices-for-ip-based-physical-security-products/ |

## Китайский стандарт (при работе с РФ/СНГ гос. проектами)

| Стандарт | Описание |
|----------|----------|
| GB/T 28181-2016 | SIP-based video networking, platform cascade |
| SRS GB28181 module | https://github.com/ossrs/srs/wiki/v4_EN_GB28181 |

## Кодеки

| Стандарт | Ссылка |
|----------|--------|
| ITU-T H.264 | https://www.itu.int/rec/T-REC-H.264 |
| ITU-T H.265 (HEVC) | https://www.itu.int/rec/T-REC-H.265 |
| ISO/IEC 14496-12 (MP4) | fMP4 segmentation for streaming |

## Как использовать

1. **Модуль 02:** RTSP RFC обзорно (sections 1–10); ONVIF Core — Device Discovery, Media Service
2. **Модуль 07:** ONVIF Security Baseline — Annex A TLS ciphers
3. **Capstone:** ссылаться на профили ONVIF для compatibility matrix

## Локальные копии (опционально)

Для offline-работы рекомендуется скачать PDF ONVIF и Milestone System Architecture в `resources/vendor/`.
