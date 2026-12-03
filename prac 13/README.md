# 🚆 RailMatrix — Train Ticket Booking System

A full-stack train ticket booking simulation built from scratch as a learning project. Inspired by IRCTC, RailMatrix lets users search trains, book tickets, manage bookings, and receive email confirmations — all backed by a custom MySQL database.

---

## 📸 Tech Stack

| Layer | Technology |
|---|---|
| Desktop GUI | Java Swing |
| Web Frontend | HTML, CSS, Vanilla JS |
| REST API | Node.js + Express |
| Database | MySQL (hosted on Railway.app) |
| Auth | JWT + SHA-256 password hashing |
| Email | Nodemailer + Jakarta Mail (SMTP/Gmail) |

---

## ✨ Features

- 🔍 **Train Search** — Search trains between 106+ stations with autocomplete
- 🎫 **Ticket Booking** — Book up to 6 passengers per trip, instant PNR generation
- ❌ **Cancellation + Refund** — Pro-rated refund based on days before journey (90% / 50% / 25% / 0%)
- 📧 **Email Notifications** — Booking confirmation and cancellation emails with HTML templates
- 🔒 **Auth** — Email verification on registration, JWT sessions, SHA-256 hashed passwords
- 🛡️ **Admin Portal** — Manage trains, stations, users, and view all bookings
- 📱 **Dual Interface** — Java Swing desktop app + responsive web frontend

---

## 🗂️ Project Structure

```
railmatrix/
├── src/com/smartrail/          # Java desktop app
│   ├── gui/                    # Swing UI screens
│   ├── dao/                    # Database access objects
│   ├── model/                  # POJOs (User, Booking, Train, etc.)
│   ├── service/                # Dijkstra shortest path, graph builder
│   ├── util/                   # DBConnection, EmailService
│   └── database/               # SQL schema + seed data
│
├── railmatrix-api/             # Node.js REST API
│   ├── routes/                 # auth.js, trains.js, bookings.js, admin.js
│   ├── middleware/             # JWT auth middleware
│   ├── utils/                  # fare.js
│   ├── db.js                   # MySQL connection pool
│   └── server.js               # Express entry point
│
└── railmatrix-web/             # Static web frontend
    ├── css/style.css           # Global design system
    ├── js/api.js               # API client + UI helpers
    └── *.html                  # Pages (index, results, dashboard, pnr, admin)
```

---

## 🗄️ Database Schema

Key tables: `users`, `admins`, `stations`, `trains`, `train_classes`, `routes`, `train_schedule`, `bookings`, `passengers`

- Trains have multi-stop routes with departure/arrival times per segment
- Seat availability tracked per train per journey date via `train_schedule`
- Bookings use transactions to prevent double-booking

---

## 🚀 Getting Started

### Prerequisites
- Java 17+, Maven or IntelliJ IDEA
- Node.js 18+
- MySQL 8+ (or a Railway.app cloud DB)

### 1. Database Setup
```sql
-- Run in order:
src/com/smartrail/database/schema.sql
src/com/smartrail/database/stations.sql
src/com/smartrail/database/trains.sql
src/com/smartrail/database/routes.sql
src/com/smartrail/database/train_schedule.sql
```

### 2. Node.js API
```bash
cd railmatrix-api
npm install

# Create .env file:
# DB_HOST=your_host
# DB_PORT=3306
# DB_USER=root
# DB_PASS=your_password
# DB_NAME=railway
# JWT_SECRET=your_secret
# EMAIL_FROM=your@gmail.com
# EMAIL_PASS=your_app_password
# EMAIL_FROM_NAME=RailMatrix Bookings
# API_BASE_URL=http://localhost:3000
# FRONTEND_URL=http://localhost:5500

npm run dev        # or: node server.js
```

### 3. Web Frontend
Open `railmatrix-web/index.html` in a browser (or use Live Server in VS Code).

### 4. Java Desktop App
Open the project in IntelliJ IDEA and run `WelcomeScreen.java`.  
Update `DBConnection.java` with your DB credentials before running.

---

## 🔑 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register + send verification email |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/verify-email?token=` | Email verification |
| GET | `/api/stations/suggest?q=` | Station autocomplete |
| GET | `/api/trains/search?from=&to=&date=` | Search trains |
| POST | `/api/bookings/create` | Book tickets |
| GET | `/api/bookings/user/:userId` | User's booking history |
| POST | `/api/bookings/cancel` | Cancel + calculate refund |
| GET | `/api/bookings/pnr/:pnr` | PNR status lookup |
| POST | `/api/admin/login` | Admin login |
| GET | `/api/admin/stats` | Dashboard stats |

---

## 💡 What I Learned

- Designing a relational database schema for a real-world problem
- Building a REST API with Express and securing it with JWT
- Java Swing for desktop GUI development
- Sending transactional emails via SMTP (Jakarta Mail + Nodemailer)
- Dijkstra's algorithm for shortest train route finding
- Handling DB transactions for seat booking consistency

---

## ⚠️ Note

This is a **learning project** — not production-ready. Credentials in source files should be moved to environment variables before any deployment.

---

## 📄 License

MIT — feel free to use this as a reference for your own projects.