# 🚀 Portfolio

## 1. e-Bank Sampah Cipta Muri — Digital Waste Bank Management System

![image](ciptamurimain.png)

**Tech Stack:** PHP 8.2 · Laravel 12 · Filament 3 · React 19 · TypeScript · Inertia.js · Tailwind CSS · Radix UI · Framer Motion · Google Gemini AI · Laravel Reverb (WebSocket) · Spatie Permissions · Laravel Sanctum · Vite · PestPHP · SQLite / MySQL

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

# 2. Soedirman Student Summit 2025 (S3 2025) — Official Event Website

**Tech Stack:** SvelteKit 2 · Svelte 5 · TypeScript · TailwindCSS 4 · Vite 6 · Swiper.js · `@sveltejs/adapter-static` (SSG)

![image](s3_main.png)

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
