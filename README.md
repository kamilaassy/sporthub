# Sport Center Hub — Court Booking System

A PHP + MySQL web application for managing sports court reservations, supporting customer self-booking and admin management.

---

## Lailatul Kamila As s - 31124006

---

## 🏟 Features

| Feature | Description |
|---------|-------------|
| **Court Management** | CRUD for courts (Padel, Badminton, Tennis) with pricing |
| **Online Booking** | Step-by-step booking flow: date → time → duration → court |
| **Real-time Availability** | AJAX-powered slot check — no double bookings |
| **Anti Double Booking** | Server-side + client-side conflict validation |
| **Customer Accounts** | Register, login, view and cancel own bookings |
| **Booking Confirmation** | Booking reference number shown after checkout |
| **Payment Tracking** | Admin marks payment as received at the venue (cashier) |
| **Daily Schedule Grid** | Hour-by-court grid, admin can add/cancel from here |
| **Admin Dashboard** | Stats: courts, today's bookings, confirmed revenue (paid only) |
| **1 Court Per Booking** | Each reservation is for exactly one court |

---

## 🛠 Tech Stack
- **Backend**: PHP 8.x (PDO, prepared statements)
- **Database**: MySQL / MariaDB
- **Frontend**: HTML5, CSS3 (custom), Vanilla JS (Fetch API)
- **Font**: Barlow Condensed + DM Sans (Google Fonts)

---

## ⚙️ Installation

### 1. Import Database
```sql
-- In phpMyAdmin or MySQL CLI:
SOURCE database.sql;
```

### 2. Configure Connection
Edit `config/database.php`:
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'sport_center_hub');
define('DB_USER', 'root');      // adjust
define('DB_PASS', '');          // adjust
```

### 3. Run the Server
**Option A — XAMPP / WAMP / Laragon:**
- Place the folder inside `htdocs/`
- Visit: `http://localhost/sport-center-hub-blue/`

**Option B — PHP Built-in Server:**
```bash
cd sport-center-hub-blue
php -S localhost:8080
# Visit: http://localhost:8080
```

---

## 🔑 Demo Accounts
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@sporthub.com | password |
| Customer | john@example.com | password |
| Customer | sarah@example.com | password |

---

## 📁 File Structure
```
sport-center-hub-blue/
├── config/
│   └── database.php              # PDO connection
├── includes/
│   ├── auth.php                  # Auth helpers (login, roles, session)
│   ├── header.php                # Global navbar + HTML head
│   └── footer.php                # Footer + app.js
├── assets/
│   ├── style.css                 # Global stylesheet
│   ├── book.css                  # Booking & confirmation styles
│   ├── app.js                    # Admin form: availability check, end-time calc
│   └── book.js                   # Customer booking flow (date→time→duration→court)
├── api/
│   └── check_availability.php    # AJAX endpoint: returns {available, conflict}
├── index.php                     # Admin dashboard (stats + today's bookings)
├── schedule.php                  # Admin daily schedule grid
├── reservations.php              # Admin CRUD + payment confirmation
├── courts.php                    # Admin court management
├── book.php                      # Customer: choose date/time/duration/court
├── cart.php                      # Customer: checkout form
├── confirmation.php              # Customer: booking confirmed + payment status
├── my_bookings.php               # Customer: view & cancel own bookings
├── login.php                     # Login page
├── register.php                  # Registration page
├── logout.php                    # Logout handler
├── database.sql                  # Schema + seed data
└── README.md
```

---

## 👤 User Roles

### Customer
- Register / Login
- Browse courts and available slots
- Book 1 court per transaction (per-hour slots)
- View booking confirmation with reference number
- Show booking code at cashier to pay
- View and cancel upcoming bookings in My Bookings

### Admin / Cashier
- View daily schedule grid
- Add / edit / cancel reservations
- **Confirm payment** (mark as Paid) from reservations list or schedule view
- Manage courts (add, edit, deactivate, delete)
- Dashboard shows revenue from paid bookings only

---

## 🔒 Security
- **PDO Prepared Statements** — prevents SQL Injection
- **`htmlspecialchars()`** — prevents XSS on all output
- **Double booking check** server-side on every POST
- **Session role checks** on every page (`requireAdmin`, `requireLogin`)
- Past time slots blocked for new bookings (client + server)
# sporthub
