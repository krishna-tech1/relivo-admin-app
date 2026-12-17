# Relivo Admin App & Backend

Administrative control suite for the Relivo platform, pairing a **Flutter** cross-platform admin application (`admin_frontend/`) with a **FastAPI + PostgreSQL** backend (`admin_backend/`).

## Tech Stack

- Flutter & Dart
- FastAPI & Uvicorn / Gunicorn
- PostgreSQL & SQLAlchemy
- JWT + Argon2 / Bcrypt Auth
- FastAPI-Mail

## Project Structure

- `admin_frontend/` — Flutter administrative UI (`admin_frontend`)
- `admin_backend/` — FastAPI server, schema migrations, grant seeding, and admin CLI scripts

## Getting Started

```bash
git clone https://github.com/krishna-tech1/relivo-admin-app.git
cd relivo-admin-app/admin_backend && pip install -r requirements.txt && python run_server.py
cd ../admin_frontend && flutter pub get && flutter run
```

## License

Licensed under the [MIT License](./LICENSE).
