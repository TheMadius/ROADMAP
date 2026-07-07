# Упражнение 06: Failover и RTO/RPO

**Модуль:** [06-reliability](../../docs/06-reliability/README.md)  
**Время:** 4–6 часов  
**Формат:** sequence diagram + RTO/RPO doc + degradation policy

## Сценарий

Критический объект: **500 камер**, требование «не более 30 s gap в записи» при падении recording server. Budget: 1 failover server (hot standby).

## Задача

### 1. RTO / RPO

| Metric | Target | Обоснование |
|--------|--------|-------------|
| RTO | | |
| RPO | | |

### 2. Sequence diagram (mermaid)

Покройте: normal → primary fail → failover record → primary recover → merge-back.

### 3. Degradation policy

При overload (CPU 95%, 200 live viewers):

| Priority | Component | Action |
|----------|-----------|--------|
| 1 | | |
| 2 | | |
| 3 | | |

### 4. Test plan

Как проверяете failover ежемесячно (chaos steps).

## Критерии приёмки

- [ ] RTO/RPO согласованы с «30 s gap» requirement
- [ ] Hot standby justified vs cold
- [ ] Merge-back failure mode (failover disk full)
- [ ] Test plan executable без production risk (staging)

## Референсы

- [Milestone failover](https://doc.milestonesys.com/latest/en-us/feature_flags/ff_recordingserverfailover/mc_failoverrecordingserversexplained.htm)
