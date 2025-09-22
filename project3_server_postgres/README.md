# Project 3 — Notes App (Node.js + Express + PostgreSQL)

## What is included
- `app.js` — Express server exposing `/api/notes` GET and POST endpoints.
- `public/index.html` — simple client to create and list notes.
- `package.json` — dependencies.
- `schema.sql` — SQL to create the `notes` table.

## Setup (local)
1. Install Node.js (>=16) and PostgreSQL.
2. Create a Postgres database and user. Example (Linux):

   ```sh
   sudo -u postgres psql
   CREATE DATABASE notesdb;
   CREATE USER notesuser WITH ENCRYPTED PASSWORD 'yourpassword';
   GRANT ALL PRIVILEGES ON DATABASE notesdb TO notesuser;
   \q
   ```

3. Set environment variables (example):
   ```sh
   export PGHOST=localhost
   export PGUSER=notesuser
   export PGPASSWORD=yourpassword
   export PGDATABASE=notesdb
   export PGPORT=5432
   ```
4. Run the SQL to create table:
   ```sh
   psql -U notesuser -d notesdb -f schema.sql
   ```
5. Install dependencies and start server:
   ```sh
   npm install
   npm start
   ```
6. Open http://localhost:3000 in your browser.

## Notes
- For production, use connection pooling and secrets management. This sample uses environment variables for clarity.
