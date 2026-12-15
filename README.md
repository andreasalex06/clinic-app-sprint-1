# Sarana Medika Clinic App — Sprint 1

This public repository provides the Sprint 1 project source as a ZIP archive: [Download clinic-app-sprint-1-source.zip](clinic-app-sprint-1-source.zip). The archive contains the patient web app, clinic dashboard, and API source.

## Sprint 1 changes

- Indonesian login and registration validation.
- Doctor search empty state with a clear-search action.
- Consultation fee shown during queue confirmation.
- Duplicate active queue prevention in the UI and API.
- Separate check-in and estimated call times.
- Patient cancellation for a waiting queue.

## Run locally

Extract the ZIP, then install dependencies in each app directory. Configure environment variables from the `.env.example` files. The backend requires PostgreSQL and the Prisma migrations under `dashboard/backend/prisma/migrations/`.

## Sprint verification

The implementation is in place, but end-to-end verification against a configured local database is still pending. See `SPRINT-1.md` in the archive for backlog status and the verification checklist.
