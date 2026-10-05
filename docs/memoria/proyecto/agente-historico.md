---
name: agente-historico
description: Agente LLM de Q&A sobre el histórico PV de San Carlos (Supabase); MVP CLI con tools atómicas (SRP) sobre las vistas limpias; el LLM solo orquesta, nunca calcula
categoria: proyecto
---

# Agente Histórico (Q&A) — histórico PV de San Carlos

Creado el **2026-08-10**. Responde preguntas en lenguaje natural sobre los datos PV de
San Carlos (la Supabase `ref-supabase`, capas crudo→corrección→calibración→PR).
Es **distinto** del [[agente-predictivo]] (que pronostica desde AgroDash) y del Agente Histórico
de [[capa-agentes]]. Sirve los objetivos 1-3 de [[evaluacion-datos]] (rendimiento por arreglo,
temperatura, irradiancia), ya desbloqueados.

## Diseño (validado con pensamiento crítico)
- **El LLM solo orquesta** (entiende, rutea, redacta); **nunca calcula**. Los números salen
  SIEMPRE de una tool = SQL de solo-lectura sobre las **vistas limpias** (encapsula los filtros
  correctos: tz local, `qc_ok/valido`, energía por integral de potencia). Se descartó una tool de
  SQL libre: el LLM produciría números plausibles-pero-mal.
- **Responsabilidad simple (pedido del usuario):** una tool = un archivo = una pregunta específica.
  El LLM **compone** varias para preguntas compuestas (no hay tool "comparar" que mezcle lógica).
- **Reutiliza el patrón probado del forecaster** (`agente-predictivo/`): lazo tool-use manual con
  el SDK Anthropic, DB por URL, read-only forzado, Haiku por defecto, system prompt con reglas.

## Estructura (`agente-historico/`, paquete aparte)
`config.py` (DB por URL → Supabase PV, modelo) · `db.py` (única resp.: query read-only
parametrizada, devuelve JSON-serializable) · `periodo.py` (normaliza [desde,hasta)) ·
`tools/{energia,performance,irradiancia,temperatura,cobertura,catalogo}.py` (cada una: SCHEMA +
run()) · `tools/__init__.py` (registro: schemas + dispatch, sin lógica) · `agent/agent.py`
(lazo genérico) + `prompts.py` · `cli.py`.

## Tools (atómicas)
| Tool | Fuente | Devuelve |
|---|---|---|
| `energia_por_arreglo` | `v_sc_electrico_corregido` | energía Wh por arreglo + AC (integral de potencia) |
| `performance_ratio` | `v_sc_performance` | PR PV1/PV2 ponderado por energía + n |
| `irradiancia_resumen` | `v_sc_radiacion_calibrada` | GHI media/máx, kt*, insolación (qc_ok+valido) |
| `temperatura_por_arreglo` | `v_sc_electrico_corregido` | temp media/máx por arreglo |
| `cobertura_datos` | tablas crudas | rango disponible + conteos en el periodo |
| `catalogo_variables` | `diccionario_variables` | definiciones de columnas |

## Estado

> **2026-08-28: el catálogo de tools pasó de 6 a 23** (16 de análisis, 7 de calidad), con 10
> endpoints GET nuevos bajo `/analitica/*` y `/calidad/pruebas`. Las 6 de la tabla de arriba
> siguen existiendo; ya no son todas. Ver [[capa-analitica]].
>
> **Dos deudas que hoy bloquean al agente**, no a las tools: `tools/hallazgos.py::QUE_ES`
> conserva los **12 tipos viejos** contra los 23 que ya guarda el store
> ([[store-hallazgos-calidad]]), y **`agent/prompts.py` nombra a mano las tools viejas** sin
> mencionar las diez nuevas, así que el agente no las usaría aunque estén registradas.
>
> **Y el PR de la tool `performance_ratio` está afectado por un sesgo de emparejamiento:** lee
> `v_sc_performance`, que une por timestamp exacto y conserva el 15 % de la muestra. Con
> emparejamiento por bin da **0,664 / 0,633** y **gana el inclinado, no el vertical**. Ver
> [[emparejamiento-por-timestamp]].

- **Tools validadas contra la base real:** energía histórica PV1≈921 kWh / PV2≈602 kWh; PR 0,62/0,63
  (⚠️ ese par es el sesgado, ver el aviso de arriba);
  temp media PV1 31,9 / PV2 31,6 °C; GHI media 293 W/m², kt* 0,46. La tool `energia` reporta cobertura
  por columna (`n_ac` vs `n_pv1/n_pv2`): en el histórico la AC sale menor que la DC por **cobertura
  distinta** (n_ac≈19,9k vs n_pv1≈34,4k), NO por pérdidas — la nota lo explica.
- **Probado end-to-end con el LLM (Haiku, key del usuario) — 12 preguntas de todo tipo, comportamiento
  excelente:** grounded (todo número de una tool), elige la tool correcta (comparación→PR), **compone**
  varias tools (pregunta general → las 5 métricas), **declina** lo fuera de alcance (pronóstico futuro,
  Cartago, inventar), **resiste inyección**, reporta caveats (nubosidad, gaps, bifacial, cobertura n).
- **Defecto corregido en pruebas:** el LLM atribuía la brecha AC/DC a "pérdidas del inversor" (mal) →
  la tool ahora expone `n_ac`/`n_pv1`/`n_pv2` + nota clara.

## Integración a VisioneFlow (patrón del forecaster) — DESPLEGADA 2026-08-10
Cerebro = nodo `aiAgent`; manos = microservicio `analizador.api` (FastAPI). Cada tool atómica es un
endpoint `POST /tool/<nombre>` = una instancia del nodo genérico `httpRequestTool`. Artefactos:
`api.py`, `Dockerfile`, `deploy/docker-compose.analizador.yml`, `flujo-visioneflow.json` (9 nodos:
trigger + aiAgent Haiku + 6 httpRequestTool + output). Runbook: `agente-historico/DEPLOY.md`.

**DEPLOY EN VIVO en el servidor (`ip-servidor-visioneflow`, `api.flow.example.com`):**
- Sidecar `analizador-analizador-1` (compose project **`analizador`**, puerto **8010**, host-net,
  `restart: unless-stopped`) en `/home/deploy/analizador/` — **fuera del `git reset` del deploy del
  Backend → sobrevive**. Lee la **Supabase PV por el pooler público** (sin Tailscale). Env en
  `analizador.env` (DATABASE_URL + HISTORICO_API_KEY generada). El comando de compose acá es
  **`docker-compose`** (con guion), NO `docker compose`.
- nginx: location **`/analizador/`** → `host.docker.internal:8010` añadida al `nginx.prod.conf`
  (mismo patrón que `/forecast/`), aplicada con **reload de cero downtime** (backup +
  `envsubst`+`nginx -t`+`nginx -s reload`). **Probado público:** `/analizador/health` OK,
  `/tool/*` con `x-api-key` OK, sin key → 401.

**Durabilidad de nginx: RESUELTA (2026-08-10).** El bloque `/analizador/` se commiteó a
`Visione-Edge/repo-visioneflow` master (commit `df218f6`, vía clon fresco: el servidor y el `Backend/` local
estaban read-only/atrasados) y el **deploy (`deploy.yml`) corrió OK** (CI+Deploy success, ~2,5 min,
**sin downtime** — health 200 durante todo). Post-`git reset`+rebuild: endpoint OK, sidecar sobrevivió.
→ La ruta pública ahora es **permanente**. (Nota: el repo backend se renombró; `Visione-Edge/repo-visioneflow`
== el viejo `iZackk26/Agent-Backend-Executor`. Frontend: `Visione-Edge/OctopIA-Flow`.)

**Pendiente (único):**
- **Canvas:** importar `flujo-visioneflow.json` + pegar la `HISTORICO_API_KEY` en cada httpRequestTool
   (acción en la plataforma). La key está en `/home/deploy/analizador/analizador.env`.
Ver [[integracion-visioneflow]].

## Futuro
Wrapper `/preguntar` (agente completo) si se quiere el lazo LLM en Python; tools de correlación
(temp vs rendimiento); tests unitarios por tool.

Relacionado: [[agente-predictivo]], [[capa-agentes]], [[evaluacion-datos]], [[geometria-sistema]],
[[implementacion]], [[capa-analitica]], [[consola-analitica]], [[store-hallazgos-calidad]],
[[emparejamiento-por-timestamp]], [[algoritmos-antes-que-agente]].

## 2026-09-11 — exportación por rango (`exportar.py`), dos fuentes (integrada a `master` el 2026-10-05)

Módulo aparte (SRP, no es tool del LLM): descarga de un rango `[desde, hasta]` de un **dataset** en
`csv` / `dat` / `mat`, desde **dos fuentes**: `supabase` (PV San Carlos, SQL) y `agrodash` (API pública
de la plataforma de sensores de la región, `agrodash_api.py`, sin credenciales). Modelo `Dataset` (origen SQL, columna temporal, convención de
reloj, columnas estáticas o de `information_schema`, filtros declarados). Misma regla de seguridad que
`datos.py` (catálogo antes de interpolar; valores parametrizados; sesión RO). Las filas se leen con `db.en_streaming()` (modo fila única de libpq, sin cargar todo en memoria).
Endpoints: `/datos/exportables`, `/datos/exportar/estimar`, `/datos/exportar/previa`, `/datos/exportar`.
Detalle en [[mvp-debugger]] (§2026-09-11) y README del paquete; relojes en [[reloj-timestamps]].
