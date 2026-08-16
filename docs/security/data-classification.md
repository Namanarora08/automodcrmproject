# Sensitive Data Classification

## 1. Data categories

The application handles sensitive data across several categories.

### A. Personal / PII

This includes:

- user name and email
- phone and mobile numbers
- customer identity and contact details
- employee profile details
- addresses and other supporting contact fields
- identity or government-related fields if present in staff/customer records

Evidence:

- [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)
- [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)
- [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js)

### B. Business data

This includes:

- customers
- vehicles
- leads
- staff assignments
- jobs
- services
- inventory and stock
- locations and branches
- operational scheduling

Evidence:

- [car_crm_backend/controllers/jobsController.js](../../car_crm_backend/controllers/jobsController.js)
- [car_crm_backend/controllers/vehiclesController.js](../../car_crm_backend/controllers/vehiclesController.js)
- [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)

### C. Financial data

This includes:

- revenue
- tax
- totals
- balances due
- payments
- discounts
- service charges
- invoice totals
- refund amounts
- commission or performance values

Evidence:

- [car_crm_backend/controllers/jobBillingController.js](../../car_crm_backend/controllers/jobBillingController.js)
- [car_crm_backend/controllers/refundsController.js](../../car_crm_backend/controllers/refundsController.js)
- [car_crm_backend/controllers/invoicePdfController.js](../../car_crm_backend/controllers/invoicePdfController.js)

### D. Confidential internal data

This includes:

- internal notes
- staff compensation data
- attendance and payout details
- management reports
- operational status and review notes
- internal comments and decision logs

Evidence:

- [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js)
- [car_crm_backend/controllers/tier1/reportsController.js](../../car_crm_backend/controllers/tier1/reportsController.js)
- [car_crm_backend/controllers/attendanceCheckoutFeedbackController.js](../../car_crm_backend/controllers/attendanceCheckoutFeedbackController.js)

### E. Authentication / security data

This includes:

- passwords
- JWTs
- refresh tokens
- token_blacklist references
- email verification tokens
- failed login tracking

Evidence:

- [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)
- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/routes/auth.js](../../car_crm_backend/routes/auth.js)

### F. System / technical data

This includes:

- database IDs
- UUIDs
- error details
- logs
- internal metadata
- API internal objects

Evidence:

- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/controllers/tier0/databaseAdminController.js](../../car_crm_backend/controllers/tier0/databaseAdminController.js)

## 2. Data inventory

| Data Category | Specific Data                         | Database Model                       | API Endpoint                                  | Frontend Location                       | Sensitivity |
| ------------- | ------------------------------------- | ------------------------------------ | --------------------------------------------- | --------------------------------------- | ----------- |
| PII           | user email, phone, name               | users, staff                         | /api/auth/profile, /api/staff, /api/customers | auth context, localStorage, staff pages | High        |
| Business      | customer info, vehicles, jobs         | customers, vehicles, jobs            | /api/customers, /api/jobs, /api/vehicles      | customer/job pages                      | High        |
| Financial     | invoice totals, payments, balance due | invoices, payments                   | /api/job-billing/\*, /api/invoice-pdf         | billing pages                           | Critical    |
| Confidential  | performance, attendance review, notes | staff, attendance, feedback, reports | /api/operations, /api/reports                 | operational dashboards                  | High        |
| Auth security | passwords, tokens, verification state | users, token_blacklist               | /api/auth/\*                                  | localStorage, auth context              | Critical    |
| Technical     | logs, IDs, metadata                   | user_activity_log, audit tables      | tier0 endpoints                               | admin views                             | Medium      |

## 3. Risk classification

The project contains several categories that require strict access control:

- employee records
- customer contact details
- vehicle ownership records
- financial totals and invoice payments
- management reports and performance data

## 4. Key concern

The code exposes many of these fields as part of broader “company-scoped” listing APIs. Even when a UI intentionally hides some elements, the backend may still return them. This is a classic frontend-only restriction issue.
