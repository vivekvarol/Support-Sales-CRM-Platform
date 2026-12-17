# Support & Sales CRM Platform

A full-stack Customer Relationship Management (CRM), technical support ticketing, subscription plan management, and quality assurance (QA) evaluation platform built with Laravel 12 and Tailwind CSS.

## What This Project Does

This platform serves as the central operational hub for a customer-facing sales and technical support organization. It unifies customer intake, device and issue diagnostics, service plan management, and post-call quality assurance into a single web application so agents, team leaders, and managers can coordinate without switching between disconnected tools.

Sales and support agents use the platform to create and search customer profiles, log device specifications and technical issues, manage active service plans (including upgrades, renewals, and modifications), and record case notes and call dispositions. Supervisors and QA evaluators use built-in evaluation scorecards to audit sales and technical support calls, track agent performance grades, and review operational and financial reports with CSV export capabilities.

To protect sensitive customer records in an operational environment, the application enforces role-based access control (RBAC), per-user IP allowlisting, obfuscated record identifiers in URLs, and comprehensive user activity logging across login and record-access events.

## Architecture

```mermaid
flowchart TD
    Client["Web Browser (Agent / Supervisor / Admin)"]
    Frontend["Blade Views + Tailwind CSS v4 + Vite / Axios"]
    Backend["Laravel 12 Application (Controllers, Middleware, RBAC, HashId)"]
    DB[("Relational Database (MySQL / SQLite)")]
    ExtMail["Email & Notification Services (SES / Postmark / Resend / Slack - Optional)"]
    ExtStorage["Object Storage (Amazon S3 / Local Disk)"]

    Client -->|"HTTPS Requests"| Frontend
    Frontend -->|"Form Submits & AJAX (Axios)"| Backend
    Backend -->|"Eloquent ORM Queries"| DB
    Backend -->|"Notifications / Alerts"| ExtMail
    Backend -->|"File & Export Storage"| ExtStorage
```

See [architecture.md](architecture.md) for component responsibilities and detailed request data flows.

## Tech Stack

| Layer | Technology | Why It Was Chosen |
| :--- | :--- | :--- |
| **Backend Framework** | Laravel 12 (`PHP ^8.2`) | Provides integrated routing, Eloquent ORM, session auth, validation, queues, and middleware in a cohesive MVC framework. |
| **Frontend & Styling** | Blade Templates, Tailwind CSS v4, Vite 6, Axios | Enables fast server-rendered UI with utility-first styling, hot-module replacement via Vite, and lightweight AJAX interactions. |
| **Database** | Relational DB (SQLite for local dev / MySQL for production) | Supports transactional integrity across customer records, plans, cases, and audit logs with zero-config local setup via SQLite. |
| **Security & ID Obfuscation** | Custom JSON RBAC, IP Allowlisting, `vinkla/hashids` | Enforces granular permission checks, restricts logins to approved IPs, and prevents sequential ID enumeration in URLs. |
| **Testing & Code Quality** | PHPUnit 11, Laravel Pint, Laravel Pail | Standardizes automated feature/unit testing, PSR-12 code formatting, and real-time log inspection. |

## Prerequisites

- **PHP** `>= 8.2` (with standard Laravel extensions: `pdo`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`)
- **Composer** `>= 2.x`
- **Node.js** `>= 18.x` and **npm**
- **Database**: SQLite (default for local development) or MySQL / MariaDB

## Local Setup

1. **Clone the repository and install dependencies**
   ```bash
   composer install
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

3. **Initialize the database**
   - For SQLite (default in `.env.example`):
     ```bash
     touch database/database.sqlite
     php artisan migrate
     ```
   - For MySQL, update `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` in `.env`, then run `php artisan migrate`.

4. **Build frontend assets and start the development server**
   - Run all local services concurrently (Laravel server, queue listener, Pail logs, and Vite dev server):
     ```bash
     composer run dev
     ```
   - Or build static assets for production:
     ```bash
     npm run build
     ```

5. **Run the test suite**
   ```bash
   composer run test
   ```

## Environment Variables

| Variable | Purpose | Example Placeholder |
| :--- | :--- | :--- |
| `APP_NAME` | Application display name | `CRM Platform` |
| `APP_ENV` | Runtime environment (`local`, `production`) | `local` |
| `APP_KEY` | Encryption key used for sessions and Hashids | `base64:YOUR_GENERATED_KEY` |
| `APP_DEBUG` | Enables detailed error pages in development | `true` |
| `APP_URL` | Base URL of the application | `http://localhost` |
| `DB_CONNECTION` | Database driver (`sqlite` or `mysql`) | `sqlite` |
| `DB_HOST` | Database server hostname | `127.0.0.1` |
| `DB_PORT` | Database server port | `3306` |
| `DB_DATABASE` | Database name or SQLite file path | `crm_database` |
| `DB_USERNAME` | Database user | `db_user` |
| `DB_PASSWORD` | Database password | `your_db_password` |
| `SESSION_DRIVER` | Session storage backend | `database` |
| `SESSION_LIFETIME` | Session timeout in minutes | `120` |
| `QUEUE_CONNECTION` | Queue backend driver | `database` |
| `CACHE_STORE` | Cache storage backend | `database` |
| `FILESYSTEM_DISK` | Default file storage disk (`local` or `s3`) | `local` |
| `MAIL_MAILER` | Mail transport driver (`log`, `smtp`, `ses`, `postmark`) | `log` |
| `AWS_ACCESS_KEY_ID` | Optional AWS credentials for S3/SES | `your_aws_key_id` |
| `AWS_SECRET_ACCESS_KEY` | Optional AWS secret for S3/SES | `your_aws_secret` |
| `AWS_DEFAULT_REGION` | AWS region | `us-east-1` |
| `AWS_BUCKET` | S3 bucket name | `your-bucket-name` |

## API & Route Overview

Most endpoints are session-authenticated web and AJAX routes defined in [routes/web.php](file:///routes/web.php), with JSON API endpoints in [routes/api.php](file:///routes/api.php).

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` / `POST` | `/login`, `/register`, `/logout` | User authentication, registration, and session termination. |
| `GET` | `/dashboard` | Main authenticated operational dashboard. |
| `GET` | `/search-crm` | Global CRM customer and ticket search interface. |
| `GET` / `POST` | `/sales`, `/save-sale`, `/sales/search` | Sales intake, customer record creation, and AJAX customer search. |
| `GET` / `POST` / `PUT` / `DELETE` | `/cases/store`, `/cases/{id}`, `/cases/{case}/update-status` | Support case creation, updates, status transitions, and deletion. |
| `POST` / `GET` / `DELETE` | `/case-notes`, `/comment`, `/issue/{id}/comments` | Case notes and issue comment threads. |
| `GET` / `PUT` | `/techsupport/{hash}`, `/techsupport/salesdetails/{hash}` | Obfuscated HashId routes for viewing and updating tech support records. |
| `GET` / `POST` / `PUT` / `DELETE` | `/plans/{crm_sales_id}`, `/plans/store`, `/plans/{id}/update` | Service plan management for customer accounts. |
| `GET` / `POST` / `PUT` / `DELETE` | `/plan-modifications/*` | Plan upgrades, renewals, and modification history tracking. |
| `POST` / `PUT` | `/api/tickets/{ticket}/product-info` | REST API endpoints to attach or update device/product details on a ticket. |
| `GET` / `POST` / `PUT` / `DELETE` | `/feedback/sales*`, `/feedback/tech*` | QA call evaluation scorecards and results for sales and tech agents. |
| `GET` | `/reports/crm`, `/reports/sales`, `/reports_tech`, `/reports/crm/export` | Operational, sales, and tech reports with CSV export. |
| `GET` / `POST` / `PUT` / `DELETE` | `/admin/users*`, `/admin/roles*`, `/activity-logs` | Admin user management, IP allowlist configuration, RBAC roles, and audit logs. |

## Project Structure

```text
├── app/            # Eloquent models, HTTP controllers, middleware, helpers, and traits
├── bootstrap/      # Laravel application bootstrapping and middleware alias configuration
├── config/         # Framework, database, session, mail, and third-party service configs
├── database/       # Schema migrations, model factories, and seeders
├── docs/           # Architecture documentation and Architecture Decision Records (ADRs)
├── public/         # Web server entry point (index.php) and compiled public assets
├── resources/      # Blade templates, Tailwind CSS stylesheets, and JS entry points
├── routes/         # Web, API, and console route definitions
├── storage/        # Application logs, compiled views, cache, and local uploads
└── tests/          # PHPUnit feature and unit test suites
```

## Design Decisions

Key architectural decisions are documented as Architecture Decision Records (ADRs) in `adr/`:

- [ADR-0001: Laravel Monolith Architecture](adr/ADR-0001-laravel-monolith-architecture.md)
- [ADR-0002: JSON-Based RBAC and IP Allowlisting](adr/ADR-0002-json-rbac-and-ip-allowlisting.md)
- [ADR-0003: HashId URL Obfuscation for Customer Records](adr/ADR-0003-hashid-url-obfuscation.md)
- [ADR-0004: Database-Backed Sessions, Cache, and Queues](adr/ADR-0004-database-backed-sessions-and-queues.md)

## License

All rights reserved.
