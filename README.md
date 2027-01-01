# ✂️ ZenBooking

<div align="center">

**AI-Powered Appointment Booking & Scheduling Platform for Salons and Service Businesses**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Groq AI](https://img.shields.io/badge/Groq-LLaMA--3.3-F05A28?style=for-the-badge)](https://groq.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

### 🌐 [Live App](https://v-booking-nine.vercel.app/) &nbsp;•&nbsp; ⚡ [Live API](https://vbooking.onrender.com/)

</div>

---

## Overview

**ZenBooking** is a full-stack MERN appointment booking platform built for salons, barbershops, spas, and independent service businesses.

Business owners manage working hours, holidays, and appointments from a dashboard, while customers book directly via a shareable link (`/:ownerId`) or a natural-language AI chat assistant — **with no customer account required**.

---

## Key Features

- **No-Login Customer Booking:** Customers choose a date, pick an open time slot, and confirm with just their name and email or phone number.
- **AI Booking Assistant:** Powered by Groq (`llama-3.3-70b-versatile`) with function calling (`book_appointment`) to understand natural-language requests, check real-time availability, and book slots conversationally.
- **Double-Booking Prevention:** Uses a MongoDB compound unique index (`ownerId + bookingDate + startTime`) paired with an atomic `findOneAndUpdate` (`$setOnInsert`, `upsert: true`) so concurrent bookings never overlap.
- **Weekly Schedules & Holidays:** Owners configure opening hours and slot durations per weekday and block off holidays or days off.
- **Owner Dashboard & Insights:** View, filter, reschedule, or cancel bookings, inspect 14-day trends and peak hours, and generate AI-powered 90-day booking insights.
- **Automated Notifications & Reminders:** Sends HTML email confirmations via Nodemailer and runs an hourly `node-cron` job for upcoming appointment reminders.
- **Responsive Light & Dark UI:** Built with React, Tailwind CSS, and Framer Motion for mobile and desktop.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS, React Router v6, Zustand, TanStack Query, React Hook Form + Zod, Axios, Recharts, Framer Motion |
| **Backend** | Node.js, Express.js, Mongoose (MongoDB), JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, `node-cron`, Winston |
| **AI & Messaging** | Groq SDK (`llama-3.3-70b-versatile`), Nodemailer (SMTP), Twilio (optional SMS) |
| **Hosting** | Vercel (Frontend), Render (Backend), MongoDB Atlas (Database) |

---

## Database Schema (MongoDB)

Connected via Mongoose (`salonbook` database) with 4 collections:

| Collection | Model | Key Fields & Constraints |
| :--- | :--- | :--- |
| `owners` | `Owner` | `name`, `email` (unique, lowercase), `passwordHash` (`bcryptjs` pre-save hook), `businessName`, `businessType`, `businessDescription`, `phone`, `timezone`, timestamps |
| `slotconfigs` | `SlotConfig` | `ownerId` (ref `Owner`), `dayOfWeek` (`Monday`–`Sunday`), `startTime`, `endTime`, `durationMinutes`, `isActive` |
| `bookings` | `Booking` | `ownerId` (ref `Owner`), `slotConfigId` (ref `SlotConfig`), `customerName`, `customerPhone`, `customerEmail`, `bookingDate`, `startTime`, `endTime`, `status` (`confirmed` / `cancelled` / `completed`), `reminderMessage`, `reminderSent`, `createdAt`. **Unique index:** `{ ownerId: 1, bookingDate: 1, startTime: 1 }` |
| `holidays` | `Holiday` | `ownerId` (ref `Owner`), `date`, `reason` |

---

## Project Structure

```text
SalonBook/
├── backend/
│   ├── ai/                  # Groq client, system prompts, chat & insights logic
│   ├── config/              # MongoDB connection (db.js)
│   ├── controllers/         # Auth, slots, bookings, public, and AI handlers
│   ├── jobs/                # Hourly reminder cron job (reminderCron.js)
│   ├── middleware/          # JWT auth guard (verifyToken) & validation wrapper
│   ├── models/              # Mongoose schemas (Owner, SlotConfig, Booking, Holiday)
│   ├── routes/              # Express API route definitions
│   ├── scripts/             # Notification smoke test & helper scripts
│   ├── services/            # Atomic booking, slot availability, email/SMS, logger
│   └── server.js            # Express app & server entry point
│
└── frontend/
    ├── src/
    │   ├── api/             # Axios client & endpoint modules
    │   ├── components/      # Booking, charts, AI chat widget, layouts, UI primitives
    │   ├── hooks/           # Custom hooks (useChat, useTheme)
    │   ├── pages/           # Landing, Auth, Dashboard, Public Booking & Info pages
    │   └── store/           # Zustand auth & theme stores
    └── vite.config.js
```

---

## API Reference

| Group | Method & Path | Auth | Description |
| :--- | :--- | :---: | :--- |
| **Health** | `GET /` | None | API health and status check |
| **Auth** | `POST /api/auth/register` | None | Register a new business owner |
| | `POST /api/auth/login` | None | Authenticate owner and issue JWT + refresh cookie |
| | `POST /api/auth/refresh` | Cookie | Issue a new access token from refresh cookie |
| | `GET /api/auth/me` | Bearer | Fetch current owner profile |
| | `PATCH /api/auth/me` | Bearer | Update owner or business details |
| **Slots** | `GET /api/slots` | Bearer | Get owner's weekly schedule rules |
| | `POST /api/slots` | Bearer | Create or update schedule for a weekday |
| | `GET /api/slots/holidays` | Bearer | List owner's blocked holiday dates |
| | `POST /api/slots/holidays` | Bearer | Block a holiday or day off |
| | `DELETE /api/slots/holidays/:id` | Bearer | Remove a blocked holiday |
| **Bookings** | `GET /api/bookings` | Bearer | List owner bookings (supports `date`, `status`, `page`, `limit`) |
| | `POST /api/bookings` | Bearer | Manually create a booking |
| | `PUT /api/bookings/:id` | Bearer | Reschedule an appointment |
| | `DELETE /api/bookings/:id` | Bearer | Cancel an appointment |
| **Public** | `GET /api/public/:ownerId` | None | Fetch business profile and open slots (next 14 days) |
| | `POST /api/public/book` | None | Create a public customer booking |
| **AI** | `POST /api/ai/public/:ownerId/chat` | None | Customer AI assistant (Q&A + automated booking) |
| | `POST /api/ai/chat` | Bearer | Owner AI assistant |
| | `GET /api/ai/insights` | Bearer | Generate 90-day AI booking insights |
| | `POST /api/ai/reminder/:bookingId` | Bearer | Regenerate a personalized reminder message |

<details>
<summary><strong>Example API Request & Responses (Public Booking & Validation)</strong></summary>

**Create Booking (`POST /api/public/book`) — `201 Created`**
```bash
curl -X POST http://localhost:8000/api/public/book \
  -H "Content-Type: application/json" \
  -d '{
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "10:00",
    "endTime": "10:30",
    "customerName": "Aarav Sharma",
    "customerEmail": "aarav@example.com"
  }'
```
```json
{
  "success": true,
  "data": {
    "_id": "6750a9b19a1b2c3d4e5f6801",
    "customerName": "Aarav Sharma",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "10:00",
    "endTime": "10:30",
    "status": "confirmed",
    "businessName": "Zen Hair & Beauty"
  }
}
```

**Validation Error — `422 Unprocessable Entity`**
```json
{
  "success": false,
  "message": "Validation failed",
  "data": [
    { "type": "field", "value": "", "msg": "Invalid value", "path": "customerName", "location": "body" },
    { "type": "field", "value": "not-an-email", "msg": "Enter a valid email", "path": "customerEmail", "location": "body" }
  ]
}
```

**Duplicate Slot — `409 Conflict`**
```json
{
  "success": false,
  "message": "Slot already booked"
}
```

</details>

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) `18+` and `npm`
- A [MongoDB](https://www.mongodb.com/) database (Atlas or local)
- A [Groq API Key](https://console.groq.com/) (required at server startup; a placeholder string works if only testing non-AI routes)

### 1. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
```

Update `backend/.env`:
```env
PORT=8000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/salonbook
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_refresh_secret_key
GROQ_API_KEY=your_groq_api_key
FRONTEND_URLS=http://localhost:5173,https://v-booking-nine.vercel.app

# Email (SMTP) — set NOTIFY_TEST_MODE=1 locally to skip real email sends
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
NOTIFY_TEST_MODE=1
EMAIL_RETRY_ATTEMPTS=3
```

Start the API server (`http://localhost:8000`):
```bash
npm run dev
```

### 2. Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
```

Update `frontend/.env`:
```env
VITE_API_URL=http://localhost:8000/api
```

Start the development server (`http://localhost:5173`):
```bash
npm run dev
```

### Useful Scripts
```bash
# Backend notification smoke test (test mode)
cd backend && node scripts/smokeNotifyTest.js

# Frontend production build
cd frontend && npm run build
```

---

## Deployment

- **Backend (Render):** Root directory `backend`, build command `npm install`, start command `npm start`. Set all backend environment variables and include your frontend domain in `FRONTEND_URLS`.
- **Frontend (Vercel):** Root directory `frontend`, Vite preset, set `VITE_API_URL` to your deployed backend `/api` URL.
