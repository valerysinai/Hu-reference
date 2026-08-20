# HU-PRJ-SENA-HORARIOS-029: Implementar administración de centros de formación y unidades institucionales

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-031 | Sprint: Sprint 2
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Implementar administración de centros de formación y unidades institucionales

## Descripción
Implementar los casos de uso de escritura para centros de formación y sus unidades/sedes, garantizando la inmutabilidad del `center_code` y disparando el evento de dominio correspondiente.

## Historia

**Como** funcionario administrativo o administrador de sistema,
**quiero** crear, actualizar y desactivar centros de formación y sus unidades/sedes institucionales,
**para** reflejar correctamente la estructura operativa del SENA que usan fichas, ambientes y actores.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `POST /training-centers` crea un centro con `center_code` único, asociado a un `municipality_id` existente. | Sí |
| AC-002 | El `center_code` es inmutable tras la creación; un intento de modificarlo se rechaza en el dominio. | Sí |
| AC-003 | Un centro no puede reasignarse a otro municipio una vez creado. | Sí |
| AC-004 | `POST /institutional-units` crea una unidad con `unit_type` en (`ACADEMIC`, `ADMINISTRATIVE`, `MIXED`). | Sí |
| AC-005 | `DELETE` es soft delete vía `is_active = false` en ambos recursos. | Sí |
| AC-006 | Al crear un centro se publica el evento `reference.training_center.created` (ver HU-032). | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). `center_code` modelado como value object inmutable en el dominio (sin setter). `phone` es PII: enmascarar en logs del adaptador HTTP y en el publisher de eventos.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-028` | Bloqueante | Requiere que exista el municipality al que se asocia el centro |
| `HU-PRJ-SENA-HORARIOS-032` | Referencia | Publicación del evento reference.training_center.created |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] RN-REF-01/RN-REF-02 confirmadas con negocio.
- [ ] HU-PRJ-SENA-HORARIOS-028 en estado `Listo` o `Hecho`.

## Definition of Done (DoD) — Alcance: `main`

- [ ] CRUD de `training_center` e `institutional_unit` mergeado a `main`.
- [ ] Prueba que confirma que `center_code` es inmutable.
- [ ] Prueba de emisión del evento `reference.training_center.created`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 8 |
| Complejidad | Media |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 2 |
| Tiempo estimado | 5 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-031 | Jerarquía institucional |
| Requisito funcional | RF-REF-01 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-029 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-01, RN-REF-02 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
