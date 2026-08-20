# HU-PRJ-SENA-HORARIOS-026: Exponer consulta de catálogos activos del sistema

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-032 | Sprint: Sprint 1
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Exponer consulta de catálogos activos del sistema

## Descripción
Implementar el caso de uso y el adaptador REST de lectura de `catalog` y `catalog_detail` (anidado bajo su catálogo padre) para que cualquier módulo lo use como lista de selección.

## Historia

**Como** usuario autenticado del sistema (cualquier rol),
**quiero** consultar los catálogos y sus valores activos,
**para** usarlos como listas de selección en formularios y validaciones.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `GET /catalogs` lista catálogos, filtrable por `code` e `is_active`. | Sí |
| AC-002 | `GET /catalogs/{id}` devuelve el detalle del catálogo. | Sí |
| AC-003 | `GET /catalogs/{catalog_id}/details` lista los valores del catálogo padre, ordenados por `display_order`. | Sí |
| AC-004 | `GET /catalogs/{catalog_id}/details/{id}` devuelve el detalle de un valor específico. | Sí |
| AC-005 | `catalog_detail` nunca se expone fuera de su `catalog` padre. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Agregado `Catalog` (raíz) con `CatalogDetail` como entidad hija en el mismo agregado (DEC-002); el repositorio persiste ambos de forma transaccional.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-024` | Bloqueante | Requiere el middleware de autenticación/RBAC ya operativo |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Modelo `catalog`/`catalog_detail` estable.
- [ ] DEC-002 aceptada.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Endpoints `GET` de `catalogs` y `catalog_detail` mergeados a `main` con pruebas.
- [ ] Validado por al menos un consumidor.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 5 |
| Complejidad | Baja |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 1 |
| Tiempo estimado | 3 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-032 | Catálogos del sistema |
| Requisito funcional | RF-REF-02 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-026 | [11-quality/](../../../11-quality/) |
| ADR relacionada | ADR-004 | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-03 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
