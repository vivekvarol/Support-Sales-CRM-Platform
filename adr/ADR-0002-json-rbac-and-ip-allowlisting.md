# ADR-0002: JSON-Based Role Permissions and Per-User IP Allowlisting

## Status
Accepted

## Context
The platform handles sensitive customer contact, device, and billing plan records across multiple internal teams (sales agents, tech support, team leaders, QA evaluators, and administrators). Standard authentication alone was insufficient to enforce granular feature access and restrict logins to approved office/VPN network locations.

## Decision Drivers
- Need for configurable role permissions without complex multi-table ACL joins on every request
- Need to restrict user logins to authorized IP addresses and audit all login IP outcomes
- Support for hierarchical manager-to-subordinate visibility

## Considered Options
- Third-party RBAC package with pivot tables (`roles`, `permissions`, `role_permission`)
- Storing a JSON `permissions` array on the `roles` table combined with a JSON `allowed_ips` array on `users` and dedicated middleware/activity logging

## Decision
The application stores granted permission slugs as a JSON array on `App\Models\Role`, exposes helper methods (`hasPermission`, `canAccess*`) on `App\Models\User`, and pairs this with `allowed_ips` on `users`, `CheckAllowedIP` middleware, and `UserActivity` audit logging.

## Consequences
### Positive
- Simple, fast permission checks in both controllers and Blade menus without extra join queries.
- Immediate visibility into IP match/mismatch events via `user_activities`.
### Negative / Trade-offs
- Querying "all roles that have permission X" in SQL requires JSON queries rather than standard relational joins.
- Some routes rely on manual controller/closure permission checks rather than uniform route-level middleware, requiring discipline when adding new routes.
