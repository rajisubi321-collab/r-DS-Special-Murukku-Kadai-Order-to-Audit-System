# r-DS-Special-Murukku-Kadai-Order-to-Audit-System
A web-based Order-to-Audit Management System for DS Special Murukku Kadai, built using React, Node.js, Express, Prisma and PostgreSQL. Manages sales orders, production, inventory, GST invoices, payments and audit reports in one integrated platform.
# DS Special Murukku Kadai – Order-to-Audit System

A web-based order, production, inventory and audit management system developed for a small snacks manufacturing business.

The system connects the complete business workflow, from customer order entry to production, stock management, GST invoicing, payments and business reports.

## Features

### 1. User Login and Role Management
- Admin
- Salesman
- Production Supervisor
- Accountant
- Owner

Each role has access to the features relevant to its responsibilities.

### 2. Sales and Order Management
- Customer and product management
- Salesman order creation
- Order approval and rejection
- Order status tracking
- Invoice generation
- Printable invoice and payment receipt

### 3. Production Management
- Product-wise Bill of Materials (BOM)
- Production run entry
- Planned and actual material consumption
- Automatic raw material stock deduction
- Finished goods stock updates
- Production history
- Production yield and material variance reports

### 4. Inventory Management
- Raw material stock tracking
- Finished goods stock tracking
- Stock movement ledger
- Current stock balance
- Low-stock alerts
- Reorder quantity settings

### 5. Payments and Finance
- Customer payment recording
- Invoice-wise outstanding balance
- Customer payment ageing
- Payment history and printable receipts

### 6. Reports and Dashboard
- Business dashboard
- Monthly sales summary
- Production costing report
- Production variance report
- GST summary report
- Supplier purchase report
- Customer outstanding report
- Stock ledger
- CSV exports

### 7. Audit Management
- Audit log
- User activity tracking
- Search and filters
- CSV export

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Backend | Node.js |
| API | Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Password Security | bcrypt |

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
- Node.js 20 or later
- PostgreSQL 16 or later
- VS Code
- Git

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd order-to-audit-system
```

### Step 2: Start PostgreSQL

If using Docker Desktop:

```bash
docker compose up -d
```

### Step 3: Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file using `.env.example` and configure the database URL and JWT secret.

Prepare the database:

```bash
npx prisma db push
npx prisma generate
```

For a new empty demo database only, create sample data:

```bash
npm run db:seed
```

**Warning:** The seed script resets application data. Do not run it on an existing database containing records you want to keep.

Start the backend:

```bash
npm run dev
```

Backend URL: `http://localhost:5000`

### Step 4: Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

`http://localhost:5173`

## Demo Login Credentials

All demo accounts use the password:

`Demo@12345`

| Email | Role |
|---|---|
| admin@orderaudit.local | Admin |
| salesman@orderaudit.local | Salesman |
| production@orderaudit.local | Production |
| accountant@orderaudit.local | Accountant |
| owner@orderaudit.local | Owner |

These accounts are available when demo seed data has been created.

## Example Business Workflow

1. Salesman creates a customer order.
2. Admin reviews and approves the order.
3. Invoice is generated.
4. Goods are dispatched and finished stock is reduced.
5. Production supervisor records material consumption and production output.
6. Raw material and finished goods stock balances are updated.
7. Customer payments are recorded.
8. Owner and accountant review business and audit reports.

## Project Objective

The main objective is to digitize and connect sales, production, inventory, invoicing and audit activities in a small manufacturing business.

The system helps improve stock visibility, production tracking, cost monitoring and financial reporting.

## Limitations

This is an educational internship prototype and is not certified accounting or GST software.

- GST and statutory compliance require professional verification.
- Offline order synchronization is not fully implemented.
- E-invoice and e-way bill integration are not implemented.
- Supplier payment tracking is not a complete payable workflow.
- Further automated testing and security hardening are needed before production deployment.

Use sample data for demonstration and testing.

## Future Enhancements

- Offline order synchronization
- Batch and expiry tracking
- Supplier payment management
- GST-compliant invoice configuration
- Tally integration
- Automated testing and deployment

## Author

Developed as an individual internship project.

**Project:** DS Special Murukku Kadai – Order-to-Audit System
