# HU-PRJ-SENA-HORARIOS-028: Implementar administración de la jerarquía geográfica

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-031 | Sprint: Sprint 2
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Implementar administración de la jerarquía geográfica

## Descripción
Implementar los casos de uso de escritura (crear, actualizar, desactivar) para macrorregión, microrregión, departamento y municipio, con las validaciones de unicidad del dominio.

## Historia

**Como** funcionario administrativo o administrador de sistema,
**quiero** crear, actualizar y desactivar macrorregiones, microrregiones, departamentos y municipios,
**para** mantener actualizada la estructura geográfica que usa el resto del sistema.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | `POST`/`PUT` sobre `/macroregions`, `/microregions`, `/departments`, `/municipalities` crea/actualiza validando la unicidad de `code`/`dane_code`. | Sí |
| AC-002 | `DELETE` es soft delete vía `is_active = false`; no hay borrado físico. | Sí |
| AC-003 | `microregion` exige `macroregion_id` válido y `code` único dentro de su macrorregión. | Sí |
| AC-004 | `department` y `municipality` validan unicidad de `dane_code` a nivel nacional. | Sí |
| AC-005 | Solo usuarios con `REF_HIERARCHY_MANAGE` ejecutan estas operaciones; el resto recibe `403`. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Las validaciones de unicidad e invariantes viven en el dominio (value objects `Code`, `DaneCode`), no en la capa HTTP. FK padre→hijo con `ON DELETE RESTRICT` por defecto.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-024` | Bloqueante | Requiere autenticación/RBAC operativo |
| `HU-PRJ-SENA-HORARIOS-025` | Bloqueante | Reutiliza el modelo de lectura ya validado de la jerarquía |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Reglas de unicidad (`dane_code`, `code`) validadas con negocio.
- [ ] HU-PRJ-SENA-HORARIOS-025 en estado `Listo` o `Hecho`.

## Definition of Done (DoD) — Alcance: `main`

- [ ] CRUD de los 4 niveles mergeado a `main` con pruebas de unicidad y soft delete.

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
| Caso de prueba | TC-028 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-01, RN-REF-02 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
