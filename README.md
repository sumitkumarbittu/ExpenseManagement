# 💼 Expense Management System

## 🧠 Overview

The **Expense Management System** is a full-stack web application designed to streamline how companies handle employee expense submissions, approvals, and reimbursements. It automates the approval workflow with support for **multi-level and conditional approvals**, ensuring transparency, control, and efficiency in corporate financial operations.

The system offers **role-based functionalities**, **dynamic approval configurations**, **real-time tracking**, and **multi-currency support** powered by Postgres and external APIs for currency data and exchange rates.

---

## 🚀 Key Highlights

- 🧩 **Multi-level approval flow** (Manager → Finance → Director → CFO)
- 💱 **Automatic currency detection** (based on country via REST API)
- 🔁 **Live currency conversion** (via ExchangeRate API)
- 🛡️ **Role-based access control (RBAC)** — Admin, Manager, Employee
- 📈 **Configurable approval rules** — Percentage, Specific approver, or Hybrid
- 💬 **Comment-based approval/rejection system**
- 🧾 **Expense storage with receipts in PostgreSQL (BYTEA)**
- 🗂️ **Modular backend architecture with Prisma ORM**
- 🌐 **Modern React + Tailwind/MUI frontend with Redux Toolkit**
- 🔒 **Secure JWT-based authentication (with bcrypt for password hashing)**

---

## 🏗️ Tech Stack

| Layer | Technology | Purpose |
|-------|-------------|----------|
| **Frontend** | React.js, TailwindCSS / Material UI, Redux Toolkit | User interface and state management |
| **Backend** | Node.js, Express.js, TypeScript | REST API and business logic |
| **Database** | PostgreSQL (via Prisma ORM) | Persistent data storage |
| **Auth** | JWT + bcrypt | Authentication and password security |
| **APIs** | restcountries.com, exchangerate-api.com | Country + Currency detection & conversion |
| **Hosting** | Render (Backend), GitHub Pages (Frontend) | Deployment & hosting environment |

---

## 🧭 Folder Structure

Below is a **verbose structure** of the project, with explanations for every key directory and file.

```
expense-management/
│
├── package.json                 # Project dependencies and scripts
├── tsconfig.json                # TypeScript configuration
├── vite.config.ts               # Vite config for React build
├── index.html                   # Entry HTML file for frontend
├── index.tsx                    # React app entry point (root renderer)
├── README.md                    # Detailed project documentation (this file)
│
├── src/                         # All source code (frontend + utilities)
│   ├── App.tsx                  # Root React component
│   ├── main.tsx                 # App bootstrapper
│   │
│   ├── components/              # Reusable UI components
│   │   ├── Navbar.tsx           # Top navigation bar
│   │   ├── Sidebar.tsx          # Role-based navigation menu
│   │   └── ExpenseCard.tsx      # Expense list item component
│   │
│   ├── pages/                   # Major frontend views (routes)
│   │   ├── Login.tsx            # User login page
│   │   ├── Dashboard.tsx        # Role-specific dashboard
│   │   ├── ExpenseForm.tsx      # Employee expense submission
│   │   ├── ApprovalQueue.tsx    # Manager/Admin approval list
│   │   ├── AdminPanel.tsx       # Manage roles, approval rules, currency logic
│   │   └── ExpenseHistory.tsx   # Employee’s previous expenses view
│   │
│   ├── store/                   # Redux Toolkit store and slices
│   │   ├── store.ts             # Root store configuration
│   │   ├── authSlice.ts         # Authentication state and actions
│   │   ├── expenseSlice.ts      # Expense submission and tracking
│   │   ├── approvalSlice.ts     # Approval logic handling
│   │   └── companySlice.ts      # Company and currency data management
│   │
│   ├── services/                # API communication layer
│   │   ├── apiClient.ts         # Axios instance with auth interceptors
│   │   ├── expenseAPI.ts        # Endpoints for expense CRUD
│   │   ├── approvalAPI.ts       # Endpoints for approval workflows
│   │   └── companyAPI.ts        # Endpoints for company setup and currency APIs
│   │
│   ├── utils/                   # Helper functions and constants
│   │   ├── currencyUtils.ts     # Conversion, formatting, and API fetching
│   │   └── roles.ts             # Enum definitions for roles (Admin, Manager, Employee)
│   │
│   └── styles/                  # Global CSS or Tailwind configuration
│       └── globals.css
│
└── backend/
    ├── src/
    │   ├── server.ts            # Entry point for backend API server
    │   ├── app.ts               # Express app setup
    │   │
    │   ├── config/              # Environment and DB configuration
    │   │   ├── env.ts           # Environment variables loader
    │   │   └── prisma.ts        # Prisma client initialization
    │   │
    │   ├── middlewares/         # Express middlewares
    │   │   ├── authMiddleware.ts # JWT verification logic
    │   │   └── errorHandler.ts  # Global error handling
    │   │
    │   ├── routes/              # REST API routes
    │   │   ├── authRoutes.ts    # Login, signup, JWT issuance
    │   │   ├── expenseRoutes.ts # Expense CRUD and status update routes
    │   │   ├── approvalRoutes.ts# Multi-level approval APIs
    │   │   └── companyRoutes.ts # Company creation and currency handling
    │   │
    │   ├── controllers/         # Business logic handlers
    │   │   ├── authController.ts
    │   │   ├── expenseController.ts
    │   │   ├── approvalController.ts
    │   │   └── companyController.ts
    │   │
    │   ├── services/            # Core reusable backend services
    │   │   ├── authService.ts
    │   │   ├── expenseService.ts
    │   │   ├── approvalService.ts
    │   │   └── companyService.ts
    │   │
    │   └── prisma/              # Prisma models & migrations
    │       ├── schema.prisma    # Database schema definition
    │       └── migrations/      # Auto-generated migration files
    │
    ├── package.json
    └── tsconfig.json

```

---

## 🧱 Database Design (Prisma Schema Overview)

### **Company Table**
| Field | Type | Description |
|--------|------|-------------|
| id | String (UUID) | Unique company identifier |
| name | String | Company name |
| country | String | Country name |
| currency_code | String | Base currency (e.g., INR, USD) |
| created_at | DateTime | Timestamp |
| updated_at | DateTime | Timestamp |

---

### **User Table**
| Field | Type | Description |
|--------|------|-------------|
| id | String (UUID) | Unique user ID |
| name | String | Full name |
| email | String | Unique email address |
| password | String | Hashed password |
| role | Enum | 'ADMIN' | 'MANAGER' | 'EMPLOYEE' |
| title | String (Optional) | Designation (CFO, Director, etc.) |
| manager_id | String (Optional, FK) | Hierarchical reporting |
| company_id | String (FK) | Associated company |
| created_at | DateTime | Record timestamp |

---

### **Expense Table**
| Field | Type | Description |
|--------|------|-------------|
| id | String (UUID) | Unique expense ID |
| employee_id | String (FK) | Linked to submitting employee |
| amount | Float | Original claimed amount |
| currency | String | Currency of expense |
| converted_amount | Float | Converted amount in company currency |
| category | String | Expense category (Travel, Meals, etc.) |
| description | String | Notes about expense |
| receipt | BYTEA | Binary file (image/PDF) stored directly in DB |
| status | Enum | 'PENDING', 'APPROVED', 'REJECTED' |
| created_at | DateTime | Submission date |

---

### **Approval Rule Table**
| Field | Type | Description |
|--------|------|-------------|
| id | String (UUID) | Unique rule ID |
| company_id | String (FK) | Associated company |
| rule_type | Enum | 'PERCENTAGE', 'SPECIFIC', 'HYBRID' |
| percentage | Float | % required (for percentage rules) |
| approver_ids | String[] | List of approvers (for specific rules) |
| condition | String | Combined logic (for hybrid) |
| created_at | DateTime | Timestamp |

---

## ⚙️ API Integration

| API | Purpose | Endpoint |
|------|----------|-----------|
| **REST Countries API** | Fetch all countries and currencies | `https://restcountries.com/v3.1/all?fields=name,currencies` |
| **Exchange Rate API** | Fetch conversion rates | `https://api.exchangerate-api.com/v4/latest/{BASE_CURRENCY}` |

---

## 🔐 Authentication Flow

1. User signs up or logs in → Backend issues a **JWT**.  
2. Token is stored in **localStorage** on the frontend.  
3. Every protected request includes the token in headers.  
4. Backend validates JWT using middleware.  

---

## 🧾 Expense Approval Flow

1. **Employee** submits an expense.  
2. **Manager** (if `is_manager_approver` is true) reviews first.  
3. If **multi-level approvers** exist, expense moves sequentially.  
4. **Conditional rules** apply:
   - **Percentage Rule:** Approved if X% approvers approve.
   - **Specific Rule:** Auto-approved if CFO approves.
   - **Hybrid Rule:** Either X% OR CFO approval triggers completion.  
5. Status updates dynamically for each stage.

---

## 🧑‍💼 Roles Summary

| Role | Responsibilities |
|------|------------------|
| **Admin** | Create company, manage users/roles, set approval logic |
| **Manager** | Approve/reject team expenses |
| **Employee** | Submit and track their own expenses |

> Titles like **CFO** or **Director** are stored in the `title` field of users but still have `role = MANAGER` for permissions.

---

## 🌍 Deployment

- **Frontend**: GitHub Pages → Deployed static React build.  
- **Backend**: Render → Node.js Express API connected to PostgreSQL.  
- **Database**: PostgreSQL on Render with Prisma migrations.

---

## 🧪 Future Enhancements

- 📊 Expense analytics dashboard
- 📨 Email notifications on approval/rejection
- 💰 Reimbursement tracking and payroll export
- 🧠 AI-based expense categorization

---

## 🏁 Conclusion

This **Expense Management System** is designed for scalability, transparency, and configurability. It bridges gaps in manual expense handling through a modern tech stack and flexible approval mechanisms, offering a clean, modular architecture ready for production deployment.

---

### 👨‍💻 Author
**Sumit Kumar**  
Full-stack Developer | Building intelligent business solutions 🚀
