# 🚀 Portfolio

## 🧪 e-Bank Sampah Cipta Muri — Digital Waste Bank Management System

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

## 🏋️ Project 1 — Gym / Fitness Center Management System

![MAIN_IMAGE](ciptamurimain.png)

**Tech Stack:** PHP Laravel, Inertia.js (React), Filament, Gemini API,  

**Description:**  
Architected and developed a full-featured gym management system with an integrated CMS to streamline operations and enhance member experience. The platform centralizes membership handling, scheduling, and payments into a single system.

**Key Contributions & Features:**
- Designed membership lifecycle management (registration, extension, and automated period calculation)
- Implemented member visit tracking system for attendance monitoring
- Built class booking system (Zumba, Yoga, Spinning, etc.)
- Developed personal trainer booking and training session tracking
- Integrated Midtrans payment gateway for memberships, class bookings, and trainer services
- Reduced manual administrative workload by centralizing all operations into one platform

**Preview:**
![IMG_1](ciptamuri1.png)
![IMG_2](gym_2.png)
![IMG_3](gym_3.png)
![IMG_4](gym_4.png)
![IMG_5](gym_5.png)
![IMG_6](gym_6.png)
![IMG_7](gym_7.png)
![IMG_8](gym_8.png)

---

## 🧪 Project 2 — Civil Laboratory Testing Reservation System

![MAIN_IMAGE](civil_main.png)

**Tech Stack:** PHP Laravel, Inertia.js (React), Filament  

**Description:**  
Designed and implemented an end-to-end reservation system for civil engineering laboratory testing at Universitas Jenderal Soedirman. The system streamlines the full service flow from booking to result delivery.

**Impact:**
- Handled **100+ monthly testing reservations**
- Reduced manual coordination through workflow automation and centralized tracking

**Key Contributions & Features:**
- Built integrated booking and administrative approval system
- Implemented payment handling and status tracking
- Developed real-time testing progress updates and automated notifications
- Centralized report delivery for clients in a single platform

**Preview:**
![IMG_1](civil_1.png)
![IMG_2](civil_2.png)
![IMG_3](civil_3.png)
![IMG_4](civil_4.png)
![IMG_5](civil_5.png)
![IMG_6](civil_6.png)
![IMG_7](civil_7.png)



---

## 👕 Project 3 — Dezoit Jersey Company Profile

![MAIN_IMAGE](dezoit_main.png)

**Tech Stack:** PHP Laravel, Inertia.js (React), Filament  

**Description:**  
Developed a company profile website for the jersey brand *Dezoit*, complete with a CMS for easy content management and product showcasing.

**Key Contributions & Features:**
- Built 4 main pages: Homepage, Gallery, Portfolio, and Catalog
- Designed product catalog with dynamic WhatsApp integration for direct customer inquiries
- Implemented pre-filled WhatsApp message links based on selected product/package
- Structured booking and ordering flow directly from the website
- Enabled non-technical users to manage content via CMS

**Preview:**
![IMG_1](dezoit_1.png)
![IMG_2](dezoit_2.png)
![IMG_3](dezoit_3.png)
![IMG_4](dezoit_4.png)
![IMG_5](dezoit_5.png)
![IMG_6](dezoit_6.png)

---

## 🌴 Project 4 — Village on Mars Company Profile

![MAIN_IMAGE](vom_main.png)

**Tech Stack:** PHP Laravel, Inertia.js (React), Filament  

**Description:**  
Built a dynamic company profile website for *Village on Mars (VOM)*, a coconut sugar brand, with a fully manageable CMS and structured content system.

**Key Contributions & Features:**
- Developed multi-page website (Homepage, Articles, Catalog, Gallery, FAQ, Testimonials)
- Implemented dynamic article system with WYSIWYG editor
- Built product catalog with detailed product pages
- Designed testimonial and FAQ modules to improve user trust and engagement
- Enabled scalable content management for business growth

**Preview:**
![IMG_1](vom_1.png)
![IMG_2](vom_2.png)
![IMG_3](vom_3.png)
![IMG_4](vom_4.png)
![IMG_5](vom_5.png)
![IMG_6](vom_6.png)
![IMG_7](vom_7.png)
![IMG_8](vom_8.png)

---