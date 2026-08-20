# HU-PRJ-SENA-HORARIOS-033: Implementar reintentos y enrutamiento a DLQ para eventos fallidos

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-034 | Sprint: Sprint 4
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go) / infraestructura de mensajería`

---

## Nombre
Implementar reintentos y enrutamiento a DLQ para eventos fallidos

## Descripción
Configurar la política de reintentos con backoff exponencial y el enrutamiento a `reference-data-events.dlq` para los eventos que fallan en su entrega, con alertas operativas.

## Historia

**Como** equipo de plataforma / operaciones,
**quiero** que los eventos fallidos se reintenten automáticamente y se enruten a una DLQ tras agotar los reintentos,
**para** no perder cambios de datos maestros ni descartarlos silenciosamente.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | Un evento fallido se reintenta hasta 3 veces con backoff exponencial (1s, 5s, 30s). | Sí |
| AC-002 | Tras agotar los 3 reintentos, el evento se enruta a `reference-data-events.dlq`. | Sí |
| AC-003 | Los mensajes en la DLQ se retienen 7 días. | Sí |
| AC-004 | Se dispara una alerta (Slack/PagerDuty) si la DLQ supera 0 mensajes en una ventana de 5 minutos. | Sí |
| AC-005 | Ningún mensaje se descarta de forma silenciosa (verificable con prueba de falla simulada del broker). | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Política configurada a nivel del adaptador `amqp` (reintentos) y de infraestructura del broker (DLQ); documentada en `runbook.md`.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-032` | Bloqueante | Requiere que los eventos ya se estén publicando |

## Prioridad

**MoSCoW: Could**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Infraestructura de alertas (Slack/PagerDuty) disponible.
- [ ] HU-PRJ-SENA-HORARIOS-032 en estado `Listo` o `Hecho`.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Política de reintentos y DLQ configurada y mergeada a `main` (IaC o configuración del broker).
- [ ] `runbook.md` actualizado con el procedimiento de reproceso de la DLQ.
- [ ] Alerta probada en ambiente de staging.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 3 |
| Complejidad | Baja |
| Prioridad MoSCoW | Could |
| Sprint objetivo | Sprint 4 |
| Tiempo estimado | 2 días (1 backend Go / DevOps) |

## Persona / rol responsable

Equipo de plataforma / Operaciones (13-operations).

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-034 | Eventos y confiabilidad de datos maestros |
| Requisito funcional | RF-AUD-02 (soporte) | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-033 | [11-quality/](../../../11-quality/) |
| ADR relacionada | ADR-001 | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-CROSS-01 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
