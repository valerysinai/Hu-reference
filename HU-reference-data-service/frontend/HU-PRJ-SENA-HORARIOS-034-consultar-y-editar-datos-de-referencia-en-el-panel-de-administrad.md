# HU-PRJ-SENA-HORARIOS-034: Consultar y editar datos de referencia en el panel de administrador

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-035 | Sprint: Sprint 2
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Frontend (reference-mfe)** | Servicio/MFE: `reference-mfe`

---

## Nombre
Consultar y editar datos de referencia en el panel de administrador

## Descripción
Construir la pantalla **05-P7 «Administración — Datos de referencia»** (listado) y el modal **05-P8 «Editar catálogo/valor/parámetro»**, en la ruta `/admin/datos-referencia`. La pantalla es de solo lectura para `CENTER_DIRECTOR` (👁) y editable para `ADMIN_STAFF`/`SYSTEM_ADMIN` (✅), según la matriz de visibilidad RBAC de `sitemap.md`.

## Historia

**Como** Director de centro (solo lectura) o Funcionario Administrativo/Administrador de Sistema (lectura y edición),
**quiero** ver el listado de datos de referencia y, si tengo permiso, editarlos desde un modal,
**para** consultar o mantener actualizada la configuración institucional sin salir del panel de administración.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | La ruta `/admin/datos-referencia` lista jerarquía y catálogos consumiendo `GET /macroregions.../catalogs` de la API. | Sí |
| AC-002 | Para `CENTER_DIRECTOR` la pantalla se renderiza en modo solo-lectura (sin botones de edición). | Sí |
| AC-003 | Para `ADMIN_STAFF`/`SYSTEM_ADMIN` cada fila tiene una acción «Editar» que abre el modal 05-P8. | Sí |
| AC-004 | El modal envía `PUT` al endpoint correspondiente y refresca el listado al guardar, mostrando errores del envelope estándar (`error.code`, `error.message`) de forma legible. | Sí |
| AC-005 | Un usuario sin `REF_HIERARCHY_VIEW`/`REF_CATALOG_VIEW` no ve la entrada de menú «Datos de referencia». | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack/arquitectura de UI:** micro-frontend `reference-mfe` (patrón MFE del sistema, ver `12-ux-ui/mockup-ddd/screen-inventory.md`), consume exclusivamente la API REST de `reference-data-service` (`reference-data.yaml`), nunca la base de datos directamente. Usa los tokens y componentes de `design-system.md`. Requiere componer resultados de dos recursos de API (jerarquía + catálogos) en un solo listado; usar el reporte `GET /reports/active-catalog` (HU-027 backend) para la parte de catálogos y evitar N+1 desde el propio frontend.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-025` | Bloqueante | Backend: lectura de jerarquía institucional |
| `HU-PRJ-SENA-HORARIOS-027` | Bloqueante | Backend: reporte consolidado de catálogos activos |
| `HU-PRJ-SENA-HORARIOS-030` | Bloqueante | Backend: escritura de catálogos (usada por el modal de edición) |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Wireframe/mockup de 05-P7 y 05-P8 disponible (`wireframes.md`, `mockup-ddd/`).
- [ ] HU-PRJ-SENA-HORARIOS-025 y HU-PRJ-SENA-HORARIOS-027 (backend) en `Listo` o `Hecho` en ambiente de pruebas.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Pantalla y modal mergeados a `main` del repo de `reference-mfe`.
- [ ] Prueba de UI que valida el modo solo-lectura para Director vs edición para Admin/Sysadmin.
- [ ] Manejo de errores del envelope estándar verificado (caso `RESOURCE_NOT_FOUND`, `SCOPE_VIOLATION`).

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 8 |
| Complejidad | Media |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 2 |
| Tiempo estimado | 5 días (1 frontend) |

## Persona / rol responsable

Director de Centro (consulta), Funcionario Administrativo / Administrador de Sistema (edición).

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-035 | UI de datos de referencia (reference-mfe) |
| Requisito funcional | RF-REF-01, RF-REF-02 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-034 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-03 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
