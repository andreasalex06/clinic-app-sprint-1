# Sarana Medika Clinic App — Sprint 1

This repository contains the Sprint 1 implementation for the DEPD project. The source is organized into three applications:

- `user-side-frontend/` — patient-facing React + TypeScript application.
- `dashboard/frontend/` — clinic staff dashboard.
- `dashboard/backend/` — Express + TypeScript API, Prisma schema, and PostgreSQL migrations.

## Sprint 1 changes

- Added Indonesian form validation for patient login and registration.
- Added an actionable empty state for doctor search.
- Displayed consultation fees in queue confirmation.
- Prevented patients from creating a second active queue, including an API-side conflict response.
- Distinguished check-in time from estimated call time.
- Added patient cancellation for waiting queues, with confirmation and API validation.

## Run locally

Install dependencies in each app directory, configure environment variables using the `.env.example` files, and start the backend and frontends using their package scripts. The backend requires PostgreSQL and the Prisma migrations in `dashboard/backend/prisma/migrations/`.

## Sprint status

Code changes are implemented. The full end-to-end Sprint 1 flow still needs to be run against a configured local database and recorded in `SPRINT-1.md`; do not treat the backlog as fully verified until then.
