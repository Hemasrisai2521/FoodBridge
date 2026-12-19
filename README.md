# FoodBridge – Beginner-friendly hackathon prototype

FoodBridge is a React + Express application for surplus-food donors, NGOs, volunteers and administrators.

## Requirements
- Node.js 20 or newer (LTS recommended)
- npm
- VS Code (recommended)

## 1. Install
Open this folder in VS Code. Open Terminal > New Terminal and run:

```bash
npm install
npm run install:all
```

## 2. Configure backend
Copy `server/.env.example` to `server/.env`.
You can keep the default local values for the demo. For any shared deployment, replace `JWT_SECRET` with a long random secret and configure CORS for your real frontend URL.

## 3. Start both applications
From the project root:

```bash
npm run dev
```

Open **http://localhost:5173** in your browser. The backend runs at **http://localhost:5000**.

If you prefer two terminals:
- Terminal 1: `npm run dev --prefix server`
- Terminal 2: `npm run dev --prefix client`

## 4. Demo accounts
All demo passwords are `Demo123!`

| Role | Email |
|---|---|
| Admin | admin@foodbridge.demo |
| Donor | donor@foodbridge.demo |
| NGO | ngo@foodbridge.demo |
| Volunteer | volunteer@foodbridge.demo |

The server creates these accounts and one sample donation on first start. Data is saved in `server/data/db.json`. To reset the demo, stop the server and delete that file; it will be recreated next time.

## 5. Suggested demo flow
1. Sign in as donor and publish a new food donation.
2. Sign out and sign in as NGO.
3. Accept the available donation.
4. Sign out and sign in as admin; verify any newly registered volunteer.
5. Sign in as NGO and assign that verified volunteer to the accepted donation.
6. Sign in as volunteer and click **Confirm collection** after pickup. The donation status becomes Collected.
7. Sign in as the accepting NGO and open **Food donations**. For its own collected donation, click **Mark as delivered** only after the food is physically received by the organization.
8. The delivered card immediately displays the NGO review form. Submit a 1–5 star rating, quantity actually received, food condition and comments.
9. Sign in as donor and open My donations to view the NGO review and notifications for acceptance, delivery and review.
8. Sign in as donor and open My donations to view the NGO review and the notifications for acceptance, delivery and review.

## Features in this prototype
- Role-based registration and login (JWT + bcrypt password hashing).
- Donor can create and view own donations.
- Verified NGOs can browse and accept available donations.
- NGO can assign verified volunteers.
- Assigned volunteer can confirm collection and delivery.
- In-app notifications are shown to users when a donation is accepted, collected, delivered, or reviewed.
- Donors are notified when an NGO accepts their donation and when delivery is confirmed.
- The accepting NGO can submit one post-delivery review with a 1–5 rating, received quantity, food condition and comments. The donor can view that review on the donation card.
- Admin can verify accounts and view platform activity.
- Search, status filtering, responsive layout and dashboard metrics.

## Important limitations before real-world use
This is a hackathon prototype, not a production food-safety or logistics service.
- The JSON file database is suitable only for a local demo / one server process. Move to MongoDB or PostgreSQL for deployment and concurrent users.
- Demo accounts are pre-verified for testing. New registrations require admin verification.
- The location matching is a basic prototype: the app currently allows search and shows location text, but does not calculate real GPS distance. Integrate a mapping/geocoding provider and test its terms before claiming proximity matching.
- Notifications are stored in-app; push/email/SMS delivery is not configured.
- No real food safety certification is performed. The donor must provide accurate preparation, ingredient, allergen and storage details; a trained/authorized recipient must inspect food at handover. Follow applicable FSSAI rules and local requirements. Never rely on AI or the website alone to declare food safe.
- Before deployment add rate limiting, stronger validation, audit logs, HTTPS, secure secret management, backups, privacy policy, consent, and role/organization verification procedures.
- Do not use real beneficiaries' personal information in a public demo.

## API overview
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/dashboard`
- `GET /api/donations`, `POST /api/donations`
- `POST /api/donations/:id/accept`
- `POST /api/donations/:id/review` (accepting NGO only; after delivery)
- `POST /api/donations/:id/assign`
- `PATCH /api/donations/:id/status`
- `GET /api/users/volunteers`
- `GET/PATCH /api/notifications`
- `GET /api/admin/overview`
- `PATCH /api/admin/users/:id/verify`

## Troubleshooting
- `npm` not recognized: install Node.js LTS, close/reopen VS Code, then run `node -v` and `npm -v`.
- Port busy: close the other app using port 5000 or 5173.
- Browser cannot reach API: check that the backend terminal says it is running at localhost:5000.
- Login fails: use one of the exact demo emails and password above.


## Troubleshooting: “Failed to fetch” during sign-in
1. Open two VS Code terminals from the project root.
2. In terminal 1 run `npm run dev --prefix server`. Confirm it says `FoodBridge API running at http://localhost:5000`.
3. In terminal 2 run `npm run dev --prefix client`. Open the exact URL Vite prints (usually `http://localhost:5173` or `http://localhost:5174`).
4. Visit `http://localhost:5000/api/health`. It should show JSON with `status: "ok"`.
5. If the backend says `EADDRINUSE` on port 5000, stop the other FoodBridge/server terminal with Ctrl+C before starting it again. Do not start multiple backend servers.
6. This version permits localhost Vite ports during local development, including 5174 when 5173 is already occupied.


## Volunteer assignments, collection and delivery
1. Sign in as the NGO (`ngo@foodbridge.demo`, password `Demo123!`). Open **Volunteers** and assign a verified volunteer to an accepted donation.
2. Sign out and sign in as the assigned volunteer (`volunteer@foodbridge.demo`, password `Demo123!`). Open **My Assignments** in the sidebar (not just Food donations).
3. Click **Confirm collection** after physically collecting the food. The status changes to Collected.
4. The volunteer card now displays **Mark as delivered to NGO**. Click it only after physically handing the food to the receiving NGO. The status changes to Delivered and the NGO and donor receive in-app notifications.
5. Sign in as the receiving NGO and open **Food donations**. The delivered donation displays the review form. Submit the rating, quantity received, condition and comments. The donor can see the review in **My donations**.

If the demo donation was already accepted by a previous test, use the NGO account to assign the volunteer. The volunteer page lists only donations assigned to that signed-in volunteer.


## NGO delivery confirmation (updated)
- The assigned volunteer confirms pickup, changing the donation status from **Accepted** to **Collected**.
- The volunteer then sees **Mark as delivered to NGO** on **My Assignments**. It appears only for donations assigned to that volunteer and only after collection.
- Clicking it changes the status to **Delivered** and sends in-app notifications to the donor and NGO. The accepting NGO can then review the food.
- After delivery, the NGO sees the **Review delivered food** form on the same donation card. The NGO submits a star rating, received quantity, food condition and optional comments. A donation can be reviewed only once.
- The donor can see the submitted review on their My donations card.


### Why a volunteer may not see the delivery button
- The NGO must first accept the donation and assign a verified volunteer in **Volunteers**.
- The volunteer must sign in with the exact account selected by the NGO and open **My Assignments**.
- The volunteer must click **Confirm collection** first. The delivery button appears only after the status becomes **Collected**. An unassigned donation or an Accepted donation will not show the delivery button.
