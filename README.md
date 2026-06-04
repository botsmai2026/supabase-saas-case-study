# Ciceron AI — Technical Case Study

> Legaltech SaaS for Colombian law firms. Built on **Next.js 15 + Supabase + Prisma**, deployed on **Vercel**.
>
> **Status:** In active development — pilot launch with a law firm in progress. This repository is a sanitized technical case study (no client data, no secrets). It documents architecture and decisions, not the production codebase.

---

## What it is

Ciceron AI is a legal task-management platform that replaces the spreadsheets and disconnected tools small-to-mid law firms use to track matters, deadlines, and document workflows. The product centers on multi-user collaboration: assigning tasks across a firm's team, mentions, file attachments, and in-app notifications, all under strict per-tenant data isolation.

I'm the full-stack developer on the project, responsible for the backend architecture, the Supabase infrastructure, and wiring the frontend to it.

---

## Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 15 (App Router) + Tailwind + shadcn/ui | SSR/RSC for fast first loads; component library for speed |
| Auth | Supabase Auth | Native integration with RLS via `auth.uid()`; no separate auth service to maintain |
| Database | Supabase Postgres + Prisma | Postgres for relational integrity; Prisma for typed schema + migrations |
| Storage | Supabase Storage | Document/attachment handling with RLS-backed access policies |
| Realtime | Supabase Realtime | Live updates for task changes and notifications |
| Payments | ePayco / Bold | Local Colombian payment gateways |
| Hosting | Vercel | Tight Next.js integration, preview deployments |

---

## Architecture decisions

**Why Supabase Auth over NextAuth.** RLS policies key off `auth.uid()`. Using Supabase Auth means the same identity flows from the client through to the row-level policies with no token translation layer. Choosing an external auth provider would have forced a mapping step and weakened the security model.

**Why Prisma alongside Supabase.** Prisma gives a typed schema and a clean migration history in version control. Supabase manages the runtime (Auth, Storage, Realtime, RLS); Prisma owns the schema definition and migrations. The two are kept consistent by treating Prisma migrations as the source of truth for table structure and applying RLS policies as explicit SQL migrations on top.

**Multi-tenancy model.** Every user-facing table carries a `firm_id`. Isolation is enforced at the database layer through RLS, not in application code — so a bug in a query can't leak another firm's data.

---

## Data model (illustrative)

A simplified view of the core tables. Names and columns are representative of the design, trimmed for the case study.

```
firms        (id, name, plan, created_at)
profiles     (id → auth.users, firm_id → firms, role, full_name)
matters      (id, firm_id, title, status, client_ref, created_at)
tasks        (id, firm_id, matter_id, assignee_id, title, status, due_date)
task_mentions(id, task_id, mentioned_profile_id, created_at)
attachments  (id, firm_id, task_id, storage_path, uploaded_by)
notifications(id, firm_id, recipient_id, type, payload, read_at)
```

Design notes:
- Composite indexes on `(firm_id, status)` and `(firm_id, assignee_id)` to keep the common dashboard queries (tasks for my firm, by status / by assignee) index-backed rather than full scans.
- Foreign keys with `on delete` behavior chosen per relationship (e.g. cascading task mentions when a task is removed, restricting matter deletion when tasks exist).
- `firm_id` denormalized onto child tables so RLS can check tenancy without a join.

---

## Row-Level Security (illustrative)

Tenancy and access are enforced in the database. The pattern below shows the approach — a helper to resolve the caller's firm, then policies that scope every row to it.

```sql
-- Resolve the firm of the currently authenticated user.
create or replace function auth_firm_id()
returns uuid
language sql stable
as $$
  select firm_id from profiles where id = auth.uid()
$$;

alter table tasks enable row level security;

-- A user can only see tasks belonging to their firm.
create policy "tasks_select_same_firm"
on tasks for select
using ( firm_id = auth_firm_id() );

-- Inserts must be stamped with the caller's own firm.
create policy "tasks_insert_same_firm"
on tasks for insert
with check ( firm_id = auth_firm_id() );

-- Updates restricted to the firm; assignment changes limited to managers.
create policy "tasks_update_same_firm"
on tasks for update
using ( firm_id = auth_firm_id() )
with check ( firm_id = auth_firm_id() );
```

Principles I apply:
- **Deny by default.** RLS on, no permissive fallback. Every access path is an explicit policy.
- **Separate `using` from `with check`.** Read visibility and write validity are different concerns and are written as such.
- **No trust in client-supplied `firm_id`.** Writes validate against `auth_firm_id()`, so a tampered payload can't cross tenants.
- **Storage policies mirror table policies.** Attachment access in Supabase Storage is gated by the same firm check, not just the app layer.

---

## Edge Functions (planned / in progress)

Business logic that shouldn't live on the client is moving into Supabase Edge Functions (TypeScript/Deno):
- **Notification fan-out** on task assignment and mentions.
- **Scheduled deadline reminders** (cron-triggered) for upcoming due dates.
- **Payment webhooks** from ePayco/Bold to update subscription state, with signature verification and idempotency keys.

---

## How I work

- Take a prototype + spec, design the schema and access model first, then build outward.
- Treat security (RLS, input validation, secrets handling) as part of the default build, not a later pass.
- Surface questions and tradeoffs in batches rather than blocking on every detail.
- Push back when a simpler or safer path exists, without overcomplicating the product.

---

## Related production work

- **Me Toys ERP** — shipped desktop application, live and in use (Electron + React + TypeScript + PostgreSQL). Complex multi-business schema; invoicing, inventory, treasury and commissions modules; full SQLite→PostgreSQL migration backed by 200+ automated tests. My strongest example of PostgreSQL fundamentals and shipped production software, applied outside of Supabase.
- **Botsmai Health** — WhatsApp conversational AI bot (Python/FastAPI + WhatsApp Cloud API + LLMs): webhook handling, secure token management, third-party API integration.

---

*Contact: michael.solarte@botsmai.com · https://www.botsmai.com · linkedin.com/in/michael-solarte-vargas*
