# HU-PRJ-SENA-HORARIOS-032: Implementar publicación de eventos de cambios en datos maestros

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-034 | Sprint: Sprint 3
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Implementar publicación de eventos de cambios en datos maestros

## Descripción
Implementar el adaptador `amqp` publisher que emite `reference.catalog.updated` y `reference.training_center.created` al topic `reference-data-events` con el envelope estándar.

## Historia

**Como** servicio consumidor de datos de referencia (audit-service, scheduling-service, actors-service),
**quiero** recibir eventos cuando cambian catálogos o se crea un centro de formación,
**para** invalidar mi caché local o registrar la auditoría sin consultar constantemente al servicio origen.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | Al modificar un catálogo o valor se publica `reference.catalog.updated` con envelope estándar (`envelope_version`, `event_id`, `event_type`, `source_service=reference-data-service`, `source_port=8002`, `occurred_at`, `correlation_id`, `payload`). | Sí |
| AC-002 | Al crear un `training_center` se publica `reference.training_center.created` con el mismo envelope. | Sí |
| AC-003 | `audit-service` registra ambos eventos en el log de auditoría. | Sí |
| AC-004 | Los eventos incluyen `updated_by`/`created_by`. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Publisher implementado como puerto de salida (`EventPublisher`) inyectado a los casos de uso de HU-029/HU-030; adaptador concreto usa `amqp091-go` o similar sobre RabbitMQ (ADR-001).

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-029` | Bloqueante | El evento de creación de centro se dispara desde esta operación |
| `HU-PRJ-SENA-HORARIOS-030` | Bloqueante | El evento de catálogo actualizado se dispara desde esta operación |

## Prioridad

**MoSCoW: Should**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] ADR-001 aceptado (broker de mensajería definido).
- [ ] Contrato de evento en `events.md` aprobado por los consumidores.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Publicación de ambos eventos mergeada a `main` junto con HU-PRJ-SENA-HORARIOS-029/HU-PRJ-SENA-HORARIOS-030.
- [ ] Prueba de integración que confirma el consumo y el formato del envelope.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 5 |
| Complejidad | Media |
| Prioridad MoSCoW | Should |
| Sprint objetivo | Sprint 3 |
| Tiempo estimado | 3 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-034 | Eventos y confiabilidad de datos maestros |
| Requisito funcional | RF-AUD-02 (soporte) | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-032 | [11-quality/](../../../11-quality/) |
| ADR relacionada | ADR-001 | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-CROSS-01 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
