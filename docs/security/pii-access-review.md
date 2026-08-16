# PII Access Review

## 1. PII fields in scope

The application clearly handles and returns the following PII fields:

- name
- email
- phone/mobile
- address
- customer relationship data
- employee personal data
- profile metadata

Evidence:

- [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js)
- [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js)
- [car_crm_backend/controllers/authController.js](../../car_crm_backend/controllers/authController.js)

## 2. Customer PII exposure

Customer PII is returned in customer listings and single-record reads.

Examples:

- name
- email
- phone
- vehicle records
- job history and customer linkage

The listing endpoint [car_crm_backend/controllers/customersController.js](../../car_crm_backend/controllers/customersController.js) returns a full customer payload without a clear user-by-user restriction beyond company_id and location scope.

## 3. Employee PII exposure

Staff endpoints return user profile fields and employee records.

Example fields from [car_crm_backend/controllers/staffController.js](../../car_crm_backend/controllers/staffController.js):

- first_name
- last_name
- email
- mobile
- role
- status
- tier_level
- user_id
- sometimes wage fields

Compensation is partially redacted for some tiers, but this is not a full data minimization strategy, and database-level filtering is not the primary control.

## 4. Auth PII exposure

The auth workflow stores user profile information in localStorage and frontend React state.

Evidence:

- [car_crm/src/contexts/AuthContext.jsx](../../car_crm/src/contexts/AuthContext.jsx)
- [car_crm/src/services/api.js](../../car_crm/src/services/api.js)

This means user identities and tier metadata are browser-visible after login, which is expected for auth but should be treated as user-sensitive data in the browser.

## 5. PII read/write/delete exposure

| Data Element             | Tier                   | Read                                        | Write                               | Delete                 | Current Enforcement            | Gap                                           |
| ------------------------ | ---------------------- | ------------------------------------------- | ----------------------------------- | ---------------------- | ------------------------------ | --------------------------------------------- |
| User email               | any authenticated user | Yes, for own profile and some company staff | limited                             | limited                | JWT + active state             | Company staff can see broader user email data |
| Customer name/phone      | company-scoped users   | Yes                                         | yes for create/update in controller | route dependent        | company/location filter        | not user-owned / department-specific          |
| Staff profile            | company-scoped users   | Yes                                         | yes in catalog                      | route dependent        | role checks plus status helper | broad access in same company                  |
| Address / contact fields | company-scoped users   | Yes                                         | yes                                 | not clearly restricted | company/location filter        | no object-level policy                        |

## 6. Findings

- PII is returned in listing APIs, not only in narrow record-detail endpoints.
- Frontend-only hiding is not a meaningful security control.
- No clear ownership-scoped PII enforcement is visible for general customer or staff reads.
- Some read restrictions exist through company and location filters, but these are not equivalent to least privilege.

## 7. Business confirmation required

The repository does not define which tiers should read customer PII, which tiers should access employee contact data, or when a manager may see cross-location records.

NOT DETERMINABLE FROM CODEBASE — BUSINESS CONFIRMATION REQUIRED.
