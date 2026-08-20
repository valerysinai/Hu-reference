# HU-PRJ-SENA-HORARIOS-036: Administrar la geografía institucional desde parametrización

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-035 | Sprint: Sprint 3
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Frontend (reference-mfe)** | Servicio/MFE: `reference-mfe`

---

## Nombre
Administrar la geografía institucional desde parametrización

## Descripción
Construir la pantalla **07-P7 «Geografía institucional»** en `/admin/parametrizacion/geografia`: formularios para crear/editar/desactivar macrorregión, microrregión, departamento, municipio, centro de formación y unidad institucional.

## Historia

**Como** Director de centro o Soporte,
**quiero** administrar la jerarquía geográfica-institucional desde una pantalla dedicada,
**para** mantener actualizada la estructura que usan fichas, ambientes y actores.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | La pantalla lista los 6 niveles jerárquicos con navegación tipo árbol o breadcrumb (padre → hijo). | Sí |
| AC-002 | Cada nivel tiene formulario de creación/edición que consume `POST`/`PUT` de la API correspondiente. | Sí |
| AC-003 | El campo `center_code` se muestra como no editable una vez creado el centro (refleja la inmutabilidad del dominio). | Sí |
| AC-004 | Las acciones de escritura solo están disponibles si el usuario tiene `REF_HIERARCHY_MANAGE`; sin ese permiso la pantalla se muestra en solo lectura. | Sí |
| AC-005 | Los errores de unicidad (`code`, `dane_code`) del envelope estándar se muestran junto al campo correspondiente del formulario. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack/arquitectura de UI:** micro-frontend `reference-mfe` (patrón MFE del sistema, ver `12-ux-ui/mockup-ddd/screen-inventory.md`), consume exclusivamente la API REST de `reference-data-service` (`reference-data.yaml`), nunca la base de datos directamente. Usa los tokens y componentes de `design-system.md`. Reutiliza los mismos componentes de formulario para los 6 niveles (mismo patrón jerárquico); el árbol de navegación puede construirse client-side sobre las respuestas paginadas de HU-025 filtradas por padre.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-025` | Bloqueante | Backend: lectura de jerarquía institucional |
| `HU-PRJ-SENA-HORARIOS-028` | Bloqueante | Backend: escritura de niveles geográficos |
| `HU-PRJ-SENA-HORARIOS-029` | Bloqueante | Backend: escritura de centros y unidades institucionales |
| `HU-PRJ-SENA-HORARIOS-035` | Bloqueante | Se navega a esta pantalla desde el hub de parametrización |

## Prioridad

**MoSCoW: Should**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Mockup de 07-P7 disponible.
- [ ] HU-PRJ-SENA-HORARIOS-028 y HU-PRJ-SENA-HORARIOS-029 (backend) en `Listo` o `Hecho` en ambiente de pruebas.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Pantalla mergeada a `main` del repo de `reference-mfe`.
- [ ] Prueba de UI que cubre creación, edición e intento de editar `center_code` (debe bloquearse en la UI).
- [ ] Prueba de UI en modo solo-lectura sin `REF_HIERARCHY_MANAGE`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 8 |
| Complejidad | Media |
| Prioridad MoSCoW | Should |
| Sprint objetivo | Sprint 3 |
| Tiempo estimado | 5 días (1 frontend) |

## Persona / rol responsable

Director de Centro, Soporte.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-035 | UI de datos de referencia (reference-mfe) |
| Requisito funcional | RF-REF-01 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-036 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-REF-01, RN-REF-02 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
