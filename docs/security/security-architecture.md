# Security Architecture

## 1. Frontend stack

The frontend is a React app using Vite and React Router.

Evidence:

- [car_crm/package.json](../../car_crm/package.json)
- [car_crm/src/App.jsx](../../car_crm/src/App.jsx)
- [car_crm/src/contexts/AuthContext.jsx](../../car_crm/src/contexts/AuthContext.jsx)
- [car_crm/src/services/api.js](../../car_crm/src/services/api.js)

The app boots through [car_crm/src/main.jsx](../../car_crm/src/main.jsx), wraps routes with AuthProvider, and protects routes via [car_crm/src/components/ProtectedRoute.jsx](../../car_crm/src/components/ProtectedRoute.jsx).

## 2. Backend stack

The backend is a Node.js Express service using PostgreSQL.

Evidence:

- [car_crm_backend/package.json](../../car_crm_backend/package.json)
- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/db.js](../../car_crm_backend/db.js)

The API is mounted under /api and uses Express middlewares including Helmet, CORS, limits, and bearer-token validation.

## 3. Database

The backend uses PostgreSQL via the pg client.

Evidence:

- [car_crm_backend/db.js](../../car_crm_backend/db.js)
- [car_crm_backend/extra_notes/sql-free/database_schema_with_tiers.sql](../../car_crm_backend/extra_notes/sql-free/database_schema_with_tiers.sql)

Key data models referenced in code include:

- users
- staff
- companies
- locations
- customers
- vehicles
- jobs
- invoices
- payments
- tier_permissions
- tiers
- notifications
- job_step_assignments
- attendance records
- stock / inventory tables
- purchase orders / goods receipts / vendor invoices

## 4. Authentication mechanism

Authentication is JWT-based.

Evidence:

- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/routes/auth.js](../../car_crm_backend/routes/auth.js)
- [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)
- [car_crm_backend/utils/auth.js](../../car_crm_backend/utils/auth.js)

The flow is:

1. User logs in via /api/auth/login
2. Server validates password against users.password
3. Server creates JWT signed with JWT_SECRET
4. Client stores accessToken in localStorage
5. Every request attaches Authorization: Bearer <token>
6. Middleware authenticates token and loads req.user from the users table

Key enforcement points:

- authenticateToken verifies JWT and checks token_blacklist
- user status must be active
- buildAuthenticatedUser resolves location and franchise scope

## 5. Authorization mechanism

Authorization is implemented in two layers:

- tier-based checks using req.user.tierLevel and requirePermission
- location/company scoping using company_id, location_id, and franchise scope utilities

Evidence:

- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/utils/franchiseScope.js](../../car_crm_backend/utils/franchiseScope.js)
- [car_crm_backend/controllers/tier0/tierPermissionsController.js](../../car_crm_backend/controllers/tier0/tierPermissionsController.js)
- [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)

The permission system is based on tier_permissions, including a module and action flags (can_create, can_read, can_update, can_delete) plus JSON restrictions. However, the actual enforcement is not uniform across all endpoints.

## 6. User/role/tier structure

The codebase has a mixed structure:

- Tier 0 = Super Admin
- Tier 1 = Company Admin
- Tier 1A = Tier 11, treated as a special company admin variant in the code
- Tier 2 = Area Manager
- Tier 3 = Store Manager
- Tier 4 = Sales Rep
- Tier 5 = Operations Staff
- Tier 6 = Store Owner
- Tier 7 = Command Station
- Tier 8 = Driver / SKH

Evidence:

- [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)
- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/extra_notes/notes/TIER_SYSTEM_GUIDE.md](../../car_crm_backend/extra_notes/notes/TIER_SYSTEM_GUIDE.md)

The actual runtime code also shows tier 11 and tier 6-8 entries being inserted into the tiers table automatically.

## 7. Major business modules

Major modules represented in routes and controllers include:

- Authentication and profile
- Customers and vehicles
- Jobs and job billing
- Staff and attendance
- Inventory and stock
- Purchase orders / vendor invoices / internal orders
- Reports and analytics
- Messages and notifications
- Payment and refund processing
- Manuals and operations documentation
- Company, locations, and Tier 0 administration

Relevant entry points:

- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/routes](../../car_crm_backend/routes)
- [car_crm_backend/controllers](../../car_crm_backend/controllers)
- [car_crm/src/App.jsx](../../car_crm/src/App.jsx)

## 8. API architecture

The backend exposes a layered route structure:

- /api/auth
- /api/customers
- /api/staff
- /api/jobs
- /api/job-billing
- /api/vehicles
- /api/invoice-pdf
- /api/refunds
- /api/operations
- /api/push
- /api/password-reset
- /api/tier0/\*
- /api/tier1/_, /api/tier2/_, /api/tier3/_, /api/tier4/_, /api/tier5/_, /api/tier6/_, /api/tier7/_, /api/tier8/_

Routes are mounted in [car_crm_backend/server.js](../../car_crm_backend/server.js), and many routes call authenticateToken universally before controller logic.

## 9. Response flow

The actual access path is:

Frontend UI
↓
Frontend API/service
↓
Express route
↓
authenticateToken / requirePermission / restrictTo
↓
Controller logic
↓
SQL query with company/location filters
↓
PostgreSQL model/table
↓
Response JSON
↓
Frontend display

This flow is visible in: [car_crm/src/services/api.js](../../car_crm/src/services/api.js), [car_crm_backend/server.js](../../car_crm_backend/server.js), [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js), and the controllers.

## 10. Important findings from the audit

The code confirms the following important security posture:

- Authentication is implemented and enforced via JWT.
- Some routes do enforce company_id and location_id constraints.
- A tier_permissions table exists and is used by requirePermission.
- Several endpoints have no explicit permission guard despite being sensitive.
- UI restrictions are not reliable as a security control.
- Some fallback logic grants effective full access when a permission row is missing, which broadens access automatically.
- Object-level authorization is often limited to company and location scope, not user ownership or role-specific restrictions.

## 11. Formal assessment outcome

This project has a real role model and a real tier engine, but the access model is only partially enforced. Code-confirmed enforcement is strongest for authentication and some route-level module checks, while many sensitive data endpoints rely on company/location assumptions.

The project should not be treated as fully secure without a business validation of allowable access by role and region.

NOT DETERMINABLE FROM CODEBASE — BUSINESS CONFIRMATION REQUIRED.
