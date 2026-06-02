# Automated Marking System (AMS) for Web Development Coursework

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/release/python-3100/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

AMS is an assessment system for web development coursework. It evaluates multi-file submissions across HTML, CSS, JavaScript, PHP, SQL, and API-backed work using deterministic checks, sandboxed execution, browser evidence, and optional LLM-assisted scoring support.

Two primary workflows:

- `ams mark` — mark a single submission via CLI
- `ams batch` — bulk mark a folder of submissions and produce a CSV + JSON report

A Flask web interface handles submission uploads, assignment management, analytics, grade release, exports, and run history.

---

## Quick Start (Demo / Supervisor Setup)

```powershell
# 1. Install the package
pip install -e .[dev]

# 2. Install Playwright browsers
python -m playwright install

# 3. Build the Docker sandbox image
./docker/build.sh

# 4. Start the web app
flask --app ams.webui:create_app run --debug
```

Open: `http://127.0.0.1:5000`

Default admin credentials:
- **Username:** `admin123`
- **Password:** `Pass123`

The 2FA code is printed to the terminal (mock email — no SMTP required).

---

## Installation

### Prerequisites

- Python 3.10+
- Docker (for Docker sandbox mode)
- Playwright browser binaries (for browser-based checks)
- LLM credentials or local provider (for LLM enrichment features)

### Install The Package

Base install:

```bash
pip install -e .
```

Development install (includes pytest, playwright, matplotlib, openai):

```bash
pip install -e .[dev]
```

Development install with LLM extras:

```bash
pip install -e .[dev,llm]
```

LLM-only extras:

```bash
pip install -e .[llm]
```

### Install Playwright Browsers

```bash
python -m playwright install
```

### Build The Docker Sandbox Image

```bash
./docker/build.sh
```

Rebuild without cache (e.g. after Dockerfile changes):

```bash
./docker/build.sh --no-cache
```

Verify the image was built:

```bash
docker images ams-sandbox
```

---

## Web Application

### Start the Web App

```bash
flask --app ams.webui:create_app run --debug
```

Then open: `http://127.0.0.1:5000`

### Default Login

| Role    | Username   | Password  |
|---------|------------|-----------|
| Admin   | `admin123` | `Pass123` |

After submitting credentials, a 6-digit 2FA code is printed to the terminal. Enter it to complete login.

### Web App Environment Variables

**PowerShell:**

```powershell
$env:AMS_RUNS_ROOT = "ams_web_runs"
$env:AMS_SANDBOX_MODE = "docker"          # or "subprocess" to bypass Docker
$env:AMS_GITHUB_CLIENT_ID = "your-id"
$env:AMS_GITHUB_CLIENT_SECRET = "your-secret"
$env:AMS_GITHUB_OAUTH_CALLBACK = "http://localhost:5000/api/github/callback"
```

**Bash:**

```bash
export AMS_RUNS_ROOT="ams_web_runs"
export AMS_SANDBOX_MODE="docker"
export AMS_GITHUB_CLIENT_ID="your-id"
export AMS_GITHUB_CLIENT_SECRET="your-secret"
export AMS_GITHUB_OAUTH_CALLBACK="http://localhost:5000/api/github/callback"
```

---

## CLI Usage

### Show Help

```bash
ams -h
ams mark -h
ams batch -h
```

### Mark a Single Submission

```bash
ams mark path/to/submission_dir --profile frontend_interactive
```

With explicit output location:

```bash
ams mark path/to/submission_dir \
  --profile frontend_interactive \
  --workspace ams_runs/manual-run \
  --out reports/report.json
```

With a custom profile file:

```bash
ams mark path/to/submission_dir \
  --profile custom_profile \
  --profile-config path/to/profile.json
```

### Run Batch Marking

```bash
ams batch path/to/submissions --profile fullstack_php_sql
```

With an explicit output directory:

```bash
ams batch path/to/submissions \
  --profile fullstack_php_sql \
  --out ams_batch_runs/coursework_01
```

Output is written to `ams_batch_runs/<timestamp>/` by default, containing:
- `batch_summary.json` — full result record per submission
- `batch_summary.csv` — columns: `id, student_id, assignment_id, overall, html, css, js, php, sql, api, status, error`

---

## Available Assessment Profiles

| Profile name             | Use case                                      |
|--------------------------|-----------------------------------------------|
| `frontend_basic`         | Simple HTML/CSS only assignment               |
| `frontend_interactive`   | HTML/CSS/JS with form interaction             |
| `frontend_css_lab`       | CSS-focused lab work                          |
| `frontend_calculator`    | JavaScript calculator assignment              |
| `fullstack_form_php`     | HTML/CSS/JS + PHP form handling               |
| `fullstack_php_sql`      | Full stack with PHP + SQL database            |
| `api_backed_web`         | API-backed web application                    |

---

## Sandbox Configuration

All sandbox settings are controlled via environment variables.

**PowerShell:**

```powershell
$env:AMS_SANDBOX_MODE = "docker"          # docker | subprocess
$env:AMS_SANDBOX_IMAGE = "ams-sandbox:latest"
$env:AMS_SANDBOX_CPU_LIMIT = "1.0"
$env:AMS_SANDBOX_MEMORY_LIMIT = "512m"
$env:AMS_SANDBOX_PIDS_LIMIT = "64"
$env:AMS_SANDBOX_NETWORK_MODE = "none"    # none = no internet access
$env:AMS_SANDBOX_TMPFS_SIZE = "50m"
$env:AMS_SANDBOX_USER = "1000:1000"       # non-root user inside container
```

Use subprocess mode if Docker is unavailable (not recommended for production):

```powershell
$env:AMS_SANDBOX_MODE = "subprocess"
```

---

## Testing

### Run the Full Test Suite

```bash
python -m pytest tests/ -q
```

### Run Focused Test Suites

```bash
# Assessor logic tests
python -m pytest tests/assessors/ -q

# Web UI tests
python -m pytest tests/webui/ -q

# Pipeline integration tests
python -m pytest tests/pipeline/ -q

# Sandbox tests
python -m pytest tests/sandbox/ -q

# Output/report tests
python -m pytest tests/output/ -q

# Scoring engine tests
python -m pytest tests/scoring/ -q
```

### Run a Single Test File

```bash
python -m pytest tests/assessors/test_html_static.py -v
```

### Run Tests with Verbose Output

```bash
python -m pytest tests/ -v
```

### Run Only LLM-backed Tests (requires LLM config)

```bash
python -m pytest tests/ -m uses_llm -v
```

### Skip LLM-backed Tests

```bash
python -m pytest tests/ -m "not uses_llm" -q
```

---

## Docker Commands

### Build the Sandbox Image

```bash
./docker/build.sh
./docker/build.sh --no-cache
```

Equivalent manual command:

```bash
docker build -f docker/Dockerfile.sandbox -t ams-sandbox:latest docker/
```

### Verify the Image

```bash
docker images ams-sandbox
```

### Inspect a Retained Threat Container

If a submission triggers the threat scanner, its container is retained (not auto-removed) for inspection:

```bash
docker ps -a | grep ams-threat
docker logs <container-name>
docker rm <container-name>
```

### Remove All AMS Containers

```bash
docker rm $(docker ps -a -q --filter "name=ams")
```

---

## Output Locations

| Source         | Default output path                          |
|----------------|----------------------------------------------|
| CLI single run | `ams_runs/<timestamp>/`                      |
| CLI batch run  | `ams_batch_runs/<timestamp>/`                |
| Web UI runs    | `ams_web_runs/` (or `AMS_RUNS_ROOT`)         |

### Clear Run History

```powershell
# Web UI runs
Remove-Item -Recurse -Force ams_web_runs\*

# CLI batch runs
Remove-Item -Recurse -Force ams_batch_runs\*

# CLI single runs
Remove-Item -Recurse -Force ams_runs\*
```

---

## Batch Submission Filename Format

Each submission ZIP inside a batch must be named:

```
<studentID>_<assignmentID>.zip
```

- `studentID` — alphanumeric only (letters and digits, no special characters)
- `assignmentID` — alphanumeric, hyphens, and underscores allowed; must match the assignment ID set in the batch form

Example valid filename: `student1234_assignment01.zip`

---

## Project Structure

```
ams/
  cli.py                  CLI entrypoint (ams mark / ams batch)
  webui.py                Flask app factory (create_app)
  core/
    pipeline.py           Main assessment pipeline
    scoring.py            Weighted scoring engine
    llm_enrichment.py     LLM enrichment pass
    profiles/             Assessment profile definitions (7 built-in profiles)
    db.py                 SQLite database (users, assignments, attempts)
  assessors/
    static/               Source code analysis assessors (HTML, CSS, JS, PHP, SQL, API)
    required/             Rule-based required element assessors
    behavioral/           Structural HTML/form assessors
  sandbox/
    playwright_docker.py  Docker + Playwright browser runner
    threat_scanner.py     Pre-execution static threat scanner
    threat_patterns.py    OWASP-informed regex threat patterns
    config.py             Sandbox environment config
  analytics/              Assignment analytics computation
  web/                    Flask blueprints (auth, admin, teacher, student)
  tools/
    batch.py              Batch processing engine
docker/
  Dockerfile.sandbox      Sandbox container definition
  build.sh                Image build script
tests/                    515 automated tests
```

---

## Notes

- The web app entrypoint is `create_app()` in `ams.webui`
- The CLI entrypoint is `ams` (defined as a console script in `pyproject.toml`)
- SQLite database is auto-created on first run via `init_db()` — no manual DB setup required
- The default admin account (`admin123` / `Pass123`) is provisioned automatically by `init_db()`
- 2FA uses a 6-digit code printed to the terminal — no SMTP configuration needed
