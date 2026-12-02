# Banking Web Application - Exploratory & Manual QA Testing

![Status](https://img.shields.io/badge/Status-In%20Progress%20%2F%20Active%20Testing-blue)

Welcome to the Quality Assurance documentation for the Local Banking Web Application project (**ShadowBank**). This repository contains test deliverables, including exploratory scenarios, test cases execution, bug reports, and testing summary reports.

---

## Project Status
> **Note:** This testing suite is currently **Active & Under Continuous Development**. Test cases, automation integration, and defect documentation are being systematically updated.

---

## Project Overview
The objective of this project is to perform end-to-end manual, exploratory, and security testing on a full-stack Banking Web Application running in a local environment.

- **Target Features:** Authentication, User Management, Account Creation, and Transaction Operations.
- **Testing Types Covered:** Functional, Boundary Value Analysis, Negative Testing, UI/UX Validation, Session Management, and Client-Side Security.

---

## Original Source Repositories
The application architecture is divided into two separate repositories managed by the course instructor:
- **Frontend Repository:** [ShadowBank React Frontend](https://github.com/Shady1997/shadow_Bank_Frontend_React)
- **Backend Repository:** [ShadowBank RESTful API](https://github.com/Shady1997/-Mobile_Bank_API_RestFul)

---

## Repository Structure & Deliverables
- `test-cases/`: Comprehensive Test Cases covering functional, UI, and edge-case scenarios (.csv / .xlsx / Google Sheets).
- `bug-reports/`: Detailed markdown documentation of identified functional, logical, and security defects.
- `test-reports/`: Test Execution Summary Report including pass/fail metrics and coverage *(In Progress)*.

---

## Key Findings & Critical Vulnerabilities

During testing, several high-severity architectural, security, and logical issues were identified:

| ID | Title | Module | Severity |
|---|---|---|---|
| [BUG-01](bug-reports/BUG-01-CreateUser_UsernameMissingInputTrimming.md) | Username missing input trimming | Create User | Low |
| [BUG-02](bug-reports/BUG-02_Login_MissingRateLimiting.md) | Missing rate limiting | Login | High |
| [BUG-03](bug-reports/BUG-03_Login_MissingInputLengthLimit.md) | Missing input length limit | Login | Low |
| [BUG-04](bug-reports/BUG-04_Login_ClientSideAuthenticationOnly.md) | Client-side only authentication | Login | Critical |
| [BUG-05](bug-reports/BUG-05_CreateUser_RawSqlDataLeakOnServerError.md) | Raw SQL / schema leak on server error | Create User | Critical |
| [BUG-06](bug-reports/BUG-06_SearchUsers_MissingPartialSearchSupport.md) | Missing partial search support | Search Users | Low |
| [BUG-07](bug-reports/BUG-07_SearchUsers_CaseSensitiveSearchMismatch.md) | Case-sensitive search mismatch | Search Users | Low |
| [BUG-08](bug-reports/BUG-08_SearchUsers_UnhandledLeadingWhitespaces.md) | Unhandled leading whitespaces | Search Users | Low |
| [BUG-09](bug-reports/BUG-09_SearchUsers_StaleResultsPersistOnSearchError.md) | Stale results persist on search error | Search Users | Medium |
| [BUG-10](bug-reports/BUG-10_CreateUser_PasswordLengthSqlError.md) | Password length causes SQL error | Create User | High |
| [BUG-11](bug-reports/BUG-11_CreateUser_DuplicatePhoneNumberAllowed.md) | Duplicate phone number allowed | Create User | Medium |
| [BUG-12](bug-reports/BUG-12_CreateUser_FullNameAcceptsSpecialChars.md) | Full name accepts special characters | Create User | Low |
| [BUG-13](bug-reports/BUG-13_CreateUser_WeakPhoneValidation.md) | Weak phone validation | Create User | Medium |
| [BUG-14](bug-reports/BUG-14_CreateAccount_InvalidAccountNumberHandling.md) | Invalid account number handling | Create Account | Medium |
| [BUG-15](bug-reports/BUG-15_CreateAccount_MissingMandatoryCreditLimit.md) | Missing mandatory credit limit | Create Account | Medium |
| [BUG-16](bug-reports/BUG-16_CreateAccount_NegativeCreditLimitAllowed.md) | Negative credit limit allowed | Create Account | High |
| [BUG-17](bug-reports/BUG-17_Transactions_ReferenceFieldIgnored.md) | Reference field ignored | Transactions | Medium |
| [BUG-18](bug-reports/BUG-18_Transactions_SelfTransferSuccessWithoutBalanceChange.md) | Self-transfer succeeds without balance change | Transactions | Medium |
| [BUG-19](bug-reports/BUG-19_Transactions_MissingAutomaticFeeCalculation.md) | Missing automatic fee calculation | Transactions | High |

📂 **[Browse All Bug Reports Folder](./bug-reports/)** — *Check the full directory for functional, UI, and edge-case bug reports.*

---

## 🛠 Tools & Technologies Used
- **Test Management:** Google Sheets
- **Environment & Developer Tools:** Microsoft Edge DevTools, DevTools Network & Storage Tabs
- **API Testing:** Postman
- **Defect Tracking & Version Control:** Git, GitHub Issues, Markdown Documentation

---

**Tested & Documented by:** Hoda Tawfik  
**Role:** Software Quality Assurance Engineer  
**Contact:** [Email](mailto:hodaa.tawfik11@gmail.com) | [LinkedIn](https://www.linkedin.com/in/hoda-tawfik-0a4596245)
