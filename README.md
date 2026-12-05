<div align="center">

# 🌱 Sensor Server

**English** · [فارسی](README.fa.md)

**A lightweight Flask IoT telemetry backend and live dashboard for agricultural & smart-greenhouse sensor nodes over cellular GPRS (`SIM800`/`SIM900`).**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-embedded-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Gunicorn](https://img.shields.io/badge/Gunicorn-22.0-499848?style=flat-square&logo=gunicorn&logoColor=white)](https://gunicorn.org/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://railway.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

[Architecture](#-architecture) •
[Features](#-features) •
[API Reference](#-api-reference) •
[SIM800/SIM900 Integration](#-sim800sim900-gprs-integration) •
[Quick Start](#-quick-start) •
[Deploying](#-deploying-on-railway)

</div>

---

## 🧭 Architecture

```mermaid
flowchart LR
    MCU["Sensors + MCU"] --> GSM["SIM800 / SIM900 (GPRS)"]
    GSM -->|"HTTP GET/POST + API Key"| API["Flask Server (app.py)"]
    API --> DB[("SQLite (sensor_data)")]
    API --> UI["Web Dashboard (Chart.js)"]
```

## ✨ Features

- **Cellular-friendly ingestion:** Accepts telemetry via simple URL query parameters (ideal for memory-constrained `SIM800`/`SIM900` AT-command HTTP requests) as well as JSON `POST` payloads.
- **Fail-closed API key authentication:** Reads `API_KEY` from the environment and validates incoming keys with constant-time `hmac.compare_digest`. If `API_KEY` is unset, `/data` rejects all writes with `503 Service Unavailable` rather than staying open.
- **Zero-setup SQLite persistence:** Automatically initializes the `sensor_data` table on startup (configurable via `DB_PATH`).
- **Live web dashboard:** Tracks air temperature (`°C`), relative humidity (`%`), soil moisture, water pump status, and ventilation fan status with live cards, a Chart.js history plot, and a recent-readings table.
- **PaaS-ready:** Ships with a `Procfile` running Gunicorn for one-click deployment on Railway or similar hosts.

---

## 🔌 API Reference

### Endpoints

| Method | Path | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` / `POST` | `/data` | Required | Ingest a sensor reading (query params or JSON body). |
| `GET` | `/data/latest` | None | Return the most recent sensor reading as JSON (`{}` if empty). |
| `GET` | `/data/all` | None | Return all stored readings ordered newest-first as JSON. |
| `GET` | `/` | None | Render the web dashboard (`templates/dashboard.html`). |
| `GET` | `/health` | None | Service health check (returns `ok`, HTTP `200`). |

### Ingesting a Reading (`GET` or `POST /data`)

Authenticate using either the `key` query parameter or the `X-API-Key` HTTP header.

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `temp` | `float` | Yes | Air temperature (`°C`) |
| `hum` | `float` | Yes | Relative air humidity (`%`) |
| `soil` | `float` | Yes | Soil moisture reading |
| `pump` | `int` | Yes | Water pump state (`0` = off, `1` = on) |
| `fan` | `int` | Yes | Fan state (`0` = off, `1` = on) |
| `ts` | `string` | No | Timestamp string (defaults to server time `YYYY-MM-DD HH:MM:SS`) |

**Example — HTTP `GET` (query string):**

```bash
curl "http://127.0.0.1:5000/data?key=changeme&temp=24.5&hum=60&soil=40&pump=0&fan=1"
```

**Example — HTTP `POST` (JSON + header):**

```bash
curl -X POST http://127.0.0.1:5000/data \
  -H "Content-Type: application/json" \
  -H "X-API-Key: changeme" \
  -d '{"temp": 24.5, "hum": 60, "soil": 40, "pump": 0, "fan": 1}'
```

**Response (`200 OK`):**

```json
{
  "status": "success",
  "temperature": 24.5,
  "humidity": 60.0,
  "soil": 40.0,
  "pump": 0,
  "fan": 1,
  "timestamp": "2025-08-30 12:34:56"
}
```

**Error responses:** `400` on missing/invalid field types, `401` on invalid API key, `503` if `API_KEY` is not configured on the server.

---

## 📡 SIM800/SIM900 GPRS Integration

Replace `YOUR_APN`, `YOUR-APP.up.railway.app`, and `YOUR_KEY` with your carrier APN, deployment host, and configured `API_KEY`:

```text
AT+CPIN?
AT+CREG?
AT+SAPBR=3,1,"CONTYPE","GPRS"
AT+SAPBR=3,1,"APN","YOUR_APN"
AT+SAPBR=1,1
AT+SAPBR=2,1

AT+HTTPINIT
AT+HTTPPARA="CID","1"
AT+HTTPPARA="URL","https://YOUR-APP.up.railway.app/data?key=YOUR_KEY&temp=24.5&hum=60&soil=40&pump=0&fan=1"
AT+HTTPACTION=0
AT+HTTPREAD
AT+HTTPTERM

AT+SAPBR=0,1
```

---

## 🚀 Quick Start

**Prerequisites:** Python 3.10+ and Git.

```bash
git clone https://github.com/sobhan-imani/sensor-server.git
cd sensor-server
python -m venv .venv
```

Activate the virtual environment, install dependencies, set `API_KEY`, and run:

```bash
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
export API_KEY=changeme
python app.py
```

```powershell
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:API_KEY = "changeme"
python app.py
```

Open `http://127.0.0.1:5000` in your browser and send a test reading using the `curl` snippet above.

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `API_KEY` | *(empty)* | **Required for writes.** Secret key checked on `/data`. Generate with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. |
| `DB_PATH` | `database.db` | Path to the SQLite database file. |
| `PORT` | `5000` | Port bound when running `python app.py` directly. |

---

## ☁️ Deploying on Railway

1. Push or fork this repository on GitHub.
2. In [Railway](https://railway.app/), select **New Project → Deploy from GitHub**.
3. Open the service **Variables** tab and set `API_KEY` to a long random string (never commit the key to source control).
4. Railway detects the `Procfile` (`web: gunicorn app:app`) and exposes your public HTTPS URL automatically.

> **Storage note:** SQLite on an ephemeral container filesystem resets on redeploys. For long-term production storage, attach a persistent volume pointed to by `DB_PATH` or migrate to PostgreSQL.

---

## 🗂️ Project Structure

```text
sensor-server/
├── app.py                   # Flask routes, API key auth, and SQLite persistence
├── Procfile                 # Gunicorn entrypoint for Railway / PaaS
├── requirements.txt         # Flask + Gunicorn dependencies
├── templates/
│   └── dashboard.html       # Agricultural sensor dashboard template
├── static/
│   ├── index.html           # Alternative greenhouse dashboard frontend
│   └── style.css            # Dashboard stylesheet
├── README.md                # English documentation
├── README.fa.md             # Persian documentation
└── LICENSE                  # MIT License
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
