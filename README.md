# BPO Request Triage API

A FastAPI prototype that classifies and routes Spanish-language customer service requests. It extracts structured facts with Groq, applies company-specific business rules, and stores decisions in SQLite so interrupted requests can resume and repeated requests can reuse the original result.

**Stack** · Python 3.12+ · FastAPI · Pydantic · Groq · SQLite · HTTPX

## How it works

1. The API checks the request payload and looks up the company's configuration.
2. Groq extracts facts from the description and selects a category from that company's catalog.
3. The service checks for required facts and assigns priority through a configured rule or an HTTP priority service.
4. The service returns the next step. When the request needs external handling, a local simulator creates a case in SQLite and returns a fictitious case ID.

Company configurations and external cases in this repository are demonstration data. Use the supplied examples when trying the service locally. New analyses send the request description to Groq.

## Run locally

Install Python 3.12 or later, obtain a Groq API key, and clone [this repository](https://github.com/Cristhian-23/BPO). Run the commands from its root.

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

### macOS and Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
test -f .env || cp .env.example .env
```

Set `GROQ_API_KEY` in your local `.env` before starting the API. Keep the key and `.env` out of version control. The other settings are documented in [`.env.example`](.env.example).

| Variable | Local value or purpose |
| --- | --- |
| `GROQ_API_KEY` | Required Groq API key. |
| `GROQ_MODEL` | Defaults to `openai/gpt-oss-20b`. |
| `PRIORIDAD_MENSAJERIA_URL` | Keep `http://127.0.0.1:8001/prioridad` for the supplied company configuration. The API validates the URL on startup. |
| `BPO_DATA_DIR` | Optional data directory. Defaults to `data/` at the repository root. |

Start the API with the command for your operating system.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

```bash
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

For the Mensajería del Valle examples, start the optional [priority simulator](simulador.py) in another terminal.

```powershell
.\.venv\Scripts\python.exe -m uvicorn simulador:app --host 127.0.0.1 --port 8001 --reload
```

```bash
.venv/bin/python -m uvicorn simulador:app --host 127.0.0.1 --port 8001 --reload
```

## Try the API

Open [Swagger UI](http://127.0.0.1:8000/docs), expand `POST /solicitudes`, and select **Try it out**. Pick a built-in example or submit this payload. The field names and company identifiers are part of the API contract.

```json
{
  "compania": "GASES DEL ORINOCO",
  "solicitud_id": "BPO-GAS-DEMO-01",
  "solicitud_descripcion": "Desde ayer no funciona mi estufa. Necesito una revisión técnica."
}
```

| Service | Endpoint | Purpose |
| --- | --- | --- |
| Request API | `POST /solicitudes` | Analyze, validate, prioritize, and route a request. |
| Request API | [`GET /health`](http://127.0.0.1:8000/health) | Check that the local API responds. |
| Priority simulator | `POST /prioridad` | Return a simulated priority for a courier request. |
| Priority simulator | [`GET /health`](http://127.0.0.1:8001/health) | Check that the local simulator responds. |

The [example requests](examples/solicitudes.json) cover external handling, direct response, missing information, courier prioritization, an additional demo company, and the fallback category. The [simulator's Swagger UI](http://127.0.0.1:8001/docs) also provides a test payload. For a side-by-side comparison, try fictional document numbers `000123` and `000456` with document type `CC` and category `NOVEDAD_ENTREGA`. Use a distinct `solicitud_id` for each request through the main API.

### Routing outcomes

| `proximo_paso` | `estado` | What the service returns |
| --- | --- | --- |
| `CIERRE_POR_INFORMACION_INSUFICIENTE` | `cerrado` | The missing fields in `campos_faltantes` and a `null` priority. |
| `RESPUESTA_DIRECTA` | `pendiente_respuesta` | A priority and an explanation for the team to prepare the response. |
| `GESTION_EXTERNA` | `pendiente` | A priority, an explanation, and a simulated `solicitud_id_plataforma_externa`. |

The API also returns the normalized company, request ID, category, UTC timestamp, and any document fields found in the description. Relative dates such as `ayer` satisfy temporal requirements when present. Document numbers are kept as strings to preserve leading zeros. A valid payload with missing case details returns an ordinary routing outcome. Malformed payloads return `422`.

### Retries and errors

The normalized company and `solicitud_id` identify a request. Repeating a completed request with the same content returns its original result and timestamp. If processing previously failed, the service resumes from saved stages where available. Simulated case creation uses the same stable identity to avoid duplicates.

| HTTP status | Meaning |
| --- | --- |
| `404` | The company has no configuration. |
| `409` | The identity was reused with different content, or the same request is still processing. In-progress requests include `Retry-After: 2`. |
| `422` | The request payload fails validation. |
| `502` | The model rejects the analysis contract, or an upstream response fails validation. |
| `503` | A dependency or local storage is unavailable. |
| `504` | The model or priority service timed out. |

## Customize the rules

[Company configuration](config/companias.json) defines required fields, categories, fallback routing, priorities, and the priority strategy for each company. Gases del Orinoco and the two demonstration utilities use category rules. Mensajería del Valle calls the configured HTTP priority service. Update the JSON and restart the API to apply changes.

The `OTRA_SOLICITUD` fallback routes requests with sufficient information to specialized review. The platform adapter in [`app/plataforma.py`](app/plataforma.py) creates simulated cases. Follow-up and final closure belong to the downstream BPO workflow.

## Project map

| Path | Responsibility |
| --- | --- |
| [`main.py`](main.py) | Request API, dependency setup, and OpenAPI examples. |
| [`app/`](app/) | Groq analysis, validation, priority strategies, routing, and persistence. |
| [`config/companias.json`](config/companias.json) | Company-specific routing and priority rules. |
| [`examples/solicitudes.json`](examples/solicitudes.json) | Sample payloads available in Swagger UI. |
| [`simulador.py`](simulador.py) | Optional HTTP service for courier priority. |
| `data/` | Local `bpo.sqlite3`, `plataforma.sqlite3`, and `bloqueos/` used for process coordination on the same host. |
