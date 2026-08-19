---
name: superficie-expuesta
description: Qué escucha y qué es alcanzable desde internet en el servidor (ip-servidor-visioneflow), verificado 2026-08-18; los agentes bindean 0.0.0.0 y solo los frena el firewall
categoria: proyecto
---

# Superficie expuesta del servidor

**Verificado 2026-08-18**, desde dentro de la máquina (`ss -ltnp`, config de nginx) y **desde
fuera** (curl contra la IP pública). Vale para `ip-servidor-visioneflow`.

## Qué escucha

| Puerto | Proceso | Bind | ¿Alcanzable desde internet? |
|---|---|---|---|
| 80 / 443 | nginx (`agent-runtime-loadbalancer-1`) | `0.0.0.0` | **Sí** — es la entrada pública |
| 8000 | uvicorn · agente de pronóstico | `0.0.0.0` | **No** (probado: sin respuesta) |
| 8010 | uvicorn · agente analizador | `0.0.0.0` | **No** (probado: sin respuesta) |
| 5433 | `agrodash-pg` (réplica del dump) | **`127.0.0.1`** | **No** — atado a loopback |
| 6379 | redis del repo-visioneflow | `0.0.0.0` | no verificado desde fuera |

**El punto fino:** 8000 y 8010 **bindean todas las interfaces**, no loopback. Hoy no responden
desde internet porque **el firewall los bloquea** — o sea, la única capa que protege es una
regla de red, no la configuración del proceso. Un cambio de grupo de seguridad los publica sin
que nadie toque el código. El comentario de `mvp-debugger/consola.sh` afirma que "los servicios
siguen escuchando solo en el loopback del servidor": **es inexacto**. La réplica de Postgres sí
está bien atada.

## Rutas públicas por nginx

Definidas en `/etc/nginx/conf.d/default.conf` dentro del contenedor del balanceador:

- `/forecast/` → `host.docker.internal:8000` — protegida con `x-api-key`
- `/analizador/` → `host.docker.internal:8010` — protegida con `x-api-key`
- `/` y `/health` → runtime de VisioneFlow (puerto 4000)

**Excepción medida:** `GET /forecast/salud/ingesta` responde **sin API key** (HTTP 503 cuando el
dato está stale) y devuelve conteos de filas, marcas de tiempo y el **texto del último error**, que
incluye host y puerto internos. Para un endpoint de salud es discutible, no grave; si se quiere
cerrar, es la misma protección por key que ya usa `/salud/panel` (que sí responde 401 sin ella).

## Gate de la consola de depuración

`mvp-debugger` **falla cerrada**: sin `DEBUGGER_PASSWORD` responde **503 en producción** en vez de
abrirse ([[mvp-debugger]]). Consecuencia práctica: **si el despliegue real no tiene esa variable
definida, la consola parece caída**. Conviene además definir `DEBUGGER_SESSION_SECRET` aparte, para
poder rotar la firma sin cambiarle la contraseña al equipo.

## Pendiente

- Atar 8000/8010 a `127.0.0.1` (nginx los alcanza igual por la red de Docker) o, como mínimo,
  corregir el comentario de `consola.sh` para que no afirme algo que no se cumple.
- Confirmar `DEBUGGER_PASSWORD` en el despliegue de la consola.
- Rotar la clave débil del rol de prueba pendiente desde [[conectividad-tailnet]].

Relacionado: [[agrodash-local]], [[mvp-debugger]], [[integracion-visioneflow]], [[conectividad-tailnet]].

## 2026-08-19 — claves con nombre y la ruta pública saneada

**Se cerró la fuga de `/salud/ingesta`.** Ese endpoint es abierto a propósito (monitoreo
externo sin clave) pero devolvía el reporte entero, incluido `ultimo_error_etl.error` con el
mensaje CRUDO de Postgres: un fragmento de `COPY` con el UUID de un sensor y el nombre de una
caja, más `por_variable` con errores de conexión y puertos internos. Ahora pasa por
`api._publico()`: sobrevive el HECHO (estado, edades, si está congelada, si la corrida terminó
bien y cuántas filas trajo) y se van los mensajes. El detalle completo sigue en `/salud/panel`,
que exige clave. Hay prueba que verifica que un UUID de ejemplo no salga.

**Una clave compartida pasó a claves con nombre** (`claves.py`, `FORECAST_API_KEYS` con pares
`nombre:clave`). Tres razones, todas operativas:
- **Revocar.** Con una sola clave, sacarle el acceso a alguien obliga a rotarla para todos: la
  consola, los flujos de VisioneFlow y cualquier script. Ahora se borra un par.
- **Atribuir.** El rate-limit (12/min) y el tope de gasto se aplican por identidad. Con la clave
  compartida todos caían en el mismo balde y un script en bucle dejaba sin servicio a las
  personas. Ahora cada consumidor se frena solo.
- **No pasear material de clave.** `_identidad()` usaba `key:{primeros 8 caracteres}` para el
  limitador y los logs. Ahora usa el nombre (`cliente:consola`).

`FORECAST_API_KEY` (una sola, sin nombre) se sigue aceptando como `legado`: hay flujos de
VisioneFlow con esa clave ya pegada.

Claves vigentes: `consola`, `visioneflow`, `izack`. Los valores viven en
`~/.agrovoltaic-claves.txt` (chmod 600, fuera del repo) y en `forecast.env` del servidor.

**Consecuencia: se eliminó el túnel SSH.** La consola local apuntaba a `127.0.0.1:18000`, un
túnel al servidor que se caía cada vez que la Mac dormía (Tailscale no cubre ese tramo: la Mac y la
servidor están en tailnets distintas). Ahora `.env.local` apunta a `api.flow.example.com`, que
ya existía y es lo que usa producción. Medido: 0,21 s por el endpoint público contra 0,28-0,38 s
por el túnel, o sea más rápido y sin piezas móviles.
