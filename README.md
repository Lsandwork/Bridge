# Family Support Platform

**This is a NEW, separate project.** It is NOT connected to Fitdog Academy or `academy.ruffops.com`.

| Project | Folder | Domain |
|---------|--------|--------|
| **Fitdog Academy** (do not touch here) | `~/Desktop/untitled folder/Fitdog-Academy-Web` | https://academy.ruffops.com |
| **Family Support** (this repo) | `~/Desktop/a` | https://bridge.ruffops.com |

---

Complete monorepo for:
- Expo native app (`apps/mobile`)
- Next.js parent portal (`apps/portal`)
- Next.js admin dashboard (`apps/admin`)
- Supabase backend schema and seed data (`supabase`)

## Safety Rule

This platform provides supportive tools, education, routines, and skill-building exercises.  
It does **not** diagnose, treat, or replace doctors, therapists, speech therapy, occupational therapy, ABA, school services, or clinical care.

## Local Preview (ports 4000/4001 — will NOT conflict with Academy on 3000)

| App | URL |
|-----|-----|
| Parent Portal | http://localhost:4000 |
| Admin Dashboard | http://localhost:4001 |

```bash
cd ~/Desktop/a
npm run dev:portal   # port 4000
npm run dev:admin    # port 4001
npm run dev:mobile   # Expo app
```

## Production — bridge.ruffops.com

Parent portal deploys to **https://bridge.ruffops.com** (Vercel + DNS CNAME). Full steps: [docs/DEPLOY-bridge.md](docs/DEPLOY-bridge.md).

Quick checklist:

1. Vercel project with **Root Directory** = `apps/portal`
2. Set `NEXT_PUBLIC_SITE_URL=https://bridge.ruffops.com`
3. Add domain `bridge.ruffops.com` in Vercel
4. DNS: **CNAME** `bridge` → `cname.vercel-dns.com` (or Vercel’s shown target)

## Setup

1. `npm install`
2. Copy `.env.example` → `.env.local` in portal/admin and `.env` in mobile
3. Apply `supabase/migrations/` and `supabase/seed/seed.sql`
4. Deploy portal per [docs/DEPLOY-bridge.md](docs/DEPLOY-bridge.md)
# Bridge
