---
id: CR1
title: "¡Cambio de requisitos! Zonas y devolución libre"
phase: cr1
priority: Crítica
labels: [epic, cambio-requisitos]
size: M
---

# CR1 · Zonas y devolución libre

> 🚨 **Publicada el día 2 a las 17:45.** Replanificad: ¿qué historias cambian, qué specs hay que modificar y qué tests dejan de ser válidos?

## Lo que pide el stakeholder

> «Las estaciones se llenan justo cuando más gente necesita devolver el patinete, y la gente acaba dejándolos tirados en cualquier sitio. Vamos a permitir la **devolución libre** de patinetes en zonas autorizadas, a prohibirla en las zonas peatonales y a cobrar un recargo. Las bicis seguirán yendo siempre a estación.»

## Reglas nuevas o modificadas

| # | Regla | Afecta a | Código de error |
|---|---|---|---|
| C1 | Existe una entidad `Zona { id, nombre, tipo: LIBRE \| PROHIBIDA }`, creada por el `GESTOR` (`ROL_NO_AUTORIZADO` en otro caso). Se siembran tres: `Z-01` Explanada del Ágora (`LIBRE`), `Z-02` Paseo peatonal del Rectorado (`PROHIBIDA`) y `Z-03` Aparcamiento ETSID (`LIBRE`). | nueva | — |
| C2 | Devolver admite `{ zonaId }` en lugar de `{ estacionId }`. Es una **devolución libre**. Solo la pueden hacer los `PATINETE`. | E2 R8–R9 | `DEVOLUCION_LIBRE_NO_PERMITIDA` |
| C3 | Devolver en una zona `PROHIBIDA` se rechaza y el préstamo **sigue en curso**. | E2 R10 | `ZONA_PROHIBIDA` |
| C4 | Un patinete devuelto en zona libre pasa al nuevo estado `FUERA_DE_ESTACION` (con `zonaId`). **No ocupa dock**, no se puede reservar ni desbloquear y no cuenta como disponible. | E1 R2–R3, E2 R2 | `VEHICULO_NO_DISPONIBLE` |
| C5 | Una devolución libre añade **1,00 €** de recargo (`recargoCent += 100`). El recargo no se descuenta con el bono ni cuenta para el tope diario. | E3 R3–R4 | — |
| C6 | Máximo **3 devoluciones libres por usuario en 7 días**. La cuarta se rechaza. | E2 | `DEVOLUCION_LIBRE_BLOQUEADA` |
| C7 | El `OPERARIO` recoge un vehículo con `POST /vehiculos/:id/recoger` y `{ estacionId }`: vuelve a `DISPONIBLE` en esa estación (aplican E2 R8–R9 sobre la estación). | nueva | `ROL_NO_AUTORIZADO` / `ESTACION_LLENA` |
| C8 | El catálogo (E1) muestra los vehículos `FUERA_DE_ESTACION` con su zona y admite el filtro `estado`. | E1 R5 | — |

**Orden de validación al devolver:** `NO_ES_TITULAR` → (si es libre) `DEVOLUCION_LIBRE_NO_PERMITIDA` → `ZONA_PROHIBIDA` → `DEVOLUCION_LIBRE_BLOQUEADA` → (si es estación) `ESTACION_NO_OPERATIVA` → `ESTACION_LLENA`.

## Ejemplos

Reloj en **martes 1-dic-2026, 09:50**. u1 tiene P-017 `EN_USO` desde las 09:40.

- u1 devuelve en `Z-01` → 200. P-017 queda `FUERA_DE_ESTACION` en `Z-01`. Importe: 0,50 + 10 × 0,15 = 2,00 €, más **1,00 €** de recargo = **3,00 €**. Batería: 20 − ⌊10 / 3⌋ = 17 %.
- u1 intenta devolverlo en `Z-02` → `ZONA_PROHIBIDA`; el préstamo sigue en curso.
- u1 tiene B-001 `EN_USO` e intenta devolverla en `Z-01` → `DEVOLUCION_LIBRE_NO_PERMITIDA`.
- u4 recoge P-017 hacia `ST-02` → P-017 `DISPONIBLE` en `ST-02` (aunque con 17 % sigue sin ser reservable, E2 R5).
- u2 ya hizo 3 devoluciones libres en los últimos 7 días e intenta una cuarta → `DEVOLUCION_LIBRE_BLOQUEADA`.
- u2 (`BONO_PLUS`) devuelve un patinete en `Z-03` tras 10 min → 1,00 € (50 % de 2,00 €) + 1,00 € de recargo = **2,00 €**.

## Lo que mira el jurado

No es solo que funcione. Queremos ver **cómo** entró el cambio en vuestro sistema: qué agente lo analizó, qué specs se modificaron (`openspec` change), qué tests se regeneraron y cuánto costó.
