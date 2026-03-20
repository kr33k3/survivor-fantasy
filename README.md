# 🔥 Survivor Fantasy Draft

A fantasy football-style draft app for Survivor fans. 11 players draft real Survivor contestants, earn points based on in-game events, and compete across the season.

---

## Stack

| Layer | Tech |
|---|---|
| Frontend | Vue 3 + TypeScript + Tailwind CSS + Vite + PWA |
| Backend | Python FastAPI |
| Database | Supabase (PostgreSQL + Realtime + Storage) |
| Auth | Custom token-based (invitation links) |

---

## Setup Guide

### 1. Create a Supabase Project

1. Go to [supabase.com](https://supabase.com) and create a new project
2. In **SQL Editor**, run the contents of `supabase/migrations/001_initial.sql`
3. In **Storage**, create two **public** buckets:
   - `avatars` — for player profile photos
   - `contestant-photos` — for Survivor cast photos
4. From **Settings > API**, copy:
   - Project URL
   - `anon` public key
   - `service_role` secret key

### 2. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env with your Supabase credentials
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 3. Frontend Setup

```bash
cd frontend
cp .env.example .env
# Edit .env with your Supabase URL and anon key
npm install
npm run dev
```

### 4. Bootstrap the Admin Account

Once the backend is running, create the admin invitation:

```bash
curl -X POST "http://localhost:8000/admin/invitations/bootstrap?secret=YOUR_ADMIN_SECRET"
```

This returns an invite URL. Open it in your browser to set up your admin account.

### 5. Generate Player Invitations

Log in as admin, go to **Admin > Invites**, and click **Generate 11 Invite Links**.
Copy each link and text it to your players.

### 6. Set Up the Draft

In **Admin > Draft**:
1. Set the draft date and time (shown to all players)
2. Arrange the draft order (use ↑↓ to reorder)
3. Save the order
4. When everyone's ready, click **Start Draft Now**

---

## How the Draft Works

- **11 players**, **4 picks each** = 44 total picks
- **Snake order**: Round 1 goes 1→11, Round 2 goes 11→1, etc.
- Each Survivor contestant can be drafted by at most **3 different players**
- A player cannot draft the same contestant twice
- Each pick has a **90-second timer** — no auto-pick, but shame messages appear if you go over

---

## Scoring System

| Event | Points |
|---|---|
| Team Immunity Win | +4 |
| Individual Immunity Win | +6 |
| Team Reward Win | +3 |
| Individual Reward Win | +5 |
| Correct Vote at Tribal | +2 |
| Vote Against You at Tribal | -1 |
| Finding a Hidden Idol | +6 |
| Successfully Using Idol to Eliminate | +8 |
| Finding an Advantage | +5 |
| Making the Jury | +10 |
| Jury Vote to Win (Final Tribal) | +5 each |

Eliminated contestants stop earning points.

---

## Weekly Score Entry (Admin)

In **Admin > Scores**:
1. Select the week number
2. Click **Load**
3. Fill in each active contestant's stats for that week
4. Click **Save Week X Scores**

The leaderboards update immediately.

---

## Project Structure

```
survivor-draft/
├── supabase/
│   └── migrations/
│       └── 001_initial.sql        # Full DB schema
├── backend/
│   ├── app/
│   │   ├── main.py                # FastAPI app
│   │   ├── core/                  # Config, auth, DB
│   │   ├── routers/               # API endpoints
│   │   └── schemas/               # Pydantic models
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── views/                 # Page components
    │   ├── components/            # Shared components
    │   ├── stores/                # Pinia state
    │   ├── lib/                   # API client + Supabase
    │   └── router/                # Vue Router
    ├── public/icons/              # PWA icons (add 192x192 and 512x512 PNGs)
    └── .env.example
```

---

## Adding PWA Icons

Place two PNG icons in `frontend/public/icons/`:
- `icon-192.png` (192×192)
- `icon-512.png` (512×512)

Use a torch 🔥 or tribal flame design. Free tools: [realfavicongenerator.net](https://realfavicongenerator.net)

---

## Deployment

**Backend**: Deploy to Railway, Render, or any Python host. Set env vars.
**Frontend**: `npm run build` → deploy `dist/` to Netlify, Vercel, or Cloudflare Pages.
Update `CORS_ORIGINS` in backend `.env` with your frontend URL.
# survivor-fantasy
