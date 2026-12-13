# TicketNest: Event Ticket Booking System

A full-stack application for discovering and booking tickets to concerts, conferences, sports and theatre.
Users register, search events, book and cancel tickets. Admins manage events and seats.

- **Backend:** Python 3.12, FastAPI, SQLAlchemy, SQLite (file database), JWT authentication, bcrypt
- **Frontend:** React, Tailwind CSS, Vite, React Router
- **Tests:** pytest (119 tests, 97% coverage) and Vitest (8 tests). See the [test report](docs/test-report.md).


## Features

| Area | What you can do |
|---|---|
| Accounts | Register, log in (JWT), automatic logout when the token expires |
| Events | Browse upcoming events, search by name, venue, category, date range and price range |
| Booking | Choose a ticket count, see the total price, book. The button is disabled when an event is sold out or has started |
| My bookings | See every booking with its status and total, cancel any booking that can still be cancelled |
| Admin | Add, edit and delete events, add seats |

## Running it locally

You need **Python 3.11+** and **Node.js 20+**.

### 1. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt

# Optional: create the admin account and some sample events (safe to run more than once)
python -m app.seed --admin-email admin@example.com --admin-password 'Admin@12345'

uvicorn app.main:create_app --factory --reload --port 8000
```

The API runs at http://localhost:8000 and interactive docs are at http://localhost:8000/docs.

Configuration is read from environment variables (see `backend/.env.example`): `DATABASE_URL`, `SECRET_KEY`,
`TOKEN_EXPIRE_MINUTES`, `BCRYPT_ROUNDS`, `CORS_ORIGINS`. **Set a long random `SECRET_KEY` outside local development.**

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. In development Vite forwards `/api` requests to port 8000, so no extra configuration is needed.
For a deployed build, set `VITE_API_URL` (see `frontend/.env.example`) and run `npm run build`.

### 3. Try it

1. Log in as the seeded admin (`admin@example.com` / `Admin@12345`) to manage events, or sign up as a normal user.
2. Admins are never created through the public sign-up form, only with the seed command above.

## Running the tests

```bash
cd backend && pytest --cov=app --cov-report=term-missing
cd frontend && npm test
```

Backend tests use a real SQLite **file** in a temporary folder for every test (never an in-memory database).

## API

All endpoints except register and login need the header `Authorization: Bearer <token>`.
Errors always look like `{"detail": "message"}`.

| Method and path | Access | Description |
|---|---|---|
| `POST /api/auth/register` | public | Create a user account |
| `POST /api/auth/login` | public | Returns an access token and the user |
| `GET /api/auth/me` | user | The logged-in user |
| `GET /api/events` | user | Upcoming events, soonest first |
| `GET /api/events/search` | user | Filters: `name`, `venue`, `category`, `date_from`, `date_to`, `min_price`, `max_price`, `include_past` |
| `POST /api/events` | admin | Add an event |
| `PUT /api/events/{id}` | admin | Update an event (send only the fields to change) |
| `DELETE /api/events/{id}` | admin | Delete an event |
| `POST /api/events/{id}/add-seats` | admin | Body `{"seats": 50}` |
| `POST /api/events/{id}/book` | user | Body `{"tickets": 2}` |
| `GET /api/bookings/me` | user | The logged-in user's bookings, newest first |
| `POST /api/bookings/{id}/cancel` | owner | Cancel a booking |

Status codes: `401` not logged in, `403` not allowed, `404` not found, `409` conflicts (duplicate event code, sold out,
event started, already cancelled), `422` invalid input.

## Business rules and where they are enforced

| Rule | Implementation |
|---|---|
| Unique event code | Checked in `EventService`, backed by a database unique index. Codes are stored upper-case, so `rock-1` and `ROCK-1` clash |
| Ticket count is a whole number from 1 up to the seats available | Strict schema (`"2"`, `1.5`, `true`, `0` are rejected with 422) plus a service check. Too many tickets gives 409. Seats never change on a rejected request |
| No booking of past events | `BookingService.book` rejects events whose start time is now or earlier |
| Booking record | Stores user, event, tickets, unit price, total price, booking time and status. The ticket price is copied at booking time, so later price changes do not affect old bookings |
| Cancellation | Only the owner, only before the event starts, only once. Tickets go back to the event's seats |
| No overbooking | Seats are reduced with one conditional `UPDATE ... WHERE seats_available >= n`, so two simultaneous requests cannot both take the last seats |

## Project structure

```
backend/
  app/
    main.py            application factory (wires settings, database, routers)
    config.py          settings from environment variables
    database.py        engine, session factory, UTC datetime column type
    models.py          User, Event, Booking
    schemas.py         request and response models (the API contract)
    security.py        password hashing and JWT helpers
    deps.py            dependencies: DB session, current user, admin check
    errors.py          domain errors and consistent error responses
    routers/           thin HTTP layer (auth, events, bookings)
    services/          business rules (AuthService, EventService, BookingService)
    seed.py            admin account and sample data
  tests/               one test module per feature
frontend/
  src/api/             fetch wrapper and token storage
  src/context/         authentication state
  src/components/      reusable UI (cards, modals, filters, route guards)
  src/pages/           Login, Register, Events, My Bookings, Admin
  src/lib/             pure helpers (availability rules, formatting) with unit tests
docs/test-report.md    results of both test suites
```

Design notes: routers only translate HTTP, services hold the rules (single responsibility), services receive their
database session and clock through constructors (dependency injection, easy to fake in tests), and the clock is
injectable so time-dependent rules are tested at the exact boundary.

## Design decisions and trade-offs

- **Money is stored as integer cents** to avoid floating point errors. The UI formats amounts in INR; change `formatPrice` in `frontend/src/lib/format.js` for another currency.
- **Times are stored in UTC.** The date filters on search use UTC days, and the browser shows local time.
- **Deleting an event deletes its bookings.** The task does not say what should happen to them. A production system would more likely soft-delete or refund first.
- **JWT is kept in `localStorage`** for simplicity. This is exposed to XSS, so a production app should prefer an httpOnly cookie. There are no refresh tokens or rate limits.
- **Schema is created with `create_all`** at startup. A production system would use migrations (for example Alembic).
- **The "max 10 tickets per booking" limit is a UI convenience** only. The API allows any count up to the seats available.
- **SQLite** is enough for this task. Set `DATABASE_URL` to PostgreSQL (and install its driver) to move to a server database. The seat logic uses standard SQL.

## My AI Usage


**Tools used:** Claude (Anthropic), in the Claude chat interface.

**How I used it:**
- Asked Claude to turn the kata brief into a plan: API design, data model, business rules and edge cases (cancellation after start, double cancel, concurrent last-seat bookings).
- Claude generated the first version of the FastAPI backend (models, services, routers), the pytest suite, and the React and Tailwind frontend.
- Claude ran the backend tests and a live API smoke test and fixed problems it found, and produced the test report in `docs/test-report.md`.
- I reviewed the code and ... _(add what you changed, tested or ran yourself)_.

**Reflection (draft, rewrite in your own words):** AI sped up the boilerplate and the long list of edge-case tests, and it
was useful for spotting rules the brief leaves open (for example what happens to bookings when an event is deleted).
The risk is trusting generated code without understanding it, so I read each module, ran the tests, and checked the
behaviour myself. _(Add: what you verified, what you would do differently.)_

