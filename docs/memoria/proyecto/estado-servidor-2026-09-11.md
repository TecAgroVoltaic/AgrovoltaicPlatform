---
name: estado-servidor-2026-09-11
description: Hallazgo del 2026-09-11 — en el servidor solo corría el runtime de VisioneFlow; el forecaster, la réplica de AgroDash y los timers habían desaparecido; el analizador se restauró ese día (deploy documentado) y Vercel se apuntó a él
categoria: proyecto
---

# Estado real del servidor (ip-servidor-visioneflow) al 2026-09-11

> **Corrección (2026-10-05): la causa SÍ se conoce.** Lo que este archivo registra como "desaparecido" se había
> mudado el 2026-08-25 al servidor propio `servidor-agrovoltaic` (`agrovoltaic.example.com`), ver [[servidor-propio]]. La
> sesión del 11-sep trabajó desde una rama que no tenía esa memoria, levantó un analizador en el servidor de VisioneFlow
> y apuntó Vercel hacia él. Lo que sigue se conserva como registro de lo que se hizo ese día, no como estado vigente.

**Hallazgo (al intentar desplegar Descargas):** en el servidor solo corrían los 4 contenedores del runtime
(`agent-runtime-{runtime,loadbalancer,redis,certbot}`). **No existían** el contenedor del analizador,
el del pronóstico (`forecast`), la réplica `agrodash-pg` (127.0.0.1:5433), las carpetas
`/home/deploy/{forecast,analizador}` ni los timers `forecast-*` (0 timers). Las imágenes
`analizador-pv`/`forecast` tampoco. El home fue modificado el **25-ago-2026** (última verificación viva
en memoria: 18-ago). Causa desconocida (¿instancia reconstruida? ¿limpieza manual?): **preguntar a
Jonathan**. Nginx sí conserva las locations `/analizador/` → 8010 y `/forecast/` → 8000 (daban 502).
Consecuencia: [[pipeline-tiempo-real]] y [[agrodash-local]] describen algo que HOY no corre; la ingesta
AgroDash→Supabase está detenida (el store `lecturas_ambientales_sc` sigue con dato hasta el 11-sep 09:03,
así que algo lo alimentó hasta hoy: revisar si el ETL corre en otro lado).

## Lo que se restauró hoy: el analizador
- `/home/deploy/analizador/{agente-analizador/, docker-compose.analizador.yml, analizador.env}`
  (env con `DATABASE_URL` pooler de Supabase, `ANALIZADOR_API_KEY` nueva generada, `DATA_HASTA=2026-08-31`).
- `docker-compose -f docker-compose.analizador.yml up -d --build` → `analizador-analizador-1` (host-net :8010).
- Verificado por `https://api.flow.example.com/analizador/{health,datos/exportables}` (401 sin clave).
- **Falta `ANTHROPIC_API_KEY` en `analizador.env`** (no había copia local): `/chat` y `/preguntar` del
  analizador no funcionan hasta agregarla y reiniciar (`docker-compose ... up -d`). Descargas y `/tool/*` sí.
- Nginx: `proxy_read_timeout 60s` en `/analizador/`. CSV/DAT emiten bytes continuamente (no vence);
  un `.mat` que tarde >60 s en armarse daría 504: acortar el rango.
- **Vercel (`agrovoltaic-consola`)**: `HISTORICO_URL` = `https://api.flow.example.com/analizador` y
  `HISTORICO_API_KEY` = la clave nueva (antes apuntaba a otro lado: la consola mostraba "Not Found").
  `PREDICTIVO_URL` sigue apuntando a un pronóstico que no existe (Predicción vs Real y Salud fallan).

## Cómo redesplegar el analizador (desde esta Mac, llave `~/.ssh/llave-ssh`)
```bash
rsync -az -e "ssh -i ~/.ssh/llave-ssh" --exclude .venv --exclude __pycache__ --exclude .env \
  --exclude '*.egg-info' agente-analizador/ deploy@ip-servidor-visioneflow:/home/deploy/analizador/agente-analizador/
ssh -i ~/.ssh/llave-ssh deploy@ip-servidor-visioneflow \
  'cd /home/deploy/analizador && docker-compose -f docker-compose.analizador.yml up -d --build'
```
(El runbook decía `~/.ssh/llave-servidor.pem`; la llave real en esta Mac es `~/.ssh/llave-ssh`.)

Relacionado: [[mvp-debugger]], [[superficie-expuesta]], [[agrodash-local]], [[pipeline-tiempo-real]].
