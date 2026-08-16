# Car CRM Security and Data Access Review

This document is a company-facing review of what the current system is allowing in terms of access to customer data, employee data, business information, and financial numbers. This is based on a read-only review of the current code and not a live security test.

The purpose is not to claim wrongdoing or blame anyone. It is to help the business clearly understand what the system currently exposes, who can probably see it, and where the risk is.

---

## 1) What we looked at

We reviewed the frontend and backend code to understand:

- how users log in
- how roles and permission levels are assigned
- what data is returned by APIs
- whether access is restricted by company, location, job, or user
- whether the frontend hides information but the backend still exposes it
- whether business data, customer information, staff details, and finance numbers are protected in a proper way

We did not change code or run anything that modifies the application. This is a static review only.

---

## 2) Simple summary

The current setup does have some protection in place, but it is not strong enough to say the business data is fully locked down.

The biggest issue is that a lot of access is based on broad rules like:

- company ID
- location ID
- user tier
- module permission

That means two people in the same company could end up seeing more information than they should if the system is not carefully designed.

In plain terms:

- the app protects some screens in the frontend,
- but the backend is still the real authority,
- and many backend queries are not tightly limited to the exact person, team, branch, department, or ownership model the business likely expects.

---

## 3) What data is currently exposed

### Customer information

The code includes customer records with details such as:

- customer names
- phone numbers
- email addresses
- vehicle information
- job history
- connected records

This is exposed in the customer and jobs APIs. In some places, customer phone and email are also embedded directly inside job records, which makes the data easier to access in bulk.

This is a real risk because customer contact information is sensitive and should usually only be visible to the people who need it for a specific business reason.

### Staff information

The staff API returns employee details like:

- names
- contact details
- likely location and role-related data
- possibly finance-related employee information depending on the fields returned

Some parts of the UI hide information, but that does not mean the backend is fully protected. If someone can call the API directly or a role is too broad, the data can still be exposed.

### Vehicle information

Vehicle records can include:

- plates
- VINs
- model details
- customer linkage
- branch/location information

A vehicle search can also return customer identity data, which means a person searching for a vehicle could end up seeing customer details too.

### Business operations data

Job records include operational details such as:

- job status
- details
- services
- stages
- customer contact information
- progress and timing data

This is useful for operations, but it means a wide audience can see more than only the job owners or assigned team members.

### Finance and numbers

The finance and reporting APIs include:

- revenue totals
- invoice information
- payment status
- job cost or billing data
- margin and performance numbers
- report data

These numbers are business-sensitive. They should usually be limited to finance, management, or clearly approved teams. The code shows they are often grouped by company or location, which is broader than many businesses would want.

### Admin and user metadata

The admin side includes user-role and permission information. This is sensitive because it tells a person who has access to which parts of the system.

If overexposed, this can create a serious risk around privilege escalation, role misuse, or access creep.

---

## 4) The main problem: access is too broad in some places

The system uses a mix of checks such as:

- user is logged in
- user has a role
- user has permission for a module
- user belongs to a company
- user belongs to a location

These are good basics, but they are not always enough for real business protection.

The main weakness is that many screens and APIs are limited only by:

- company
- location
- role group

This means the code is often not checking whether the person is actually the owner of the record, the assigned staff member, the correct department, the correct branch, or the correct team.

This creates a risk of:

- someone seeing customer data they should not see
- managers seeing data from other branches or teams
- sales users seeing more job or customer data than their work requires
- finance data becoming more visible than intended
- staff details being exposed outside a need-to-know group

---

## 5) Why the frontend is not enough

The frontend does hide some pages and fields, but that is not the same as real access control.

A user can still:

- open the browser dev tools
- inspect network calls
- copy the API request
- call the backend directly
- try to fetch records by ID or by a search value

So if the backend allows it, the frontend hiding is not a proper security control.

This is important because a lot of the protection in the app is UI-level, while the real authority is the backend.

---

## 6) The biggest security concerns found

### 1. Sensitive customer data is exposed through the API

The customer and jobs APIs return contact information and customer job records. If a user has broad company access, they may be able to view customer contact details that should be limited to a selected team or function.

### 2. Staff records are at risk even though some data is hidden in the UI

The backend stores and returns staff data in a way that is wider than a simple “front-end only” restriction. This is a classic case where the UI hides the data, but the backend may still expose it if permissions are broad enough.

### 3. Finance numbers may be visible too widely

The billing and report endpoints can expose revenue, payment status, totals, job cost data, and other finance information. These should be tightly restricted to a specific type of user and should not simply be available to anyone within a company.

### 4. Vehicle and plate searches can expose more than they should

Vehicle search results may include both the vehicle and the linked customer identity. This is a direct way of connecting a person with their vehicle and contact data.

### 5. Browser token storage is a real risk

The frontend stores access tokens in the browser. That makes it easier for a malicious script, browser issue, or stolen machine to misuse the session.

### 6. Permission fallback may over-grant access

There is logic in the auth layer that can grant access if no permission row exists. That is risky because missing permissions can accidentally act like broad access instead of denying access.

### 7. Business data is not always limited by ownership or team

A lot of the system checks only the company or location. It does not consistently check:

- owner
- assigned user
- branch
- department
- team
- region
- business relationship

This matters because a user may be able to see records simply because they are in the same company, even when they should not be allowed to.

---

## 7) What this means in simple business terms

If the business expects these rules, then the current code does not always follow them:

- Salesperson should only see their own customers
- Manager should only see their team or branch
- Staff records should only be visible to HR, management, or approved users
- Finance users should only see finance numbers
- Operations users should only see jobs they are assigned to
- Customer data should not become accessible just because the user is in the same company

The current code often falls short of those expectations because the system is mostly using broad company and location filters instead of stronger, more exact business rules.

---

## 8) The practical risk by tier

This is the most useful part for a business review. The current code suggests the following pattern:

### Tier 0 / Super Admin

This tier likely has broad access to almost everything in the system, including customer data, staff data, reports, and admin tools. This may be intentional for a system owner, but the business should still confirm what is actually required.

### Tier 1 / Company Admin

This tier likely has large company-wide visibility, and in practice it may be close to full company access.

### Tier 2 / Manager-level users

This level may be able to view team or company-level business data and some employee/customer information, depending on permissions.

### Tier 3 / Store Manager

This tier may see location-specific operations and records, but there is still a chance the access is wider than intended.

### Tier 4 / Sales and operational roles

These users may have access to customer and job information relevant to their work, but the system should carefully define whether they can see contacts, notes, or financial dependencies.

### Tier 5 / Operations staff

This tier is likely intended to access job and assigned operational records only, not all customer or finance information.

### Tier 6 / Inventory or warehouse roles

This tier may need product, stock, or warehouse-related access, but the business should confirm whether they should see customer or finance information linked to those records.

### Tier 7 / Command station or read-only roles

This tier should likely be limited to selected operational visibility and should not be exposed to customer personal details or finance records.

### Tier 8 / Driver or field-user roles

These users should normally only see their assigned jobs and related work, not broad company customer data or finance records.

---

## 9) Biggest takeaway

The project does not appear to be a full least-privilege system.

It has real authentication and some role-based checks, but the data is still too often controlled by broad company and location scopes rather than more exact access rules.

In practical terms, this means:

- some sensitive business data is likely visible to more users than intended
- customer contact data can be exposed through jobs and vehicle searches
- staff data may be overly exposed
- finance numbers may be too broadly visible
- browser token storage is a real risk
- access control depends heavily on configuration and permission setup

This is not a small issue, but it is also not necessarily an intentional loophole. It is more likely a system design gap: a lot of the data is protected only by broad role scope instead of exact business ownership and need-to-know rules.

---

## 10) Recommended next step for the business

The business should do a formal review and approve the maximum allowed access per tier for:

- customer PII
- staff data
- vehicle data
- job data
- finance numbers
- reports and exports
- admin and user management data

A good rule is this:

- if the person does not need it to do their job, they should not be able to see it
- if the data is not tied to their department, role, or task, it should be blocked
- if the system cannot clearly prove the rule, it should be treated as a risk

---

## 11) Sign-off section for business owners

This section should be completed by the business owner before making final access decisions.

### Review status

- Review completed by: ********\_\_\_\_********
- Date: ********\_\_\_\_********
- Business owner: ********\_\_\_\_********
- Approved by: ********\_\_\_\_********

### Business decision record

| Data type            | Allowed for Tier 0 | Allowed for Tier 1 | Allowed for Tier 2 | Allowed for Tier 3 | Allowed for Tier 4 | Allowed for Tier 5 | Allowed for Tier 6 | Allowed for Tier 7 | Allowed for Tier 8 |
| -------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| Customer PII         |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Staff PII            |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Vehicle data         |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Job/customer contact |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Finance totals       |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Reports and exports  |                    |                    |                    |                    |                    |                    |                    |                    |                    |
| Admin access         |                    |                    |                    |                    |                    |                    |                    |                    |                    |

### Final approval statement

I confirm that the above access rules reflect the actual business requirement for each role and that the data listed above should be restricted to the approved users only.

Signature: ********\_\_\_\_********
Date: ********\_\_\_\_********

---

## 12) Final statement

This review is intended to give the business a realistic view of what the current system is likely allowing today. It is not a blame document and not a claim that the system is intentionally malicious. It is a practical risk review aimed at making sure the right people can see the right information and nobody gets access beyond their business requirement.

The most important action now is to decide what access is truly needed per role and then tighten the backend rules to match that business policy.
