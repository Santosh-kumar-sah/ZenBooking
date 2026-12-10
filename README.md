# ✂️ ZenBooking

<div align="center">

### **Simple Online Appointment Booking & AI Assistant for Salons and Service Businesses**

[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Groq AI](https://img.shields.io/badge/Groq-AI-F05A28?style=for-the-badge)](https://groq.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

---

### 🌐 [Live Website](https://v-booking-nine.vercel.app/) &nbsp;•&nbsp; ⚡ [Live API Service](https://vbooking.onrender.com/)

</div>

---

## About this project

- **What it does:** ZenBooking is an AI-assisted appointment booking and scheduling backend (with a React frontend) for salons and service businesses. Business owners manage weekly hours, holidays, and appointments via a protected dashboard, while customers book slots online or through an AI chat assistant without creating an account.
- **What I built:** Built solo end-to-end — the Express.js REST API, MongoDB/Mongoose schemas (`Owner`, `SlotConfig`, `Booking`, `Holiday`), JWT access/refresh authentication, slot availability engine, Groq function-calling booking assistant, Nodemailer/Twilio notifications, hourly `node-cron` reminder worker, and the React dashboard/booking UI.
- **Hardest problem solved:** Preventing double-bookings under concurrent requests by pairing a MongoDB compound unique index (`ownerId + bookingDate + startTime`) with an atomic `findOneAndUpdate` (`$setOnInsert`, `upsert: true`) in `backend/services/bookingService.js`, and connecting Groq AI tool calls to live MongoDB slot availability so the assistant never books unavailable times.
- **What I would improve next:** Add an automated Jest + Supertest API test suite (`npm test`), update the stale `backend/scripts/integrationTest.js` script, add Express rate limiting and refresh-token revocation, and remove the two empty legacy files in `backend/middlewares/`.

---

## 🤖 AI Tools Used

- **Claude:** Used for backend/frontend code generation, debugging API/database logic, and brainstorming architecture.
- **Antigravity:** Used for code refactoring, repository cleanup, generating project documentation, and updating this `README.md`.

---

## 📖 Table of Contents

- [About this project](#about-this-project)
- [🤖 AI Tools Used](#-ai-tools-used)
- [🛠️ Tech Stack](#️-tech-stack)
- [🗄️ Data Model & Project Structure](#️-data-model--project-structure)
- [🔌 API Reference](#-api-reference)
- [📬 Example Requests & Responses](#-example-requests--responses)
- [⚙️ How to Run Locally](#️-how-to-run-locally)
- [🧪 Testing, Scripts & What Is Missing](#-testing-scripts--what-is-missing)
- [👤 Author](#-author)

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js, MongoDB (Mongoose), JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, Groq SDK, Nodemailer, `node-cron`, Winston
- **Frontend:** React 18, Vite, Tailwind CSS, Zustand, Axios, React Router v6
- **Hosting:** Render (API), Vercel (Frontend), MongoDB Atlas (Database)

---

## 🗄️ Data Model & Project Structure

### MongoDB Collections (`backend/models/`)
- **`Owner` (`Owner.js`):** Business owner account (`name`, unique lowercase `email`, `passwordHash` hashed via `pre('save')`, `businessName`, `businessType`, `businessDescription`, `phone`, `timezone`, timestamps).
- **`SlotConfig` (`SlotConfig.js`):** Weekly recurring working hours per owner (`ownerId` ref `Owner`, `dayOfWeek` enum, `startTime`, `endTime`, `durationMinutes`, `isActive`).
- **`Booking` (`Booking.js`):** Customer appointments (`ownerId` ref `Owner`, `slotConfigId` ref `SlotConfig`, `customerName`, `customerPhone`, `customerEmail`, `bookingDate`, `startTime`, `endTime`, `status` enum `confirmed|cancelled|completed`, `reminderMessage`, `reminderSent`, `createdAt`). Enforces a compound unique index on `{ ownerId: 1, bookingDate: 1, startTime: 1 }` to prevent double-bookings.
- **`Holiday` (`Holiday.js`):** Blocked dates per owner (`ownerId` ref `Owner`, `date`, `reason`).

### Directory Layout
```text
SalonBook/
├── backend/
│   ├── ai/              # Groq client, system prompts, chat & insights helpers
│   ├── config/          # MongoDB connection (db.js)
│   ├── controllers/     # Route handlers (auth, slots, bookings, public, ai)
│   ├── jobs/            # Hourly reminder cron job (reminderCron.js)
│   ├── middleware/      # JWT verifyToken & express-validator validate wrapper
│   ├── models/          # Mongoose schemas (Owner, SlotConfig, Booking, Holiday)
│   ├── routes/          # Express routers
│   ├── scripts/         # Smoke & integration scripts
│   ├── services/        # Atomic bookingService, slotService, notifyService, logger
│   └── server.js        # Express app entry point
└── frontend/            # React + Vite client app
```

---

## 🔌 API Reference

### Authentication (`/api/auth`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | None | Register a new business owner |
| `POST` | `/api/auth/login` | None | Log in and receive access tokens |
| `POST` | `/api/auth/refresh` | Cookie | Refresh expired access token |
| `GET` | `/api/auth/me` | Logged In | Get current owner profile |
| `PATCH` | `/api/auth/me` | Logged In | Update owner profile and preferences |

### Slots & Schedules (`/api/slots`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/slots` | Logged In | Get recurring weekly slot settings |
| `POST` | `/api/slots` | Logged In | Save or update working hours for a day |
| `GET` | `/api/slots/holidays` | Logged In | List all configured holidays and days off |
| `POST` | `/api/slots/holidays` | Logged In | Add a new holiday or day off |
| `DELETE` | `/api/slots/holidays/:id`| Logged In | Remove a holiday or day off |

### Bookings (`/api/bookings`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/bookings` | Logged In | List owner's bookings with optional filters |
| `POST` | `/api/bookings` | Logged In | Manually add a booking from the dashboard |
| `PUT` | `/api/bookings/:id` | Logged In | Reschedule an existing appointment |
| `DELETE` | `/api/bookings/:id` | Logged In | Cancel an appointment and notify the customer |

### Public Customer Booking (`/api/public`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/public/:ownerId` | None | Get public salon profile and available slots |
| `POST` | `/api/public/book` | None | Submit a customer booking |

### AI Booking Assistant (`/api/ai`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/ai/public/:ownerId/chat` | None | Customer AI chat for questions and instant booking |
| `POST` | `/api/ai/chat` | Logged In | Owner AI assistant for schedule queries |
| `GET` | `/api/ai/insights` | Logged In | Get business analytics and peak-hour insights |
| `POST` | `/api/ai/reminder/:bookingId` | Logged In | Generate a personalized reminder message |

---

## 📬 Example Requests & Responses

Below are example requests and responses for every endpoint in the API (assuming local server at `http://localhost:8000` and `<TOKEN>` from login/register).

### Health Check (`GET /`)
```bash
curl http://localhost:8000/
```
```json
{
  "success": true,
  "message": "ZenBooking API is running",
  "status": "operational",
  "version": "1.0.0"
}
```

---

### Authentication (`/api/auth`)

#### `POST /api/auth/register`
```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Priya Verma",
    "email": "priya@example.com",
    "password": "password123",
    "businessName": "Zen Hair & Beauty",
    "businessType": "Salon"
  }'
```
```json
// 201 Created (also sets HttpOnly refreshToken cookie)
{
  "success": true,
  "accessToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### `POST /api/auth/login`
```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{ "email": "priya@example.com", "password": "password123" }'
```
```json
// 200 OK (401 Unauthorized on wrong password)
{
  "success": true,
  "accessToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### `POST /api/auth/refresh`
```bash
curl -X POST http://localhost:8000/api/auth/refresh -b "refreshToken=<COOKIE_VALUE>"
```
```json
// 200 OK
{
  "success": true,
  "data": { "accessToken": "eyJhbGciOiJIUzI1NiIs..." }
}
```

#### `GET /api/auth/me`
```bash
curl http://localhost:8000/api/auth/me -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": {
    "_id": "674f1c2e9a1b2c3d4e5f6789",
    "name": "Priya Verma",
    "email": "priya@example.com",
    "businessName": "Zen Hair & Beauty",
    "businessType": "Salon",
    "businessDescription": "Zen Hair & Beauty offers tailored hair and wellness services..."
  }
}
```

#### `PATCH /api/auth/me`
```bash
curl -X PATCH http://localhost:8000/api/auth/me \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "phone": "+91 9876543210", "timezone": "Asia/Kolkata" }'
```
```json
// 200 OK
{
  "success": true,
  "data": {
    "_id": "674f1c2e9a1b2c3d4e5f6789",
    "name": "Priya Verma",
    "email": "priya@example.com",
    "businessName": "Zen Hair & Beauty",
    "businessType": "Salon",
    "phone": "+91 9876543210",
    "timezone": "Asia/Kolkata"
  }
}
```

---

### Slots & Holidays (`/api/slots`)

#### `POST /api/slots`
```bash
curl -X POST http://localhost:8000/api/slots \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "dayOfWeek": "Monday",
    "startTime": "09:00",
    "endTime": "18:00",
    "durationMinutes": 30,
    "isActive": true
  }'
```
```json
// 201 Created (or 200 OK when updating existing day)
{
  "success": true,
  "data": {
    "_id": "674f1c4a9a1b2c3d4e5f6790",
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "dayOfWeek": "Monday",
    "startTime": "09:00",
    "endTime": "18:00",
    "durationMinutes": 30,
    "isActive": true
  }
}
```

#### `GET /api/slots`
```bash
curl http://localhost:8000/api/slots -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": [
    {
      "_id": "674f1c4a9a1b2c3d4e5f6790",
      "ownerId": "674f1c2e9a1b2c3d4e5f6789",
      "dayOfWeek": "Monday",
      "startTime": "09:00",
      "endTime": "18:00",
      "durationMinutes": 30,
      "isActive": true
    }
  ]
}
```

#### `POST /api/slots/holidays`
```bash
curl -X POST http://localhost:8000/api/slots/holidays \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "date": "2026-12-25", "reason": "Christmas Holiday" }'
```
```json
// 201 Created
{
  "success": true,
  "data": {
    "_id": "674f1d009a1b2c3d4e5f6799",
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "date": "2026-12-25T00:00:00.000Z",
    "reason": "Christmas Holiday"
  }
}
```

#### `GET /api/slots/holidays`
```bash
curl http://localhost:8000/api/slots/holidays -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": [
    {
      "_id": "674f1d009a1b2c3d4e5f6799",
      "ownerId": "674f1c2e9a1b2c3d4e5f6789",
      "date": "2026-12-25T00:00:00.000Z",
      "reason": "Christmas Holiday"
    }
  ]
}
```

#### `DELETE /api/slots/holidays/:id`
```bash
curl -X DELETE http://localhost:8000/api/slots/holidays/674f1d009a1b2c3d4e5f6799 \
  -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK (404 Not Found if ID does not exist)
{
  "success": true,
  "data": {
    "_id": "674f1d009a1b2c3d4e5f6799",
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "date": "2026-12-25T00:00:00.000Z",
    "reason": "Christmas Holiday"
  }
}
```

---

### Owner Bookings (`/api/bookings`)

#### `GET /api/bookings`
```bash
curl "http://localhost:8000/api/bookings?status=confirmed&page=1&limit=20" \
  -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": [
    {
      "_id": "6750a9b19a1b2c3d4e5f6801",
      "ownerId": "674f1c2e9a1b2c3d4e5f6789",
      "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
      "customerName": "Aarav Sharma",
      "customerEmail": "aarav@example.com",
      "bookingDate": "2026-12-15T00:00:00.000Z",
      "startTime": "10:00",
      "endTime": "10:30",
      "status": "confirmed",
      "reminderSent": false
    }
  ]
}
```

#### `POST /api/bookings`
```bash
curl -X POST http://localhost:8000/api/bookings \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "11:00",
    "endTime": "11:30",
    "customerName": "Riya Patel",
    "customerPhone": "+91 9811122233"
  }'
```
```json
// 201 Created (409 Conflict if slot already booked)
{
  "success": true,
  "data": {
    "_id": "6750aa129a1b2c3d4e5f6802",
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
    "customerName": "Riya Patel",
    "customerPhone": "+91 9811122233",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "11:00",
    "endTime": "11:30",
    "status": "confirmed",
    "reminderSent": false
  }
}
```

#### `PUT /api/bookings/:id`
```bash
curl -X PUT http://localhost:8000/api/bookings/6750aa129a1b2c3d4e5f6802 \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "bookingDate": "2026-12-16T00:00:00.000Z",
    "startTime": "14:00",
    "endTime": "14:30"
  }'
```
```json
// 200 OK (409 Conflict if target slot is taken)
{
  "success": true,
  "data": {
    "_id": "6750aa129a1b2c3d4e5f6802",
    "bookingDate": "2026-12-16T00:00:00.000Z",
    "startTime": "14:00",
    "endTime": "14:30",
    "status": "confirmed"
  }
}
```

#### `DELETE /api/bookings/:id`
```bash
curl -X DELETE http://localhost:8000/api/bookings/6750aa129a1b2c3d4e5f6802 \
  -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": {
    "_id": "6750aa129a1b2c3d4e5f6802",
    "status": "cancelled"
  }
}
```

---

### Public Customer Booking (`/api/public`)

#### `GET /api/public/:ownerId`
```bash
curl http://localhost:8000/api/public/674f1c2e9a1b2c3d4e5f6789
```
```json
// 200 OK (404 Not Found if business does not exist)
{
  "success": true,
  "data": {
    "owner": {
      "_id": "674f1c2e9a1b2c3d4e5f6789",
      "businessName": "Zen Hair & Beauty",
      "businessType": "Salon"
    },
    "slots": [
      {
        "date": "2026-12-15T00:00:00.000Z",
        "startTime": "09:00",
        "endTime": "09:30",
        "slotConfigId": "674f1c4a9a1b2c3d4e5f6790"
      }
    ]
  }
}
```

#### `POST /api/public/book`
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
// 201 Created
{
  "success": true,
  "data": {
    "_id": "6750a9b19a1b2c3d4e5f6801",
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
    "customerName": "Aarav Sharma",
    "customerEmail": "aarav@example.com",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "10:00",
    "endTime": "10:30",
    "status": "confirmed",
    "reminderSent": false,
    "reminderMessage": "Your appointment at Zen Hair & Beauty on Dec 15 at 10:00 AM is confirmed. We look forward to seeing you!",
    "businessName": "Zen Hair & Beauty"
  }
}
```

---

### AI Endpoints (`/api/ai`)

#### `POST /api/ai/public/:ownerId/chat`
```bash
curl -X POST http://localhost:8000/api/ai/public/674f1c2e9a1b2c3d4e5f6789/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Book me at 10:00 on 2026-12-15. My name is Aarav Sharma, email aarav@example.com",
    "conversationHistory": []
  }'
```
```json
// 200 OK (includes bookingCreated when Groq calls book_appointment)
{
  "success": true,
  "data": {
    "reply": "Your appointment is confirmed! ...",
    "role": "customer",
    "bookingCreated": {
      "bookingId": "6750a9b19a1b2c3d4e5f6801",
      "customerName": "Aarav Sharma",
      "businessName": "Zen Hair & Beauty",
      "bookingDate": "2026-12-15T00:00:00.000Z",
      "startTime": "10:00",
      "endTime": "10:30"
    }
  }
}
```

#### `POST /api/ai/chat`
```bash
curl -X POST http://localhost:8000/api/ai/chat \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "message": "Write a short holiday closure announcement", "conversationHistory": [] }'
```
```json
// 200 OK
{
  "success": true,
  "data": {
    "reply": "We will be closed on Dec 25 for the holiday and look forward to welcoming you back on Dec 26!",
    "role": "owner"
  }
}
```

#### `GET /api/ai/insights`
```bash
curl http://localhost:8000/api/ai/insights -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": "- Saturdays are your busiest day...\n- Peak bookings occur between 10:00 and 13:00..."
}
```

#### `POST /api/ai/reminder/:bookingId`
```bash
curl -X POST http://localhost:8000/api/ai/reminder/6750a9b19a1b2c3d4e5f6801 \
  -H "Authorization: Bearer <TOKEN>"
```
```json
// 200 OK
{
  "success": true,
  "data": "Hi Aarav Sharma, your appointment at Zen Hair & Beauty is coming up on Dec 15 at 10:00."
}
```

---

### Error Responses (Validation & Conflicts)

#### Bad Input / Validation Error (`422 Unprocessable Entity`)
When required fields are missing or invalid (e.g., empty `customerName` or malformed `customerEmail`), `express-validator` in `backend/middleware/validate.js` rejects the request:

```bash
curl -X POST http://localhost:8000/api/public/book \
  -H "Content-Type: application/json" \
  -d '{
    "ownerId": "674f1c2e9a1b2c3d4e5f6789",
    "slotConfigId": "674f1c4a9a1b2c3d4e5f6790",
    "bookingDate": "2026-12-15T00:00:00.000Z",
    "startTime": "10:00",
    "endTime": "10:30",
    "customerName": "",
    "customerEmail": "not-an-email"
  }'
```
```json
{
  "success": false,
  "message": "Validation failed",
  "data": [
    {
      "type": "field",
      "value": "",
      "msg": "Invalid value",
      "path": "customerName",
      "location": "body"
    },
    {
      "type": "field",
      "value": "not-an-email",
      "msg": "Enter a valid email",
      "path": "customerEmail",
      "location": "body"
    }
  ]
}
```

#### Duplicate Slot Conflict (`409 Conflict`)
If a customer tries to book a slot that is already taken for that business, `backend/services/bookingService.js` returns:

```json
{
  "success": false,
  "message": "Slot already booked"
}
```

---

## ⚙️ How to Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) `18+` and `npm`
- A [MongoDB](https://www.mongodb.com/) connection URI (Atlas or local)

### 1. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env`:
```env
PORT=8000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/zenbooking
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_refresh_secret_key
GROQ_API_KEY=your_groq_api_key
FRONTEND_URLS=http://localhost:5173,https://v-booking-nine.vercel.app
NOTIFY_TEST_MODE=1
EMAIL_RETRY_ATTEMPTS=3
```

> **Startup Notes:**
> - `GROQ_API_KEY` must be non-empty on boot because `backend/ai/groqClient.js` initializes the Groq SDK when imported (a placeholder like `GROQ_API_KEY=dummy` works if only testing non-AI routes).
> - Keep `NOTIFY_TEST_MODE=1` when running locally without SMTP credentials so booking endpoints succeed without email errors.

Start the backend server (`http://localhost:8000`):
```bash
npm run dev
```

### 2. Frontend Setup (Optional)
```bash
cd frontend
npm install
cp .env.example .env
# Set VITE_API_URL=http://localhost:8000/api in frontend/.env
npm run dev
```

---

## 🧪 Testing, Scripts & What Is Missing

### Available Backend Script
```bash
cd backend
node scripts/smokeNotifyTest.js   # Notification smoke test (runs with NOTIFY_TEST_MODE=1)
```

### What Is Missing / Known Issues
- **No Automated Unit/Integration Test Suite:** `backend/package.json` does not currently include a Jest, Vitest, or Supertest `npm test` suite for HTTP route assertions.
- **Outdated Integration Script:** `backend/scripts/integrationTest.js` is out of date — it imports `parseChatMessage` from `../ai/chatbot.js`, which was refactored to `generateChatReply`.
- **Environment Variable Naming Note:** `backend/.env.example` lists `CLIENT_URL`, whereas `backend/server.js` reads `FRONTEND_URLS` (comma-separated) for CORS configuration. Use `FRONTEND_URLS` in `backend/.env`.
- **Unused Legacy Files:** `backend/middlewares/` contains two empty (`0 B`) legacy files (`auth.js`, `validate.js`); the active middleware lives in `backend/middleware/`.

---

## 👤 Author

**Santosh Kumar Sah**
- GitHub: [@SureshSirf](https://github.com/SureshSirf)
- LinkedIn: [@santosh-kumar-sah-45a9b6328](https://www.linkedin.com/in/santosh-kumar-sah-45a9b6328/)
