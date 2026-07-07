# Упражнение 07: Security review

**Модуль:** [07-security](../../docs/07-security/README.md)  
**Время:** 4–6 часов  
**Формат:** checklist + migration plan

## Задача A: API security review

Новый REST endpoint: `GET /api/v1/cameras/{id}/stream` возвращает URL для live view.

Проведите review по checklist:

- [ ] Authentication mechanism
- [ ] Authorization (RBAC, per-camera)
- [ ] TLS version and cipher suite
- [ ] Rate limiting
- [ ] Audit logging
- [ ] URL expiry / signed token
- [ ] Information leakage in errors
- [ ] Direct camera URL exposure (should not)

Для каждого пункта: **Pass / Fail / N/A** + remediation.

## Задача B: ONVIF Profile migration plan

План миграции Profile S → Profile T для парка 3000 mixed-vendor cameras:

| Phase | Action | Duration | Risk |
|-------|--------|----------|------|
| 1 | Inventory | | |
| 2 | Pilot | | |
| 3 | Rollout | | |
| 4 | Decommission S | | |

## Задача C: Network diagram

Mermaid: CCTV VLAN, management VLAN, firewall rules (ports).

## Критерии приёмки

- [ ] ≥ 2 Fail items с remediation в задаче A
- [ ] Migration plan с rollback
- [ ] Network diagram с explicit deny rules

## Референсы

- [ONVIF Security Baseline](https://www.onvif.org/specs/srv/security/ONVIF-SecurityBaseline-Spec.pdf)
- [ONVIF Cybersecurity whitepaper](https://www.onvif.org/profiles/whitepapers/onvif-recommendations-for-cybersecurity-best-practices-for-ip-based-physical-security-products/)
