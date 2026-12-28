# Petsafe — Animal Rescue & Welfare Management Platform

**Tagline:** *Every Life Matters. Every Paw Deserves Care.*  
**Vision:** *One Platform. Multiple Departments. One Mission.*

Built directly from [PETSAFE_PROJECT_PROPOSAL.md](docs/PETSAFE_PROJECT_PROPOSAL.md) as a full-stack Next.js 15 + TypeScript + Tailwind CSS web application with role-based access control, interactive analytics, zero-config local persistence, and a production-ready PostgreSQL/Supabase migration schema.

## Quick Start

1. **Prerequisite:** Install [Node.js LTS](https://nodejs.org/) (v20+ recommended).
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Run development server:**
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000).

> The app automatically creates `.data/petsafe-db.json` with realistic Pakistan seed data on first request—no external database setup is needed for local testing.

## Production Verification Commands

```bash
npm run typecheck
npm run build
npm start
```

## Connecting Production Supabase (PostgreSQL + Auth + Storage)

1. Create a Supabase project.
2. Run [`supabase/migrations/0001_initial_schema.sql`](supabase/migrations/0001_initial_schema.sql) in the SQL Editor (includes all 29 core + supporting tables, indexes, and RLS policies).
3. Copy `.env.example` to `.env.local` and fill in your Supabase URL, keys, and a strong `PETSAFE_SESSION_SECRET`.
4. Swap the repository adapter inside `src/lib/db/store.ts` with `@supabase/supabase-js`.

## Demo Login Accounts

Shared password for all demo accounts: **`Password123!`**

| Role | Email | Default Portal |
|---|---|---|
| Super Admin | `superadmin@petsafe.pk` | `/admin` |
| Admin | `admin@petsafe.pk` | `/admin` |
| Rescue Staff | `rescue@petsafe.pk` | `/department/rescue` |
| Veterinarian | `vet@petsafe.pk` | `/department/vet` |
| Volunteer | `volunteer@petsafe.pk` | `/department/volunteer` |
| Foster Parent | `foster@petsafe.pk` | `/department/foster` |
| Donor | `donor@petsafe.pk` | `/department/donor` |
| Registered User | `user@petsafe.pk` | `/dashboard` |

## Complete Route Map

### Public Website
- `/` — Homepage (Hero, Live Stats, Featured Animals, Rescue Map, Campaigns, Stories, Volunteer/Foster CTA, Testimonials)
- `/about` — Mission, Vision, History, Values, Leadership Team & Veterinary Partners
- `/animals` & `/animals/[id]` — Searchable/Filterable Animal Directory & Digital Health Passports
- `/rescue` — Rescue Request Form (with photo upload & disclaimer) + Public Tracking Lookup
- `/adopt` — Adoption Application Form with Welfare Agreement
- `/donate` — Active Campaigns, One-Time/Monthly Checkout & Printable PKR Receipts
- `/volunteer` — Volunteer Registration Form
- `/foster` — Foster Care Application Form
- `/lost-found` — Lost & Found Community Board
- `/stories` — Rescue & Recovery Success Stories + Verified Testimonials
- `/learn` — Educational Learning Hub (Filterable Guides)
- `/impact` — Transparency Centre with Recharts Visualizations & Expenditure Table
- `/contact` — Contact & Partnership Form
- `/login` — Sign In, Register & 1-Click Role Demo Access

### Role-Protected Dashboards
- `/dashboard` — Registered User Dashboard (all 12 navigation modules)
- `/admin` — Admin & Super Admin Central Management Console (all 11 modules + Audit Logs + Settings)
- `/department/rescue` — Rescue Staff Field Operations Dashboard
- `/department/vet` — Veterinary Clinical Records & Vaccination Dashboard
- `/department/volunteer` — Volunteer Tasks, Hours & Printable Certificates
- `/department/foster` — Foster Assignments & Care Instructions
- `/department/donor` — Donor History, Recurring Gifts & Receipts
"# Animal-Rescue-Managment-System" 
