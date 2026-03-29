# hyreMe — Agentic Hiring Platform PoC

## Context
Building a proof-of-concept frontend for an ideathon. hyreMe is a blockchain-based agentic hiring platform that helps Indonesian citizens find jobs more easily — whether through human recruiters or AI agents. Inspired by hyreagent.fun (concept) and Placed/Fuzu (design direction). Frontend-only, mock data, flow must be clear to judges. Target audience: Indonesian government / ideathon judges.

## Core Concept
hyreMe menggabungkan tiga pilar:
- **AI-Powered Screening** — AI agent sebagai asisten rekruter: screening, ranking, matching kandidat secara otomatis
- **Verified Identity** (inspired by PopCard) — kredensial on-chain, skill badges, compatibility scoring
- **Blockchain Trust** — escrow pembayaran, reputasi Soulbound NFT, data immutable

### Model Perekrutan
Satu flow perekrutan dengan AI sebagai asisten (bukan pihak dalam transaksi):

**Rekruter:**
1. Posting lowongan (full-time / part-time / project)
2. AI agent screening & ranking kandidat dari talent pool
3. Review hasil screening + verified credentials
4. Pilih kandidat → buat kontrak

**Job Seeker:**
1. Daftar, buat profil, verifikasi credentials (PopCard optional)
2. Browse lowongan / terekspos ke rekruter via talent pool
3. **AI agent merekomendasikan perusahaan & lowongan yang cocok** berdasarkan profil, skills, dan career goals
4. Lamar pekerjaan atau di-match oleh AI
5. Terpilih → kontrak

## Tech Stack
- **Next.js 14** (App Router) + **TypeScript**
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- No backend, no real wallet integration

## Design System

### Theme: Clean Modern Light
Inspired by Placed & Fuzu — clean, professional, approachable. Not dark/glassmorphism.

### Colors
- **Background**: White (`#FFFFFF`) with subtle gray sections (`#F8FAFC`)
- **Primary**: Blue (`#2563EB`) — buttons, links, active states
- **Secondary**: Purple (`#7C3AED`) — agent-related accents, AI features
- **Success**: Green (`#10B981`) — verified badges, "Applied" status, completed
- **Accent stats**: Yellow-green (`#D4E157` / `#E8F5E9`) — stat cards background
- **Text primary**: Dark gray (`#1E293B`)
- **Text secondary**: Medium gray (`#64748B`)
- **Borders**: Light gray (`#E2E8F0`)

### Cards & Surfaces
- White cards with subtle shadow (`shadow-sm` or `shadow-md`)
- Rounded corners (`rounded-xl` or `rounded-2xl`)
- Light border (`border border-gray-100`)
- No glassmorphism — clean solid backgrounds

### Typography
- **Font**: Inter (sans-serif)
- **Headings**: Bold, dark, large — confident and clear
- **Body**: Regular weight, secondary gray
- **Stats/Numbers**: Extra bold, large, colored background cards (like Placed's 68%, 80% cards)

### Components Style
- **Buttons**: Rounded-full, solid fill primary (blue) + outline secondary
- **Badges/Pills**: Small rounded-full with colored bg (green for verified, purple for agent, blue for human)
- **Stat Cards**: Colored soft background (green/yellow tint) with large bold number + small label below
- **Step Flow**: Horizontal icons with connecting lines, numbered or icon-based (like Placed's "Get started in a few steps")
- **Dashboard Cards**: 2x2 grid with illustrations or icons, each card has title + count/description + arrow
- **Profile Sidebar**: Avatar, name, progress bar, quick actions (like Fuzu)
- **Quick Action Pills**: Row of rounded pill buttons with icon + label (like Fuzu's bottom section)

### Layout Patterns
- **Landing**: Full-width hero → trust bar (company logos) → features grid → stats section → steps → CTA
- **Dashboard**: Sidebar (profile + actions) + main content area (cards grid + activity list)
- **Marketplace**: Top filter bar → card grid (3 cols desktop, responsive)

### Social Proof Elements (Landing)
- Avatar stack with "+2K Users" count
- Trusted by logos row
- Trustpilot-style rating badge
- Bullet points with checkmarks (Set up in minutes, No training required, etc.)

### Animations
- Subtle fade-in on scroll (framer-motion `whileInView`)
- Hover lift on cards (`hover:shadow-lg hover:-translate-y-1`)
- Smooth transitions on state changes
- Stat number count-up animation on landing page

## Authentication Flow (Mock Privy)
- **Primary login**: Email via mock Privy (familiar for Indonesian users)
- **Optional wallet connect**: If wallet has PopCard on-chain certificate, credentials auto-import
- After login, user has a basic profile (unverified)
- **"Connect PopCard" button** on profile — simulates verifying credentials:
  - Click → mock loading → verified badges appear on profile
  - Shows "Verified via PopCard" indicator
- PopCard is **optional** — an identity/trust layer, not a gatekeeper
- Users without PopCard can still use the platform, just without "verified" status

> Note: PopCard claims "sertifikat on-chain" but doesn't publicly specify blockchain or NFT details. For the PoC we treat it as an on-chain certificate concept that can be visualized as verified badges.

## File Structure
```
src/
  app/
    layout.tsx            # Root layout: light theme, Inter font, nav, footer
    page.tsx              # Landing page
    globals.css           # Tailwind + custom utilities
    jobs/page.tsx          # Job board — job seekers browse lowongan
    talent/page.tsx        # Talent pool — rekruter browse kandidat
    talent/[id]/page.tsx   # Talent detail profile with verified badges
    post-job/page.tsx      # Rekruter posting lowongan (prompt-style)
    match/page.tsx         # AI screening & matching flow
    contract/page.tsx      # Contract creation (escrow for project / kontrak for FT/PT)
    dashboard/page.tsx     # Dashboard (role-based: job seeker / rekruter)
  components/
    layout/Navbar.tsx, Footer.tsx
    landing/Hero.tsx, HowItWorks.tsx, Features.tsx, UseCases.tsx
    jobs/JobCard.tsx, FilterBar.tsx
    talent/TalentCard.tsx, TalentProfile.tsx, VerifiedBadges.tsx, CompatibilityScore.tsx
    match/MatchingAnimation.tsx, MatchResult.tsx
    contract/ContractCard.tsx, EscrowCard.tsx
    dashboard/ContractRow.tsx, ReputationBadge.tsx, StatsGrid.tsx
    ui/Card.tsx, Button.tsx, Badge.tsx, StatCard.tsx, AuthButton.tsx, PageHeader.tsx
  lib/mock-data.ts        # All mock talents, contracts, reputation
  lib/constants.ts        # Colors, hiring modes, enums
  hooks/useAuth.ts         # Mock Privy auth state (email login + optional wallet)
  hooks/usePopCard.ts      # Mock PopCard verification state
```

## Pages

### 1. Landing Page
- **Hero**: "Rekrut Lebih Cepat, Lamar Lebih Mudah" + CTAs (Cari Lowongan / Pasang Lowongan) + avatar stack social proof ("2K+ Users")
- **Trust Bar**: "Dipercaya 100+ perusahaan" with logo row
- **Stats Section**: Colored stat cards — e.g., "68% Lebih Cepat", "5% Biaya Platform", "92% Akurasi Matching", "10K+ Talent Pool"
- **How It Works (Rekruter)**: Posting Lowongan → AI Screening → Review Kandidat → Kontrak
- **How It Works (Job Seeker)**: Buat Profil → Verifikasi Skills → Lamar/Di-match AI → Dapat Kerja
- **Features**: AI Screening, Verified Credentials, Escrow Payment, Soulbound Reputation
- **Use Cases**: Job seekers finding work faster, companies hiring verified talent, AI screening ribuan CV dalam detik

### 2. Job Board (`/jobs`)
- **Untuk Job Seeker**: browse lowongan yang tersedia
- **"Rekomendasi Untukmu"** section di atas — AI agent menyarankan lowongan & perusahaan yang cocok berdasarkan profil, skills, dan career goals. Setiap rekomendasi ada penjelasan singkat kenapa cocok (e.g., "Cocok karena pengalaman React 3 tahun dan minat di fintech")
- Filter bar: job type (Full-time / Part-time / Project) + kategori + lokasi + search
- Grid of job cards: company, title, job type, salary range, skills needed, posted date
- Clicking a card → detail lowongan + "Lamar" button
- 8-10 mock lowongan dari berbagai perusahaan

### 2.5. Talent Pool (`/talent`) — Rekruter View
- **Untuk Rekruter**: browse kandidat yang tersedia
- Filter bar: skills, availability, verified status, search
- Grid of talent cards: avatar, name, skills, rate, rating, verified badges
- Clicking a card → talent detail profile

### 2.6. Talent Profile (`/talent/[id]`)
- Full profile page for a candidate
- **Verified Credentials Section**: on-chain verified skill badges with proof indicator (e.g., "Verified via PopCard" or "On-chain Certified")
- **Compatibility Score**: visual percentage showing match with job requirements
- **Portfolio/Past Work**: mock list of completed jobs with ratings
- **Stats**: completed jobs, on-time rate, avg rating, member since
- **CTA**: "Rekrut" button → navigates to `/contract`

### 3. Post a Job (`/post-job`) — Rekruter
- **Prompt-style input** at the top: pre-filled dengan *"Saya butuh Frontend Developer dengan pengalaman React dan Solana, part-time, budget 2000 USDC/bulan"*
- Below: auto-filled structured fields — title, job type (FT/PT/Project), skills, budget/salary, deadline
- All fields **pre-filled with mock data** — demo bisa langsung klik tanpa typing
- "Cari Kandidat" button → navigates to `/match`

### 4. AI Screening & Matching (`/match`) — demo highlight
- Multi-phase animation (AI agent bekerja):
  1. "Menganalisis kebutuhan..." (2s)
  2. "Scanning 10,247 kandidat..." (2s)
  3. "AI screening & ranking..." (1.5s)
  4. Results reveal — 3 kandidat terbaik dengan match scores (97%, 92%, 87%)
- Each result: "Kenapa cocok" explanation + **compatibility score** + verified badge count
- "Buat Kontrak" button

### 5. Contract & Payment
- **Escrow** is only for **project-based** jobs — USDC locked upfront, released on delivery, 5% platform fee
- **Full-time / Part-time** jobs — platform handles matching and contract creation only, salary payments are handled outside the platform
- Contract details card: talent, job, job type, amount, fee (project only)
- Mock Solana tx preview (for escrow)
- "Fund Escrow" button for project jobs / "Create Contract" button for FT/PT
- Timeline (project): Funded → In Progress → Delivered → Released
- Timeline (FT/PT): Hired → Active → Ended

### 6. Dashboard (Fuzu-inspired layout)
Tampilan berbeda berdasarkan role:

**Job Seeker Dashboard:**
- **Sidebar**: Profile avatar, name, profile completion progress bar, "Connect PopCard" button (if not verified)
- **Main area**: 2x2 card grid — Lowongan Untukmu, Lamaran Saya, Reputasi Saya, Kontrak Aktif
- **Stats row**: Total Earned, Completed Jobs, Reputation Score
- **Soulbound NFT Identity Card**: verified credentials, reputation tier, on-chain proof
- **Shareable Profile Link**: URL profil yang bisa dibagikan (Web3 resume)

**Rekruter Dashboard:**
- **Sidebar**: Company profile, "Connect PopCard" button
- **Main area**: 2x2 card grid — Lowongan Saya, Kandidat Baru, Kontrak Aktif, AI Screening Results
- **Stats row**: Total Hired, Active Jobs, Avg Time-to-Hire

## Implementation Order

1. **Scaffold**: `create-next-app`, install framer-motion, set up globals.css + layout
2. **UI primitives**: Card, Button, Badge, StatCard, PageHeader, Navbar, Footer
3. **Data layer**: mock-data.ts, constants.ts, useWallet hook
4. **Pages in flow order**: Landing → Marketplace → Post Job → Match → Escrow → Dashboard
5. **Polish**: animations, responsive tweaks, final visual tuning

## E2E Demo Flow
Dua jalur demo — bisa pilih salah satu atau keduanya:

### Demo A: Rekruter Flow
1. **Landing** → Pahami konsep
2. **Login** → Email via mock Privy
3. **Post Lowongan** → Prompt pre-filled, klik "Cari Kandidat"
4. **AI Screening** → Animasi AI screening → 3 kandidat terbaik muncul
5. **Lihat Profil Kandidat** → Verified credentials + compatibility score
6. **Buat Kontrak** → Escrow (project) atau kontrak (FT/PT)
7. **Dashboard Rekruter** → Lowongan aktif, kandidat, kontrak

### Demo B: Job Seeker Flow
1. **Landing** → Pahami konsep
2. **Login** → Email via mock Privy
3. **Browse Lowongan** → Lihat job board, filter by type
4. **Lamar** → Klik lamar di lowongan
5. **Dashboard Job Seeker** → Lamaran saya, kontrak aktif, Soulbound NFT identity card

## Verification
- Run `npm run dev` and walk through the full E2E demo flow above
- Check mobile responsiveness at 375px, 768px, 1024px widths
- Ensure all navigation links work and the demo story is clear
