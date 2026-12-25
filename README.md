![Ameer-e-Milat Traders — Business Management System](assets/project-banner.png)

# Ameer-e-Milat Traders

A full-stack business management application for agricultural and livestock supply businesses. It brings inventory, sales, purchases, customer accounts and financial reporting into one workspace, reducing the need for manual bookkeeping.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**Status:** Local release verified · Production deployment planned

## Application preview

The following screenshots show the actual application running locally with test data. They do not represent real business performance.

### Dashboard

![Business dashboard](assets/02-dashboard.png)

### Inventory and stock management

![Inventory management](assets/04-inventory.png)

### Sales and billing

![Sales management](assets/05-sales.png)

![Sales invoice](assets/12-sales-invoice.png)

### Financial reporting

![Financial analytics](assets/09-analytics.png)

[View the complete application gallery →](assets/README.md)

## What the system does

| Business operations | Accounting and reporting |
| --- | --- |
| Product catalogue and batch-based stock management | FIFO inventory costing |
| Sales, purchases and returns | Double-entry bookkeeping |
| Customer and supplier management | Customer and supplier ledgers |
| Bilingual invoices and receipt image sharing | Cashbook, payments and expenses |
| Stock adjustments and transaction history | Financial periods, dashboards and reports |

## Engineering approach

- Modular frontend and backend with a REST API and relational database.
- Responsive, installable Progressive Web App (PWA), with protected offline workflows and synchronization for supported operations.
- Authentication, role-based access control, validation and audit logging.
- Automated inventory and accounting calculations.
- Encrypted database backup and recovery workflow.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Navigation and state | React Router, Zustand, TanStack Query |
| Backend | Node.js, NestJS, REST API |
| Data | MySQL, Prisma ORM |
| Application delivery | PWA, service worker |
| Testing | Jest, Node.js Test Runner |
| Development | Git, GitHub, VS Code |

## Architecture

```mermaid
flowchart LR
    U[Business users] --> F[React PWA]
    F <--> O[Protected offline workspace]
    F <--> A[NestJS REST API]
    A --> B[Business logic]
    B --> P[Prisma ORM]
    P <--> D[(MySQL)]
    D --> E[Encrypted backup and recovery]
```

## Verification and release

The local development and release workflow included automated tests, functional checks, database migration checks and backup recovery rehearsals.

| Local release evidence | Result |
| --- | --- |
| Reported backend unit tests | 233 passed |
| Reported end-to-end tests | 37 passed |
| Reported additional automated tests | 23 passed |
| Reported database tables | 58 |
| Database migrations | 7 |
| Packaged release files verified byte-for-byte | 240 |
| Release integrity | SHA-256 checksum generated |

Test counts are the recorded local results from the earlier project documentation, not a new independent test run. Overdue-payment and offline-synchronization alerts are not enabled in this release. Production deployment, server-side security and performance checks, scheduled backups, physical-device testing and live business acceptance are still pending. The public showcase is not a downloadable application release.

## Repository scope

This repository is a documentation and visual showcase. Proprietary application source code, private configuration, credentials, customer records and database backups are not distributed here.

## Developer

**Rana Muhammad Ali** — Software Engineering student and full-stack developer.

[GitHub](https://github.com/ranamuhammadali378-sys) · [LinkedIn](https://www.linkedin.com/in/rana-muhammad-ali/) · [Portfolio](https://rana-ali-portfolio.vercel.app/)

---
*Your trust, our resolve.*
