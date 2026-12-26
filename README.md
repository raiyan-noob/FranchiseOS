# FranchiseOS

**An All-in-One Franchise Management Platform**

CSE 3100 Project Proposal, Department of Computer Science and Engineering, Ahsanullah University of Science and Technology

> **Status:** Proposal stage. The features, endpoints and screens below are planned.

## Table of Contents

- [Team](#team)
- [Problem Statement](#problem-statement)
- [Our Solution](#our-solution)
- [Features](#features)
- [CRUD Operations](#crud-operations)
- [API Endpoints](#api-endpoints)
- [System Workflow](#system-workflow)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [UI Design](#ui-design)
- [Milestones](#milestones)
- [Conclusion](#conclusion)

## Team

| Student ID | Name | Email | Role |
|---|---|---|---|
| 00724105101002 | Rejwanul Islam | rejwanul.cse.00724105101002@aust.edu | Front-end Developer |
| 00724105101003 | Raiyan Anam | raiyan.cse.00724105101003@aust.edu | Lead |
| 00724105101004 | Azmaeen Mahtab Ezaz | azmaeen.cse.00724105101004@aust.edu | Back-end Developer |

## Problem Statement

| User | Problem |
|---|---|
| Franchise Owners | Sales reports arrive late and expenses are hard to track |
| Head Office Managers | Branch performance is difficult to monitor |
| Branch Managers | Branches run on spreadsheets, phone calls and emails |
| Warehouse Managers | Stock tracking, requests and purchases are manual and slow |
| Employees | Sales and stock records need manual updates |

## Our Solution

FranchiseOS is a centralized, web-based franchise management platform that:

- Manages franchises, branches, users, products, inventory, sales, expenses and reports from one system
- Serves Franchise Owners, Head Office Managers, Branch Managers, Warehouse Managers and Employees
- Uses role-based access control so every user sees only what they need
- Keeps branches, inventory, sales and finance synchronized in real time

## Features

| Feature | What it does |
|---|---|
| AI Restock Assistant | Uses an LLM API to suggest restock quantities from stock and sales history; a manager approves |
| AI Sales Summary | Explains branch performance and unusual expenses in plain language |
| JWT Authentication | Token-based login with role-based access control |
| Integrated POS | Billing, invoices and automatic stock updates |
| Stock and Purchases | Stock requests, approvals and purchase records |
| Reports and Alerts | Dashboard, low-stock and pending-request notifications |

## CRUD Operations

| Data | Create | Read | Update | Delete |
|---|---|---|---|---|
| Branches | Add branch | View list | Edit details | Deactivate |
| Users | Add employee | View staff | Change role | Deactivate |
| Products | Add product | Browse catalog | Edit price | Remove |
| Stock requests | Raise request | Track status | Approve / reject | Cancel |
| Expenses | Record expense | View history | Correct entry | Remove |

## API Endpoints

These endpoints are approximate and may change during development.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login`, `/api/auth/logout` | JWT sign-in and sign-out |
| GET, POST | `/api/branches` | Branch management |
| PUT, DELETE | `/api/branches/{id}` | Branch management |
| GET, POST | `/api/users` | Employees and roles |
| PUT, DELETE | `/api/users/{id}` | Employees and roles |
| GET, POST | `/api/products` | Product catalog |
| PUT, DELETE | `/api/products/{id}` | Product catalog |
| GET | `/api/inventory` | Branch stock levels |
| POST | `/api/orders` | POS sales |
| GET | `/api/orders/{id}/invoice` | Invoices |
| GET, POST | `/api/stock-requests` | Restocking |
| PATCH, DELETE | `/api/stock-requests/{id}` | Restocking |
| GET, POST | `/api/expenses` | Expenses |
| PUT, DELETE | `/api/expenses/{id}` | Expenses |
| GET | `/api/reports/sales` | Analytics |
| POST | `/api/ai/restock-suggestions` | AI restock suggestions |
| POST | `/api/ai/sales-summary` | AI sales summary |

## System Workflow

**Setup**

1. Login / Signup
2. Create / Manage Franchise
3. Create / Manage Branches
4. Manage Users
5. Add Products
6. Manage Inventory

**Daily operations**

7. Sell Products (POS)
8. Update Stock & Sales
9. Handle Requests & Purchases
10. Track Expenses

**Monitoring and analysis**

11. Generate Reports
12. Analyze Business Performance

Every sale, request and expense updates stock and reports in real time.

## System Architecture

```mermaid
flowchart TD
    U["Franchise Owner · Head Office Manager · Branch Manager<br/>Warehouse Manager · Employee"]
    W["FranchiseOS Web Application<br/>(Role-Based Access Control)"]
    subgraph M[Modules]
        direction LR
        A[Authentication and RBAC]
        B[Franchise and Branch Management]
        C[User and Employee Management]
        D[Product Management]
        E[Inventory Management]
        F[Point of Sale]
        G[Purchase and Stock Requests]
        H[Expense Management]
        I[Reports and Analytics]
        J[Notification System]
    end
    DB[("Centralized Database<br/>PostgreSQL")]
    U --> W --> M --> DB
```

## Technology Stack

| Layer | Choice |
|---|---|
| Back-end | Laravel (PHP) REST API |
| Front-end | React with Vite, plus Bootstrap |
| Rendering Method | Client-Side Rendering (CSR) |
| Database | PostgreSQL, managed with pgAdmin |
| Authentication | JWT with role-based access control |
| AI Integration | LLM API, called from the Laravel back-end |
| Tools | Git and GitHub, VS Code |

## UI Design

| Screen | Main contents |
|---|---|
| Login | Email and password, role-based redirect |
| Dashboard | Revenue, expenses, branch performance, alerts |
| Branches and Users | Lists, add/edit forms, role assignment |
| Inventory | Stock table, low-stock flags, restock suggestions |
| POS | Product search, cart, payment, invoice |
| Reports | Filters, charts, AI summary |

**UI Prototype:** [FranchiseOS UI Prototype](https://walrus-mj96dh.my.canva.site/)

## Milestones

| Milestone | Features to implement |
|---|---|
| 1. Foundation | Figma mock UI, Laravel and React setup, database migrations, JWT login, roles, franchise, branch and user CRUD |
| 2. Operations | Products and categories, inventory, POS and invoices, stock requests, purchases, expenses |
| 3. Insights and Release | Reports dashboard, notifications, AI restock and sales summary, testing, deployment |

## Conclusion

FranchiseOS connects branches, employees, inventory, sales and finances in one platform. It reduces manual work, improves operational efficiency, and gives real-time information, reports and alerts for better decisions. Its role-based design keeps every user focused on their own tasks, and building it provides hands-on experience with a complete, database-driven system.
