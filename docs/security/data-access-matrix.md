# Data Access Matrix

## 1. Matrix summary

This matrix summarizes observed access levels based on actual code enforcement, not UI assumptions.

| Role/Tier    | PII                         | Customer Data               | Lead Data           | Dealer Data         | Sales Data          | Financial Data                                 | Profit/Margin                     | Pricing             | Commission          | Reports             | Employee Data                | Management Data     | Internal Notes      | Sensitive Operational Data |
| ------------ | --------------------------- | --------------------------- | ------------------- | ------------------- | ------------------- | ---------------------------------------------- | --------------------------------- | ------------------- | ------------------- | ------------------- | ---------------------------- | ------------------- | ------------------- | -------------------------- |
| Tier 0       | FULL                        | FULL                        | FULL                | FULL                | FULL                | FULL                                           | FULL                              | FULL                | FULL                | FULL                | FULL                         | FULL                | FULL                | FULL                       |
| Tier 1       | FULL within company         | FULL within company         | FULL within company | FULL within company | FULL within company | FULL within company                            | FULL within company               | FULL within company | FULL within company | FULL within company | FULL within company          | FULL within company | FULL within company | FULL within company        |
| Tier 1A / 11 | FULL within company         | FULL within company         | FULL within company | FULL within company | FULL within company | FULL within company                            | FULL within company               | FULL within company | FULL within company | FULL within company | FULL within company          | FULL within company | FULL within company | FULL within company        |
| Tier 2       | PARTIAL / company           | PARTIAL / company           | PARTIAL / company   | UNKNOWN             | READ ONLY / company | READ ONLY / company, not consistently enforced | UNKNOWN / may expose in analytics | PARTIAL             | UNKNOWN             | READ ONLY / company | PARTIAL                      | PARTIAL             | UNKNOWN             | PARTIAL                    |
| Tier 3       | TEAM / location             | TEAM / location             | TEAM / location     | UNKNOWN             | TEAM / location     | TEAM / location                                | UNKNOWN                           | TEAM / location     | UNKNOWN             | TEAM / location     | TEAM / location              | TEAM / location     | UNKNOWN             | TEAM / location            |
| Tier 4       | OWN + location              | OWN + location              | OWN + location      | UNKNOWN             | OWN + location      | NO ACCESS / maybe hidden UI                    | NO ACCESS                         | NO ACCESS           | NO ACCESS           | NO ACCESS           | READ/UPDATE own profile only | NO ACCESS           | NO ACCESS           | limited                    |
| Tier 5       | OWN records only            | LIMITED                     | UNKNOWN             | UNKNOWN             | NO ACCESS           | NO ACCESS                                      | NO ACCESS                         | NO ACCESS           | NO ACCESS           | NO ACCESS           | OWN records only             | NO ACCESS           | NO ACCESS           | assigned jobs only         |
| Tier 6       | TEAM / warehouse            | TEAM / warehouse            | UNKNOWN             | UNKNOWN             | UNKNOWN             | PARTIAL                                        | UNKNOWN                           | PARTIAL             | UNKNOWN             | PARTIAL             | PARTIAL                      | PARTIAL             | UNKNOWN             | PARTIAL                    |
| Tier 7       | READ ONLY assigned location | READ ONLY assigned location | UNKNOWN             | UNKNOWN             | UNKNOWN             | NO ACCESS                                      | NO ACCESS                         | READ ONLY           | UNKNOWN             | NO ACCESS           | LIMITED                      | NO ACCESS           | NO ACCESS           | assigned jobs only         |
| Tier 8       | OWN / assigned jobs         | OWN / assigned jobs         | UNKNOWN             | UNKNOWN             | UNKNOWN             | NO ACCESS                                      | NO ACCESS                         | NO ACCESS           | NO ACCESS           | NO ACCESS           | OWN profile only             | NO ACCESS           | NO ACCESS           | assigned jobs only         |

## 2. Access interpretation

The matrix is based on actual code behavior:

- stringently restricted route guards for some modules
- default company/location filtering for many listing endpoints
- inconsistent object-level enforcement for records beyond the current company/location
- UI hidden fields should not be treated as secure restrictions

## 3. Important caveat

This project does not provide a single canonical policy document covering cross-role restrictions for every data category. Therefore, some access assignments are marked as UNKNOWN or PARTIAL where the code does not make the rule explicit.

NOT DETERMINABLE FROM CODEBASE — BUSINESS CONFIRMATION REQUIRED.
