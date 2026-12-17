# ADR-0001: Laravel Monolith Architecture with Blade and Vite

## Status
Accepted

## Context
The platform needed to unify sales intake, technical support case tracking, subscription plan management, QA call evaluations, and operational reporting into one cohesive internal tool. Building and maintaining separate frontend SPA and backend API repositories would increase deployment complexity and slow down iteration on form-heavy operational workflows.

## Decision Drivers
- Rapid development of data-dense internal forms, tables, and role-gated views
- Unified routing, validation, session authentication, and database transactions
- Minimal operational overhead for hosting on standard PHP environments

## Considered Options
- Decoupled SPA frontend (e.g., React/Vue) consuming a standalone REST/GraphQL API
- Server-rendered Laravel 12 monolith using Blade templates, Tailwind CSS v4, Vite, and targeted Axios AJAX calls

## Decision
The team chose a Laravel 12 monolith (`PHP ^8.2`) with server-rendered Blade views, Tailwind CSS v4 bundled via Vite 6, and Axios for asynchronous search and inline updates.

## Consequences
### Positive
- Single codebase, single deployment artifact, and shared validation/authorization logic between views and controllers.
- Fast initial page loads and straightforward CSRF/session handling without token-refresh complexity.
### Negative / Trade-offs
- Tight coupling between backend controllers and Blade templates makes building a separate native mobile client or third-party frontend require additional API endpoints in `routes/api.php`.
