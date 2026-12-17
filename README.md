# KingAqua Academy Web System — IT Department Documentation

Technical operations, deployment, and maintenance manual for the **KingAqua Academy** (`KENCANA AQUA ACADEMY`, SSM Reg. No. `NS0250087-D`) web portal at **https://kingaquaacademy.my**.

> **Transferring Account Ownership?** See **[HANDOVER_GUIDE.md](./HANDOVER_GUIDE.md)** for the step-by-step account handover checklist (GitHub, Supabase, Render, Domain DNS, and In-App SuperAdmin).

---

## 1. System Architecture & Infrastructure

| Layer | Service | Purpose |
|-------|---------|---------|
| **Application** | **Next.js 16.3.1** (App Router, Turbopack), **React 19**, **TypeScript** | Frontend portals, server actions, API routes, and PDF generation |
| **Hosting** | **Render** (`dashboard.render.com`) | Node.js web service running `npm start` on port `10000` (auto-deploys from GitHub `main`) |
| **Database, Auth & Storage** | **Supabase** | PostgreSQL database, Supabase Auth, and Storage bucket (`receipts`) |
| **Source Control** | **GitHub** | Repository source of truth (`main` branch = production) |
| **PDF Engine** | `@react-pdf/renderer` | Server-side A4 PDF generation (Receipts, Invoices, Sales Invoices, Trainer Payslips, Coach Statements) |

---

## 2. Production Hosting Configuration (Render)

When creating or managing the Web Service on **Render** (`dashboard.render.com`):

- **Region:** Singapore *(recommended for lowest latency in Malaysia)*
- **Branch:** `main` *(auto-deploy enabled)*
- **Runtime:** Node (`>= 20.0.0`, `.node-version` / `package.json` `"engines"`)
- **Build Command:** `npm install && npm run build`
- **Start Command:** `npm start` *(shorthand for `npm run start` -> `next start`)*
- **Port:** Keep Render's default **`PORT=10000`** *(Next.js automatically reads `process.env.PORT`)*
- **Custom Domains:**
  - `kingaquaacademy.my` (root `A` / `ALIAS` record pointing to Render's provided IP)
  - `www.kingaquaacademy.my` (`CNAME` pointing to `<service>.onrender.com`)

> **Important:** In Supabase Dashboard → **Authentication → URL Configuration**, keep **Site URL** set to `https://kingaquaacademy.my` and include `https://kingaquaacademy.my/**` in **Redirect URLs** so password resets and auth redirects stay on the production domain.

---

## 3. Environment Variables

Configure these in **Render → Service → Environment** (for production) and `.env.local` (for local development). **Never commit `.env.local` or secret keys to GitHub.**

### Required Variables

| Variable | Value / Notes |
|----------|---------------|
| `NEXT_PUBLIC_APP_URL` | `https://kingaquaacademy.my` in production (`http://localhost:3000` locally) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase Project URL (`https://<project-ref>.supabase.co`) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase `anon public` API key |
| `SUPABASE_SERVICE_ROLE_KEY` | **Secret** Supabase `service_role` key (server-side admin operations only) |
| `PORT` | `10000` (Render default — **do not delete**) |

### Optional / Integration Variables

| Variable | Default / Notes |
|----------|-----------------|
| `PAYMENT_PROVIDER` | Defaults to `bank_transfer` (`toyyibpay` / `billplz` stubs also exist in `lib/payments/`) |
| `NEXT_PUBLIC_BANK_NAME` | Defaults to `Maybank` |
| `NEXT_PUBLIC_BANK_ACCOUNT_NAME` | Defaults to `KENCANA AQUA ACADEMY` |
| `NEXT_PUBLIC_BANK_ACCOUNT_NUMBER` | Defaults to `5515 8406 8475` |
| `NEXT_PUBLIC_DUITNOW_ID` | Defaults to `551584068475` |
| `CRON_SECRET` | **Optional.** Only required if you configure an external cron job (e.g., Render Cron Job or `cron-job.org`) to call `/api/cron/monthly-invoice` or `/api/cron/session-check` with `Authorization: Bearer <CRON_SECRET>` |
| `META_WA_ACCESS_TOKEN` / `META_WA_PHONE_NUMBER_ID` | **Optional.** Meta WhatsApp Cloud API credentials (`lib/whatsapp/client.ts` currently runs in mock mode; interactive WhatsApp links use `https://wa.me/...`) |

---

## 4. Portals, Role Access & Route Map

Access control is enforced in [proxy.ts](./proxy.ts) based on `user.user_metadata.role`:

| Portal Prefix | Allowed Roles | Key Features |
|---------------|---------------|--------------|
| `/superadmin/*` | `superadmin` | User provisioning, password resets (`/superadmin/users`), admin controls, audit logs |
| `/admin/*` | `superadmin`, `admin` | Dashboard, Students & CSV import, Finances, Classes, Pricing, Staff & Coaches, Coach Schedule (`/admin/coach-schedule`), **Trainer Payroll Generator** (`/admin/payroll`) |
| `/staff/*` | `superadmin`, `admin`, `staff` | Dashboard, Attendance, Students, Parents, Pricing, Coach Schedule & WhatsApp Attendance Reports, Level 1–6 Evaluations (`/staff/evaluations`), Invoices & Receipts (`/staff/invoices`), Sales Invoices, Games |
| `/coach/*` | `superadmin`, `admin`, `staff`, `coach` | Coach Portal with priority upcoming classes (`/coach/portal`), Attendance, Students, Evaluations, Profile |
| `/parent/*` | `superadmin`, `admin`, `staff`, `parent` | Parent Portal, Multi-child invoice payments & receipt uploads (`/parent/invoices`), Report Cards (`/parent/evaluations`), Games, Settings |

### Public & API Endpoints

| Route | Auth | Purpose |
|-------|------|---------|
| `/` | Public | Static marketing landing page (`public/landing.html`) & WhatsApp inquiry form (`public/js/main.js`) |
| `/auth/login`, `/auth/reset-password` | Public | Portal login and WhatsApp-assisted password reset page |
| `/receipt/[code]` | Public | Branded masked URL (`https://kingaquaacademy.my/receipt/RCP-...`) streaming cached/on-demand PDFs from Supabase Storage / API |
| `/api/receipts/[id]/pdf` | Public | Generates & caches official receipt, unpaid invoice, and sales invoice PDFs |
| `/api/admin/payroll-pdf` | Session | Generates A4 Trainer Payslip PDFs (`lib/pdf/TrainerPayrollPdf.tsx`) |
| `/api/coach-payment-pdf` | Public | Generates monthly coach class attendance & payment statement PDFs |
| `/api/cron/monthly-invoice`, `/api/cron/session-check` | `CRON_SECRET` Bearer | Scheduled billing / session-check endpoints |

---

## 5. Database, Auth Metadata & Storage (Supabase)

- **Schema Migrations:** Stored in `supabase/migrations/` (`001`–`016`, `20261005114000_add_school_name.sql`, and consolidated `all.sql`).
- **Storage Buckets:**
  - `receipts` (**Public** bucket) storing cached PDFs under `official_receipts/`, `unpaid_invoices/`, and `sales_invoices/`.
  - `sales-data` (**Private** bucket, auto-created by `lib/sales/store.ts`) storing Sales Invoices JSON collections (`customers`, `products`, `categories`, `invoices`).
- **Auth `user_metadata` Fields Used:**
  - `role` (`superadmin` | `admin` | `staff` | `coach` | `parent`)
  - `display_name`
  - `rate_per_class` (saved coach rate per session)
  - `payroll_profile` (saved NRIC, bank name, account number, default rates, and monthly payslip sheets from `/admin/payroll`)

---

## 6. Local Development Setup

### Prerequisites
- **Node.js** `>= 20.0.0` (`npm` included)
- Git

### Commands

```bash
# 1. Clone repository
git clone https://github.com/najibunus/kingaquaacademywebsystem.git
cd kingaquaacademywebsystem

# 2. Install dependencies
npm install

# 3. Create environment file
cp .env.local.example .env.local
# Fill in NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY

# 4. Run development server (http://localhost:3000)
npm run dev

# 5. Run production build verification (matches Render deploy)
npm run build

# 6. Run ESLint
npm run lint
```

---

## 7. Common IT Operations & Troubleshooting

1. **User Forgot Password / Creating New Staff, Coach, or Admin Accounts:**
   - Log in with a `superadmin` account at `/auth/login` and open **`/superadmin/users`**.
   - Supabase passwords are one-way hashed and cannot be viewed; reset passwords directly from `/superadmin/users`.
2. **Branded `/receipt/...` Link Not Loading PDF:**
   - Verify `SUPABASE_SERVICE_ROLE_KEY` is set in Render → Environment.
   - Verify `NEXT_PUBLIC_APP_URL` is `https://kingaquaacademy.my` (no trailing slash).
   - Verify the `receipts` Storage bucket exists and is set to **Public** in Supabase.
3. **Render Deploy Fails or Site Doesn't Respond:**
   - Check Render **Logs** tab for build or runtime errors.
   - Confirm Build Command is `npm install && npm run build`, Start Command is `npm start`, and **`PORT=10000`** is present in Environment Variables.
4. **Password Reset Links Redirect to Wrong URL:**
   - Check `NEXT_PUBLIC_APP_URL` on Render **and** Supabase → **Authentication → URL Configuration**.
5. **Deploying Updates:**
   - Pushing commits to the `main` branch on GitHub automatically triggers a Render build and zero-downtime deploy. Always run `npm run build` locally before pushing changes to `main`.
