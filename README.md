# Pujamitr Frontend

A single self-contained `index.html` (no build step, no dependencies besides Google Fonts)
that talks to your FastAPI backend: browsing pujas & pandits, signup/login, booking,
"My Bookings" with cancel/review, a pandit dashboard, and an admin dashboard.

## Option A — drop it into the backend (easiest)

Replace the existing file with this one, then run the backend as usual:

```
cp index.html pujamitr-backend/static/index.html
cd pujamitr-backend
docker compose up --build
```

Visit **http://localhost:8000/** — the page calls the API at `same-origin/api/v1`
automatically, so nothing else needs to change.

## Option B — host it separately (e.g. Netlify, Vercel, S3, GitHub Pages)

1. Upload `index.html` anywhere that serves static files.
2. Open the page, click the **⚙ (Settings)** icon in the top-right nav, and enter your
   backend's API URL, e.g. `https://your-backend.com/api/v1`. It's saved in the browser
   and used for every request afterwards.
3. On the backend, add that frontend's origin to `BACKEND_CORS_ORIGINS` in `.env` so the
   browser is allowed to call it, then restart the backend.

## What it covers

- **Auth**: signup, login, JWT stored in `localStorage`, automatic refresh on 401.
- **Browse**: puja catalog and pandit directory, both with search/filter, pulled live
  from `GET /pujas` and `GET /pandits`.
- **Booking**: pick a puja and (optionally) a specific pandit, choose date/time and
  address, submits to `POST /bookings`. Prompts login first if you're signed out, then
  resumes the booking automatically.
- **My Bookings**: lists your bookings with status/payment badges, lets you cancel a
  pending/confirmed booking and leave a star review once one is completed.
- **Become a Pandit**: any customer can apply (`POST /pandits/apply`); the account is
  promoted to the `pandit` role pending admin verification.
- **Pandit Dashboard**: edit your profile (bio, price, availability) and move your
  assigned bookings through pending → confirmed → in progress → completed.
- **Admin Dashboard**: platform stats, a pandit verification queue, a bookings table
  (assign a pandit / update payment status), and a users table (activate/deactivate).

## Notes

- It's one file on purpose, so it's easy to drop anywhere — open it directly, or serve
  it from any static host.
- Nothing beyond `fetch` and vanilla JS is used, so there's no `npm install` step.
- If you'd rather I split it into separate HTML/CSS/JS files (to match the backend's
  original `static/js/api.js` + `app.js` layout) or add features like the OTP/forgot
  password flow, just say the word.
