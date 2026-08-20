# HU-PRJ-SENA-HORARIOS-030: Implementar administración de catálogos y sus valores

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-032 | Sprint: Sprint 2
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Implementar administración de catálogos y sus valores

## Descripción
Implementar los casos de uso de escritura para `catalog` y `catalog_detail`, publicando el evento de dominio `reference.catalog.updated` con el detalle de los ítems cambiados.

## Historia

**Como** funcionario administrativo o administrador de sistema,
**quiero** crear, actualizar, desactivar catálogos y agregar/editar/desactivar sus valores,
**para** que el resto de los módulos disponga de listas de selección consistentes y actualizadas sin despliegues.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `POST /catalogs` crea un catálogo con `code` único. | Sí |
| AC-002 | `POST /catalogs/{catalog_id}/details` agrega un valor con `code` único dentro del catálogo padre. | Sí |
| AC-003 | `PUT` permite editar `name`/`label`/`display_order`/`is_active`; `DELETE` es soft delete. | Sí |
| AC-004 | Al modificar un catálogo o sus valores se dispara `reference.catalog.updated` con `changed_items` y `change_type` (`ADDED`/`UPDATED`/`DEACTIVATED`). | Sí |
| AC-005 | Solo usuarios con `REF_CATALOG_MANAGE` ejecutan escritura. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). El caso de uso de escritura acumula los `changed_items` durante la transacción y los pasa al adaptador `amqp` al confirmar (outbox pattern recomendado para consistencia con la BD).

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-026` | Bloqueante | Reutiliza el modelo de lectura ya validado de catálogos |
| `HU-PRJ-SENA-HORARIOS-032` | Referencia | Publicación del evento reference.catalog.updated |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] HU-PRJ-SENA-HORARIOS-026 en estado `Listo` o `Hecho`.
- [ ] Formato del evento acordado con los consumidores.

## Definition of Done (DoD) — Alcance: `main`

- [ ] CRUD de `catalog` y `catalog_detail` mergeado a `main`.
- [ ] Prueba que valida la unicidad de `code` dentro del catálogo.
- [ ] Prueba de emisión del evento con `changed_items` correcto.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 5 |
| Complejidad | Media |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 2 |
| Tiempo estimado | 4 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-032 | Catálogos del sistema |
| Requisito funcional | RF-REF-02 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-030 | [11-quality/](../../../11-quality/) |
| ADR relacionada | ADR-004 | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-03 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
