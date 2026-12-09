# Aadat

<p align="center">
  <a href="demo/demo.mp4"><img src="demo/demo.gif" alt="Aadat demo" width="300"></a>
</p>

Demo walkthrough: splash, sign up, add habits, check them off, open a habit's streak and month view, see the Overall screen, and switch between the light and dark themes. Click the animation to open the full video: [demo/demo.mp4](demo/demo.mp4). The history from 22 to 29 October shown in the demo is sample data added through the API so the streaks and the Overall screen have something to show. Everything else is done live in the app. It is recorded from the Expo web build in a phone-sized window.

A habit tracker with a week strip, compact habit rows, streaks and an Overall screen with a month calendar and monthly rate. React Native app (Expo, TypeScript) on a small Node.js + TypeScript REST API with PostgreSQL. Demo project with fake data.

## Architecture at a glance

```mermaid
flowchart LR
    App["Expo app<br/>React Native + TypeScript"] -->|"REST + JWT"| Routes
    subgraph API["Node.js + TypeScript API (Express)"]
        Routes["routes<br/>/api/auth, /api/habits"]
        Routes --> Auth["auth.ts<br/>requireAuth (JWT)"]
        Routes --> Zod["zod schemas<br/>input and date validation"]
        Routes --> Streaks["streaks.ts<br/>current and best streak"]
        Routes --> Db["db.ts (pg)"]
    end
    Db --> PG[("PostgreSQL 16")]
    Mig["migrations/001_init.sql"] -.->|"applied at startup"| PG
```

## Tech stack

- **App** — React Native + Expo (TypeScript), React Navigation (tabs + stacks), React Native Gesture Handler + Reanimated for swipe-to-complete, Expo Secure Store for the auth token, AsyncStorage for the theme choice. Runs in Expo Go on a physical phone.
- **Backend** — Node.js + TypeScript, Express, PostgreSQL (`pg`), JWT auth, bcrypt password hashing, zod validation. Streaks are computed server-side on the user's local calendar days. Tests: vitest + supertest on an in-memory PostgreSQL.
- **CI** — GitHub Actions runs the backend tests and the app typecheck + unit tests on every push.

## Features

- Email + password accounts with hashed passwords and expiring JWT sessions
- Habit list with pull-to-refresh, plus empty, loading and error states
- Swipe a habit to complete it for today; the row updates immediately and rolls back if the save fails
- Streaks per habit: current streak keeps counting while today is still open, best streak ever
- Monthly calendar heatmap per habit, Monday-first
- Add and edit habits with a validated form and a colour picker
- Completing is idempotent: the same day can only be completed once
- The server validates every client-sent date and refuses future completions
- Light, Dark or Match phone theme in Settings, remembered on the device

## How to run

Backend (needs Node 20+ and PostgreSQL, or Docker for the database):

```bash
cd backend
docker compose up -d          # starts PostgreSQL
cp .env.example .env          # optional; defaults work locally
npm install
npm run migrate               # creates the tables
npm run dev                   # API on http://localhost:8081
```

Windows PowerShell one-command setup and run: `scripts\run.ps1`

Everything in Docker (PostgreSQL + API, no Node needed for the backend):

```bash
cd backend
docker compose --profile full up --build   # API on http://localhost:8081
```

CI builds this image and starts it on every push, so the command above is tested.

App (needs Node 20+ and the Expo Go app on your phone):

```bash
cd app
npm install
EXPO_PUBLIC_API_URL=http://<your-computer-ip>:8081 npx expo start
```

Scan the QR code with Expo Go. The phone and computer must be on the same network.

Tests:

```bash
cd backend && npm test         # streak logic + API behaviour
cd app && npm test             # heatmap grid
```

## Code flow

### Backend

```mermaid
flowchart TD
    App["Expo app<br/>api.ts"] -->|"HTTPS + Bearer JWT"| Express["Express app"]
    Express --> Auth["routes/auth.ts<br/>register, login (bcrypt, JWT)"]
    Express --> Mw["auth middleware<br/>verify JWT, set user"]
    Mw --> Habits["routes/habits.ts<br/>zod validation"]
    Habits --> Streaks["streaks.ts<br/>current + best streak"]
    Auth --> DB[("PostgreSQL<br/>app_user, habit, completion")]
    Habits --> DB
```

Completing a habit for a day:

```mermaid
sequenceDiagram
    participant App as Today screen
    participant API as POST /habits/{id}/complete
    participant DB as PostgreSQL
    App->>App: show the row as done (optimistic)
    App->>API: { date: local day }
    API->>API: validate date (format, not in the future)
    API->>DB: insert completion, unique (habit, day)
    alt saved or already saved
        API-->>App: 200 done
    else rejected or network error
        API-->>App: error
        App->>App: roll the row back, show the error
    end
```

Reading streaks: the app sends its own local "today", the server validates it, loads the completed days for the habit and `streaks.ts` computes the current and best streak on those calendar days.

### Frontend

```mermaid
flowchart TD
    Boot["Splash, then App.tsx<br/>load saved token"] --> Q{"Signed in?"}
    Q -- no --> Auth["AuthScreen<br/>register / log in"]
    Auth -->|"token saved"| Tabs
    Q -- yes --> Tabs["Main tabs"]
    Tabs --> Today["TodayScreen<br/>habit list, swipe or hold to complete"]
    Tabs --> Stats["StatsScreen (Overall)<br/>month calendar, rate, perfect days"]
    Tabs --> Settings["SettingsScreen<br/>theme, log out"]
    Today -->|"+"| Add["AddHabitScreen<br/>name + colour"]
    Today -->|"tap a habit"| Detail["HabitDetailScreen<br/>streaks + month heatmap"]
    Detail -->|"Edit habit"| Add
```

```mermaid
flowchart TD
    Screen["Screen"] --> Api["api.ts<br/>adds Bearer token"]
    Api -->|"fetch"| Backend["Express API"]
    Api --> Store["Secure Store (token)"]
    Screen --> Theme["theme.tsx<br/>Light / Dark / Match phone<br/>kept in AsyncStorage"]
    Screen --> Heat["heatmap.ts<br/>Monday-first month grid"]
```

### How the Overall numbers are counted

`app/src/tracking.ts` holds the logic and `app/src/__tests__/tracking.test.ts` tests it. A habit is tracked from the day it was created, or from an earlier recorded check-in if history was added for earlier days. Days before that are not counted as misses. Days after that with no check-in are counted as misses, including days before the first check-in. The monthly rate is check-ins divided by tracked habit-days in the current month. Perfect days are days when every habit that had started was checked off. The API returns each habit's `createdAt` so the app can do this.

## Repo layout

| Path | What it is |
| ---- | ---------- |
| `app/` | Expo React Native app (screens, theme, heatmap, API client) |
| `backend/` | Express API (routes, streak logic, migrations) |
| `backend/migrations/` | Database schema |
| `scripts/` | One-command setup and run |
| `demo/` | Demo video (`demo.mp4`) and preview animation |
| `.github/workflows/` | CI: backend tests, app typecheck and tests |

## Notes

- Demo project: secrets come from environment variables (see `backend/.env.example`), nothing real is committed.
- A real deployment would need its own credentials and a security review; this repo is a portfolio demo, not a production service.
