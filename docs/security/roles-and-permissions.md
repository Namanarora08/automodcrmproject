# Roles and Permissions

## 1. Role inventory

This table distinguishes code-defined roles from UI-intended roles and policy gaps.

| Role/Tier                 | Where Defined                                                                                                                                                                              | Backend Enforcement                                           | Frontend Enforcement            | Permissions Found                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------- |
| Tier 0 / Super Admin      | [car_crm_backend/server.js](../../car_crm_backend/server.js), [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js) | Yes, global permissions in table plus route protections       | Yes, separate system admin UI   | Full system access                                                                |
| Tier 1 / Company Admin    | [cars...](../../car_crm_backend/extra_notes/notes/TIER_SYSTEM_GUIDE.md)                                                                                                                    | Partially via requirePermission and company restriction       | Yes, admin dashboard and routes | Broad CRUD across company                                                         |
| Tier 1A / 11              | [car_crm_backend/server.js](../../car_crm_backend/server.js)                                                                                                                               | Partially, special case in middleware                         | Yes, Tier 1A UI pages exist     | Treated as admin-like in code                                                     |
| Tier 2 / Area Manager     | [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)                                                               | Mixed; some module checks and location/company filtering      | Yes                             | Cross-location access, read-only financials implied but not consistently enforced |
| Tier 3 / Store Manager    | [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)                                                               | Mixed; location-scoped in many controllers                    | Yes                             | Assigned-store scope                                                              |
| Tier 4 / Sales Rep        | same as above                                                                                                                                                                              | Mixed                                                         | Yes                             | job/customer creation, own-location access                                        |
| Tier 5 / Operations Staff | same as above                                                                                                                                                                              | Mixed                                                         | Yes                             | assigned jobs, attendance                                                         |
| Tier 6 / Store Owner      | [car_crm_backend/server.js](../../car_crm_backend/server.js)                                                                                                                               | Some inventory owner logic; route restrictions via restrictTo | Yes                             | warehouse/inventory permissions                                                   |
| Tier 7 / Command Station  | [car_crm_backend/server.js](../../car_crm_backend/server.js)                                                                                                                               | Mixed; some read-only job display logic                       | Yes                             | read-only jobs/services                                                           |
| Tier 8 / Driver / SKH     | [car_crm_backend/server.js](../../car_crm_backend/server.js)                                                                                                                               | Mixed                                                         | Yes                             | assigned jobs and attendance                                                      |

## 2. Role model evidence

The code confirms the roles through several sources:

- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js)
- [car_crm_backend/server.js](../../car_crm_backend/server.js)
- [car_crm_backend/extra_notes/notes/TIER_SYSTEM_GUIDE.md](../../car_crm_backend/extra_notes/notes/TIER_SYSTEM_GUIDE.md)

The following tier names appear in the actual runtime insertion logic:

- Super Admin (T0)
- Company Admin (T1)
- Area Manager (T2)
- Store Manager (T3)
- Sales Rep (T4)
- Operations Staff (T5)
- Store Owner (T6)
- Tier 1A (T1A, tier 11)
- Command Station (T7)
- Driver (T8)

## 3. Permission table

The permission system is centered on tier_permissions.

Evidence:

- [car_crm_backend/controllers/tier0/tierPermissionsController.js](../../car_crm_backend/controllers/tier0/tierPermissionsController.js)
- [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)
- [car_crm_backend/extra_notes/sql-free/database_schema_with_tiers.sql](../../car_crm_backend/extra_notes/sql-free/database_schema_with_tiers.sql)

The table stores:

- tier_level
- company_id
- module
- can_create
- can_read
- can_update
- can_delete
- additional_restrictions

## 4. Code-confirmed vs implied roles

### Code-confirmed

The following roles are clearly present in the actual codebase and database bootstrapping:

- Tier 0
- Tier 1
- Tier 2
- Tier 3
- Tier 4
- Tier 5
- Tier 6
- Tier 7
- Tier 8
- Tier 11 (Tier 1A)

### UI-implied roles

The frontend route tree in [car_crm/src/App.jsx](../../car_crm/src/App.jsx) strongly implies separate dashboards for tiers 1-8 and Tier 0. This is consistent with the backend but the route protection is not a complete authorization guarantee because the backend may still expose data to any authorized member within the company scope.

### Configuration-defined roles

The onboarding and tiers insertion logic define the roles as default entries. See [car_crm_backend/controllers/tier0/onboardingController.js](../../car_crm_backend/controllers/tier0/onboardingController.js).

### Intended but not truly enforced

Several role boundaries are described in docs and comments but are not consistently enforced as server-side checks. Examples include:

- financial read-only for Tier 2 or Tier 3
- own-record-only restrictions for staff and job data
- region and department restrictions described in docs but not consistently encoded in query filters
- manager-only access to customer or financial dashboards

## 5. Critical permission logic in code

The middleware has fallback permission logic that grants broad access when no explicit permission row exists.

Evidence: [car_crm_backend/middleware/auth.js](../../car_crm_backend/middleware/auth.js)

This means a missing row in tier_permissions can automatically grant a module-level access pattern based on tier and module. This is not equivalent to a role policy review and can obscure actual authorization decisions.

## 6. Security conclusion

The project has a real role system but the effective access model depends heavily on:

- company_id scoping
- location_id scoping
- whether permission rows exist
- whether UI route assumptions match backend enforcement

It should be treated as partially enforced authorization rather than a complete least-privilege model.

BUSINESS DECISION REQUIRED: Which tiers should access cross-location, financial, and management report data?
