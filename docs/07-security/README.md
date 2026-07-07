# Модуль 07: Безопасность и hardening

## Зачем Tech Lead

VMS — **критическая инфраструктура**: физический доступ, privacy, compliance. Утечка RTSP URL = обход всей системы. TL задаёт security baseline и review'ит изменения API.

## Ключевые концепции

1. **Network isolation** — CCTV VLAN, firewall, no cameras on Internet
2. **No direct camera access** — clients только через VMS/proxy
3. **TLS 1.2/1.3** — HTTPS management, RTSPS, SRTP для streams
4. **ONVIF Profile T** — замена legacy Profile S auth
5. **RBAC** — Administrator / Operator / Viewer; object-level camera permissions
6. **Unique accounts** — accountability, no shared passwords
7. **Certificate-based auth** — cameras, clients, 802.1X on switches
8. **Replay attack protection** — ONVIF nonce + timestamp
9. **Disable unused services** — UPnP, SSH default, SNMP v2c
10. **Secrets management** — no credentials in config repos

## Архитектурные решения

| Layer | Control | Standard |
|-------|---------|----------|
| Network | VLAN, firewall | Zero trust segment |
| Transport | TLS 1.3, strong ciphers | ONVIF Security Baseline |
| Application | RBAC, audit log | OWASP API |
| Device | ONVIF Profile T | Vendor hardening guide |
| Storage | Encryption at rest | AES-256, KMS |

### Threat model (кратко)

| Threat | Mitigation |
|--------|------------|
| Eavesdropping on LAN | TLS/SRTP |
| Stolen camera creds | Per-device creds, rotate |
| Lateral movement | VLAN isolation |
| Unauthorized playback | RBAC + session audit |
| DDoS on gateway | Rate limit, WAF |
| Supply chain (firmware) | Signed updates, vendor track |

### Anti-patterns

- RTSP без auth на камере в production
- Profile S username token в 2025+
- VMS API без rate limiting
- Default admin/password на NVR

## Что изучить

| Ресурс | Summary (RU) |
|--------|----------------|
| [ONVIF Cybersecurity Best Practices](https://www.onvif.org/profiles/whitepapers/onvif-recommendations-for-cybersecurity-best-practices-for-ip-based-physical-security-products/) | VLAN, HTTPS, passwords |
| [ONVIF Security Baseline Spec](https://www.onvif.org/specs/srv/security/ONVIF-SecurityBaseline-Spec.pdf) | TLS ciphers, SRTP |
| [Axis OS Hardening Guide](https://help.axis.com/en-us/axis-os-hardening-guide) | Ports, TLS, replay protection |
| [VideoEdge Hardening (JCI)](https://www.johnsoncontrols.com/-/media/project/jci-global/johnson-controls/us-region/united-states-johnson-controls/cyber-solutions/documents/videoedge-v611-hardening-guide-rev-a-final.pdf) | RBAC, TLS 1.2, LDAP |
| [Profile T vs S](https://www.securitysystemsnews.com/article/onvif-ending-support-for-profile-s-recommends-profile-t) | Migration path |

## Практика

[Упражнение 07: Security review](../../exercises/per-module/07-security.md)

## Чеклист компетенции

- [ ] Составил threat model для VMS
- [ ] Hardening checklist для deployment
- [ ] План миграции Profile S → T
- [ ] RBAC model для API и cameras

## Вопросы для design review

1. Какие порты открыты наружу? Зачем?
2. Где хранятся camera credentials?
3. Audit log для playback/download?
4. TLS termination — где, какие ciphers?
5. Pen test scope для нового API?

## Следующий модуль

→ [Модуль 08: Observability](../08-observability/README.md)
