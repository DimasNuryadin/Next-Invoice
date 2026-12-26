# Next-Invoice (Archived)

> **Status: Archived / Read-Only**
>
> This repository has been **migrated and superseded** by the unified monorepo:
> **https://github.com/DimasNuryadin/Invoice-Management-V2** *(currently private — located under `apps/web`)*

---

## Security Notice

**Do not deploy this legacy repository to production.** It is preserved purely for historical reference. Known issues fixed in **Invoice Management V2** include:

- Client-accessible JWT cookies (`js-cookie` + `btoa`/`atob`) replaced with server-side opaque `HttpOnly` sessions and a same-origin BFF reverse proxy.
- Non-atomic multi-request invoice creation/edit/deletion replaced with single transactional API operations and optimistic concurrency (`row_version`).
- Balance calculation bug (showing `subtotal` instead of `total` when no down payment exists) fixed via the shared `decimal.js`-backed `@invoice/invoice-core` package.
- Fragile single `localStorage` draft state replaced with server-backed drafts.
- Upgraded from Next.js `13.1.0` / React `18.2` / TypeScript `4.9` (Pages Router) to Next.js `16.5.3` / React `19.3.1` / TypeScript `5.9` / Tailwind CSS `4.3` (App Router).

## What This Repo Was

The legacy **Next.js (Pages Router)** frontend for the Invoice Management System:
- Invoice creation & editing wizard (`step-1` / `step-2`)
- Client/invoice listing and company search
- Discount, tax, shipping, and down payment inputs
- Invoice preview & browser printing

## Current Development

All active development, bug fixes, tests, and documentation now happen in **Invoice-Management-V2**:
- Frontend: `apps/web`
- Backend: `apps/api`
- Shared packages: `packages/{contracts,invoice-core,validation,database}`
