# Shop Management System

A cloud-ready, multi-tenant inventory, customer, sales, and shop management platform built with React, Node.js, Express, Prisma, and MySQL.

## Features

- **Multi-tenant architecture** — single database with `shop_id` isolation per tenant
- **Super Administrator Panel** — manage shops, subscriptions, and system settings
- **Shop Dashboard** — products, customers, POS, stock, sales, reports
- **Authentication** — JWT + refresh tokens, bcrypt password hashing
- **Point of Sale** — multi-product cart, discounts, multi-currency receipts
- **Reports** — daily, weekly, monthly, and custom date range
- **Themes** — light and dark mode with persisted preference
- **Modals** — all forms open in modals without page reloads
- **Activity logs** — audit trail for important actions

## Tech Stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Recharts |
| Backend  | Node.js, Express, TypeScript        |
| Database | MySQL (XAMPP)                       |
| ORM      | Prisma                              |
| Auth     | JWT, Refresh Tokens, bcrypt         |

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [XAMPP](https://www.apachefriends.org/) with MySQL running
- npm

## Setup

### 1. Create the database

Open phpMyAdmin or MySQL CLI and create the database:

```sql
CREATE DATABASE shop_management;
```

### 2. Backend setup

```bash
cd backend
cp .env.example .env
# Edit .env if your MySQL credentials differ from root with no password

npm install
npm run db:push
npm run db:seed
npm run dev
```

The API runs at **http://localhost:5000**.

### 3. Frontend setup

```bash
cd frontend
npm install
npm run dev
```

The app runs at **http://localhost:5173**.

## Default Admin Credentials

| Field    | Value                          |
|----------|--------------------------------|
| Email    | ndikumanaderick12@gmail.com    |
| Password | admin123                       |

> Credentials are seeded via `prisma/seed.ts` with a bcrypt hash — not hard-coded in application logic.

## Creating a Shop

1. Log in as Super Administrator
2. Go to **Shops → Add Shop**
3. Fill in shop details and owner login credentials
4. The shop owner can then log in via **Shop Login**

## Project Structure

```
shop-management-system/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma    # Database schema
│   │   and seed.ts            # Admin + currency seeder
│   └── src/
│       ├── controllers/     # Route handlers
│       ├── middleware/      # Auth, upload, helpers
│       ├── routes/          # API routes
│       └── index.ts         # Entry point
├── frontend/
│   └── src/
│       ├── components/      # UI, layout
│       ├── context/         # Auth, theme
│       ├── pages/           # Admin & shop pages
│       └── lib/             # API client, utils
└── README.md
```

## API Endpoints

| Prefix          | Description              |
|-----------------|--------------------------|
| `/api/auth`     | Login, logout, profile   |
| `/api/admin`    | Shop management (admin)  |
| `/api/shop`     | Shop operations          |

## Cloud Migration

The architecture is designed for cloud deployment:

- Environment variables for all secrets and config
- Single database with tenant isolation via `shop_id`
- Static file uploads via Multer (can switch to S3/cloud storage)
- Stateless JWT authentication

## License

MIT
