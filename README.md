# Sahulat — Har Zaroorat, Aik Jagah.

Pakistan's everyday-services super app: customers discover, book, pay for and track home services, healthcare and tutoring; providers get verified and receive live jobs; admins run the marketplace. English + Urdu (RTL). Payments are **simulated** (Sahulat Wallet).

## 1. Tech stack
| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, JavaScript, Tailwind CSS, React Router, Axios, Context API, Socket.IO client, Recharts, Lucide, react-hot-toast, react-hook-form, qrcode.react |
| Backend | Node 18+, Express, Mongoose, JWT (httpOnly cookie), bcryptjs, Socket.IO, Multer, Cloudinary, express-validator, Helmet, CORS allow-list, cookie-parser, rate limiting, express-mongo-sanitize |
| Data | MongoDB Atlas (everything persistent lives here), Cloudinary (documents/images) |
| Deploy | Vercel (frontend), Render (backend, persistent for Socket.IO), Atlas |

## 2. Features
- Customer: browse/search/filter services & providers, book with a unique tracking number (`SH-2026-0001`, atomic DB counter), live status timeline, simulated wallet payments with idempotency, printable receipt with QR, reviews, notifications.
- Provider: registration with CNIC/certificates/photo (Cloudinary), admin verification, dashboard, live job requests, accept/decline, status updates, earnings, availability (overlapping bookings blocked by a unique index), profile.
- Admin: stats, provider review (signed document links), verify/reject/suspend, bookings with server-side filters + pagination, user management, MongoDB-aggregation analytics (Recharts), CSV exports, audit log.
- Security: cookie JWT + HMAC CSRF token, role checks on the server, ownership checks (`checkBookingOwnership`, `checkProviderOwnership`), validators on every route, NoSQL-injection protection, file signature checks, rate limits, Helmet, CORS allow-list, append-only booking history and immutable wallet ledger.
- Real time: Socket.IO with server-assigned rooms (`user:<id>`, `role:ADMIN`); persisted notifications; bell with unread count.

## 3. Folder structure
```
sahulat/
├── frontend/   (Vite + React; src/{components,pages,context,hooks,services,utils,routes})
├── backend/    (src/{config,controllers,models,routes,middleware,services,sockets,utils,validators}, tests/)
├── render.yaml  README.md  .gitignore
```

## 4. Install & run locally
Requires **Node 18+** (Node 20 LTS recommended: `nvm install 20 && nvm use 20`).
```bash
# Backend
cd backend
cp .env.example .env        # fill in the values (see sections 5-7)
npm install
npm run seed                # demo data (development only)
npm run dev                 # http://localhost:5000  (health: /api/health)

# Frontend (new terminal)
cd frontend
cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```

## 5. MongoDB Atlas
1. https://cloud.mongodb.com → create a free **M0** cluster.
2. **Database Access → Add Database User** (username + password, "Read and write to any database").
3. **Network Access → Add IP Address**. For local dev add your IP; for Render use `0.0.0.0/0` (or Render's outbound IPs).
4. **Database → Connect → Drivers** → copy the string, e.g. `mongodb+srv://USER:PASS@cluster0.xxxxx.mongodb.net/sahulat?retryWrites=true&w=majority`. Put it in `MONGODB_URI` (URL-encode special characters in the password, and keep `/sahulat` as the database name).
5. Transactions (used for bookings and payments) work on Atlas out of the box.

**MongoDB Compass:** open Compass → *New connection* → paste the **same** `MONGODB_URI` → Connect. Open the `sahulat` database to browse `users`, `bookings`, `bookingstatushistories`, `wallets`, `wallettransactions`, `payments`, `notifications`, etc.

## 6. Cloudinary
1. https://cloudinary.com → free account → Dashboard shows *Cloud name, API Key, API Secret*.
2. Put them in `CLOUDINARY_CLOUD_NAME / _API_KEY / _API_SECRET` (backend only, never in the frontend).
3. CNIC and certificates are uploaded as **authenticated** assets (private; admins view them through server-signed links). Profile photos are public.
Without these keys everything works except provider document upload (the API answers 503 with a clear message).

## 7. Environment variables
**backend/.env** — `PORT`, `NODE_ENV`, `MONGODB_URI`, `JWT_SECRET` (32+ chars in production), `JWT_EXPIRES_IN`, `CLIENT_URL`, `CORS_EXTRA_ORIGINS`, `COOKIE_NAME`, `CSRF_SECRET`, `ADMIN_INVITE_CODE`, `CLOUDINARY_*`, `MAX_UPLOAD_MB`, `WELCOME_BONUS`, `DEMO_PASSWORD`, `DEMO_WALLET_BALANCE`.
Generate secrets: `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`.
**frontend/.env** — `VITE_API_URL`, `VITE_SOCKET_URL`, optional `VITE_DEMO_HINTS=true` (demo buttons on the login page).

## 8. Demo accounts
`npm run seed` (refuses to run when `NODE_ENV=production`) creates, with the password from `DEMO_PASSWORD` (default `Demo@12345`):
| Role | Email |
|---|---|
| Customer | customer@sahulat.demo |
| Provider (verified plumber, Karachi) | provider@sahulat.demo |
| Admin | admin@sahulat.demo |
| Provider awaiting review | pending@sahulat.demo |

Plus 12 service categories (EN/UR), 6 more providers, bookings in every status, wallet transactions, reviews and notifications. `npm run seed:reset` wipes the database first. Real admins are created with `POST /api/auth/admin-register` + `ADMIN_INVITE_CODE`.

**Demo script:** customer searches "plumber" → books Usman Raza → provider (second browser) gets a live alert → accepts → customer's timeline updates instantly → provider walks On the way → In progress → Completed → customer pays from wallet → receipt with QR → scan QR (public tracking page) → admin dashboard shows booking + revenue.

## 9. API summary (all under `/api`, JSON `{success, data, meta?}`)
- **Auth:** `POST /auth/register`, `/auth/login`, `/auth/logout`, `/auth/admin-register`; `GET /auth/me`, `/auth/socket-token`
- **Users:** `GET|PUT /users/profile`
- **Services:** `GET /services?q=`, `GET /services/:id?city=&area=`, `POST /services`, `PUT /services/:id` (admin)
- **Providers:** `GET /providers?category&city&area&q&sort&page`, `POST /providers/apply` (multipart: `cnic`, `certificates[]`, `profileImage`), `GET|PUT /providers/profile`, `GET /providers/jobs?scope=requests|active|history`, `/providers/dashboard`, `/providers/earnings`, `/providers/:id/public`
- **Bookings:** `POST /bookings`, `GET /bookings/my`, `GET /bookings/:id`, `PATCH /bookings/:id/status {status, note}`, `POST /bookings/:id/decline`, `GET /bookings/track/:trackingNumber` (public, 4 fields only)
- **Wallet/Payments:** `GET /wallet`, `/wallet/transactions`, `POST /payments {bookingId}` with header `Idempotency-Key`, `GET /payments/:id/receipt`
- **Notifications:** `GET /notifications`, `PATCH /notifications/:id/read`, `PATCH /notifications/read-all`
- **Reviews:** `POST /reviews`, `GET /reviews/provider/:providerProfileId`
- **Admin:** `GET /admin/dashboard|bookings|analytics|users|providers|providers/pending|providers/:id|audit-logs`, `PATCH /admin/providers/:id/verify|reject|suspend`, `PATCH /admin/users/:id/status`, `POST /admin/users/:id/wallet-topup`, `GET /admin/reports/:type` (`bookings|revenue|providers`, CSV)

Booking lifecycle: `REQUESTED → ACCEPTED → ON_THE_WAY → IN_PROGRESS → COMPLETED`. Cancellation: customer until the provider is on the way; provider only by rejecting a new request; admin any time before completion. Paid bookings are refunded to the wallet automatically.

## 10. Tests
```bash
cd backend && npm test
```
Uses `mongodb-memory-server` (replica set, so transactions work); the first run downloads a MongoDB binary. Covers registration, login, invalid JWT, CSRF, role authorization, booking creation, tracking-number uniqueness, ownership, provider verification, status transitions, append-only history, payment idempotency, insufficient balance, duplicate/concurrent payments, refunds, receipt access and review eligibility.

## 11. Deployment
**Backend (Render):** push the repo to GitHub → Render → *New → Blueprint* (uses `render.yaml`) or *New Web Service* with root `backend`, build `npm install`, start `npm start`, health check `/api/health`. Set the env vars from section 7 (`NODE_ENV=production`, `CLIENT_URL=https://<your-vercel-domain>`). Use a persistent service, **not** a serverless function, so Socket.IO stays connected.
**Frontend (Vercel):** import the repo, root directory `frontend`, framework Vite. Set `VITE_API_URL=https://<render-app>.onrender.com/api` and `VITE_SOCKET_URL=https://<render-app>.onrender.com`. `vercel.json` already contains the SPA fallback.
**Cookies across domains:** in production the cookie is `Secure; SameSite=None`, which works in Chrome/Edge/Firefox. Safari and some mobile browsers block third-party cookies; if judges use Safari, put both apps on one parent domain (e.g. `app.example.com` + `api.example.com`) or proxy `/api` through Vercel with a rewrite.
**Seeding production:** the seed script refuses to run with `NODE_ENV=production`. To demo against Atlas, run it locally with your Atlas `MONGODB_URI` and `NODE_ENV=development`.

## 12. Manual end-to-end checklist
- [ ] Register customer → lands on dashboard with PKR 5,000 welcome credit
- [ ] Register provider with CNIC → "Pending" banner; log in as admin → application visible, open documents, verify
- [ ] Provider receives "You are verified" notification live
- [ ] Customer searches "plumber", filters city/area, opens provider profile, books (tracking number shown)
- [ ] Provider gets a live alert; accept → customer timeline updates without refresh
- [ ] Provider: On the way → In progress → Completed; each step creates a history entry + notification
- [ ] Customer pays (double-click Pay: only one charge); receipt opens, prints, QR opens `/track/...` showing only 4 fields
- [ ] Customer leaves a review; provider rating updates
- [ ] Cancel a paid booking → wallet refunded
- [ ] Booking same provider/date/slot twice → second is blocked
- [ ] Admin: dashboard numbers, bookings filters + pagination, users suspend/reactivate, analytics charts, CSV exports
- [ ] Language switch: English ⇄ اردو (RTL layout intact)
- [ ] A customer cannot open another customer's booking URL (404); a customer hitting `/admin/*` is redirected

## 13. Known limitations
- Payments, wallet and earnings are simulated (no real gateway, no payouts).
- Cloudinary keys are required for provider document upload.
- Notifications fan out to at most 50 matching providers per open request.
- Urdu covers the whole interface; user-generated text (descriptions, bios) stays as typed.
- Free Render instances sleep when idle; the first request may take ~30 s.
