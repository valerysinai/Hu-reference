# HU-PRJ-SENA-HORARIOS-025: Exponer consulta de la jerarquía institucional completa

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-031 | Sprint: Sprint 1
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Exponer consulta de la jerarquía institucional completa

## Descripción
Implementar el caso de uso y el adaptador REST de lectura para los 6 niveles de la jerarquía institucional (`macroregion → microregion → department → municipality → training_center → institutional_unit`), con listados paginados y filtro por el id del nivel padre inmediato.

## Historia

**Como** usuario con permiso `REF_HIERARCHY_VIEW` (todos los roles salvo Aprendiz),
**quiero** consultar los niveles de la jerarquía institucional con filtros por nivel padre,
**para** ubicar correctamente centros y sedes al operar otros módulos (fichas, ambientes, actores).

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `GET /macroregions`, `/microregions`, `/departments`, `/municipalities`, `/training-centers`, `/institutional-units` responden lista paginada con el envelope `{data, pagination}`. | Sí |
| AC-002 | Cada listado admite filtro por el id del nivel padre inmediato según `contract.md`. | Sí |
| AC-003 | `GET /training-centers` admite además el filtro `center_code`. | Sí |
| AC-004 | `GET /institutional-units` admite además el filtro `unit_type`. | Sí |
| AC-005 | `GET /{recurso}/{id}` devuelve el detalle o `404 RESOURCE_NOT_FOUND` si no existe. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Repositorio `postgres` por agregado (uno por nivel jerárquico), casos de uso de solo lectura sin efectos secundarios. Modelo de árbol simple con `parent_id` (DEC-004), consultas de subárbol vía CTE recursivo si se requieren a futuro.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-024` | Bloqueante | Requiere el middleware de autenticación/RBAC ya operativo |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Modelo de datos `data-model.md` aprobado (🟢 Estable).
- [ ] `reference-data.yaml` define los 6 recursos de jerarquía con sus filtros.

## Definition of Done (DoD) — Alcance: `main`

- [ ] 6 endpoints `GET` (lista + detalle) mergeados a `main` con pruebas de contrato y paginación (`go test` + prueba de contrato OpenAPI).
- [ ] Consumido exitosamente por al menos un servicio cliente en ambiente de prueba.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 8 |
| Complejidad | Media |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 1 |
| Tiempo estimado | 5 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-031 | Jerarquía institucional |
| Requisito funcional | RF-REF-01 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-025 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-01, RN-REF-02 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
