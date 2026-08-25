---
name: estado
description: Pipeline ETL corrido OK; MVP endurecido (auth, topes, CI, salud) y verificado en producción el 2026-08-18; riesgos abiertos: cuota del store al 79 % y superficie expuesta
categoria: proyecto
---

# Estado actual

**Actualizado 2026-06-02.** El pipeline está implementado y corrió con éxito.

| Fase | Estado |
|---|---|
| EDA exhaustivo | ✅ Hecho (`../../referencia/EDA-Monitoreo-AgroVoltaic.md`) |
| Pipeline de limpieza (diseño) | ✅ Definido (`../../referencia/TODO-Pipeline-Limpieza.md`) |
| Código de limpieza | ✅ Implementado (`src/agrovoltaic/`), ver [[implementacion]] |
| Carga a Supabase | ✅ Corrió: 285 CSV → 36.630 filas en `monitoreo_agrovoltaic` |
| Copia local de AgroDash (Cartago) | ✅ Dump de `control` descargado 2026-06-30 → `sql/dump/agrodash_control_2026-06-30.dump` (609 MB) — ver [[agrodash]] |
| Restaurar dump AgroDash (entorno de pruebas) | ✅ Corriendo en `izack-rig` (Docker `agrodash-pg`, Tailscale `ip-tailnet-replica:5432`, DB `agrodash_control`, 21.3M filas) — ver [[agrodash]] |
| Explorar AgroDash para el Agente Histórico | ⬜ Pendiente (ya consultable, ver [[capa-agentes]]) |
| Separación fina de filas mezcladas (Paso 2) | ⬜ Pendiente (hoy se saltan las ragged) |
| Calibración de irradiancia / Performance Ratio | ⬜ Bloqueado por [[bloqueantes]] |
| EDA notebook + tests | ⬜ Vacíos |
| Dashboard / predicción / IA | ⬜ Futuro |

## 2026-08-14 — las 6 tareas de confiabilidad del MVP, cerradas

| Tarea | Qué se hizo |
|---|---|
| Ingesta automatizada + frescura | El ETL fallaba en silencio hace 9 días (Cartago caído): corregido, fuente movida a una réplica del dump **en el servidor**, units versionados y `GET /salud/ingesta` |
| Auth en el mvp-debugger | `middleware.ts` con sesión firmada (Web Crypto, runtime Edge). **Falla cerrada** sin `DEBUGGER_PASSWORD` |
| Tope de gasto y rate-limit | Token bucket por identidad + tope diario leído de `gasto_diario` en el store |
| Tests de humo + CI | 3 jobs en GitHub Actions; analizador pasó de 0 a 24 tests |
| Observabilidad | Vistas `v_salud_ingesta`/`v_agente_errores` + panel "Salud del sistema" en la consola |
| Estados de error en la web | Las vistas ya no quedan en "cargando…" para siempre ante una respuesta inesperada |

Detalle en [[pipeline-tiempo-real]] y [[agrodash-local]]. 12 PRs.

## 2026-08-18 — verificación en producción y dos riesgos operativos

Todo lo del 14-ago **comprobado en vivo** contra el servidor y el store (no solo contra los commits):
réplica arriba con 21.314.662 filas, ETL corriendo cada 15 min con `exit 0`, `forecast.env`
apuntando a `127.0.0.1:5433` y los objetos nuevos del store presentes. Detalle y tabla completa
en [[agrodash-local]]; resumen ejecutivo en `../../analisis/cambios-2026-08-18.html`.

Dos riesgos que **no existían documentados** y ahora sí:

- **Cuota del store al 79 %** (395/500 MB del Free tier), con `lecturas_ambientales_sc`
  llevándose el 89 %. El próximo backfill grande deja el proyecto en solo-lectura →
  [[cuota-store-supabase]].
- **Superficie expuesta del servidor**: los agentes bindean `0.0.0.0:8000/8010` y hoy solo los frena
  el firewall (verificado: no responden desde internet); `/forecast/salud/ingesta` es
  público sin key → [[superficie-expuesta]].

**Próximo paso:** decidir qué hacer con la cuota antes de cualquier backfill nuevo; explorar
AgroDash para el Agente Histórico ([[capa-agentes]]); notebook EDA; Paso 2 (filas mezcladas).

Relacionado: [[objetivo]], [[implementacion]], [[dataset-actual]], [[bloqueantes]],
[[cuota-store-supabase]], [[superficie-expuesta]].
