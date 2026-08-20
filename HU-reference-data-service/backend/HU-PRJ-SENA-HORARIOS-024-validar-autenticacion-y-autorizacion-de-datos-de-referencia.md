# HU-PRJ-SENA-HORARIOS-024: Validar autenticación y autorización de datos de referencia

> Estado: Backlog | Última actualización: 2026-08-20
> Épica: EPC-03 — Datos maestros institucionales | Feature: FEA-030 | Sprint: Sprint 1
> Tracker: [Ver en tracker](<pendiente>)
> Tipo: **Backend (Go · DDD · Hexagonal)** | Servicio/MFE: `reference-data-service (Go)`

---

## Nombre
Validar autenticación y autorización de datos de referencia

## Descripción
Implementar el middleware transversal (adaptador HTTP de entrada) que valida el JWT emitido por `iam-service` en cada solicitud y autoriza la operación por feature RBAC del módulo `MOD_REFERENCE` (`REF_HIERARCHY_VIEW/MANAGE`, `REF_CATALOG_VIEW/MANAGE`, `REF_PARAMETER_VIEW/MANAGE`). Es la base técnica de la que dependen todos los casos de uso del servicio.

## Historia

**Como** consumidor autenticado del sistema (cualquier rol o servicio),
**quiero** que cada solicitud a reference-data-service sea validada por JWT y autorizada por feature RBAC,
**para** que solo usuarios y servicios con permiso accedan o modifiquen datos maestros.

## Criterios de aceptación

| ID | Criterio | Testeable |
|----|----------|-----------|
| AC-001 | Toda solicitud sin header `Authorization: Bearer <JWT>` válido responde `401`. | Sí |
| AC-002 | Un usuario sin el feature `REF_*` requerido para la operación responde `403` con el envelope estándar de error (guidelines §7). | Sí |
| AC-003 | El JWT se valida contra `iam-service` (o su llave pública) en cada request; `reference-data-service` no mantiene sesión propia. | Sí |
| AC-004 | Cada endpoint del contrato queda mapeado a su feature correspondiente según `contract.md`. | Sí |

> Los criterios deben ser verificables, específicos y acordados con producto antes de pasar a `Listo`.

## Notas técnicas

**Stack:** Go · DDD · arquitectura hexagonal (puertos y adaptadores). Capa de dominio (entidades + reglas de negocio) sin dependencias de framework; capa de aplicación (casos de uso) orquesta puertos; adaptadores de infraestructura: `postgres` (repositorio), `http` (handler REST, expone `reference-data.yaml`), `amqp` (publisher de eventos hacia `reference-data-events`). Implementar como middleware HTTP (adaptador de entrada) desacoplado de los casos de uso; el dominio nunca conoce JWT/HTTP. Dependencia síncrona de `iam-service` (servicio base, ver README.md).

## Dependencias

| HU / Artefacto | Tipo | Descripción |
|----------------|------|-------------|
| `HU-PRJ-SENA-HORARIOS-016` | Bloqueante | Login e iam-service deben emitir JWT válido antes de poder validarlo aquí |
| `HU-PRJ-SENA-HORARIOS-017` | Bloqueante | Control de acceso por feature + scope (RF-IAM-03) debe estar definido en iam-service |

## Prioridad

**MoSCoW: Must**

## Definition of Ready (DoR) — Requerido para iniciar

- [ ] JWT válido de `iam-service` disponible en ambiente de pruebas.
- [ ] Matriz de features `REF_*` aprobada en `rbac-design.md`.
- [ ] El contrato `reference-data.yaml` define el feature requerido por cada endpoint.

## Definition of Done (DoD) — Alcance: `main`

- [ ] Middleware de autenticación/RBAC mergeado a `main` con pruebas unitarias (`go test`) de `401`/`403` por cada feature `REF_*`.
- [ ] Mapeo endpoint↔feature documentado en `contract.md`.

## Estimación

| Campo | Valor |
|-------|-------|
| Story points | 5 |
| Complejidad | Media |
| Prioridad MoSCoW | Must |
| Sprint objetivo | Sprint 1 |
| Tiempo estimado | 3 días (1 backend Go) |

## Persona / rol responsable

Equipo Backend (Go) — reference-data-service.

## Trazabilidad

| Tipo | ID | Referencia |
|------|----|-----------|
| Épica | EPC-03 | Datos maestros institucionales |
| Feature | FEA-030 | Acceso y autorización a datos de referencia |
| Requisito funcional | RF-IAM-03 (soporte) | [functional.md](../../../04-requirements/functional.md) |
| Caso de prueba | TC-024 | [11-quality/](../../../11-quality/) |
| ADR relacionada | — | [05-architecture/decisions/records/](../../../05-architecture/decisions/records/) |
| Regla de negocio | RN-IAM-03 | [02-domain/entities-and-rules.md](../../../02-domain/entities-and-rules.md) |
