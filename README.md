# DS Special Murukku Kadai – Order-to-Audit Management System

## Project Description

The **Order-to-Audit System** is a web-based application developed for DS Special Murukku Kadai to manage business operations in one place.

It connects sales orders, production, inventory, GST invoicing, payments and audit reports. It helps the business track products, raw materials, finished goods, customer orders and financial transactions.

## GitHub Repository

Project URL:https://github.com/rajisubi321-collab/r-DS-Special-Murukku-Kadai-Order-to-Audit-System.git

## Technologies Used

- Frontend: React.js, Vite
- Backend: Node.js, Express.js
- Database: PostgreSQL
- ORM: Prisma
- Authentication: JWT and bcrypt
- Reporting: CSV exports and printable invoices/receipts

## Main Features

### 1. Login and User Roles
- Admin
- Salesman
- Production Supervisor
- Accountant
- Owner

### 2. Sales and Order Management
- Create customer orders
- View and manage orders
- Approve or reject orders
- Track order status

### 3. Production Management
- Manage production batches
- Record raw material consumption
- Record finished product output
- View production history
- Monitor production variance and costing

### 4. Inventory Management
- Track raw materials and finished goods
- View stock balances and stock ledger
- Monitor low-stock alerts
- Configure minimum stock and reorder quantities

### 5. GST Invoice Management
- Generate invoices
- View invoice details
- Print invoices

### 6. Payment Management
- Record customer payments
- Track invoice balances
- View payment history
- Print payment receipts
- View outstanding amounts and ageing

### 7. Reports and Dashboard
- Sales reports
- Production variance and costing reports
- GST summary
- Supplier purchase reports
- Customer outstanding reports
- Stock ledger
- Low-stock reports
- CSV export
- Business insights dashboard

### 8. Master Data Management
- Products
- Customers
- Suppliers
- Users
- Stock items
- Audit logs

## Project Structure

```text
order-to-audit-system/
│
├── backend/
│   ├── prisma/
│   ├── src/
│   ├── package.json
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── docker-compose.yml
└── README.md
```

## Installation and Setup

### Requirements

- Node.js
- PostgreSQL
- npm
- Git

### Step 1: Clone the Repository

```bash
git clone PASTE_YOUR_GITHUB_REPOSITORY_URL_HERE
cd order-to-audit-system
```

### Step 2: Start PostgreSQL

If Docker is configured:

```bash
docker compose up -d
```

Otherwise, start your local PostgreSQL server.

### Step 3: Configure Backend

```bash
cd backend
npm install
```

Copy `.env.example` to `.env` and configure your PostgreSQL database connection and JWT secret.

Then run:

```bash
npx prisma db push
npx prisma generate
npm run dev
```

Backend runs at:

```text
http://localhost:5000
```

### Step 4: Configure Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

## Demo Login Credentials

All demo accounts use the password:

`Demo@12345`

| Role | Email |
|---|---|
| Admin | admin@orderaudit.local |
| Salesman | salesman@orderaudit.local |
| Production | production@orderaudit.local |
| Accountant | accountant@orderaudit.local |
| Owner | owner@orderaudit.local |

**Note:** Demo accounts are available only after the database has been initialized with the project's seed data. Run the seed script only on a new or disposable database, because it may recreate application data.

## Business Workflow

1. Salesman creates a customer order.
2. Admin reviews and approves the order.
3. Invoice is generated.
4. Finished goods are dispatched.
5. Production supervisor records material consumption and finished output.
6. Inventory balances are updated through stock movements.
7. Customer payments are recorded.
8. Accountant and owner review reports and business performance.

## Project Objective

The main objective is to provide a connected system that improves order tracking, production monitoring, inventory control, financial visibility and audit readiness for a small food manufacturing business.

## Future Enhancements

- Offline order entry and synchronization
- Batch number and expiry tracking
- Advanced GST and accounting integrations
- Mobile-friendly improvements
- Automated reorder suggestions

## Project Information

**Project Name:** DS Special Murukku Kadai – Order-to-Audit Management System

**Project Type:** Individual Internship Project

**Purpose:** Business process automation for a small-scale snacks manufacturing unit.
