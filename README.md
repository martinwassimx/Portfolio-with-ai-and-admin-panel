<div align="center">

# AI Portfolio & Admin Panel

### Full-stack developer portfolio powered by Smart Portfolio Auto-Fill 2.0 (Generative AI CV parser), live Theme Studio, and dual-layer persistence

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-22D3EE?style=for-the-badge&logo=vercel&logoColor=F4F7FF&labelColor=060B16)](https://ai-portfolio-with-admin-panel.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16.4-3B82F6?style=for-the-badge&logo=next.js&logoColor=F4F7FF&labelColor=060B16)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%2015%2B-10B981?style=for-the-badge&logo=supabase&logoColor=F4F7FF&labelColor=060B16)](https://supabase.com/)
[![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge&labelColor=060B16)](LICENSE)

[Live Demo](https://ai-portfolio-with-admin-panel.vercel.app) · [Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Tech Stack](#tech-stack)

</div>

---

## Overview

**AI Portfolio & Admin Panel** turns updating a developer portfolio into a 1-click workflow. Upload a PDF resume (or paste plain text) inside the private `/admin` panel, and the **Smart Portfolio Auto-Fill 2.0** engine extracts, enriches, and publishes your bio, skills, projects, experience, education, and certifications automatically—backed by **Supabase PostgreSQL (RLS)** with a zero-config local JSON fallback.

| Attribute | Details |
| :--- | :--- |
| **AI Engine** | Google Gemini 1.5 Flash, OpenAI GPT-4o-mini, or built-in offline heuristics |
| **Admin Modules** | 18 dedicated management screens under `/admin` |
| **Data Layer** | Dual-store: Supabase PostgreSQL (16 tables + RLS) & local JSON fallback |
| **Themes** | 12 atmosphere presets with real-time CSS custom property studio |

---

## Features

### Public Portfolio Experience
- **Hero & Narrative Bio (`#about`)**: Responsive hero typography, live availability badge, downloadable CV trigger, ambient radial glow orbs, and structured 3-paragraph biography.
- **Competency Matrix (`#skills`)**: 5-category taxonomy with weighted proficiency ratings and color-coded badges.
- **Featured Projects & Deep Case Studies (`/projects/[slug]`)**: Dynamic project cards linking to full case study pages with problem statements, architecture, code blocks, callouts, and metric counters.
- **Timelines & Credentials**: Chronological `#education`, `#experience`, and `#certifications` sections with verification links.
- **Validated Contact Form (`#contact`)**: Zod validation, anti-spam honeypot (`_hp`), and in-memory IP rate limiting (5 requests / 10 min).

### Administrative Control Panel (`/admin`)
- **Smart Portfolio Auto-Fill 2.0 (`/admin/cv-import`)**: PDF/text parsing (`unpdf` / `pdf-parse`), persona tone modeling (`Senior Engineer`, `Founder & Visionary`, `Product Innovator`, `Concise`), 3-stage bio synthesis, project case-study expansion, skill proficiency classifier, automatic atmosphere theme recommendation, live 0–100% readiness scorecard, Merge/Replace modes, and verified **Clear All Portfolio Data** reset.
- **Full Content CMS**: Dedicated editors for Hero Content, About, Skills Studio, Case Study Builder, Education, Experience, Certifications, Inquiries Inbox, Media Library, Layout & Sections, Navigation & Footer, SEO & Metadata, Website Settings, Security Audit, and Activity Log.
- **Theme & Colors Studio (`/admin/theme`)**: Live preview across 12 atmosphere presets and custom color pickers without page reloads.

---

## Architecture

### System Flow

```mermaid
graph TD
    subgraph PublicFlow ["Public Visitor Flow"]
        Browser["Visitor Browser"] -->|GET /| Page["app/page.tsx (RSC)"]
        Page --> ServerStore["lib/db/server-store.ts"]
        ServerStore -->|Read| SupabaseDB[("Supabase PostgreSQL")]
        ServerStore -.->|Fallback| LocalJSON[("data/portfolio-store.json")]
        Browser -->|POST /api/contact| ContactRoute["app/api/contact/route.ts"]
        ContactRoute -->|Validate & Honeypot| SupabaseDB
    end

    subgraph AdminFlow ["Admin Management Flow"]
        AdminBrowser["Admin Browser (/admin)"] -->|CV Upload| ParseRoute["app/api/cv/parse/route.ts"]
        ParseRoute --> ParserEngine["lib/cv/parser.ts"]
        ParseRoute --> AIEngine["lib/cv/ai-enhancer.ts"]
        AdminBrowser -->|Apply Updates| StoreRoute["app/api/store/route.ts"]
        StoreRoute -->|Service Role| SupabaseDB
        StoreRoute -->|Mirror| LocalJSON
    end
```

### API Reference

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/contact` | Submit contact inquiry (honeypot + rate limit) | No |
| `POST` | `/api/cv/parse` | Parse PDF / raw text CV into structured entities | Admin |
| `POST` | `/api/cv/ai-enhance` | Run generative AI bio, project & theme enrichment | Admin |
| `GET` | `/api/store` | Retrieve entity data by key | No |
| `POST` | `/api/store` | Batch or single entity synchronization | Admin |
| `POST` | `/api/store/reset` | Wipe dynamic portfolio data & reset defaults | Admin |
| `POST` | `/api/upload` | Upload media to local uploads & Supabase Storage | Admin |

### Directory Structure

```text
Portfolio-with-ai-and-admin-panel/
├── app/                # Next.js App Router (public, /projects/[slug], /admin, /api)
├── components/         # Public sections, admin panels, project blocks & UI atoms
├── lib/                # cv/, db/, security/, supabase/, theme/, validation/
├── docs/               # ARCHITECTURE.md, API.md, DATABASE.md
├── supabase/migrations/# 3 sequential SQL migrations (16 tables + RLS + Storage)
├── public/             # Static assets & icons
├── SETUP.md            # Detailed setup guide
└── CONTRIBUTING.md     # Contribution guidelines
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | Next.js 16.4 (App Router, Turbopack) | RSC, routing & API handlers |
| **UI Library** | React 19.3 + Tailwind CSS v4 | Component architecture & live theme tokens |
| **Icons & Motion** | Lucide React + Framer Motion | Icons & micro-animations |
| **Validation** | React Hook Form + Zod | Strict form & API schema validation |
| **Database** | Supabase (PostgreSQL 15+ / RLS) | Primary cloud store + Storage buckets |
| **Document Parsing** | `unpdf` + `pdf-parse` | PDF resume extraction |

---

## Getting Started

### Prerequisites

- **Node.js** `v20+` and **npm** `v10+`
- Optional: [Supabase](https://supabase.com) project for cloud mode (works out-of-the-box locally)

### Installation

```bash
# Clone repository
git clone https://github.com/martinwassimx/Portfolio-with-ai-and-admin-panel.git
cd Portfolio-with-ai-and-admin-panel

# Install dependencies
npm install
cp .env.example .env.local
```

### Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
GEMINI_API_KEY=                # Optional: Gemini 1.5 Flash
OPENAI_API_KEY=                # Optional: GPT-4o-mini
```

### Database Setup (Cloud Mode)

Run these migrations in order in **Supabase SQL Editor**:
1. `supabase/migrations/20261010000000_initial_schema.sql`
2. `supabase/migrations/20261010000001_storage_setup.sql`
3. `supabase/migrations/20261010000002_certifications.sql`

> The first user created in Supabase Auth is automatically assigned the `admin` role via trigger. Manual grant:
> ```sql
> UPDATE public.profiles SET role = 'admin' WHERE email = 'your-email@example.com';
> ```

### Run & Build

```bash
npm run dev    # http://localhost:3000 and http://localhost:3000/admin
npm run build  # Typecheck & compile production build
npm run lint   # ESLint static analysis
```

---

## Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [API Reference](docs/API.md)
- [Database Schema & RLS](docs/DATABASE.md)
- [Setup Guide](SETUP.md)
- [Contributing Guide](CONTRIBUTING.md)

---

## License

Released under the [MIT License](LICENSE). Copyright © 2026 **Martin Wassim**.

---

<div align="center">

**[Portfolio](https://www.martinx.work/) · [GitHub](https://github.com/martinwassimx) · [LinkedIn](https://www.linkedin.com/in/martin-wassim/) · [Systemize EG](https://www.systemize-eg.tech/) · [Email](mailto:martinwassims@gmail.com)**

<sub>Built & maintained by <b>Martin Wassim</b> · © 2026</sub>

</div>
