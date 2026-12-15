# Wathiqa: Multi-Company HR & Compliance Platform

> **Status:** in development (May 2026 – present) · personal product
> **Source code:** private. This repository is a public overview of the project. It contains no code, screenshots or company data.

Wathiqa is a multi-company HR and compliance platform. One deployment serves many companies, and each company's data is kept separate from the others. It covers attendance, payroll and document-expiry tracking, with role- and branch-based access control and a full audit trail.

---

## ✨ Features

- **Multi-company support:** many companies on one platform, each with its own isolated data
- **Attendance:** recording and managing employee attendance
- **Payroll:** payroll processing for each company
- **Document-expiry tracking:** tracks employee and company documents and their expiry dates
- **Access control:** role-based and branch-based permissions, so users only see what their role and branch allow
- **Secure login:** JWT authentication with token revocation
- **Audit logging:** records who did what, and when
- **Bilingual interface:** the front end supports two languages

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django REST Framework |
| Frontend | Next.js, TypeScript (bilingual) |
| Database | PostgreSQL (schema-per-company) |
| Auth & security | JWT with token revocation, role- and branch-based access control, audit logging |
| Testing | 1,100+ automated backend tests |

---

## 🏗 Architecture

```mermaid
flowchart LR
    U[Users] --> FE[Next.js / TypeScript front end<br/>bilingual UI]
    FE -->|REST API + JWT| API[Django REST Framework API]
    API --> AUTH[Auth & access control<br/>JWT, token revocation,<br/>role + branch permissions]
    API --> MOD[Modules<br/>Attendance · Payroll · Document expiry]
    API --> AUD[Audit logging]
    MOD --> DB[(PostgreSQL)]
    AUTH --> DB
    AUD --> DB
    DB --> S1[Schema: Company A]
    DB --> S2[Schema: Company B]
    DB --> S3[Schema: Company N]
```

Each request is authenticated, checked against the user's role and branch, and then handled inside the schema of the user's own company.

---

## 🔍 Engineering Highlights

### Schema-per-company data isolation
Each company's data lives in its own PostgreSQL schema. This keeps one company's records separate from every other company at the database level, not only in application code.

### Role- and branch-based access control
Permissions depend on both the user's role and their branch, so a user can be limited to the data of the branches they work in.

### Secure authentication
JWT-based sessions with token revocation, so access can be withdrawn straight away (for example, on logout or when a user is disabled).

### Audit logging
Important actions are logged to give a clear record of changes to company data.

### Tested before it's called done
The attendance, payroll and document-expiry modules are covered by **1,100+ automated backend tests**.

---

## 🔒 About the Code

Wathiqa is a product in development, so the source code, screenshots and implementation details are kept private. I'm happy to walk through the architecture, design decisions and testing approach in an interview or technical discussion.

---

## 👤 Author

**Mohammed Adnaan**, Python Backend Developer · Dubai, UAE
[GitHub](https://github.com/MohammedAdnaanJ) · [LinkedIn](https://linkedin.com/in/mohammedadnaan14) · [Portfolio](https://mohammedadnaan.netlify.app)
