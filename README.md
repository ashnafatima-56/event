# Campus Pulse

Campus Pulse is an event portal for college campuses. Students can see what's happening on campus, sign up for an event in one click, and keep track of the events they've registered for. Every event shows how many seats are left, so you know whether it's worth hurrying.

Live demo: https://event-ash-b037.vercel.app

## What it does

- Lists upcoming campus events with their category, date and details
- Lets you register for an event and tells you clearly whether it worked
- Shows live seat capacity, which updates as people register
- Has a "My Tickets" page with every event you've signed up for
- Includes a demo mode where you can try the app as a student, an administrator or an organization

## How it's built

The frontend is a React app built with Vite. The backend is a small REST API written in Python with Flask, and the data lives in a Supabase (PostgreSQL) database. Both parts are deployed together on Vercel, and the backend also runs on Render.

```
event/
├── Frontend/     React + Vite web app
├── backend/      Flask API (app.py, requirements.txt)
└── vercel.json   Deploys the frontend and backend as one Vercel project
```

## API

| Method | Endpoint | What it does |
|---|---|---|
| GET | `/api/events` | Lists all events |
| GET | `/api/events/<event_id>` | Gets a single event |
| POST | `/api/registrations` | Registers a user for an event |
| GET | `/api/me/registrations?email=...` | Lists one user's registrations |
| GET | `/api/events/<event_id>/registrations` | Lists everyone registered for an event |
| GET | `/api/demo/emails?role=...` | Lists demo accounts for a role |

## Running it on your machine

You'll need Python 3.12, Node.js, and a Supabase project.

Start the backend:

```sh
cd backend
python -m venv .venv
.venv\Scripts\activate        # on macOS or Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then add your SUPABASE_URL and SUPABASE_PUBLISHABLE_KEY
flask --app app run
```

Then start the frontend in another terminal:

```sh
cd Frontend
npm install
npm run dev
```

By default the frontend talks to the hosted backend. To use your local one instead, copy `Frontend/.env.example` to `Frontend/.env` and set `VITE_API_URL`.

## Screenshots

| API | Database |
|---|---|
| ![API response](backend/screenshot/api.jpeg) | ![Database](backend/screenshot/database.png) |

## Author

Made by Ashna Fatima, a B.Tech CSE (AI/ML) student. You can find more of my work on [GitHub](https://github.com/ashnafatima-56).
