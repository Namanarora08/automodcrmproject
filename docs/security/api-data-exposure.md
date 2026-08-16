# API Data Exposure Audit

## 1. Auth APIs

### GET /api/auth/profile

AUTH: Required
ROLE: any authenticated user
QUERY RESTRICTION: loaded by user id from users
FIELDS RETURNED: name, email, phone, tier_level, company_id, location_id, isFranchiseStaff, franchiseLocationId
SENSITIVE DATA: PII + auth-related identity
RISK: sensitive identity in localStorage and frontend state
ACTUAL ENFORCEMENT: JWT token and active-status check in [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js) and [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)

### POST /api/auth/login

AUTH: Not required
ROLE: any valid user
FIELDS RETURNED: accessToken, refreshToken, user profile
SENSITIVE DATA: auth credentials and profile data
RISK: token stored in browser localStorage
ACTUAL ENFORCEMENT: password verification and lockout logic in [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)

## 2. Customer APIs

### GET /api/customers

AUTH: Required
ROLE: any authenticated company member
QUERY RESTRICTION: filters by company_id and possibly franchise location
FIELDS RETURNED: name, phone, email, behaviors, jobs, vehicles
SENSITIVE DATA: PII + customer relationship data + vehicle ownership
RISK: broad company-scoped PII exposure; no per-user ownership filter in the listing endpoint
ACTUAL ENFORCEMENT: limited by company_id and location scope in [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)

### GET /api/customers/:id

AUTH: Required
ROLE: any authenticated user within same company/location scope
QUERY RESTRICTION: id + company_id + franchise location scope
FIELDS RETURNED: full customer record plus jobs and vehicles
SENSITIVE DATA: PII + customer service records + vehicle data
RISK: IDOR risk if user can guess another customer id within company scope; object-level authorization not implemented beyond company/location
ACTUAL ENFORCEMENT: query filters by id plus company and location in [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)

## 3. Staff APIs

### GET /api/staff

AUTH: Required
ROLE: all authenticated users within company scope
QUERY RESTRICTION: company_id and location scope
FIELDS RETURNED: full staff profile including contact details, salary-related fields unless redacted
SENSITIVE DATA: employee PII + compensation data
RISK: broad employee disclosure; some wage fields redacted in list logic but not all fields are filtered at the database level
ACTUAL ENFORCEMENT: [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js)

## 4. Jobs APIs

### GET /api/jobs

AUTH: Required
ROLE: any authenticated user within company/location scope
QUERY RESTRICTION: company_id + location scope
FIELDS RETURNED: job_id, customer name, phone, email, vehicle, stages, services, delays, billing metadata
SENSITIVE DATA: customer PII + business operations + potential financial summary
RISK: broad operational data exposure and customer contact exposure
ACTUAL ENFORCEMENT: company/location scoping in [car_crm_backend/controllers/jobsController.js](../../car_crm_backend/controllers/jobsController.js)

### GET /api/jobs/:id

AUTH: Required
ROLE: same company/location scope
QUERY RESTRICTION: id + company_id + location scope
FIELDS RETURNED: detailed job and customer contact info
SENSITIVE DATA: PII + job data + financial summary + customer details
RISK: object-level access is limited to company/location, not specific user assignment
ACTUAL ENFORCEMENT: [car_crm_backend/controllers/jobsController.js](../../car_crm_backend/controllers/jobsController.js)

## 5. Vehicle APIs

### GET /api/vehicles

AUTH: Required
ROLE: authenticated company member
QUERY RESTRICTION: company_id + location scope
FIELDS RETURNED: vehicle details, VIN, customer info embed
SENSITIVE DATA: vehicle ownership + customer linkage
RISK: vehicle privacy exposure, especially when customer name and contact are embedded
ACTUAL ENFORCEMENT: [car_crm_backend/controllers/vehiclesController.js](../../car_crm_backend/controllers/vehiclesController.js)

## 6. Billing and finance APIs

### POST /api/job-billing/create

AUTH: Required
ROLE: any authenticated user if route is accessible
QUERY RESTRICTION: companyId from req.user
FIELDS RETURNED: invoice creation and payment records
SENSITIVE DATA: financial totals, tax, payment records, payment method, job revenue
RISK: financial mutation by any authenticated user with company access; role enforcement is not evident at route boundary
ACTUAL ENFORCEMENT: route-level auth only in [car_crm_backend/routes/jobBilling.js](../../car_crm_backend/routes/jobBilling.js); controller logic does not show role checks beyond company scope

### GET /api/job-billing/job/:job_id

AUTH: Required
ROLE: same company scope
FIELDS RETURNED: invoice and payment details
SENSITIVE DATA: billing and payments
RISK: exposure of invoice and payment data to any authorized user with same company scope
ACTUAL ENFORCEMENT: controller checks not clearly role-specific

## 7. Reporting APIs

The reporting and analytics endpoints are routed under tier1 report routes and analytics routes.

Examples:

- /api/tier1/reports
- /api/tier1/analytics/dashboard
- /api/tier1/analytics/revenue

These are authorized using requirePermission and should be read with caution. The risk depends on whether company-scoped tier data is broader than intended.

## 8. API exposure conclusion

The strongest consistent pattern is:

- authenticated user
- same company
- same location when franchise-scoped
- not necessarily same ownership, same department, or same role

This creates broad exposure of sensitive data to any user who can authenticate to the same company.
