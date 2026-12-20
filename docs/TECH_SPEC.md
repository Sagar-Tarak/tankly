# Tankly — Technical Specification & Architecture

This is the consolidated engineering specification for **Tankly** (`tankly/` Expo + Uniwind mobile app and `server/` Go + PostgreSQL backend). For UI/UX guidelines, see [docs/DESIGN.md](file:///e:/work/Tankly/tankly/docs/DESIGN.md).

---

## 1. System Architecture & Tech Stack

- **Mobile (`tankly/`)**: Expo SDK 58, Expo Router, Uniwind + Tailwind CSS v4, `expo-secure-store` (JWT storage), `expo-notifications` (local scheduled reminders), automatic Light & Dark mode via `@theme` in `src/global.css`.
- **Backend (`server/`)**: Go 1.22+ (`net/http` or `chi`), PostgreSQL (`pgx/v5`), SQL migrations (`goose` or `golang-migrate`), JWT (`golang-jwt/jwt/v5`).
- **Auth & Sync**: Online-first with Email + Password, 15-min access JWT + 30-day rotating refresh JWT, cached responses on mobile for quick viewing.

```mermaid
flowchart LR
    subgraph Mobile["Expo App (tankly)"]
        UI["Screens & Modals (Expo Router + Uniwind)"]
        API["API Client (JWT Bearer + Auto Refresh)"]
        Store["expo-secure-store (Tokens)"]
        Notif["expo-notifications (Local Reminders)"]
    end

    subgraph Backend["Go Server (server)"]
        Router["net/http Router + Auth Middleware"]
        Services["Domain Services"]
        DBPool["pgx/v5 Pool"]
    end

    PG[("PostgreSQL")]

    UI --> API
    UI --> Notif
    API <--> Store
    API <-->|"HTTPS JSON (/api/v1)"| Router
    Router --> Services
    Services --> DBPool
    DBPool <--> PG
```

---

## 2. Repository Folder Structures

### Expo App (`tankly/`)
```text
tankly/
├── assets/                          # Icons, splash, images, fonts
├── docs/
│   ├── DESIGN.md                    # UI/UX Designer specification
│   └── TECH_SPEC.md                 # This technical specification
├── src/
│   ├── app/                         # Expo Router screens & layouts ONLY
│   │   ├── _layout.tsx              # Root layout (../global.css, auth gate, providers)
│   │   ├── (auth)/                  # login.tsx, register.tsx
│   │   ├── (tabs)/                  # _layout.tsx, index.tsx, fuel.tsx, analytics.tsx, maintenance.tsx
│   │   ├── vehicles/                # index.tsx, [id].tsx
│   │   ├── modals/                  # add-fuel.tsx, add-maintenance.tsx, add-reminder.tsx
│   │   └── settings.tsx
│   ├── components/                  # ui/ primitives & common/ shared components
│   ├── features/                    # auth/, vehicles/, fuel/, analytics/, maintenance/, reminders/
│   ├── services/                    # api/ (client.ts + endpoints) & notifications.ts
│   ├── store/                       # Active vehicle, auth session, preferences
│   ├── hooks/
│   ├── constants/
│   ├── types/
│   ├── utils/
│   ├── global.css                   # Tailwind v4 + Uniwind @theme tokens
│   ├── global.d.ts
│   └── uniwind-types.d.ts
├── app.json
├── metro.config.js
├── package.json
└── tsconfig.json
```

### Go Backend (`server/`)
```text
server/
├── cmd/api/main.go                  # Entrypoint, DB pool, router, graceful shutdown
├── internal/
│   ├── config/                      # Env config
│   ├── database/                    # pgx pool & health check
│   ├── middleware/                  # auth.go, cors.go, logger.go
│   ├── auth/                        # handler.go, service.go, model.go
│   ├── vehicle/                     # handler.go, service.go, repository.go, model.go
│   ├── fuel/                        # handler.go, service.go, repository.go, model.go
│   ├── maintenance/                 # handler.go, service.go, repository.go, model.go
│   ├── analytics/                   # handler.go, service.go, model.go
│   ├── reminder/                    # handler.go, service.go, repository.go, model.go
│   └── httpx/                       # JSON response & error helpers
├── migrations/                      # 001..005 SQL migrations
├── .env.example
├── go.mod
└── Makefile
```

---

## 3. PostgreSQL Schema & ER Diagram

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ VEHICLES : owns
    VEHICLES ||--o{ FUEL_LOGS : records
    VEHICLES ||--o{ MAINTENANCE_LOGS : records
    VEHICLES ||--o{ REMINDERS : tracks
```

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    name          TEXT NOT NULL,
    distance_unit TEXT NOT NULL DEFAULT 'km' CHECK (distance_unit IN ('km', 'mi')),
    volume_unit   TEXT NOT NULL DEFAULT 'L'  CHECK (volume_unit IN ('L', 'gal')),
    currency      TEXT NOT NULL DEFAULT 'INR',
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE refresh_tokens (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash TEXT NOT NULL UNIQUE,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);

CREATE TABLE vehicles (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id          UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name             TEXT NOT NULL,
    make             TEXT NOT NULL DEFAULT '',
    model            TEXT NOT NULL DEFAULT '',
    year             INT,
    vehicle_type     TEXT NOT NULL DEFAULT 'car' CHECK (vehicle_type IN ('car', 'motorcycle', 'scooter', 'truck', 'other')),
    fuel_type        TEXT NOT NULL DEFAULT 'petrol' CHECK (fuel_type IN ('petrol', 'diesel', 'cng', 'hybrid', 'electric')),
    tank_capacity    NUMERIC(8, 2),
    current_odometer NUMERIC(12, 2) NOT NULL DEFAULT 0,
    is_active        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_vehicles_user_id ON vehicles(user_id);

CREATE TABLE fuel_logs (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vehicle_id       UUID NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    logged_at        TIMESTAMPTZ NOT NULL,
    odometer         NUMERIC(12, 2) NOT NULL CHECK (odometer >= 0),
    quantity         NUMERIC(10, 3) NOT NULL CHECK (quantity > 0),
    price_per_unit   NUMERIC(10, 3) NOT NULL CHECK (price_per_unit >= 0),
    total_cost       NUMERIC(12, 2) NOT NULL CHECK (total_cost >= 0),
    computed_mileage NUMERIC(10, 3),
    station          TEXT NOT NULL DEFAULT '',
    notes            TEXT NOT NULL DEFAULT '',
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_fuel_logs_vehicle_logged ON fuel_logs(vehicle_id, logged_at DESC, odometer DESC);

CREATE TABLE maintenance_logs (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vehicle_id        UUID NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    category          TEXT NOT NULL CHECK (category IN ('oil_change', 'tires', 'brakes', 'battery', 'service', 'insurance', 'inspection', 'other')),
    title             TEXT NOT NULL,
    logged_at         TIMESTAMPTZ NOT NULL,
    odometer          NUMERIC(12, 2) NOT NULL CHECK (odometer >= 0),
    cost              NUMERIC(12, 2) NOT NULL DEFAULT 0 CHECK (cost >= 0),
    next_due_date     TIMESTAMPTZ,
    next_due_odometer NUMERIC(12, 2),
    notes             TEXT NOT NULL DEFAULT '',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_maintenance_vehicle_logged ON maintenance_logs(vehicle_id, logged_at DESC);

CREATE TABLE reminders (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vehicle_id        UUID NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    type              TEXT NOT NULL CHECK (type IN ('fuel', 'maintenance')),
    title             TEXT NOT NULL,
    due_date          TIMESTAMPTZ,
    due_odometer      NUMERIC(12, 2),
    repeat_days       INT CHECK (repeat_days IS NULL OR repeat_days > 0),
    repeat_distance   NUMERIC(10, 2) CHECK (repeat_distance IS NULL OR repeat_distance > 0),
    is_enabled        BOOLEAN NOT NULL DEFAULT TRUE,
    last_triggered_at TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_reminders_vehicle_enabled ON reminders(vehicle_id, is_enabled);
```

---

## 4. Core Business Logic & Flows

### Auth & Silent Token Refresh
```mermaid
sequenceDiagram
    actor User
    participant App as Expo App
    participant Secure as expo-secure-store
    participant API as Go API

    User->>App: Open Tankly
    App->>Secure: Read tokens
    alt No tokens
        App->>User: Show (auth)/login
    else Tokens exist
        App->>API: GET /auth/me
        alt 401 Expired
            App->>API: POST /auth/refresh
            alt 200 OK
                API-->>App: New access & refresh tokens
                App->>Secure: Rotate tokens
                App->>API: Retry request
            else 401 Revoked/Expired
                App->>Secure: Clear tokens
                App->>User: Redirect to (auth)/login
            end
        end
    end
```

### Fuel Logging & Mileage Calculation
- **Simple per-fill calculation**: Every fuel log is treated as a full-tank fill.
- Logs are ordered chronologically by `(logged_at ASC, odometer ASC)`.
- First log has `computed_mileage = NULL`; subsequent logs compute `(odometer - prev_log.odometer) / quantity`.
- On `POST / PATCH / DELETE`, validate against chronological neighbors, recompute affected `computed_mileage`, update `vehicles.current_odometer`, and return any `due_reminders` where `current_odometer >= due_odometer - 500`.

```mermaid
flowchart TD
    Start(["Add Fuel Log"]) --> Validate["Validate quantity > 0, odometer >= 0"]
    Validate --> Neighbors["Check prev_log < odometer < next_log"]
    Neighbors -->|Invalid| Err400["400 VALIDATION_ERROR"]
    Neighbors -->|Valid| First{"Has prev_log?"}
    First -->|No| NullM["computed_mileage = NULL"]
    First -->|Yes| CalcM["computed_mileage = (odometer - prev.odometer) / quantity"]
    NullM --> Tx["DB Tx: Insert log, recompute next_log if backdated, update vehicle.current_odometer"]
    CalcM --> Tx
    Tx --> Alerts["Return 201 + due_reminders"]
```

### Smart Fuel-Up Estimation & Reminders
- `avg_daily_distance`: `(latest_odo - earliest_odo) / days_elapsed` over the last 30–90 days.
- `estimated_range`: `vehicle.tank_capacity * avg_mileage`.
- App schedules a local `expo-notifications` alert at `last_fuel_date + 80% of (estimated_range / avg_daily_distance)`.

---

## 5. REST API Contract (`/api/v1`)

Error envelope: `{ "error": { "code": "VALIDATION_ERROR", "message": "...", "fields"?: { ... } } }`

| Domain | Endpoints |
| :--- | :--- |
| **Health** | `GET /health` |
| **Auth** | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `PATCH /auth/me` |
| **Vehicles** | `GET /vehicles`, `POST /vehicles`, `GET /vehicles/:id`, `PATCH /vehicles/:id`, `DELETE /vehicles/:id` |
| **Fuel Logs** | `GET /vehicles/:id/fuel-logs?limit=20&offset=0`, `POST /vehicles/:id/fuel-logs`, `PATCH /fuel-logs/:logId`, `DELETE /fuel-logs/:logId` |
| **Maintenance** | `GET /vehicles/:id/maintenance?limit=20&offset=0&category=`, `POST /vehicles/:id/maintenance`, `PATCH /maintenance/:logId`, `DELETE /maintenance/:logId` |
| **Analytics** | `GET /vehicles/:id/analytics/summary?range=3m`, `GET /vehicles/:id/analytics/trends?range=6m` |
| **Reminders** | `GET /vehicles/:id/reminders`, `POST /vehicles/:id/reminders`, `PATCH /reminders/:id`, `DELETE /reminders/:id` |
