# QueueFlow

QueueFlow is a simple full-stack appointment and patient queue manager for clinics.
It combines a React/Vite dashboard with a FastAPI backend and PostgreSQL database.
Staff can book appointments, check patients in, call the next patient, and complete visits.
The dashboard also shows queue status, waiting estimates, services, and blocked time slots.
Demo clinic data is added automatically the first time the application starts.

## How to run

Install Docker Desktop, open a terminal in this folder, and run `docker compose up --build`.
Then open http://localhost:5173 for the app or http://localhost:8000/docs for the API.

## Working with appointments

The API documentation at `/docs` lets you inspect and try the available endpoints. Use `GET /api/services` to find a service ID, then provide it when creating an appointment with `POST /api/appointments`. Dates use `YYYY-MM-DD` and scheduled times use 24-hour `HH:MM` format.

The appointment list and dashboard accept a `day` query parameter, for example `/api/appointments?day=2026-12-01`. If omitted, they use the server's current date. A new appointment that overlaps an existing appointment or blocked slot is rejected with HTTP 409; its duration comes from the selected service.

## API examples

Create an appointment with `POST /api/appointments` using a patient name, an appointment date (`YYYY-MM-DD`), a scheduled time (`HH:MM`), and a service ID from `GET /api/services`. To view a specific day's queue, pass that date to `GET /api/dashboard?day=YYYY-MM-DD`. Only checked-in appointments can be called next; an active visit must be completed before the next patient is called.
