# Python Boilerplate 2025

A lightweight starting point for containerised Python services. It ships with a ready-to-run Docker setup, a minimal dependency list, and a simple entry point ready for you to replace with your own application code.

## Features
- Container-first workflow with `Dockerfile` and `compose.yml`
- Automatic `.env` loading through `python-dotenv`
- Simple project layout under `src/` for your Python package

## Getting Started

### Prerequisites
- Python 3.13 or newer (only needed for local runs without Docker)
- Docker Desktop or compatible Docker Engine with Compose V2

### 1. Clone the repository
```bash
git clone <your-fork-url> python-boilerplate-2025
cd python-boilerplate-2025
```

### 2. Configure environment variables
Create a `.env` file in the project root if you need runtime configuration. Any key/value pairs inside will be loaded before the app starts via `python-dotenv`.

### 3. Run the app

#### With Docker Compose (recommended)
```bash
docker compose up --build app
```
- Builds the image defined in `Dockerfile`
- Mounts your local `src/` directory into the container for rapid iteration
- Executes `python -m src.main` inside the container

Stop the service with `Ctrl+C`, or run `docker compose down` to remove the container afterwards.

#### Without Docker
```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m src.main
```

## Project Structure
```
.
├── compose.yml        # Docker Compose service definition
├── Dockerfile         # Image build instructions
├── requirements.txt   # Python dependencies (currently python-dotenv)
└── src
    └── main.py        # Sample entry point that loads .env then prints a greeting
```

Swap the sample logic inside `src/main.py` with your application. Whether you are building an API, CLI, or background worker, this boilerplate gives you the basic wiring so you can focus on your app's behaviour.

## Development Notes
- Update `requirements.txt` as you add dependencies; rebuild the Docker image afterwards (`docker compose up --build`).
- If you introduce unit tests, consider wiring them into a separate Compose service (e.g. `tests`) for repeatable CI runs.
- Keep container names unique: the Compose config explicitly sets `container_name: app` to make the container easy to spot. If you run multiple copies simultaneously, change or remove that field.

## Troubleshooting
- **Container name conflict**: Remove the existing container via `docker rm -f app` before recreating it, or delete the `container_name` entry from `compose.yml` so Docker assigns unique names automatically.
- **Environment not loading**: Ensure the `.env` file lives in the project root and is readable by Docker; mounted volumes override files packaged into the image.

Happy building!
