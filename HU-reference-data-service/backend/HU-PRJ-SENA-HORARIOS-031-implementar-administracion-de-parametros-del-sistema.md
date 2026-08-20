# HU-PRJ-SENA-HORARIOS-031: Implementar administración de parámetros del sistema

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-033 | Sprint: Sprint 3
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Implementar administración de parámetros del sistema

## Descripción
Implementar los casos de uso de lectura y actualización de parámetros de configuración (patrón EAV), sin operación de borrado.

## Historia

**Como** administrador de sistema,
**quiero** crear y actualizar parámetros de configuración del sistema,
**para** ajustar reglas operacionales sin requerir un nuevo despliegue.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `POST /parameters` crea un parámetro con `key` único, `value` y `value_type` en (`integer`, `string`, `boolean`, `json`). | Sí |
| AC-002 | `GET /parameters` lista y filtra por `key` y `value_type`. | Sí |
| AC-003 | `PUT /parameters/{id}` actualiza el `value`; no existe `DELETE`. | Sí |
| AC-004 | Solo `SYSTEM_ADMIN` puede crear/editar; `CENTER_DIRECTOR` y `ADMIN_STAFF` solo consultan. | Sí |
| AC-005 | El `value` se valida contra `value_type` en el caso de uso antes de persistir. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Validación de `value_type` implementada como strategy en la capa de aplicación (un validador por tipo); patrón EAV (DEC-005), sin soft delete por diseño.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-024` | Bloqueante | Requiere autenticación/RBAC operativo |

## Prioridad

**MoSCoW: Should**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Lista inicial de parámetros de negocio confirmada con producto (RN-REF-04).

## Definition of Done (DoD) — Alcance: `main`

- [ ] Endpoints `POST`/`GET`/`PUT` de `parameters` mergeados a `main`.
- [ ] Validación de `value_type` cubierta por pruebas.
- [ ] Ausencia de `DELETE` documentada en `contract.md`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 5 |
| Complejidad | Baja |
| Prioridad MoSCoW | Should |
| Sprint objetivo | Sprint 3 |
| Tiempo estimado | 3 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-033 | Parámetros del sistema |
| Requisito funcional | RF-REF-03 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-031 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-04 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
