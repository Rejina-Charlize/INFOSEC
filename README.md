# MedStock

MedStock is a MERN application: a React/Vite frontend, a Node.js/Express REST API, and MongoDB. The administrator inventory screen is backed by the API; it does not contain hardcoded medicine rows.

## Requirements

- Node.js 20.19+ and npm
- For the shared database: access to the project’s MongoDB Atlas cluster
- For a local-only database instead: Docker Desktop or a local MongoDB instance

## Run with MongoDB Atlas

Use these steps when connecting to the team’s shared Atlas database. Ask the project owner for the Atlas cluster address and a database username/password through a private channel; do not put credentials in Git, chat, screenshots, or this README. Each developer must add their current public IP under **Atlas → Security → Network Access**. Prefer a specific IP instead of allowing access from everywhere.

1. From the repository root, install dependencies and create your local backend environment file:

   ```powershell
   npm install
   Copy-Item backend\.env.example backend\.env
   ```

   If `backend\.env` already exists, edit it instead of copying over it. This file is ignored by Git and must stay local.

2. In Atlas, open **Cluster → Connect → Drivers** and copy the connection string. In `backend\.env`, replace the `MONGODB_URI` value with that URI:

   Paste Atlas's complete URI after `MONGODB_URI=`. Use the real cluster hostname and database user, replace any password placeholder, and URL-encode special characters in the password. Make sure the URI selects `medstock` as the database name before any `?` options. Do not leave Atlas placeholders in the URI.

3. Configure the staff account used to sign in to the app. In the same file, set a private admin username and a strong `MEDSTOCK_ADMIN_PASSWORD`. These are application credentials, separate from the Atlas database credentials. Save the file.

4. Open a terminal at the repository root and start the API:

   ```powershell
   $env:SPRING_PROFILES_ACTIVE = "local"
   # Optional: use another MongoDB URI:
   # $env:MONGODB_URI = "mongodb://localhost:27017/medstock"
   mvn -f backend/pom.xml spring-boot:run
   ```

   The local profile provisions `admin@gmail.com` / `admin@123` and the `worker` / `worker-password` pharmacist demo account. It also adds four categories and five sample medicines with batches and stock movements. Demo data is inserted only when its SKU is missing and persists in MongoDB across restarts. These credentials and records are for local testing only; replace them before using a shared or production database.

5. Open a second terminal at the repository root and start the frontend:

   ```powershell
   npm run dev:web
   ```

   Open the Vite URL (normally `http://localhost:5173`). Vite proxies `/api` requests to Spring Boot at port 8080.

## Staff accounts

Sign in as an administrator and choose **Manage staff** in the sidebar to create pharmacist accounts for workers. Passwords are stored as BCrypt hashes. Only administrators can create staff accounts.

## API

All responses are JSON. Public read endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Liveness check |
| GET | `/api/medicines?page=0&size=8` | Searchable, filtered, paginated inventory |
| GET | `/api/medicines/{id}` | Medicine, eligible stock, batches, and movement log |
| GET | `/api/categories` | Active categories |
| GET | `/api/dashboard/summary` | Inventory statistics calculated from MongoDB |

Staff endpoints use HTTP Basic authentication and require the configured administrator or a pharmacist account:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/me` | Verify staff credentials |
| POST | `/api/medicines` | Create a medicine |
| PUT | `/api/medicines/{id}` | Update medicine details |
| DELETE | `/api/medicines/{id}` | Archive a medicine while preserving history (administrator only) |
| POST | `/api/medicines/{id}/adjustments` | Receive a dated batch or dispense stock using FEFO |

Inventory filters include `search`, `category`, `prescription=true|false`, `stock=low|healthy`, and `expiry=soon|expired|ok`. Page size is limited to 100. Prices, stock, and batches are validated by the server. Stock batches and their movement history are embedded in each medicine document; optimistic concurrency prevents concurrent stock adjustments from silently overwriting one another.

HTTP Basic credentials are appropriate for local development only. Deploy behind HTTPS and use strong, unique staff passwords.

## Current scope

The connected, working vertical slice covers inventory listing and detail data, database-derived dashboard metrics, medicine create/update/archive, batch receiving, FEFO dispensing, auditable stock movements, pagination, filters, CSV export, BCrypt-protected staff writes, and responsive React UI. Storefront, order, supplier, purchase, and prescription features are not yet exposed as completed modules.

No sample medicine or sales records are inserted. Add actual inventory through the staff interface or API. Categories are initialized as lookup values only.

## Project layout

- `frontend/` — React, Vite, Tailwind CSS, Axios, React Router, Lucide React, Recharts
- `backend/` — Node.js, Express, Mongoose, BCrypt staff authentication, and API tests
- `docker-compose.yml` — local MongoDB service and persistent volume
- `package.json` — all project dependencies and root-level development, test, build, and lint commands
