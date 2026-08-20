# HU-PRJ-SENA-HORARIOS-027: Exponer reporte consolidado de catálogos activos

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-032 | Sprint: Sprint 1
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Exponer reporte consolidado de catálogos activos

## Descripción
Implementar `GET /reports/active-catalog`: un caso de uso de solo lectura que devuelve el inventario de catálogos activos con sus valores activos en una sola llamada, evitando el patrón N+1 en los consumidores.

## Historia

**Como** frontend o servicio consumidor con permiso `REF_CATALOG_VIEW`,
**quiero** obtener en una sola llamada el inventario de catálogos activos con sus valores activos,
**para** precargar todos los selects/dropdowns del sistema sin resolver cada catálogo por separado.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `GET /reports/active-catalog` devuelve todos los catálogos activos con sus `catalog_detail` activos, paginado por offset. | Sí |
| AC-002 | Admite el filtro opcional `catalog_code`. | Sí |
| AC-003 | Requiere el feature `REF_CATALOG_VIEW`. | Sí |
| AC-004 | El origen de datos es `catalog` + `catalog_detail` con `is_active = true`. | Sí |
| AC-005 | El reporte es de solo lectura; no admite `POST`/`PUT`/`DELETE`. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Caso de uso de agregación (read model) que consulta el repositorio con un `JOIN` optimizado; no reutiliza los casos de uso de HU-026 uno por uno (evita N+1 también a nivel interno).

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-026` | Bloqueante | Requiere que catalog/catalog_detail estén implementados |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] HU-PRJ-SENA-HORARIOS-026 completada.
- [ ] Formato de respuesta acordado con los consumidores.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Endpoint mergeado a `main`.
- [ ] Probado con la carga representativa de todos los catálogos actuales.
- [ ] Documentado en `contract.md`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 3 |
| Complejidad | Baja |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 1 |
| Tiempo estimado | 2 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-032 | Catálogos del sistema |
| Requisito funcional | RF-REF-02 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-027 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-03 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
