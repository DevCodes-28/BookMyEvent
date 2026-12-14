# BookMyEvent

BookMyEvent is a full-stack MERN application for browsing and booking events with a built-in, third-party-free checkout flow. It includes an admin dashboard to create and manage free or paid events and manually verify bookings and direct payments.

## Features

* **Event Discovery:** Browse events, filter by category, search by title, and view event details including seat availability and ticket pricing.

* **Authentication & OTP Verification:** Register with email OTP verification (`POST /api/auth/register`, `POST /api/auth/verify-otp`) and sign in with JWT-based authentication (`POST /api/auth/login`).

* **Event Booking Flow:** Book free or paid events with booking OTP verification, view booking history on the User Dashboard (`/dashboard`), and cancel bookings.

* **Email Notifications:** Sends OTP verification codes and booking confirmation emails via Gmail using Nodemailer.

* **Admin Dashboard:** Create, update, and delete events, and confirm bookings from `/admin` (requires an `admin` role account).

* **Postman Collection:** Ready-to-import API collection included at [`BookMyEvent_Postman_Collection.json`](./BookMyEvent_Postman_Collection.json).

## Tech Stack

* **Frontend (`client`):** React 19, Vite 8, React Router 7, Axios, Tailwind CSS 4, React Icons

* **Backend (`server`):** Node.js, Express 5, Mongoose 9 (MongoDB), JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `nodemailer`, `dotenv`, `cors`

* **Root Tooling:** `concurrently` for running the server and client together

## Project Structure

```text
BookMyEvent/
├── client/                         # React + Vite frontend
│   ├── src/
│   │   ├── components/             # Shared UI components (Navbar)
│   │   ├── context/                # AuthContext
│   │   ├── pages/                  # Home, EventDetail, Login, Register, UserDashboard, AdminDashboard, Payment pages
│   │   └── utils/axios.js          # Axios instance (baseURL: http://localhost:5000/api)
│   └── package.json
├── server/                         # Express + Mongoose backend
│   ├── controllers/                # Auth, booking, and event controllers
│   ├── middleware/                 # JWT protect & admin middleware
│   ├── models/                     # User, Event, Bookings, OTP schemas
│   ├── routes/                     # /api/auth, /api/events, /api/bookings
│   ├── utils/email.js              # Nodemailer Gmail transporter & templates
│   ├── .env.example                # Sample environment config
│   ├── index.js                    # Express app entry point
│   ├── seed.js                     # Database seed script
│   └── package.json
├── BookMyEvent_Postman_Collection.json
└── package.json                    # Root monorepo-style scripts
```

## Setup Guidelines

### 1. Install Dependencies

From the project root (`BookMyEvent/`), install dependencies for the root, `server`, and `client`:

```bash
npm install
npm run setup
```

### 2. Configure Environment Variables

Create `server/.env` (using `server/.env.example` as a reference):

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-host>/BookmyeventDEV?appName=Cluster0
JWT_SECRET=your_super_secret_jwt_key
EMAIL_USER=your_gmail_address@gmail.com
EMAIL_PASS=your_16_char_gmail_app_password
```

### 3. Seed Sample Data (Optional)

```bash
npm run seed --prefix server
```

### 4. Run the Application

Run both the backend (`http://localhost:5000`) and frontend (`http://localhost:5173/`) concurrently:

```bash
npm run dev
```