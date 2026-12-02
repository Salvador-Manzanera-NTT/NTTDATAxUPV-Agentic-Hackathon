---
id: CR2
title: "¡Cambio de requisitos! Rebalanceo y tareas del operario"
phase: cr2
priority: Alta
labels: [epic, cambio-requisitos]
size: M
---

# CR2 · Rebalanceo y tareas del operario

> 🚨 **Publicada el día 2 a las 18:15.** Es más pequeña que CR1, pero cruza E1, E2, E4 y CR1: un buen test para vuestro orquestador.

## Lo que pide el stakeholder

> «Ahora que sabemos cuándo una estación se queda vacía o llena, quiero que el sistema avise al operario. Una cola de tareas ordenada por urgencia: reponer bicis donde faltan, retirar donde sobran, recoger los patinetes tirados y recargar los que se quedan sin batería.»

## Reglas

| # | Regla | Código de error |
|---|---|---|
| W1 | Un **proceso de rebalanceo** (endpoint o tarea, con el reloj inyectable, sin cron externo) evalúa cada estación activa y genera tareas. Solo se ejecuta entre **07:00 y 22:00**. | — |
| W2 | **`REPONER`**: se crea si los vehículos reservables de la estación son **menos del 25 %** de su capacidad (comparación con el valor exacto). `cantidad` = `⌈50 % × capacidad⌉ − reservables`. | — |
| W3 | **`RETIRAR`**: se crea si `docksLibres` es **menos del 10 %** de la capacidad (valor exacto). `cantidad` = `⌈25 % × capacidad⌉ − docksLibres`. | — |
| W4 | **`RECOGER`**: una por cada vehículo `FUERA_DE_ESTACION` (CR1). **`RECARGAR`**: una por cada patinete `DISPONIBLE` en estación con batería **< 20 %** (E1 R6). | — |
| W5 | **Idempotencia:** no se crea una tarea si ya hay otra abierta (`PENDIENTE` o `ASIGNADA`) del mismo tipo para la misma estación o el mismo vehículo. | — |
| W6 | **Prioridad:** `ALTA` si la estación no tiene ningún reservable (`REPONER`) o ningún dock libre (`RETIRAR`); `MEDIA` en el resto de `REPONER` y `RETIRAR`; `BAJA` en `RECOGER` y `RECARGAR`. La cola se ordena por prioridad y por antigüedad. | — |
| W7 | El `OPERARIO` **toma** una tarea (`PENDIENTE` → `ASIGNADA`). Máximo **3 tareas asignadas** a la vez. | `ROL_NO_AUTORIZADO` / `CUPO_OPERARIO` |
| W8 | **Completar** (`ASIGNADA` → `HECHA`): `REPONER` con `{ origenId, vehiculoIds[] }` mueve esos vehículos `DISPONIBLE` a la estación de la tarea; `RETIRAR` con `{ destinoId, vehiculoIds[] }` los mueve fuera; `RECOGER` con `{ estacionId }` aplica CR1 C7; `RECARGAR` pone la batería al 100 %. | `VEHICULOS_INSUFICIENTES` / `VEHICULO_NO_DISPONIBLE` / `ESTACION_LLENA` |
| W9 | En `REPONER` y `RETIRAR` hace falta **al menos 1 vehículo** y los vehículos deben estar en la estación de origen. La estación de destino debe tener docks libres para todos. | los de W8 |
| W10 | Si al volver a ejecutar el proceso la condición ya no se cumple, las tareas `PENDIENTE` pasan a `CANCELADA`. Las `ASIGNADA` no se tocan. | — |
| W11 | El panel de E4 añade dos KPI: **Tareas abiertas** (`PENDIENTE` + `ASIGNADA`) y **Tiempo medio de resolución** de las tareas `HECHA` en los últimos 7 días, en minutos. | — |

## Diccionario de datos · `Tarea`

| Campo | Tipo | Notas |
|---|---|---|
| id | string | |
| tipo | enum | `REPONER`, `RETIRAR`, `RECOGER`, `RECARGAR` |
| estacionId | string? | `null` en `RECOGER` si el vehículo está en una zona |
| vehiculoId | string? | Solo en `RECOGER` y `RECARGAR` |
| cantidad | int? | Solo en `REPONER` y `RETIRAR` |
| prioridad | enum | `ALTA`, `MEDIA`, `BAJA` |
| estado | enum | `PENDIENTE`, `ASIGNADA`, `HECHA`, `CANCELADA` |
| asignadaA | string? | `usuarioId` del operario |
| creadaEn / hechaEn | datetime | |

## Ejemplos

Reloj en **martes 1-dic-2026, 09:00**.

1. **`ST-07` (capacidad 12)** queda con 2 vehículos reservables. 25 % × 12 = 3 → `REPONER`, `cantidad = ⌈6⌉ − 2 = 4`, prioridad `MEDIA`. Si queda con 0 reservables, `cantidad = 6` y prioridad `ALTA`.
2. **`ST-02` (capacidad 14)** tiene 13 vehículos presentes, es decir, 1 dock libre. 10 % × 14 = 1,4 → `RETIRAR`, `cantidad = ⌈3,5⌉ − 1 = 3`.
3. Se ejecuta el proceso dos veces seguidas → sigue habiendo **una** tarea por estación y tipo (W5).
4. Con los datos semilla, **P-018** (19 %) genera `RECARGAR`; **P-017** (20 %) no.
5. u4 toma una tarea `REPONER` de `ST-07` y la completa con 4 bicis de `ST-01` → `HECHA`; `ST-07` pasa a tener 6 vehículos y `ST-01` a 6 bicis.
6. Si `ST-07` tiene 11 vehículos presentes, completar con 2 → `ESTACION_LLENA` (11 + 2 > 12).
7. u4 ya tiene 3 tareas `ASIGNADA` y toma una cuarta → `CUPO_OPERARIO`. u1 intenta tomar una → `ROL_NO_AUTORIZADO`.
8. Entre tanto, varios usuarios devuelven bicis en `ST-07` y los reservables superan el 25 %: al ejecutar el proceso, la tarea `PENDIENTE` pasa a `CANCELADA`.

## Wireframe orientativo

```
┌ Mis tareas · Pau ─────────────────────────────────────────────┐
│ ● ALTA   REPONER  CPI · faltan 6      PENDIENTE     [Tomar]     │
│ ● MEDIA  RETIRAR  Biblioteca · sobran 3  ASIGNADA   [Completar] │
│ ○ BAJA   RECARGAR P-018 (19 %)        PENDIENTE     [Tomar]     │
└───────────────────────────────────────────────────────────────┘
```

## Lo que mira el jurado

No es solo que funcione. Queremos ver **cómo** entró el cambio en vuestro sistema: qué agente lo analizó, qué specs se modificaron (`openspec` change), qué tests se regeneraron y cuánto costó.
