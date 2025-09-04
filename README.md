# ACEestFitness — DevOps Assignment Live demo: https://aceest-fitness.onrender.com/

Small Flask fitness tracker used for a DevOps assignment.
Features: add workouts (name, duration, reps, calories), view table, reset all workouts. In-memory storage.

---

## What this repo contains
- `aceest_fitness/` — Python package (Flask app)
  - `app.py` — Flask application
  - `__init__.py`
  - `templates/` — HTML templates
- `tests/` — pytest unit tests
- `Dockerfile` — containerization
- `.github/workflows/main.yml` — CI pipeline (GitHub Actions)
- `requirements.txt`, `pytest.ini`, `.pre-commit-config.yaml`
- `.gitignore`

---

## Prerequisites (local)
- Python 3.10+ (3.12 used during dev)
- pip
- Docker (for container run)
- (optional) `pre-commit`

---

## Run locally (development)
```bash
# create and activate virtualenv (recommended)
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
python -m aceest_fitness.app
# open http://127.0.0.1:5000 in your browser
```
---

## Run Tests Locally
To check that the app works correctly, run:

```bash
pytest
```

---

## CI/CD Pipeline Overview
- Triggered automatically on every push to the `main` branch
- Steps:
  1. Checkout code
  2. Install Python dependencies
  3. Run pytest unit tests
  4. Build Docker image
- You can view the workflow in `.github/workflows/main.yml`

---

## Run with Docker
To run the app inside a container:

```bash
docker build -t aceest_fitness .
docker run -p 5000:5000 aceest_fitness
# Open http://127.0.0.1:5000 in your browser
```

---






# ACEestFitness — DevOps Assignment

✅ Working Flask app with features

✅ Unit tests with pytest

✅ Pre-commit hooks enforcing quality

✅ Dockerized app

✅ GitHub Actions CI pipeline

✅ Live deployment (Render) 🌍

## Notes
- The application currently has two endpoints:
  - `/` → Welcome message
  - `/workouts` → View and add workouts
- All data is stored in-memory and resets on server restart.
