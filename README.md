# Employee Monitoring System (JS Stack)

Three-tier scaffold: React frontend, Node/Express API, MySQL data layer.

## Structure
- `backend/` – Express API with modular routes and MySQL pool.
- `frontend/` – React single-page app scaffold (Vite-style structure).
- `backend/db/schema.sql` – Bootstrap SQL tables.

## Getting Started
1) Create `.env` from `backend/env.example`.
2) Start MySQL and apply schema:
```sh
mysql -u <user> -p employee_monitoring < backend/db/schema.sql
```
3) Install deps and run:
```sh
cd backend && npm install && npm run dev
cd ../frontend && npm install && npm run dev
```
4) Frontend dev server defaults to `http://localhost:5173`, API at `http://localhost:4000`.

## Notes
- JWT auth with role checks.
- Socket.IO wired for presence/activity broadcasts.
- PDF/Excel report endpoints return sample data; replace with job queue + templates later.
- Data validation via zod; extend schemas as needed.











