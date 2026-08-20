# Backlog de Historias de Usuario — `reference-data-service`

> Épica: **EPC-03 — Datos maestros institucionales** (Must · Fase 1) · Project key: `PRJ-SENA-HORARIOS`
> **Backend:** `reference-data-service` — Go · DDD · arquitectura hexagonal.
> **Frontend:** `reference-mfe` — micro-frontend que consume exclusivamente la API REST del backend.
> Fuentes: `04-requirements/*`, `02-domain/entities-and-rules.md`, `09-microservices/services/02-reference-data-service/*`,
> `12-ux-ui/mockup-ddd/screen-inventory.md` y `sitemap.md` (pantallas reales de `reference-mfe`).

Las 14 HU se separan en dos carpetas — `backend/` y `frontend/` — porque son equipos y repos distintos:
el backend implementa la API (Go, DDD, hexagonal) y el frontend (`reference-mfe`) la consume desde las
6 pantallas ya inventariadas en `12-ux-ui`. Cada HU de frontend declara como dependencia bloqueante la(s)
HU de backend de las que depende.

---

## 🔧 BACKEND — `reference-data-service` (Go · DDD · Hexagonal)

| # | HU | Título | Prioridad | Sprint | SP | Tiempo |
|---|----|--------|:---:|:---:|:---:|---|
| 1 | HU-PRJ-SENA-HORARIOS-024 | Validar autenticación y autorización de datos de referencia | **Must** | Sprint 1 | 5 | 3 días |
| 2 | HU-PRJ-SENA-HORARIOS-025 | Exponer consulta de la jerarquía institucional completa | **Must** | Sprint 1 | 8 | 5 días |
| 3 | HU-PRJ-SENA-HORARIOS-026 | Exponer consulta de catálogos activos del sistema | **Must** | Sprint 1 | 5 | 3 días |
| 4 | HU-PRJ-SENA-HORARIOS-027 | Exponer reporte consolidado de catálogos activos | **Must** | Sprint 1 | 3 | 2 días |
| 5 | HU-PRJ-SENA-HORARIOS-028 | Implementar administración de la jerarquía geográfica | **Must** | Sprint 2 | 8 | 5 días |
| 6 | HU-PRJ-SENA-HORARIOS-029 | Implementar administración de centros de formación y unidades institucionales | **Must** | Sprint 2 | 8 | 5 días |
| 7 | HU-PRJ-SENA-HORARIOS-030 | Implementar administración de catálogos y sus valores | **Must** | Sprint 2 | 5 | 4 días |
| 8 | HU-PRJ-SENA-HORARIOS-031 | Implementar administración de parámetros del sistema | Should | Sprint 3 | 5 | 3 días |
| 9 | HU-PRJ-SENA-HORARIOS-032 | Implementar publicación de eventos de cambios en datos maestros | Should | Sprint 3 | 5 | 3 días |
| 10 | HU-PRJ-SENA-HORARIOS-033 | Implementar reintentos y enrutamiento a DLQ para eventos fallidos | Could | Sprint 4 | 3 | 2 días |

**Subtotal backend:** 55 SP · ~35 días-persona.

**Notas de arquitectura (todas las HU backend):** capa de dominio (entidades + reglas, sin dependencias de
framework) → capa de aplicación (casos de uso, puertos) → adaptadores de infraestructura (`postgres`
repositorio, `http` handler REST sobre `reference-data.yaml`, `amqp` publisher hacia `reference-data-events`).
Las validaciones de negocio (unicidad, inmutabilidad de `center_code`, `value_type` de parámetros) viven en
el dominio/aplicación, nunca en el adaptador HTTP.

---

## 🎨 FRONTEND — `reference-mfe`

Basadas en las **6 pantallas reales** ya inventariadas para `reference-mfe` en
`12-ux-ui/mockup-ddd/screen-inventory.md` (05-P7, 05-P8, 06-P4, 06-P9, 07-P1, 07-P7).

| # | HU | Título | Prioridad | Sprint | SP | Tiempo | Pantalla(s) |
|---|----|--------|:---:|:---:|:---:|---|---|
| 1 | HU-PRJ-SENA-HORARIOS-034 | Consultar y editar datos de referencia en el panel de administrador | **Must** | Sprint 2 | 8 | 5 días | 05-P7 + 05-P8 |
| 2 | HU-PRJ-SENA-HORARIOS-035 | Construir el hub de parametrización | Should | Sprint 2 | 3 | 2 días | 07-P1 |
| 3 | HU-PRJ-SENA-HORARIOS-036 | Administrar la geografía institucional desde parametrización | Should | Sprint 3 | 8 | 5 días | 07-P7 |
| 4 | HU-PRJ-SENA-HORARIOS-037 | Administrar catálogos y parámetros en el backoffice | Should | Sprint 3 | 8 | 5 días | 06-P4 + 06-P9 |

**Subtotal frontend:** 27 SP · ~17 días-persona.

**Notas de arquitectura (todas las HU frontend):** el MFE `reference-mfe` consume exclusivamente la API
REST del backend (nunca la base de datos), usa los tokens/componentes de `design-system.md`, y se integra
al `shell-host` según `navigation-map.md`.

---

## 🔗 Matriz de dependencia Frontend → Backend

| HU Frontend | Depende de (bloqueante) |
|---|---|
| HU-034 (Datos de referencia + editar) | HU-025, HU-027, HU-030 |
| HU-035 (Hub de parametrización) | — (solo navegación; comparte shell con HU-034) |
| HU-036 (Geografía institucional) | HU-025, HU-028, HU-029, HU-035 |
| HU-037 (Catálogos y parámetros backoffice) | HU-026, HU-030, HU-031 |

Ninguna HU de frontend puede pasar a `Listo` sin que su(s) HU de backend bloqueante(s) estén al menos en
`Listo` en ambiente de pruebas (mock o real).

## Roadmap sugerido (backend y frontend en paralelo por sprint)

```
Sprint 1 — Backend: HU-024 → HU-025 → HU-026 → HU-027            (Frontend: sin trabajo, esperando API)
Sprint 2 — Backend: HU-028 → HU-029 → HU-030   Frontend: HU-034 → HU-035  (contra API de Sprint 1)
Sprint 3 — Backend: HU-031 → HU-032            Frontend: HU-036 → HU-037  (contra API de Sprint 2)
Sprint 4 — Backend: HU-033                     Frontend: —
```

El frontend siempre va **un sprint detrás** del backend del que depende, para consumir contra API ya
implementada y no contra mocks todo el ciclo.

## Totales

| | HU | Story points | Tiempo estimado |
|---|:--:|:--:|---|
| Backend | 10 | 55 | ~35 días-persona (1 dev Go) |
| Frontend | 4 | 27 | ~17 días-persona (1 dev frontend) |
| **Total** | **14** | **82** | — |

## Gaps y puntos abiertos

- `events.md` no define eventos para altas/cambios en `macroregion`/`microregion`/`department`/`municipality`
  (solo cubre `catalog` y `training_center`) — afecta a HU-028 backend; validar con producto.
- `FEA-030..035` son IDs de Feature **propuestos** en este ejercicio; `03-product/product-backlog.md` no
  los formaliza aún — deben confirmarse en el tracker externo.
- HU-035 (hub de parametrización) navega a submódulos servidos por otros MFE (academic, scheduling,
  environment, monitoring, actors, iam); su DoD solo cubre la navegación, no la implementación de esos
  submódulos (quedan fuera del alcance de `reference-data-service`/`reference-mfe`).
