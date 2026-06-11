# JejakAgent

JejakAgent adalah aplikasi investigasi insiden siber berbasis AI Agent untuk membantu proses Digital Forensics and Incident Response (DFIR). Aplikasi ini menerima artefak log, melakukan parsing dan analisis anomali, menjalankan orkestrasi investigasi berbantuan LLM, lalu menyajikan hasil temuan, rekomendasi, dan laporan investigasi melalui antarmuka web.

## Fitur Utama

- Upload dan kelola sesi investigasi log.
- Parsing log Windows EVTX, Sysmon, Linux log, dan profil log umum.
- Deteksi anomali berbasis DeepLog.
- Analisis investigasi berbantuan LLM dengan dukungan Ollama, Groq, OpenRouter, dan Gemini.
- Integrasi threat intelligence melalui API key opsional.
- Dashboard hasil investigasi, rekomendasi respons, dan ekspor laporan.

## Tech Stack

### Backend

- Python 3.11
- FastAPI
- Uvicorn
- PyTorch
- Drain3
- LangChain dan LangGraph
- Ollama SDK
- SQLite untuk data autentikasi/runtime

### Frontend

- React 18
- Vite
- Material UI
- React Router
- Axios
- Recharts
- React Markdown

### Infrastruktur

- Docker dan Docker Compose
- Nginx untuk serving frontend production
- Volume lokal untuk `data/`, `output/`, dan `models/`

## Struktur Proyek

```text
JejakAgent/
  backend/              FastAPI app, router API, service, dan modul analisis
  frontend/             React app dan konfigurasi Nginx
  models/               Model DeepLog dan vocabulary per profil log
  data/                 Data runtime, upload, session, dan SQLite
  output/               Hasil export dan laporan
  docker-compose.yml    Konfigurasi service backend dan frontend
```

## Menjalankan Dengan Docker Compose

Pastikan Docker sudah berjalan, lalu jalankan dari root proyek:

```powershell
cd D:\FAKI\JejakAgent
docker compose up --build
```

Aplikasi akan tersedia di:

- Frontend: http://localhost:3000
- Backend API: http://localhost:8001

Secara default backend memakai Ollama dari host melalui:

```text
http://host.docker.internal:11434
```

Jika ingin mengubah provider/model LLM atau mengisi API key threat intelligence, salin `.env.example` menjadi `.env`, lalu sesuaikan nilainya.

```powershell
copy .env.example .env
```

## Menjalankan Tanpa Docker

### 1. Jalankan Backend

```powershell
cd D:\FAKI\JejakAgent\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```

Backend lokal akan berjalan di:

```text
http://localhost:8001
```

### 2. Jalankan Frontend

Buka terminal baru, lalu jalankan:

```powershell
cd D:\FAKI\JejakAgent\frontend
npm install
npm run dev
```

Frontend lokal akan berjalan di:

```text
http://localhost:3000
```

Vite sudah dikonfigurasi untuk meneruskan request `/api` ke `http://localhost:8001`.

## Konfigurasi LLM dan API Key

Konfigurasi runtime dapat diatur melalui environment variable atau file `.env`. Beberapa konfigurasi yang umum dipakai:

- `OLLAMA_BASE_URL`
- `OLLAMA_MODEL`
- `LLM_FORCED_PROVIDER`
- `GROQ_API_KEY`
- `ABUSECH_API_KEY`
- `ALIENVAULT_OTX_API_KEY`
- `GREYNOISE_API_KEY`
- `VIRUSTOTAL_API_KEY`

Contoh nilai tersedia di `.env.example`.

## Catatan Model

Model DeepLog diletakkan di folder `models/` dan digunakan oleh backend sesuai profil log:

- `models/general/`
- `models/lmd_enriched/`
- `models/windows_evtx/`
- `models/linux_log/`

Setiap profil membutuhkan file model `.pt` dan vocabulary `.pkl`.
