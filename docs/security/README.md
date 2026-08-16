# Automod Data Access Review

This package documents the code-level security and authorization review for the Automod/Car CRM project.

## Scope

This review is based on a static analysis of the code in:

- [car_crm](../../car_crm)
- [car_crm_backend](../../car_crm_backend)

The review covers:

- architecture and routing
- auth and token validation
- role and tier model
- database access restrictions
- PII and financial data exposure
- frontend-only restrictions vs server-enforced controls
- object-level authorization risks
- formal business review template

## Primary evidence

The most important implementation references are:

- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/routes/auth.js](../../car_crm_backend/routes/auth.js)
- [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)
- [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js)
- [car_crm_backend/controllers/jobsController.js](../../car_crm_backend/controllers/jobsController.js)
- [car_crm_backend/controllers/vehiclesController.js](../../car_crm_backend/controllers/vehiclesController.js)
- [car_crm_backend/controllers/jobBillingController.js](../../car_crm_backend/controllers/jobBillingController.js)
- [car_crm_backend/routes/customers.js](../../car_crm_backend/routes/customers.js)
- [car_crm_backend/routes/staff.js](../../car_crm_backend/routes/staff.js)
- [car_crm_backend/routes/jobs.js](../../car_crm_backend/routes/jobs.js)
- [car_crm_backend/routes/vehicles.js](../../car_crm_backend/routes/vehicles.js)
- [car_crm_backend/routes/jobBilling.js](../../car_crm_backend/routes/jobBilling.js)
- [car_crm_backend/controllers/tier0/tierPermissionsController.js](../../car_crm_backend/controllers/tier0/tierPermissionsController.js)
- [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)
- [car_crm/src/App.jsx](../../car_crm/src/App.jsx)
- [car_crm/src/contexts/AuthContext.jsx](../../car_crm/src/contexts/AuthContext.jsx)
- [car_crm/src/components/ProtectedRoute.jsx](../../car_crm/src/components/ProtectedRoute.jsx)
- [car_crm/src/services/api.js](../../car_crm/src/services/api.js)

## Security review status

This is a static code review and documentation exercise. It does not modify application code.

## How to use this documentation

- Developers: start with [security-architecture.md](security-architecture.md) and [roles-and-permissions.md](roles-and-permissions.md).
- Security reviewers: review [security-gaps.md](security-gaps.md), [idor-object-authorization-review.md](idor-object-authorization-review.md), and [api-data-exposure.md](api-data-exposure.md).
- Business owners: complete [data-access-review.md](data-access-review.md) and confirm missing policy decisions.
- Diagram readers: see [diagrams](diagrams).

## Executive summary

The codebase does implement authentication and a tier-based permission model, but several access restrictions are not enforced consistently at the route/controller layer. In practice, many endpoints rely on company or location scoping rather than explicit user ownership, role, or module permission enforcement. Some UI restrictions appear to hide sensitive data, but the backend often still returns the same data to any authenticated company member in the same company scope. This creates a real risk of overexposure, especially around customer PII, employee records, vehicle data, and financial data.

## Business policy note

Where the repository does not define a business policy, this review explicitly marks the decision as:

- NOT DETERMINABLE FROM CODEBASE — BUSINESS CONFIRMATION REQUIRED.

## Document index

- [security-architecture.md](security-architecture.md)
- [roles-and-permissions.md](roles-and-permissions.md)
- [data-classification.md](data-classification.md)
- [data-access-matrix.md](data-access-matrix.md)
- [api-data-exposure.md](api-data-exposure.md)
- [pii-access-review.md](pii-access-review.md)
- [financial-data-access.md](financial-data-access.md)
- [database-access-review.md](database-access-review.md)
- [frontend-exposure-review.md](frontend-exposure-review.md)
- [idor-object-authorization-review.md](idor-object-authorization-review.md)
- [security-gaps.md](security-gaps.md)
- [debugging-security-issues.md](debugging-security-issues.md)
- [data-access-review.md](data-access-review.md)

## Diagrams

- [diagrams/authorization-flow.md](diagrams/authorization-flow.md)
- [diagrams/data-access-flow.md](diagrams/data-access-flow.md)
- [diagrams/pii-flow.md](diagrams/pii-flow.md)
- [diagrams/financial-data-flow.md](diagrams/financial-data-flow.md)
- [diagrams/role-hierarchy.md](diagrams/role-hierarchy.md)
