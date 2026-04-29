# 🚀 Portfolio

## 1. e-Bank Sampah Cipta Muri — Digital Waste Bank Management System

**Tech Stack:** PHP 8.2 · Laravel 12 · Filament 3 · React 19 · TypeScript · Inertia.js · Tailwind CSS · Radix UI · Framer Motion · Google Gemini AI · Laravel Reverb (WebSocket) · Spatie Permissions · Laravel Sanctum · Vite · PestPHP · SQLite / MySQL

![image](ciptamurimain.png)

**Live Project:** [ciptamuri.com](https://ciptamuri.com)

---

**Description:**
A full-stack digital waste banking platform built for Cipta Muri, a community recycling program in Central Java, Indonesia. The system digitizes the entire lifecycle of waste collection operations — from citizen account registration and recyclable deposits to financial withdrawals and gold savings integration. It replaces manual ledger-based processes with a real-time, role-aware web application featuring a Filament-powered admin panel and an animated React public site. A built-in AI assistant (powered by Google Gemini) provides contextual guidance to both administrators and community members directly within the interface.

---

**Impact:**
- Digitized waste deposit and financial transaction workflows for a community-scale recycling program, eliminating manual double-entry bookkeeping
- Enabled real-time balance and point tracking across multiple waste types, removing reconciliation delays for program administrators
- Integrated gold savings (Pegadaian) withdrawal channel alongside cash and bank transfer, expanding financial inclusion options for participants
- Delivered a structured audit trail with full transaction reversal support, reducing data recovery risk for financial records
- Embedded a conversational AI assistant into the admin panel to lower operational onboarding friction and reduce support overhead

---

**Key Contributions & Features:**
- **Multi-role access control** via Spatie Laravel Permissions (Super Admin / Admin / User) with Filament UI enforcement
- **Waste deposit engine** with automatic weight-to-balance and weight-to-points conversion per waste category, supporting donation mode for non-member submissions
- **Financial operations module** implementing soft double-entry: deposits, validated withdrawals, and atomic transaction reversal on record deletion
- **Pegadaian gold savings integration** — tracks existing accounts and supports direct transfers to the national pawning service
- **AI assistant panel** built on `@google/genai` (Gemini), injected with domain knowledge about member counts and operations, rendered with animated streaming UI via Framer Motion
- **Real-time event broadcasting** via Laravel Reverb and Laravel Echo React for live dashboard updates
- **Comprehensive export system** (Excel, CSV, PDF) using `filament-excel` and `filament-export` with configurable column selection
- **Animated public-facing React site** — hero, program overview, how-it-works, testimonials, and contact — built with Radix UI primitives and Framer Motion transitions
- **ULID primary keys** across all database entities for sortable, URL-safe, collision-resistant identifiers
- **Test suite** using PestPHP with Laravel plugin; code quality enforced via ESLint, Prettier, and TypeScript strict mode


**Preview:**
![IMG_1](ciptamuri2.png)
![IMG_2](ciptamuri3.png)
![IMG_3](ciptamuri4.png)
![IMG_4](ciptamuri5.png)
![IMG_5](ciptamuri6.png)
![IMG_6](ciptamuri7.png)
![IMG_7](ciptamuri8.png)
![IMG_8](ciptamuri9.png)
![IMG_1](ciptamuri10.png)
![IMG_2](ciptamuri11.png)
![IMG_3](ciptamuri12.png)
![IMG_4](ciptamuri13.png)
![IMG_5](ciptamuri14.png)
![IMG_6](ciptamuri15.png)
![IMG_7](ciptamuri16.png)
![IMG_8](ciptamuri17.png)
![IMG_1](ciptamuri18.png)
![IMG_2](ciptamuri19.png)
![IMG_3](ciptamuri20.png)
![IMG_4](ciptamuri21.png)
![IMG_5](ciptamuri22.png)
![IMG_6](ciptamuri23.png)
![IMG_7](ciptamuri24.png)
![IMG_8](ciptamuri25.png)
![IMG_1](ciptamuri26.png)
![IMG_2](ciptamuri27.png)
![IMG_3](ciptamuri28.png)

---

## 2. Soedirman Student Summit 2025 (S3 2025) — Official Event Website

**Tech Stack:** SvelteKit 2 · Svelte 5 · TypeScript · TailwindCSS 4 · Vite 6 · Swiper.js · `@sveltejs/adapter-static` (SSG)

![image](s3_main.png)

**Live Project:** [soedirmanstudentsummit.unsoed.ac.id](https://soedirmanstudentsummit.unsoed.ac.id)

**Description:**
A fully static, multi-page event portal built for the Soedirman Student Summit 2025 (S3 2025) at Universitas Jenderal Soedirman (UNSOED), Indonesia. The site serves as the central digital hub for the event — presenting the university's 12 faculties, 6+ student organizations (UKM), regional student associations (Paguyuban), the event committee, sponsors, and a new-student guide (Gensoed Guide). Deployed as a pre-rendered static site for zero-runtime cost and instant global performance.

---

**Impact:**
- Delivers a single, canonical information source for thousands of incoming UNSOED students navigating the onboarding summit
- Zero server cost post-deployment through full static site generation (`adapter-static`), making the site resilient under high traffic spikes during the event period
- Covers all 12 UNSOED faculties with direct links and faculty-color-coded UI, reducing the friction of navigating a large and diverse university

---

**Key Contributions & Features:**
- **Dynamic slug-based routing** for UKM (`/ukm/[slug]`) and Paguyuban (`/paguyuban/[slug]`) detail pages with SSG pre-rendering, each surfacing events, galleries, and social contact links
- **Faculty explorer** with a Swiper.js carousel, unique per-faculty accent colors (Tailwind arbitrary values), and direct links to 12 official faculty sites
- **Committee showcase** page listing divisional leads (Project Officer, Secretary, Treasurer, Publications & IT, Design) with staff rosters and personal statements
- **Gensoed Guide & FAQ** pages targeted at new students, consolidating orientation content in one navigable location
- **Sponsorship & after-movies sections** on the homepage, supporting event documentation and partner visibility
- **Typed data layer** — all content (faculties, UKM, committees, events, sponsorships) modeled as typed TypeScript arrays, keeping templates logic-free and data easy to update
- **Prettier + ESLint (Svelte plugin)** enforced code style with `prettier-plugin-tailwindcss` for consistent class ordering across the component tree

**Preview:**
![IMG_1](s3_1.png)
![IMG_2](s3_2.png)
![IMG_3](s3_3.png)
![IMG_4](s3_4.png)
![IMG_5](s3_5.png)
![IMG_6](s3_6.png)
![IMG_7](s3_7.png)
![IMG_8](s3_8.png)

---

## 3. Hieren Company — Renewable Energy Corporate Website

**Tech Stack:** Astro 5 · Tailwind CSS v4 · TypeScript · AOS (Animate On Scroll) · Vercel

![image](hieren_main.png)

**Live Project:** [hieren.id](https://hieren.id)

**Description:**
A production-deployed multi-page corporate website for **Hieren Energy**, an Indonesian renewable energy company specialising in solar panel systems, wind turbines, and hybrid green energy solutions. Built with Astro's island architecture to achieve near-zero JavaScript overhead, the site serves as the primary digital presence for the company — targeting SMEs, households, and underserved communities (Daerah 3T) across Indonesia through a Zero Capex financing model.

**Impact:**
- Deployed to production via Vercel, serving as the official public-facing platform for Hieren Energy's client acquisition and brand credibility in the Indonesian renewable energy market
- Full SEO optimisation (meta tags, Open Graph, structured keywords) targeting high-intent queries for solar panel installation and renewable energy services across Central Java
- Bilingual (Indonesian/English) support broadens reach to international investors and partners

**Key Contributions & Features:**
- **Multi-page architecture** spanning 9 routes: Home, About, Solutions, Technical Info, FAQ, Team, Our Complete Solutions, Contact, and a custom 404 page
- **Zero Capex financing model showcase** — dedicated pages explaining lease, fixed rental, and flexible investment models with no upfront cost for end users
- **Bilingual i18n switcher** — client-side language toggle (ID/EN) persisted via `localStorage`, dynamically updating all `data-translate` elements without a full page reload
- **AOS (Animate On Scroll)** integrated for scroll-triggered entrance animations across sections, enhancing perceived performance and UX polish
- **Modular Astro component system** — reusable `Navbar`, `Hero`, `Keunggulan` (Advantages), `Testimonials`, and `Solutions` components with clear separation of concerns
- **Embedded Google Maps** with real office coordinates (Purwokerto, Jawa Tengah) for location credibility
- **SEO-complete page metadata** — every route has unique `title`, `description`, `keywords`, and `ogImage` properties set through a shared `Layout` component
- **Responsive Tailwind CSS v4 design** using utility-first grid/flex layouts, consistent orange brand palette, and hover/transition micro-interactions throughout

**Preview:**
![IMG_1](hieren1.png)
![IMG_2](hieren2.png)
![IMG_3](hieren3.png)
![IMG_4](hieren4.png)
![IMG_5](hieren5.png)
![IMG_6](hieren6.png)
![IMG_7](hieren7.png)
![IMG_8](hieren8.png)
![IMG_9](hieren9.png)

---

## 4. CTF Digiyok — Jeopardy-Style Capture The Flag Platform

**Tech Stack:** Laravel 12 · PHP 8.2 · React 19 (TypeScript) · Inertia.js · Tailwind CSS v4 · Laravel Reverb (WebSocket) · MySQL · Vite · Radix UI · Pusher-JS

![image](ctf_main.png)

**Live Project:** [ctf.latihaja.com](https://ctf.latihaja.com)

**Description:**
A full-stack, team-based Capture The Flag (CTF) competition platform built for cybersecurity events. Designed with a Jeopardy-style challenge structure, the system enables admins to fully manage events, challenges, teams, and participants while providing competitors with a real-time scoreboard and flag submission interface. The frontend is rendered as a SPA via Inertia.js with no separate API layer, and real-time updates are pushed via Laravel Reverb WebSockets.

**Impact:**
- Eliminated manual scorekeeping by automating team-based scoring with server-side flag validation using hashed comparisons — flags are never exposed to the client
- Real-time scoreboard powered by Laravel Reverb delivers live rank updates on every successful solve, removing the need for polling or page refreshes
- Rate-limiting (1 submission per 3 seconds per team) prevents brute-force flag guessing at the infrastructure level
- Race condition safeguards ensure a challenge can only be solved once per team, even under concurrent submissions
- Admin-controlled user/team provisioning eliminates public registration attack surface while remaining architecturally extensible

**Key Contributions & Features:**
- **Admin Panel:** Full CRUD for users, teams, challenges, and events; submission log visibility; publish/unpublish challenge toggles; writeup management
- **Real-time Scoreboard:** Event-driven (`ScoreboardUpdated`) broadcast via `scoreboard.global` WebSocket channel, surfacing team rank, score, and last solve time
- **Secure Flag Submission:** Server-side hash comparison (SHA/bcrypt), case-sensitive matching, one-solve-per-team enforcement, incorrect attempts logged without score penalty
- **Challenge System:** Category-based challenges (Web, Crypto, Forensic, Reverse, Misc) with fixed scoring, optional inter-challenge dependencies, and per-challenge publish control
- **Writeup Module:** Post-event writeup submission and review per challenge, supporting knowledge sharing among participants
- **Countdown Timer:** Event time management with real-time countdown displayed to participants
- **Role-based Access Control:** Middleware-enforced `admin` vs `participant` roles — admins are fully isolated from competition scoring
- **File Upload Support:** Challenge attachments with server-side validation and storage
- **SPA Architecture:** Inertia.js + React 19 with TypeScript delivers a seamless single-page experience without a separate REST/GraphQL API, reducing round-trips and complexity

![image](ctf_1.png)
![image](ctf_2.png)
![image](ctf_3.png)
![image](ctf_4.png)
![image](ctf_5.png)
![image](ctf_6.png)
![image](ctf_7.png)
![image](ctf_8.png)

---

## 5. E-Kantin — Digital Canteen Ordering System

**Tech Stack:** Laravel 12 · PHP 8.2 · React 19 · TypeScript · Inertia.js (SPA) · Tailwind CSS v4 · Filament v3 · MySQL · Midtrans Snap API · Laravel Sanctum · Google OAuth (Socialite) · Vite · Radix UI

![image](ekantin_main.png)

**Live Project:** [e-kantin.hieren.id](https://e-kantin.hieren.id)

**Description:**

E-Kantin is a full-stack **multi-tenant digital canteen marketplace** built for the Faculty of Engineering at Universitas Jenderal Soedirman. It replaces cash-based, queue-heavy canteen transactions with a Single Page Application that connects students, lecturers, and staff to multiple food stalls — all within one unified checkout flow. The system integrates a production-grade payment gateway, automated order lifecycle management, and a dedicated Filament admin panel for each stall operator.

---

**Impact:**

- Eliminates cash handling at the point of sale by providing fully digital payment via QRIS, e-wallets (GoPay, ShopeePay, OVO), and virtual bank transfers through the Midtrans Snap API
- Reduces order abandonment with an automated 1-hour countdown timer that cancels unpaid orders and restores stock automatically, removing the need for manual operator intervention
- Enables a paperless, real-time inventory workflow across multiple stalls, lowering operational overhead for canteen staff
- Delivers a cross-device responsive UI (mobile + desktop) with instant search and real-time cart updates, reducing friction in the ordering experience for ~hundreds of campus users

---

**Key Contributions & Features:**

- **Multi-tenant marketplace architecture** — multiple independent stalls operate under one platform, each with isolated management panels; supports multi-store checkout in a single transaction
- **Midtrans Snap integration** — full payment gateway pipeline: token generation, Snap popup, and automated webhook-based payment verification with status reconciliation
- **Google OAuth SSO** — frictionless one-click login and registration via `laravel/socialite` and `@react-oauth/google`, alongside conventional email/password auth secured by Laravel Sanctum
- **Automated order lifecycle** — queue-driven auto-cancellation of pending orders after 1 hour with atomic stock rollback, implemented via Laravel Jobs and Actions
- **Real-time cart & search** — client-side cart state management with group-by-store rendering, select-all multi-item checkout, and instant menu/stall search without page reloads
- **Rating, review & like system** — per-menu star ratings with review CRUD, like/favorite toggle, and aggregate display of average rating and total sold
- **Filament v3 admin panel** — role-separated dashboards with widgets for daily orders, revenue totals, order-status pie charts, and best-selling menu bar charts; resource management for Shops, Menus, Orders, Transactions, Expenses, and Settlements
- **Image optimization pipeline** — server-side image processing via `spatie/laravel-image-optimizer` to keep page load times low
- **Type-safe frontend** — full TypeScript coverage with strict ESLint (typescript-eslint) and Prettier enforced on all React components; Radix UI primitives used for accessible, unstyled component foundations
- **Trend analytics** — sales trend data via `flowframe/laravel-trend` surfaced in the admin dashboard with chart visualizations

**Preview:**
![IMG_1](ekantin1.png)
![IMG_2](ekantin2.png)
![IMG_3](ekantin3.png)
![IMG_4](ekantin4.png)
![IMG_5](ekantin5.png)
![IMG_6](ekantin6.png)
![IMG_7](ekantin7.png)
![IMG_8](ekantin8.png)
![IMG_9](ekantin9.png)
![IMG_10](ekantin10.png)
![IMG_11](ekantin11.png)
![IMG_12](ekantin12.png)
![IMG_13](ekantin13.png)
![IMG_14](ekantin14.png)
![IMG_15](ekantin15.png)
![IMG_16](ekantin16.png)
![IMG_17](ekantin17.png)
![IMG_18](ekantin18.png)
![IMG_19](ekantin19.png)
![IMG_20](ekantin20.png)
![IMG_21](ekantin21.png)
