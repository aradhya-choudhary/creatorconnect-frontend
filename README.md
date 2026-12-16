# CreatorConnect

**A collaboration marketplace that connects micro-creators with local businesses.**

A business posts a collaboration listing, a creator browses listings and applies with a pitch and a rate, and the business accepts or rejects the application from its dashboard.

This is the **frontend** (React + Vite). The API lives in [creatorconnect-backend](https://github.com/aradhya-choudhary/creatorconnect-backend).

> MCA project for Web Development – II (CA222B), KIET Group of Institutions, session 2026–27.

---

## Features

**For creators**
- Register and log in with the creator role
- Build a profile: niche, platform, follower count, location, bio
- Browse open collabs with **search**, **niche filters** and **sorting** (newest, highest budget, ending soonest, lowest follower requirement)
- Apply with a pitch and a rate; get a live hint on whether the rate is within the brand's budget
- Already-applied listings are marked **✓ Applied**
- Track each application's status (pending, accepted, rejected) in **My Applications**

**For businesses**
- Post collaboration listings with niche, follower requirement, budget range, location and deadline
- See your own listings and the applications for each one on the **Dashboard**
- Accept or reject applications

**Interface**
- Deadline badges ("12 days left", red when ending soon)
- Skeleton loading, toast notifications, hover animations
- Role-aware navbar with active-page highlighting

---

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, React Router 7 |
| Build tool | Vite 8 |
| Styling | Tailwind CSS 4 |
| HTTP client | Axios (JWT attached by a request interceptor) |
| Backend | Node.js, Express 5, MongoDB with Mongoose, JWT, bcryptjs |

---

## Project structure

```
src/
├── api/index.js          Axios instance and API request functions
├── components/Navbar.jsx Role-aware navigation bar
├── pages/
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
│   ├── RegisterPage.jsx
│   ├── ListingsPage.jsx         Browse, search, filter and apply
│   ├── ProfilePage.jsx          Creator profile
│   ├── PostListingPage.jsx      Business: post a listing
│   ├── MyApplicationsPage.jsx   Creator: application status
│   └── BusinessDashboardPage.jsx Business: review applications
├── App.jsx               Routes
└── main.jsx              Entry point
```

---

## Running locally

**Prerequisites:** Node.js 20+ and the [backend](https://github.com/aradhya-choudhary/creatorconnect-backend) running on port 3000.

```bash
git clone https://github.com/aradhya-choudhary/creatorconnect-frontend
cd creatorconnect-frontend
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

The API address is set in `src/api/index.js` (`baseURL`). Point it at `http://localhost:3000/api` for local development, or at your deployed backend URL for production.

---

## How it works

1. A user registers as a **creator** or a **business**. The password is hashed with bcrypt and the server returns a JWT.
2. The token is stored in `localStorage`, and Axios sends it as `Authorization: Bearer <token>` on every request.
3. The backend's `protect` middleware verifies the token. Controllers check the user's role, and for applications they check that the listing belongs to the business making the request.
4. Browse-page search, filters and sorting run in the browser on the fetched listings (`useMemo`), so they don't make extra API calls.

---

## Known limitations

- No payments, messaging, notifications or password recovery
- Listings can't be edited or closed from the UI
- Follower counts are self-reported, not verified
- The navbar doesn't collapse on very narrow screens

---

## Author

**Aradhya Choudhary** · MCA, KIET Group of Institutions
Supervisor: Ms. Anita Yadav, Assistant Professor
