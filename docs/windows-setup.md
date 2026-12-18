# Windows setup guide

This guide gets CourtCoach running on Windows 10/11 with PowerShell. It covers two ways to run the app:

- **Docker Desktop (recommended)** — runs Postgres, Redis, the API, the Celery worker and the frontend with one command.
- **Native Python venv** — for running the test suite, linting, and working on the Python code directly.

The `Makefile` targets in the main README assume a Unix shell (`.venv/bin/...`, `cp`), so this guide gives the PowerShell equivalent of each one.

## 1. Prerequisites

| Tool | Version | Why |
|------|---------|-----|
| [Git for Windows](https://git-scm.com/download/win) | any recent | clone the repo |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | any recent | runs the full stack |
| [Python](https://www.python.org/downloads/windows/) | **3.12** (64-bit) | local venv, tests, lint |
| [Node.js](https://nodejs.org/) | 18.17+ (20 LTS or 22 LTS recommended) | Next.js 14 frontend |

When installing Python, tick **"Add python.exe to PATH"**. The `py` launcher lets you pick 3.12 explicitly even if other versions are installed.

Check everything from a new PowerShell window:

```powershell
git --version
docker --version
py -3.12 --version
node --version
npm --version
```

## 2. Clone the repo

```powershell
git clone https://github.com/gsarmaonline/tennis-coach.git
cd tennis-coach
```

## 3. Docker Desktop with WSL 2 (first run)

Docker Desktop on Windows needs the WSL 2 backend.

1. Open PowerShell **as Administrator** and install WSL:

   ```powershell
   wsl --install
   ```

   Restart Windows when it asks you to. If WSL is already installed, make sure it is up to date and on version 2:

   ```powershell
   wsl --update
   wsl --set-default-version 2
   ```

2. Install Docker Desktop and leave **"Use WSL 2 instead of Hyper-V"** checked in the installer.
3. Start Docker Desktop and accept the terms. In **Settings → General**, confirm **"Use the WSL 2 based engine"** is on.
4. Wait for the whale icon in the system tray to show **"Docker Desktop is running"**, then check:

   ```powershell
   docker run --rm hello-world
   docker compose version
   ```

If `docker` says it cannot connect to the Docker daemon, Docker Desktop is not running yet. If you see a virtualization error, enable virtualization (VT-x / AMD-V) in your BIOS/UEFI.

The Celery worker runs MediaPipe and can use several GB of memory on long videos. If the worker gets killed, raise the WSL memory limit by creating `%UserProfile%\.wslconfig`:

```ini
[wsl2]
memory=8GB
```

then run `wsl --shutdown` and restart Docker Desktop.

## 4. Create the `.env` file and set your Anthropic API key

Both the Docker setup and the local setup read settings from a `.env` file in the repo root (see `.env.example` and `api/settings.py`).

```powershell
Copy-Item .env.example .env
notepad .env
```

Get an API key from the [Anthropic Console](https://console.anthropic.com/settings/keys) and paste it in:

```ini
ANTHROPIC_API_KEY=sk-ant-...your key...
```

Notes:

- `api/settings.py` makes `ANTHROPIC_API_KEY`, `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` **required** — the API and worker will fail at startup if any is missing. Fill in the Cloudflare R2 values too (Cloudflare dashboard → R2 → Manage R2 API tokens).
- Google sign-in needs `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Set `JWT_SECRET` to a random value, for example from PowerShell:

  ```powershell
  -join ((1..32) | ForEach-Object { '{0:x2}' -f (Get-Random -Max 256) })
  ```

- `.env` is already in `.gitignore` and `.dockerignore`, so it will not be committed or baked into an image.
- Prefer the `.env` file over a system environment variable: the app loads the key from `.env` through Pydantic settings, and Docker Compose passes `.env` to the containers via `env_file`. If you do want the key in your PowerShell session as well (for example for ad-hoc scripts), set it for the current session only:

  ```powershell
  $env:ANTHROPIC_API_KEY = "sk-ant-..."
  ```

  or persist it for your user (takes effect in new terminals):

  ```powershell
  [Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...", "User")
  ```

## 5. Run the full stack with Docker

```powershell
docker compose up --build
```

The first build downloads the base images and installs MediaPipe/OpenCV in the worker image, so it takes a while. When it is up:

| Service | URL |
|---------|-----|
| Next.js frontend | http://localhost:3000 |
| FastAPI docs | http://localhost:8000/docs |
| Postgres | localhost:**5433** (user `postgres`, password `postgres`, db `courtcoach`) |
| Redis | localhost:6379 |

Postgres is published on host port **5433**, not 5432, so it does not clash with a Postgres you may have installed on Windows. The schema in `db_schema.sql` is applied automatically the first time the Postgres volume is created.

Equivalents of the Makefile Docker targets:

| Makefile | PowerShell |
|----------|------------|
| `make docker-build` | `docker compose build` |
| `make docker-up` | `docker compose up` |
| `make docker-down` | `docker compose down` |
| `make docker-logs` | `docker compose logs -f` |

To wipe the database and start fresh: `docker compose down -v`.

## 6. Python 3.12 virtual environment

Use this for tests, lint and working on the Python code outside Docker. (The Docker images use Python 3.11; every pinned dependency also ships Windows wheels for 3.12, including `mediapipe`, `opencv-python-headless`, `asyncpg` and `psycopg2-binary`, so nothing needs to compile.)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If activation fails with *"running scripts is disabled on this system"*, allow local scripts for your user once and try again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

With the venv active (your prompt starts with `(.venv)`), install everything — this is `make install` plus flake8:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install pytest pytest-asyncio flake8
```

For a lighter API-only environment without MediaPipe/OpenCV (`make install-api`), use `pip install -r requirements-api.txt` instead of `requirements.txt`.

On first analysis run, the pipeline downloads the MediaPipe pose landmarker model into `models/` (ignored by Git) and reuses it afterwards.

### Run the tests (`make test`)

```powershell
$env:PYTHONPATH = "."
pytest tests/ -v --tb=short
```

No Redis, Postgres, R2 or API key is needed for the test suite. At the time of writing, 67 of 68 tests pass; `tests/test_models.py::TestJobResultResponse::test_valid` fails because the test data is missing a field that `JobResultResponse` now requires. That failure is in the repo, not in your Windows setup.

### Run the linters (`make lint`)

```powershell
flake8 api/ pipeline/ utils/ config.py celery_app.py --max-line-length=100 --ignore=E203,W503
```

The codebase currently has existing flake8 warnings; the Makefile target ignores the exit code (`|| true`), so treat the output as advisory.

The frontend lint runs from the `frontend` folder after step 7: `npm run lint`.

## 7. Frontend packages

```powershell
cd frontend
Copy-Item .env.local.example .env.local
npm install
```

`npm install` also installs Puppeteer (used only by `npm run screenshots`), which downloads a copy of Chrome. To skip that download:

```powershell
$env:PUPPETEER_SKIP_DOWNLOAD = "true"
npm install
```

Start the dev server (`make dev-frontend`):

```powershell
npm run dev
```

and open http://localhost:3000. `.env.local` points the frontend at `http://localhost:8000`, so the API must be running — either via `docker compose up` (step 5) or natively (step 8).

## 8. Running the backend natively (optional)

Running in Docker is simpler. If you want hot-reload on the Python code, you can run Postgres and Redis in Docker and the API and worker from your venv:

```powershell
docker compose up -d postgres redis
```

Then point `.env` at the Docker-published ports (note Postgres is on **5433**):

```ini
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/courtcoach
REDIS_URL=redis://localhost:6379/0
```

In one terminal (venv active), start the API (`make dev-api`):

```powershell
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

In another terminal (venv active), start the worker (`make dev-worker`). Celery's default prefork pool does not work on Windows, so use the `solo` pool:

```powershell
celery -A celery_app worker --loglevel=info --pool=solo
```

If the native worker gives you trouble (MediaPipe and OpenCV are the heavy parts), keep just the worker in Docker instead: `docker compose up -d postgres redis worker`.

## Troubleshooting

- **`python` opens the Microsoft Store** — turn off the "App execution aliases" for `python.exe` and `python3.exe` in Windows Settings → Apps → Advanced app settings, or use `py -3.12`.
- **Port already in use** — something else is on 3000, 8000, 5433 or 6379. Find it with `netstat -ano | findstr :8000` and stop it, or change the host port in `docker-compose.yml`.
- **API container restarts with a validation error** — a required variable is missing from `.env` (see step 4).
- **Line endings** — if Git converts files to CRLF and a script misbehaves inside a container, re-clone with `git config --global core.autocrlf input` set.
