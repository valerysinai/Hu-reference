# HU-PRJ-SENA-HORARIOS-037: Administrar catálogos y parámetros en el backoffice

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-035 | Sprint: Sprint 3
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Frontend (reference-mfe)** | Servicio/MFE: `reference-mfe`

---

## Nombre
Administrar catálogos y parámetros en el backoffice

## Descripción
Construir la pantalla **06-P4 «Parametrización»** (listado, en `/backoffice/parametrizacion`) y los modales **06-P9 «Formularios CRUD catálogos/parámetros»**, para que back-office administre catálogos, sus valores y los parámetros del sistema.

## Historia

**Como** Funcionario Administrativo o Administrador de Sistema,
**quiero** administrar catálogos, sus valores y los parámetros del sistema desde el backoffice,
**para** mantener actualizadas las listas de selección y las reglas de configuración sin depender de un despliegue.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | La ruta `/backoffice/parametrizacion` lista catálogos y parámetros en pestañas o secciones separadas. | Sí |
| AC-002 | El modal CRUD de catálogos permite crear/editar catálogo, agregar/editar/desactivar valores (`catalog_detail`). | Sí |
| AC-003 | El modal CRUD de parámetros permite crear parámetros y editar su `value`; **no ofrece opción de eliminar** (refleja que `parameter` no tiene `DELETE` en la API). | Sí |
| AC-004 | El formulario de parámetros valida el `value` según `value_type` seleccionado antes de enviarlo (integer/string/boolean/json). | Sí |
| AC-005 | Solo `ADMIN_STAFF`/`SYSTEM_ADMIN` acceden a esta ruta (según matriz de visibilidad de `sitemap.md`). | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack/arquitectura de UI:** micro-frontend `reference-mfe` (patrón MFE del sistema, ver `12-ux-ui/mockup-ddd/screen-inventory.md`), consume exclusivamente la API REST de `reference-data-service` (`reference-data.yaml`), nunca la base de datos directamente. Usa los tokens y componentes de `design-system.md`. El formulario de parámetros debe renderizar un input distinto según `value_type` (numérico, texto, switch booleano, editor JSON) para prevenir errores de formato antes de llegar a la API.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-026` | Bloqueante | Backend: lectura de catálogos |
| `HU-PRJ-SENA-HORARIOS-030` | Bloqueante | Backend: escritura de catálogos y valores |
| `HU-PRJ-SENA-HORARIOS-031` | Bloqueante | Backend: lectura/escritura de parámetros del sistema |

## Prioridad

**MoSCoW: Should**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Mockup de 06-P4 y 06-P9 disponible.
- [ ] HU-PRJ-SENA-HORARIOS-030 y HU-PRJ-SENA-HORARIOS-031 (backend) en `Listo` o `Hecho` en ambiente de pruebas.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Pantalla y modales mergeados a `main` del repo de `reference-mfe`.
- [ ] Prueba de UI que confirma que el modal de parámetros no expone acción de borrado.
- [ ] Prueba de UI de validación de `value` según `value_type`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 8 |
| Complejidad | Media |
| Prioridad MoSCoW | Should |
| Sprint objetivo | Sprint 3 |
| Tiempo estimado | 5 días (1 frontend) |

## Persona / rol responsable

Funcionario Administrativo (ADMIN_STAFF), Administrador de Sistema (SYSTEM_ADMIN).

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-035 | UI de datos de referencia (reference-mfe) |
| Requisito funcional | RF-REF-02, RF-REF-03 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-037 | [11-quality/](../../../11-quality/) |
| ADR relacionada | ADR-004 | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-03, RN-REF-04 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
