# 🐶 Groomie

**A full-stack pet grooming marketplace.** Pet owners find local groomers, save their pets' profiles, book and pay online, message their groomer, and leave reviews. Groomers run their business from their own dashboard, and admins approve groomers and manage the platform.

**Live app:** [groomieapp.com](https://www.groomieapp.com) (beta)

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

---

## Features

### For pet owners
- Search and filter groomers by city, then view their profile, services, reviews, and open time slots
- Save pet profiles and book appointments for each pet
- Reschedule or cancel bookings
- Save a card securely with Stripe for checkout
- Message groomers in the app and get notifications for booking updates
- Leave reviews and ratings after an appointment

### For groomers
- Build a business profile with services and prices, specialties, and photos, then upload verification documents and submit it for admin approval
- Set weekly availability, block off vacation days, and set a cancellation window
- Confirm, decline, complete, reschedule, or cancel bookings, and view customer and pet details
- Connect a Stripe account to receive payouts (Stripe Connect, with a configurable platform fee)
- Track their reviews and ratings

### For admins
- Dashboard with revenue, booking, and user stats, date filters, and alerts
- Groomer approval workflow with email and in-app notifications
- Manage users (view, suspend, delete), moderate reviews, and handle support conversations
- Charge or refund bookings

### Platform
- JWT authentication with role-based access (customer, groomer, admin)
- Transactional email with Resend
- API rate limiting with `express-rate-limit` (stricter limits on auth routes)
- Stripe webhooks for payment events
- Installable PWA (manifest and service worker), being packaged for Google Play
- Mobile-first, responsive UI with an error boundary

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React (Create React App), React Router, Tailwind CSS, Axios, Stripe Elements |
| Backend | Node.js, Express, Mongoose, JWT, bcrypt, Multer, express-rate-limit |
| Database | MongoDB Atlas |
| Payments | Stripe (SetupIntents, Connect, webhooks) |
| Email | Resend |
| Hosting | Vercel (frontend), Railway (backend) |

---

## Project structure

```
groomie-v2/
├── client/                 # React frontend (deployed on Vercel)
│   ├── public/             # PWA manifest, service worker, icons
│   └── src/
│       ├── components/     # Navbar, NotificationBell, ImageUpload, ErrorBoundary
│       ├── context/        # AuthContext
│       └── pages/          # customer/, groomer/, admin/, Messages, Login, Register
└── server/                 # Express API (deployed on Railway)
    ├── models/             # User, GroomerProfile, Pet, Booking, Review,
    │                       # Conversation, Message, Notification
    ├── routes/             # auth, groomers, bookings, pets, reviews, messages,
    │                       # notifications, payments, upload, admin
    ├── middleware/         # JWT auth and role checks
    └── utils/              # email and notification helpers
```

---

## Running locally

**Requirements:** Node.js, a MongoDB database (local or Atlas), and a Stripe account in test mode.

```bash
git clone https://github.com/Jayrileyx/groomie-v2.git
cd groomie-v2

# Backend
cd server
npm install
cp .env.example .env      # then fill in your values (see below)
npm run dev               # runs on port 5001

# Frontend (in a second terminal)
cd client
npm install
npm start                 # http://localhost:3000, proxies /api to port 5001
```

Optionally, run `node seed.js` in `server/` to load sample data.

### Environment variables

**`server/.env`**

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret for signing login tokens |
| `PORT` | API port (use `5001` locally) |
| `CLIENT_URL` | Frontend URL, for CORS and links in emails |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |
| `PLATFORM_FEE_PERCENT` | Platform fee taken on each booking |
| `RESEND_API_KEY` | Resend API key for transactional email |

**`client/.env`**

| Variable | Purpose |
|---|---|
| `REACT_APP_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

Never commit `.env` files. They're already listed in `.gitignore`.

---

## Author

**Jay Riley**: full-stack software engineer and former Doctor of Chiropractic.

[Portfolio](https://jayrileyx.github.io/portfolio-github-pages/) · [LinkedIn](https://www.linkedin.com/in/jay-rileyx) · [GitHub](https://github.com/Jayrileyx)
