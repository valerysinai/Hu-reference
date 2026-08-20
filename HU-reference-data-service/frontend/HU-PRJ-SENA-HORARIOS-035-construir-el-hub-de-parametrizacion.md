# HU-PRJ-SENA-HORARIOS-035: Construir el hub de parametrización

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-035 | Sprint: Sprint 2
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Frontend (reference-mfe)** | Servicio/MFE: `reference-mfe (shell)`

---

## Nombre
Construir el hub de parametrización

## Descripción
Construir la pantalla **07-P1 «Hub de parametrización»** en `/admin/parametrizacion`: el punto de entrada que compone y enlaza a los submódulos de parametrización de todo el sistema (currículo, jornadas, ambientes, monitoreo, estados de actores, geografía institucional, RBAC), varios de ellos servidos por otros MFE.

## Historia

**Como** Director de centro o Soporte,
**quiero** ver un hub único con acceso a todos los módulos de parametrización del sistema,
**para** configurar de forma centralizada los datos maestros que los flujos operativos requieren como prerrequisito.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | La ruta `/admin/parametrizacion` muestra las 8 tarjetas/enlaces de submódulo definidos en `screen-inventory.md` (07-P2 a 07-P8). | Sí |
| AC-002 | Cada tarjeta navega al submódulo correcto, incluidos los servidos por otros MFE (`academic-mfe`, `scheduling-mfe`, `environment-mfe`, `monitoring-mfe`, `actors-mfe`, `iam-mfe`). | Sí |
| AC-003 | El hub solo es visible para `CENTER_DIRECTOR` y Soporte (`director + soporte`), según `sitemap.md`. | Sí |
| AC-004 | Un usuario sin acceso a `/admin/parametrizacion` no ve la entrada de menú. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack/arquitectura de UI:** micro-frontend `reference-mfe` (patrón MFE del sistema, ver `12-ux-ui/mockup-ddd/screen-inventory.md`), consume exclusivamente la API REST de `reference-data-service` (`reference-data.yaml`), nunca la base de datos directamente. Usa los tokens y componentes de `design-system.md`. El shell (`reference-mfe (shell)`) monta el hub; no consume directamente la API de `reference-data-service` salvo para la tarjeta de Geografía institucional (HU-036), que sí navega a un submódulo propio de `reference-mfe`.

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-034` | Referencia | Comparte el shell y la navegación del área de administración |

## Prioridad

**MoSCoW: Should**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] Mockup del hub (07-P1) disponible.
- [ ] Rutas de los 8 submódulos confirmadas en `sitemap.md`.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Hub mergeado a `main` del repo de `reference-mfe`.
- [ ] Navegación a los 8 submódulos verificada (aunque algunos aún no estén implementados, deben degradar de forma controlada).

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 3 |
| Complejidad | Baja |
| Prioridad MoSCoW | Should |
| Sprint objetivo | Sprint 2 |
| Tiempo estimado | 2 días (1 frontend) |

## Persona / rol responsable

Director de Centro, Soporte.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-035 | UI de datos de referencia (reference-mfe) |
| Requisito funcional | RF-REF-01, RF-REF-02, RF-REF-03 | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-035 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | — | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
