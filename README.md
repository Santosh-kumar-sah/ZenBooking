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
- [Overview](#-overview)
- [✨ Key Features](#-key-features)
- [📋 How It Works](#-how-it-works)
- [🏗️ System Architecture](#️-system-architecture)
- [📸 Application Showcase](#-application-showcase)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🔌 API Reference](#-api-reference)
- [📬 Example Requests & Responses](#-example-requests--responses)
- [⚙️ Getting Started & Installation](#️-getting-started--installation)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [🧪 Testing, Scripts & What Is Missing](#-testing-scripts--what-is-missing)
- [🚀 Deployment Guide](#-deployment-guide)
- [🔐 Security & Privacy](#-security--privacy)
- [🗺️ Product Roadmap](#️-product-roadmap)
- [🤝 Contributing](#-contributing)
- [👤 Author & Connect](#-author--connect)

---

## 🌟 Overview

**ZenBooking** is a simple, smart appointment booking platform designed for salons, barbers, spas, and service businesses. It allows customers to book appointments online in seconds through a clean booking page or an AI chat assistant—**with no customer account or sign-up needed**.

Business owners get full control of their working hours, holidays, and schedule from an intuitive dashboard with real-time updates and automated email notifications.

---

## ✨ Key Features

### 🤖 Friendly AI Booking Assistant
- **Everyday Language**: Customers can simply type natural messages like *"Can I book a haircut this Friday at 3 PM?"* and the AI will understand the service, date, and time.
- **Live Availability Checks**: Instantly checks open time slots to prevent scheduling conflicts.
- **Direct Confirmation**: Confirms appointments directly inside the chat window.

### 📅 Smart Schedule Management
- **Custom Working Hours**: Set regular weekly working hours and choose slot lengths (such as 15, 30, 45, or 60 minutes).
- **Holidays & Days Off**: Add planned vacations or days off to prevent bookings during closed hours.
- **No Double-Bookings**: Automatically locks slots to protect against overlapping appointments.

### 📊 Owner Dashboard & Insights
- **Appointment Overview**: View, filter, reschedule, or cancel bookings in one place.
- **Helpful Charts**: See peak hours, popular booking days, and weekly trends at a glance.
- **Smart Insights**: Receive helpful suggestions on busy hours to help plan staff and resources.

### ⚡ Easy Customer Experience
- **Zero Registration Required**: Clients choose an available time, enter their name and contact info (phone/email), and confirm.
- **Shareable Booking Link**: A clean link (`/:ownerId`) that can be shared in Instagram bios, WhatsApp messages, or Google profiles.
- **Automated Confirmations**: Instant email confirmations and automatic reminders help reduce missed appointments.

### 🎨 Clean, Mobile-Friendly Design
- **Light & Dark Theme**: Toggle comfortably between light and dark modes with a single click.
- **Mobile Friendly**: Designed to work smoothly on mobile phones, tablets, and desktop computers.

---

## 📋 How It Works

### For Business Owners:
1. Register and sign in to your dashboard.
2. Set your weekly working hours, slot durations, and holidays.
3. Copy your unique public booking link and share it with your clients.
4. Manage appointments and view booking insights in real time.

### For Customers:
1. Open the shared booking link (`/:ownerId`).
2. Pick an open date and time slot, or message the AI assistant.
3. Enter name, phone number, or email.
4. Receive an immediate email confirmation with appointment details.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Users["Users"]
        Customer["Customer<br/>(No sign-up required)"]
        Owner["Salon Owner<br/>(Signs in to dashboard)"]
    end

    subgraph Frontend["Frontend (React + Vite + Tailwind)"]
        Landing["Landing Page"]
        OwnerDash["Owner Dashboard & Settings"]
        PublicBook["Customer Booking Page (/:ownerId)"]
        AIChat["AI Chat Booking Assistant"]
    end

    subgraph Backend["Backend (Express.js & Node.js)"]
        BookingEngine["Booking & Schedule Manager"]
        AIEngine["AI Assistant Service"]
        ReminderJob["Automated Reminder Service"]
    end

    subgraph Services["Database & Notifications"]
        Database[("Secure Database<br/>MongoDB")]
        AIModel["AI Language Model (Groq)"]
        EmailService["Email Notifications (Nodemailer)"]
    end

    Customer --> PublicBook
    Customer --> AIChat
    Owner --> Landing
    Owner --> OwnerDash

    PublicBook --> BookingEngine
    AIChat --> AIEngine
    OwnerDash --> BookingEngine
    OwnerDash --> AIEngine

    AIEngine --> AIModel
    BookingEngine --> Database
    AIEngine --> Database
    ReminderJob --> Database
    ReminderJob --> EmailService
    BookingEngine --> EmailService
```

---

## 📸 Application Showcase

### 🏠 Landing Page
A welcoming landing page presenting services, live features, and quick theme toggle.

<p align="center">
  <img src="https://github.com/user-attachments/assets/12b2d408-bb1f-42cb-b9da-8688c2714b73" alt="ZenBooking Landing Page" width="95%" />
</p>

---

### 📊 Owner Dashboard & Business Analytics
Shows appointment totals, upcoming schedules, peak hours, and AI-generated business insights.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5f06be36-22b7-4b41-a65e-9148d455c48a" alt="ZenBooking Analytics & Insights" width="95%" />
</p>

---

### 📋 Booking Management
Review client reservations, update statuses, reschedule appointments, or cancel when needed.

<p align="center">
  <img src="https://github.com/user-attachments/assets/aa938538-7532-40e5-9be7-54493058915a" alt="Bookings Management" width="95%" />
</p>

---

### 📅 Public Customer Booking Flow
A clean step-by-step screen where customers select a date, choose an open slot, and confirm.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bdb02efa-e3dc-4c90-a2ae-cb377b262d78" alt="Public Booking Page" width="95%" />
</p>

---

### 💬 AI Booking Assistant (Desktop & Mobile)
An interactive AI assistant that answers questions, finds open slots, and books appointments.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d1c1da92-ccb3-4e56-b04a-5892f8810968" alt="Desktop AI Chat Widget" width="45%" />
  &nbsp; &nbsp; &nbsp;
  <img src="https://github.com/user-attachments/assets/366d038e-951a-4322-a472-bb8c4b156537" alt="Mobile Booking & AI View" width="45%" />
</p>

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 18](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Routing**: [React Router v6](https://reactrouter.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand)
- **API Client**: [Axios](https://axios-http.com/)
- **Icons & Animations**: [Lucide React](https://lucide.dev/), [Framer Motion](https://www.framer.com/motion/)
- **Hosting**: [Vercel](https://vercel.com/)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/) & [Express.js](https://expressjs.com/)
- **Database**: [MongoDB](https://www.mongodb.com/) (Mongoose)
- **Authentication**: JWT & secure password hashing (bcryptjs)
- **AI Engine**: [Groq Cloud](https://groq.com/)
- **Email Service**: [Nodemailer](https://nodemailer.com/)
- **Scheduled Tasks**: [node-cron](https://github.com/node-cron/node-cron)
- **Validation**: [express-validator](https://express-validator.github.io/)
- **Hosting**: [Render](https://render.com/)

---

## 📁 Project Structure

```text
SalonBook/
├── backend/
│   ├── ai/                      # AI assistant logic & prompts
│   ├── config/                  # Database connection setup
│   ├── controllers/             # Request handlers (auth, slots, bookings, AI)
│   ├── jobs/                    # Automated reminder tasks
│   ├── middleware/              # Auth & validation checks
│   ├── models/                  # Database schemas (User, SlotConfig, Booking)
│   ├── routes/                  # Express API routes
│   ├── scripts/                 # Verification scripts
│   ├── services/                # Notification & booking services
│   ├── server.js                # Server entry point
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/                 # API connection modules
│   │   ├── components/          # Reusable UI components
│   │   │   ├── booking/         # Calendar, slot pickers, cards
│   │   │   ├── charts/          # Booking charts & trends
│   │   │   ├── chat/            # AI chat assistant widget
│   │   │   ├── layout/          # Dashboard & public layouts
│   │   │   └── ui/              # Buttons, inputs, modals, badges
│   │   ├── hooks/               # Custom React hooks
│   │   ├── pages/               # Pages (Landing, Dashboard, Public Booking)
│   │   ├── store/               # Zustand app state
│   │   ├── App.jsx              # Main routes
│   │   └── main.jsx             # React entry point
│   ├── tailwind.config.js       # Tailwind configuration
│   ├── vite.config.js           # Vite build settings
│   └── package.json
│
└── README.md                    # Project documentation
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

## ⚙️ Getting Started & Installation

### Prerequisites
- [Node.js](https://nodejs.org/) (`18.x` or higher)
- [npm](https://www.npmjs.com/)
- A free [MongoDB](https://www.mongodb.com/) database (Atlas or local)
- A [Groq API Key](https://console.groq.com/) for the AI assistant
- An email account (such as Gmail with an App Password) for notifications

---

### Backend Setup

1. **Go to the backend folder**:
   ```bash
   cd backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment variables**:
   Create a `.env` file in `backend/`:
   ```bash
   cp .env.example .env
   ```

   Add your details:
   ```env
   PORT=8000
   MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/zenbooking
   JWT_SECRET=your_jwt_secret_key
   JWT_REFRESH_SECRET=your_refresh_secret_key

   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_app_password

   GROQ_API_KEY=your_groq_api_key
   FRONTEND_URLS=http://localhost:5173,https://v-booking-nine.vercel.app

   # Set to 1 locally to skip real SMTP email sends during testing
   NOTIFY_TEST_MODE=1
   EMAIL_RETRY_ATTEMPTS=3
   ```

   > **Important Startup Notes:**
   > - `GROQ_API_KEY` must be non-empty on boot because `backend/ai/groqClient.js` initializes the Groq SDK when imported (you can set a placeholder like `GROQ_API_KEY=dummy` if only testing non-AI routes).
   > - Keep `NOTIFY_TEST_MODE=1` when running locally without SMTP credentials so booking endpoints succeed without email errors.

4. **Start the backend server**:
   ```bash
   npm run dev
   ```
   The backend API will run at `http://localhost:8000`.

---

### Frontend Setup

1. **Go to the frontend folder**:
   ```bash
   cd ../frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment variables**:
   Create a `.env` file in `frontend/`:
   ```bash
   cp .env.example .env
   ```

   Set the local backend API URL:
   ```env
   VITE_API_URL=http://localhost:8000/api
   ```

4. **Start the frontend app**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

## 🧪 Testing, Scripts & What Is Missing

### Backend Scripts
```bash
cd backend

# Smoke test for email/SMS notification service (runs in safe NOTIFY_TEST_MODE=1)
node scripts/smokeNotifyTest.js
```

### Honest Status: What Is Missing / Known Issues
- **No Automated Unit/Integration Test Suite:** `backend/package.json` does not currently include a Jest, Vitest, or Supertest `npm test` suite for HTTP route assertions.
- **Outdated Integration Script:** `backend/scripts/integrationTest.js` is currently out of date — it imports `parseChatMessage` from `../ai/chatbot.js`, which was refactored to `generateChatReply`.
- **Environment Variable Naming Note:** `backend/.env.example` lists `CLIENT_URL`, whereas `backend/server.js` reads `FRONTEND_URLS` (comma-separated) for CORS configuration. Use `FRONTEND_URLS` in `backend/.env`.
- **Unused Legacy Files:** `backend/middlewares/` contains two empty (`0 B`) legacy files (`auth.js`, `validate.js`); the active middleware lives in `backend/middleware/`.

### Frontend Scripts
```bash
cd frontend

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 🚀 Deployment Guide

### Deploy Backend to Render
1. Push your code to GitHub.
2. Create a new **Web Service** on [Render](https://render.com/).
3. Connect your repository.
4. Set Build Command: `cd backend && npm install`
5. Set Start Command: `cd backend && npm start`
6. Add the environment variables from your backend `.env` file.

### Deploy Frontend to Vercel
1. Import your GitHub repository into [Vercel](https://vercel.com/).
2. Set Root Directory to `frontend`.
3. Set Framework Preset to **Vite**.
4. Add environment variable:
   - `VITE_API_URL`: Your deployed backend URL (e.g. `https://vbooking.onrender.com/api`)
5. Deploy.
6. Make sure `FRONTEND_URLS` in your Render backend settings includes your Vercel URL.

---

## 🔐 Security & Privacy

- **Protected Accounts**: Secure password hashing and encrypted sessions keep owner accounts safe.
- **Private Customer Information**: Customer names, phone numbers, and emails are kept strictly private and visible only to the business owner.
- **Reliable Email Delivery**: Automatic retries ensure booking confirmations and reminders reach clients reliably.
- **Accurate Form Validation**: Input checks prevent invalid booking dates, duplicate slots, or mistyped contact details.

---

## 🗺️ Product Roadmap

- [x] Easy online customer booking link (no customer sign-up needed)
- [x] Flexible weekly working hours and slot durations
- [x] AI chat assistant for booking through conversation
- [x] Automated email confirmations and reminders
- [x] Clean light and dark theme
- [ ] Online payments (credit cards, UPI, digital wallets)
- [ ] Multiple staff and service provider schedules
- [ ] Google Calendar and Apple Calendar sync
- [ ] WhatsApp notifications and reminders
- [ ] Multi-language support

---

## 🤝 Contributing

Contributions are welcome! Please feel free to open an issue or submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewFeature`)
3. Commit your Changes (`git commit -m 'feat: Add NewFeature'`)
4. Push to the Branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 👤 Author & Connect

**Santosh Kumar Sah**

- **LinkedIn**: [@santosh-kumar-sah-45a9b6328](https://www.linkedin.com/in/santosh-kumar-sah-45a9b6328/)
- **GitHub**: [@SureshSirf](https://github.com/SureshSirf)
- **Live Project**: [v-booking-nine.vercel.app](https://v-booking-nine.vercel.app/)

<div align="center">
  <sub>Built with ❤️ for modern businesses and effortless appointments.</sub>
</div>
