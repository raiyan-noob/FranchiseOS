# FranchiseOS – An All-in-One Franchise Management Platform

CSE 3100 Project Proposal, Department of CSE, Ahsanullah University of Science and Technology

## Team Members

| Student ID | Name | Email | Role |
| :---- | :---- | :---- | :---- |
| 00724105101002 | Rejwanul Islam | [rejwanul.cse.00724105101002@aust.edu](mailto:rejwanul.cse.00724105101002@aust.edu) | Front-end Developer |
| 00724105101003 | Raiyan Anam | [raiyan.cse.00724105101003@aust.edu](mailto:raiyan.cse.00724105101003@aust.edu) | Lead |
| 00724105101004 | Azmaeen Mahtab Ezaz | [azmaeen.cse.00724105101004@aust.edu](mailto:azmaeen.cse.00724105101004@aust.edu) | Back-end Developer |


## Project Overview

| Item | Description |
| :---- | :---- |
| Project Title | FranchiseOS – An All-in-One Franchise Management Platform |
| Objective | Replace spreadsheets, calls and separate tools with one system for branches, inventory, sales, expenses and reports |
| Target Audience | Franchise owners, head office, branch and warehouse managers, and employees |
| Project Category | Small Business & Professional Support System, with AI-assisted decision support |

## Project Features

| Feature | What it does |
| :---- | :---- |
| AI Restock Assistant | Uses an LLM API to suggest restock quantities from stock and sales history; a manager approves |
| AI Sales Summary | Explains branch performance and unusual expenses in plain language |
| JWT Authentication | Token-based login with role-based access control |
| Integrated POS | Billing, invoices and automatic stock updates |
| Stock and Purchases | Stock requests, approvals and purchase records |
| Reports and Alerts | Dashboard, low-stock and pending-request notifications |

## CRUD Operations

| Data | Create | Read | Update | Delete |
| :---- | :---- | :---- | :---- | :---- |
| Branches | Add branch | View list | Edit details | Deactivate |
| Users | Add employee | View staff | Change role | Deactivate |
| Products | Add product | Browse catalog | Edit price | Remove |
| Stock requests | Raise request | Track status | Approve / reject | Cancel |
| Expenses | Record expense | View history | Correct entry | Remove |

## API Endpoints

| Endpoint (approximate) | Purpose |
| :---- | :---- |
| POST /api/auth/login, /api/auth/logout | JWT sign-in and sign-out |
| GET, POST /api/branches; PUT, DELETE /api/branches/{id} | Branch management |
| GET, POST /api/users; PUT, DELETE /api/users/{id} | Employees and roles |
| GET, POST /api/products; PUT, DELETE /api/products/{id} | Product catalog |
| GET /api/inventory | Branch stock levels |
| POST /api/orders; GET /api/orders/{id}/invoice | POS sales and invoices |
| GET, POST /api/stock-requests; PATCH, DELETE /{id} | Restocking |
| GET, POST /api/expenses; PUT, DELETE /{id} | Expenses |
| GET /api/reports/sales | Analytics |
| POST /api/ai/restock-suggestions, /api/ai/sales-summary | AI features |

## Tech Stack

| Layer | Choice |
| :---- | :---- |
| Back-end | Laravel (PHP) REST API |
| Front-end | React with Vite, plus Bootstrap |
| Rendering Method | Client-Side Rendering (CSR) |
| Database | PostgreSQL, managed with pgAdmin |
| Authentication | JWT with role-based access control |
| AI Integration | LLM API, called from the Laravel back-end |
| Tools | Git and GitHub, VS Code, Docker (optional) |

## UI Design

| Screen | Main contents |
| :---- | :---- |
| Login | Email and password, role-based redirect |
| Dashboard | Revenue, expenses, branch performance, alerts |
| Branches and Users | Lists, add/edit forms, role assignment |
| Inventory | Stock table, low-stock flags, restock suggestions |
| POS | Product search, cart, payment, invoice |
| Reports | Filters, charts, AI summary |
| Design link (Figma) | \[add Figma link\] |

## Milestones

| Milestone | Features to implement |
| :---- | :---- |
| 1\. Foundation | Figma mock UI, Laravel and React setup, database migrations, JWT login, roles, franchise, branch and user CRUD |
| 2\. Operations | Products and categories, inventory, POS and invoices, stock requests, purchases, expenses |
| 3\. Insights and Release | Reports dashboard, notifications, AI restock and sales summary, testing, deployment |

&nbsp;
