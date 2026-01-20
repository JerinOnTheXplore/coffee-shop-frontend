
# ☕ Coffee Shop Management System – Frontend

This is the **frontend application** for the Coffee Shop Management System, built using **Next.js App Router** and modern UI practices.

---

## 🚀 Tech Stack

- Next.js (App Router)
- TypeScript
- Tailwind CSS
- shadcn/ui
- Server & Client Components
- Cookie-based authentication

---

## 🎨 Core Features

### 🌐 Public Pages
- Coffee menu listing
- Coffee details page
- Search & filtering
- Optimized loading states

### 🔐 Authentication
- Login & registration
- Google OAuth login
- Email verification handling
- Protected routes

### 🧑‍💼 Dashboards
- Customer dashboard (orders, profile)
- Admin dashboard (coffee management, analytics)
- Role-based layouts using route groups

### ⚡ Performance
- Server-side rendering (SSR)
- Incremental Static Regeneration (ISR)
- Optimized data fetching
- Loading & error boundaries

---

##  Folder Structure

coffee-shop-frontend/
├─ app/
│ ├─ (public)/
│ │ └─ coffees/
│ ├─ (auth)/
│ │ ├─ login/
│ │ └─ register/
│ ├─ (dashboard)/
│ │ ├─ admin/
│ │ └─ user/
│ ├─ layout.tsx
│ └─ page.tsx
├─ components/
├─ services/
├─ lib/
├─ styles/
└─ package.json

yaml
Copy code

---

## 🔄 Data Fetching Strategy

- **Coffee menu** → ISR
- **Orders & dashboard** → SSR
- **Admin analytics** → Server Components

---

## 🛠 Setup Instructions

1. Clone the repository
2. Install dependencies  
   ```bash
   npm install
Setup environment variables

env
Copy code
NEXT_PUBLIC_API_BASE_URL=
Start development server

bash
Copy code
npm run dev
🎯 Purpose
This frontend demonstrates:

Modern Next.js architecture

Clean UI structure

Secure auth handling

Real-world dashboard patterns