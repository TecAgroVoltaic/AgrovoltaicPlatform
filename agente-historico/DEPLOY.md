# Deploy del Historico en VisioneFlow

Mismo patrón que el forecaster ([[integracion-visioneflow]]): **cerebro vs. manos**.
El LLM lo orquesta el nodo `aiAgent` de VisioneFlow; los números salen de este
**microservicio Python** (FastAPI), expuesto por HTTP. Cada tool atómica = un
endpoint = una instancia del nodo genérico `httpRequestTool`.

## 1. El servicio (`historico.api:app`)
- `GET /health` — ping (abierto).
- `GET /tools` — esquemas de las tools (para configurar los nodos).
- `POST /tool/<nombre>` — ejecuta la tool con el body JSON como params. Exige
  header `x-api-key` si `HISTORICO_API_KEY` está en el entorno.

Local:
```bash
cd agente-historico && pip install -e ".[service]"
HISTORICO_API_KEY=xxx uvicorn historico.api:app --host 0.0.0.0 --port 8000
curl localhost:8000/health
curl -XPOST localhost:8000/tool/performance_ratio -H 'x-api-key: xxx' -H 'content-type: application/json' -d '{}'
```

## 2. Variables de entorno (contenedor / servidor)
- `DATABASE_URL` (o `HISTORICO_DB_URL`): Supabase PV de AgroVoltaic (Session pooler,
  usuario `postgres.<ref>`, SOLO LECTURA de facto: el servicio solo consulta).
- `HISTORICO_API_KEY`: clave fuerte; la misma va en cada `httpRequestTool` del canvas.
- `ANTHROPIC_*`: NO hace falta acá (el LLM vive en el `aiAgent` de VisioneFlow).

## 3. Docker

**Antes del build (y antes del rsync al servidor):** copiar la documentación al paquete.
El contexto de build es `agente-historico/`, así que `docs/` y `secciones.json` de la
consola no llegan solos; `buscar_documentacion` y `navegar_consola` leen esa copia
(gitignored, viaja como package-data). Sin ella responden «documentación no disponible».
```bash
python3 scripts/sincronizar-conocimiento.py   # desde la raíz del repo; idempotente
```
Si el rsync filtra por `.gitignore` (`--filter=':- .gitignore'` o similar), excluir de ese
filtro `src/historico/conocimiento/datos/`, o la copia no llega al servidor.

```bash
docker build -t historico-svc agente-historico/
docker run -p 8000:8000 -e DATABASE_URL=... -e HISTORICO_API_KEY=... historico-svc
```
En el servidor: contenedor sidecar (compose independiente, como `docker-compose.forecast.yml`)
+ location nginx **`/historico/`** → `host.docker.internal:<puerto>`. **Ojo SSRF:** el
`httpRequestTool` bloquea `localhost`/IPs privadas → exponer por **nginx HTTPS + API key**
(URL externa), NO apuntar al `localhost` del runtime.

## 4. VisioneFlow (canvas)
- Importar **`flujo-visioneflow.json`** (formato verificado contra el importer, igual que
  el flujo del forecaster). Tiene: `trigger → aiAgent(anthropic/claude-haiku-4-5) → output`
  + 6 `httpRequestTool` (uno por tool) conectados por el handle `tool`.
- En cada `httpRequestTool`: reemplazar `PEGAR_HISTORICO_API_KEY` por la clave real, y
  ajustar la `url` base si el dominio/location difiere (`.../historico/tool/<nombre>`).
- El modelo `claude-haiku-4-5` ya se agregó al plugin Anthropic de VisioneFlow (deploy del
  forecaster). El fix de key-por-usuario también ya está en prod.

## Estado
- ✅ Servicio + Dockerfile + flujo JSON: **listos y probados local** (TestClient: health,
  tools, ejecución de tools, 404).
- ⬜ **Deploy al servidor** (sidecar + nginx `/historico/`) e **import del flujo**: pendientes
  (tocan la infra de VisioneFlow y prod → requieren go-ahead + acceso al servidor/plataforma).
