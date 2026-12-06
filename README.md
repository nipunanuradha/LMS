# 🎓 ICT Academy LMS — Full-Stack Learning Management System

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.2-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-18%20%2F%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5%20%2F%206-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.19-000000?style=for-the-badge&logo=express)
![MySQL / TiDB](https://img.shields.io/badge/MySQL_%2F_TiDB-Serverless-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-4.8-010101?style=for-the-badge&logo=socket.io)

**A modern, production-ready Learning Management System (LMS) built for ICT Academy.**  
Includes a high-converting Next.js public website, a monthly-access Student Learning Portal with custom video player & PayHere/Bank payments, a comprehensive Admin Management Console, and a Dockerized Node.js + Express + Socket.io backend.

[🌐 Public Website](https://www.ictacdemyanuradha.site) · [🧑‍🎓 Student Portal](https://student.ictacdemyanuradha.site) · [🛡️ Admin Console](https://admin.ictacdemyanuradha.site)

</div>

---

## 📋 Table of Contents

- [Live Portals](#-live-portals)
- [Architecture & Project Structure](#%EF%B8%8F-architecture--project-structure)
- [Key Features](#-key-features)
  - [Public Landing Website (`frontend/landing`)](#-1-public-landing-website-frontendlanding)
  - [Student Learning Portal (`frontend/student`)](#-2-student-learning-portal-frontendstudent)
  - [Admin Management Console (`frontend/admin`)](#-3-admin-management-console-frontendadmin)
  - [Backend API & Real-Time Engine (`backend`)](#-4-backend-api--real-time-engine-backend)
- [Database Schema Overview](#%EF%B8%8F-database-schema-overview)
- [API Endpoints Summary](#-api-endpoints-summary)
- [Technology Stack](#%EF%B8%8F-technology-stack)
- [Environment Configuration](#-environment-configuration)
- [Local Development Setup](#-local-development-setup)
- [Production Deployment](#-production-deployment)
- [Security & Compliance](#-security--compliance)
- [License](#-license)

---

## 🌐 Live Portals

| Portal | Description | Production Domain | Local Dev URL |
| :--- | :--- | :--- | :--- |
| **Landing Website** | Public academy showcase, class catalog, testimonials & inquiry form | `https://www.ictacdemyanuradha.site` | `http://localhost:3000` |
| **Student Portal** | Student login, enrolled classes, monthly access, video player & payments | `https://student.ictacdemyanuradha.site` | `http://localhost:5173` |
| **Admin Console** | Student/admin management, course months, content, revenue & live chat | `https://admin.ictacdemyanuradha.site` | `http://localhost:5174` |
| **Backend API** | Express REST API, PayHere gateway, SMTP/Resend mail & Socket.io server | Hugging Face Spaces / Docker | `http://localhost:5000` |

---

## 🏗️ Architecture & Project Structure

This repository is organized as a **monorepo** containing one backend API service and three independent frontend web applications:

```text
LMS/
├── backend/                          # Node.js + Express + Socket.io API Server
│   ├── uploads/                      # Uploaded course assets & thumbnails
│   ├── Dockerfile                    # Docker image config for Hugging Face Spaces (port 7860)
│   ├── vercel.json                   # Serverless deployment config
│   ├── package.json                  # Backend dependencies (express, mysql2, socket.io, etc.)
│   ├── seed_data.js                  # Initial database seeder (courses, users, sample metrics)
│   └── server.js                     # DB initialization, REST APIs, PayHere IPN & WebSockets
│
└── frontend/
    ├── landing/                      # Public Website — Next.js 16 (App Router) + Tailwind v4
    │   ├── src/app/
    │   │   ├── components/           # Hero, About, CourseGrid, Testimonials, LocationMap, ContactForm, LoginModal, Navbar, Footer
    │   │   ├── config.js             # Environment & cross-portal URL resolver
    │   │   ├── layout.js             # Metadata, Google Fonts (Inter, Outfit), JSON-LD & theme script
    │   │   └── page.js               # Main landing page
    │   └── vercel.json
    │
    ├── student/                      # Student Portal — React 18 + Vite 6 + Tailwind v4 + Radix UI
    │   ├── src/
    │   │   ├── main.tsx              # Canonical domain redirect & app entry point
    │   │   └── app/
    │   │       ├── pages/            # Login, Registration, Dashboard, CourseDetails, Legal pages
    │   │       ├── components/       # ChatWidget (Socket.io), ThemeToggle, Radix UI primitives
    │   │       ├── hooks/            # useAutoLogout (inactivity session guard)
    │   │       ├── context/          # ThemeContext (Light / Dark mode)
    │   │       └── config.ts         # API & cross-portal URL helpers
    │   └── vercel.json
    │
    └── admin/                        # Admin Console — React 18 + Vite 5
        ├── src/
        │   └── app/
        │       ├── pages/            # Dashboard, Students, Admins, Courses, Revenue, Inquiries, Messages, Settings
        │       ├── components/
        │       │   ├── modals/       # ModalManager (course editor, month access, content/recordings, password reset)
        │       │   ├── layout/       # Sidebar, Header, ThemeToggle
        │       │   ├── dashboard/    # KPICard analytics widgets
        │       │   └── AdminChatWidget.jsx
        │       └── config.js         # API & cross-portal URL helpers
        └── vercel.json
```

---

## 🚀 Key Features

### 🌟 1. Public Landing Website (`frontend/landing`)
* **Hero & Live Academy Metrics:** Displays live enrolled student counts, exam pass rates, and tutor statistics synced dynamically with the backend.
* **Dynamic Class Catalog (`CourseGrid`):** Automatically loads active courses with thumbnails, categories, pricing, offer prices, and discount badges.
* **Cross-Portal Authentication (`LoginModal`):** Students and Admins can log in directly from the landing page and are securely redirected with a JWT session token to the Student or Admin portal.
* **Testimonials, About & Location Map:** Dedicated sections highlighting student success stories, academy background, and physical location.
* **Contact & Inquiry Form:** Prospective students can submit inquiries directly into the Admin Support Desk.
* **Light / Dark Theme & SEO:** Includes Google Fonts (`Inter`, `Outfit`), structured JSON-LD schema markup, and legal compliance pages (`/terms-of-service`, `/privacy-policy`, `/refund-policy`).

### 🧑‍🎓 2. Student Learning Portal (`frontend/student`)
* **Student Dashboard:**
  * Displays all enrolled/active classes with thumbnails, countdown timers (`days remaining` / `Next Due / Window`), progress bars, and active month badges.
  * Profile password update and inactivity auto-logout protection (`useAutoLogout`).
  * **Official Bank & Payment Details Panel:** Shows all admin-configured bank accounts (Bank Name, Branch, Account Number, Account Holder Name) with **1-click Copy**, **Copy All Details**, step-by-step deposit instructions, and a direct **Send Slip via WhatsApp** button pre-filled with the student's details.
* **Academic Year Month-by-Month System (`CourseDetails`):**
  * Each class is structured across **12 academic months (January – December)** with clear status badges (`Paid`, `Pending Unlocking`, `Locked` with monthly fee).
  * Instant tab navigation per month across **Notices**, **Recordings**, **Notes / PDFs**, and **External Materials**.
* **Custom Interactive Video Player:**
  * Built-in YouTube video player wrapper with custom **Playback Speed controls** (`0.5x`, `1x`, `1.25x`, `1.5x`, `2x`), **Volume slider & mute**, **Video Quality selector** (`Auto`, `1080p`, `720p`, `480p`, `360p`, `240p`, `144p`), and **Fullscreen mode**.
* **Dual Payment Flows:**
  * **Online Card & Wallet Payments (PayHere):** Server-signed PayHere checkout supporting Visa, MasterCard, Frimi, Genie, and eZ Cash, with live payment status polling and instant month unlocking upon verification.
  * **Bank Transfer / Deposit Slip:** Multi-bank selector pills inside the payment modal allowing students to choose a preferred bank account, copy account details, and send their payment slip via WhatsApp with pre-filled course, month, and fee details.
* **Real-Time Admin Support Chat:** Floating **Socket.io** `ChatWidget` for instant 1-on-1 messaging with academy admins.

### 🛡️ 3. Admin Management Console (`frontend/admin`)
* **Overview Dashboard:** KPI cards and real-time activity notifications feed.
* **Student & Admin Management:**
  * Create, search, filter, and delete Student and Admin accounts (with district/province tracking).
  * Instant password resets and manual course enrollment management.
  * **Granular Month Access Control:** Grant or revoke individual month access or toggle all months for any student, plus record verified manual/bank payments.
* **Course & Academic Month Content Manager:**
  * Create and edit courses with regular price, offer price, discount badge, category, and thumbnail upload.
  * Configure pricing per academic month and publish **Video Recordings**, **Notes / PDFs**, **External Links**, and **Course Notices** scoped to specific months.
* **Revenue & Enrollment Analytics:** Live polling dashboard tracking monthly revenue (LKR), enrollment trends, and average revenue per student.
* **Inquiries & Email Reply Desk:** View contact form inquiries and reply directly via email (**Resend REST API** or **Nodemailer SMTP**) with formatted HTML templates.
* **Live Support Chat Center:** Dedicated `Messages` page and floating `AdminChatWidget` for real-time two-way conversations with students over Socket.io.
* **System & Multi-Bank Payment Settings:**
  * Toggle bank payment visibility on the student portal (`Active` / `Hidden`).
  * Add, edit, or remove **multiple bank accounts** dynamically with a **Live Student Portal Preview**.
  * Configure WhatsApp verification contact number, payment instructions, processing notes, general platform info, and notification toggles.

### ⚙️ 4. Backend API & Real-Time Engine (`backend`)
* **Auto-Initializing Database Layer:** Automatically creates all required MySQL/TiDB tables, applies safe schema migrations, and seeds default system settings on startup.
* **JWT Authentication & Role Protection:** Bcrypt password hashing (`bcryptjs`) and JWT verification protecting sensitive admin and payment endpoints.
* **PayHere Secure Integration:** Generates server-side MD5 signatures using merchant secrets, handles PayHere server-to-server notifications, and verifies transactions via the PayHere Retrieval API before unlocking month access.
* **Rate-Limited Status Polling:** Built-in rate limiting on payment status checks to prevent abuse.
* **Real-Time WebSockets:** Socket.io server powering live admin notifications and student–admin messaging.

---

## 🗄️ Database Schema Overview

On first startup, `backend/server.js` automatically initializes the following tables in MySQL / TiDB:

| Table | Purpose |
| :--- | :--- |
| `users` | Student and Admin accounts, hashed passwords, phone numbers, district & province |
| `courses` | Course catalog metadata, thumbnails, pricing, offer prices & discount badges |
| `course_months` | 12 monthly modules per course with custom monthly fees and active status |
| `course_content` | Course notes, PDFs, and external links linked to courses and specific months |
| `video_recordings` | Recorded class video links organized by course and month |
| `course_notifications` | Course-specific announcements and notices |
| `notifications` | Global admin dashboard activity feed notifications |
| `enrollments` | Student-to-course enrollment records and expiry tracking |
| `month_access` | Granular unlocked month access per student/enrollment/payment |
| `payments` | PayHere and manual bank payment records, order IDs, amounts & status |
| `messages` | Persistent 1-on-1 chat history between students and admins |
| `contact_inquiries` | Landing page contact inquiries and admin email reply logs |
| `system_settings` | Key-value configuration store (general settings, toggles & multi-bank accounts JSON) |

---

## 📡 API Endpoints Summary

<details>
<summary>Click to view main REST API routes in <code>backend/server.js</code></summary>

* **Auth & Users**
  * `POST /api/auth/register` — Register a new student account
  * `POST /api/auth/login` — Authenticate student or admin and issue JWT
  * `POST /api/users/:id/change-password` — Update user password
* **Public & Courses**
  * `GET /api/public/stats` — Live landing page statistics
  * `POST /api/contact` — Submit landing page inquiry
  * `GET /api/courses` & `GET /api/courses/:id` — List courses or retrieve course details
  * `GET /api/courses/:id/months` & `PUT /api/courses/:id/months/:monthId` — Retrieve or configure academic months
  * `GET|POST|PUT|DELETE /api/courses/:id/content` — Manage notes, PDFs & external links
  * `GET|POST|PUT|DELETE /api/courses/:id/recordings` — Manage class video recordings
  * `GET|POST|PUT|DELETE /api/courses/:id/notifications` — Manage course notices
* **Student Access & Payments**
  * `GET /api/student/:userId/courses` — Fetch enrolled courses & month status
  * `GET /api/student/:userId/courses/:courseId/month-access` — Check unlocked months for a course
  * `POST /api/student/payhere/initiate` — Create PayHere order & server-side hash
  * `GET /api/payhere/payment-status` & `GET /api/payhere/order-status/:orderId` — Poll payment state
  * `POST /api/payhere/verify-and-fulfill` & `POST /api/payhere/confirm-success` — Verify & unlock month access
  * `POST /api/student/process-monthly-payment` — Admin-only manual bank transfer approval
  * `GET /api/payment-details` — Public endpoint returning active bank accounts & WhatsApp slip guidelines
* **Admin Management**
  * `GET /api/admins`, `GET /api/admin/students`, `POST /api/admin/users`, `DELETE /api/admin/users/:id`, `POST /api/admin/users/:id/reset-password`
  * `POST|PUT|DELETE /api/admin/courses` — Course CRUD
  * `POST|DELETE /api/admin/enrollments`, `GET /api/admin/students/:userId/enrollments`, `POST /api/admin/students/:userId/courses/:courseId/month-access`, `POST /api/admin/students/:userId/courses/:courseId/toggle-all-months`
  * `GET /api/admin/revenue-stats` — Revenue & enrollment analytics
  * `GET /api/admin/inquiries` & `POST /api/admin/inquiries/:id/reply` — Inquiry desk & email replies
  * `GET|POST /api/admin/settings` & `POST /api/admin/payment-details` — System & multi-bank settings
  * `GET /api/admin/notifications`, `POST /api/admin/notifications/clear`
  * `GET /api/admin/conversations`, `GET /api/admin/messages/:other_user_id`, `POST /api/admin/messages`

</details>

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js 20, Express 4.19, Socket.io 4.8, MySQL2, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, Nodemailer, Resend API |
| **Database** | MySQL / TiDB Serverless (SSL-enabled connection pooling) |
| **Landing Page** | Next.js 16.2 (App Router, Turbopack), React 19, Tailwind CSS v4, Lucide React |
| **Student Portal** | React 18, Vite 6, React Router 7, Tailwind CSS v4, Radix UI, MUI Icons, Recharts, Motion, Canvas Confetti, Socket.io-client |
| **Admin Console** | React 18, Vite 5, Socket.io-client, Custom CSS Theme Variables (Light/Dark) |
| **Payments** | PayHere Checkout & Retrieval API + Multi-Account Bank Transfer / WhatsApp Slip Verification |

---

## 🔐 Environment Configuration

### 1. Backend (`backend/.env`)
Create a `.env` file inside `backend/` with the following variables (never commit `.env` to Git):

```env
# Server
PORT=5000
BACKEND_BASE_URL=http://localhost:5000
PLATFORM_NAME=ICT Academy LMS

# Database (MySQL / TiDB Serverless)
DB_HOST=your-tidb-or-mysql-host
DB_PORT=4000
DB_USERNAME=your-db-username
DB_PASSWORD=your-db-password
DB_DATABASE=your-database-name

# Authentication
JWT_SECRET=your-strong-jwt-secret

# Email (Resend API & SMTP Fallback)
RESEND_API_KEY=your-resend-api-key
RESEND_FROM_EMAIL="ICT Academy <info@yourdomain.com>"
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=your-smtp-email
SMTP_PASS=your-smtp-app-password

# PayHere Payment Gateway
PAYHERE_MODE=sandbox
PAYHERE_MERCHANT_ID=your-merchant-id
PAYHERE_MERCHANT_SECRET=your-merchant-secret
PAYHERE_APP_ID=your-payhere-app-id
PAYHERE_APP_SECRET=your-payhere-app-secret
PAYHERE_CURRENCY=LKR
PAYHERE_FALLBACK_EMAIL=payments@yourdomain.com
```

### 2. Frontends (`frontend/landing`, `frontend/student`, `frontend/admin`)

* **Landing (`frontend/landing/.env.local`):**
  ```env
  NEXT_PUBLIC_API_URL=http://localhost:5000
  NEXT_PUBLIC_STUDENT_URL=http://localhost:5173
  NEXT_PUBLIC_ADMIN_URL=http://localhost:5174
  ```
* **Student (`frontend/student/.env`):**
  ```env
  VITE_API_URL=http://localhost:5000
  VITE_LANDING_URL=http://localhost:3000
  VITE_STUDENT_URL=http://localhost:5173
  VITE_ADMIN_URL=http://localhost:5174
  ```
* **Admin (`frontend/admin/.env`):**
  ```env
  VITE_API_URL=http://localhost:5000
  VITE_LANDING_URL=http://localhost:3000
  VITE_STUDENT_URL=http://localhost:5173
  VITE_ADMIN_URL=http://localhost:5174
  ```

---

## 💻 Local Development Setup

### Prerequisites
- **Node.js** v18 or v20+
- **npm**
- A running **MySQL** or **TiDB Serverless** database

### Step 1: Start the Backend Server
```bash
cd backend
npm install
npm run dev
```
> The server runs on `http://localhost:5000` by default and automatically creates all tables on startup.  
> *(Optional)* Run `node seed_data.js` inside `backend/` if you want to populate sample seed data.

### Step 2: Start the Landing Page
```bash
cd frontend/landing
npm install
npm run dev
```
> Accessible at `http://localhost:3000`

### Step 3: Start the Student Portal
```bash
cd frontend/student
npm install
npm run dev
```
> Accessible at `http://localhost:5173`

### Step 4: Start the Admin Console
```bash
cd frontend/admin
npm install
npm run dev
```
> Accessible at `http://localhost:5174`

---

## ☁️ Production Deployment

### 🐳 Backend on Hugging Face Spaces (Docker SDK)
1. Create a new **Space** on Hugging Face and choose **Docker** (`Blank` template).
2. Add all variables from `backend/.env` as **Repository Secrets** in Space Settings (note: `backend/Dockerfile` exposes port `7860` by default for Hugging Face Spaces).
3. Push the `backend/` directory to the Space repository.

### ⚡ Frontends on Vercel
Each frontend (`frontend/landing`, `frontend/student`, `frontend/admin`) includes its own `vercel.json` configuration:
1. Import this GitHub repository into **Vercel** as **three separate projects**, setting the Root Directory to:
   - `frontend/landing`
   - `frontend/student`
   - `frontend/admin`
2. Set the corresponding `NEXT_PUBLIC_*` / `VITE_*` environment variables in each Vercel project to point to your live backend and custom domains.
3. Connect your custom domain DNS records (`www`, `student`, `admin`) to Vercel.

---

## 🔒 Security & Compliance
* Passwords hashed with **BcryptJS** and sessions secured via **JWT**.
* Server-side PayHere hash generation & Retrieval API verification (client-side requests cannot self-approve payments).
* Admin-only middleware validation for manual bank payment approvals and user/course mutations.
* Dedicated **Terms of Service**, **Privacy Policy**, and **Refund Policy** pages integrated across both the Landing and Student portals.

---

## 📄 License

This project is licensed under the **MIT License**.
