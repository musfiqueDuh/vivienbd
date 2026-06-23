<div align="center">

# Vivien Lifestyle — Live Client Commerce Platform

### A private client build documented as a public engineering, product, and case-study archive.

This repository does **not** expose the production codebase. It documents the thinking, architecture, technical decisions, UX systems, infrastructure choices, proof gaps, and future roadmap behind a live full-stack client project.

<br />

[![Case Study](https://img.shields.io/badge/Read_Case_Study-111827?style=for-the-badge&logo=readme&logoColor=white)](#case-study-map)
[![Private Client Project](https://img.shields.io/badge/Client_Code-Private-red?style=for-the-badge&logo=github&logoColor=white)](#why-this-repo-exists)
[![Live System](https://img.shields.io/badge/Status-Live_Project-16a34a?style=for-the-badge&logo=vercel&logoColor=white)](#project-snapshot)
[![Built Solo](https://img.shields.io/badge/Built_By-Solo_Full--Stack_Builder-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white)](#what-i-owned)

<br />

<img src="./assets/hero-vivien-showcase.png" alt="Vivien Lifestyle storefront and admin showcase" width="900" />

<br />
<br />

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Sharp](https://img.shields.io/badge/Sharp-Media_Pipeline-111827?style=flat-square&logo=sharp&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_VPS-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-Process_Manager-2B037A?style=flat-square&logo=nodedotjs&logoColor=white)
![Web Push](https://img.shields.io/badge/Web_Push-Admin_Alerts-2563EB?style=flat-square&logo=googlemessages&logoColor=white)

</div>

---

## Why This Repo Exists

This repository is a **public documentation layer** for a private client project.

The original production repository contains client-specific business logic, credentials, operational data, and implementation details that should not be public. Instead of exposing that private code, this repo shows how I approached the project as a builder:

- product strategy
- brand-led interface design
- full-stack architecture
- custom commerce logic
- admin workflow design
- media pipeline decisions
- order lifecycle design
- production infrastructure
- future growth strategy

> The purpose is not to show every line of code. The purpose is to show judgment, ownership, and system thinking behind a real client build.

---

## Project Snapshot

| Area | What was built |
| --- | --- |
| Brand experience | A custom storefront for a premium candle and lifestyle brand |
| Commerce flow | Product browsing, filtering, checkout, payment rules, and custom-order support |
| Admin operations | Protected admin workflows for product, media, variant, order, and merchandising control |
| Media system | Processed image variants, durable object storage, and responsive delivery strategy |
| Data model | Relational product, variant, order, payment, customer, media, and admin structures |
| Infrastructure | Linux VPS deployment with Nginx reverse proxy and PM2 process supervision |
| Growth foundation | Roadmap for analytics, retention, automation, subscriptions, and business intelligence |

---

## What I Owned

<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/figma/figma-original.svg" width="42" alt="Design" />
      <br />
      <strong>Product & Design</strong>
      <br />
      Brand direction, storefront structure, mobile-first UX, visual hierarchy, motion feel.
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" width="42" alt="Next.js" />
      <br />
      <strong>Frontend System</strong>
      <br />
      Next.js App Router, React composition, product surfaces, filtering, cart flow.
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="42" alt="PostgreSQL" />
      <br />
      <strong>Backend Logic</strong>
      <br />
      Prisma schema, checkout rules, order lifecycle, admin routes, data integrity.
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" width="42" alt="Nginx" />
      <br />
      <strong>Production Ops</strong>
      <br />
      VPS deployment, Nginx reverse proxy, PM2 runtime management, environment setup.
    </td>
  </tr>
</table>

---

## Core Positioning

This was not treated as a basic e-commerce template.

The stronger interpretation is:

> I built a brand-controlled commerce system where storefront experience, checkout behavior, admin control, media handling, and operational workflows connect into one production-minded digital business asset.

---

## Architecture Overview

```txt
Customer Storefront
  ├─ Brand-led landing sections
  ├─ Product discovery and filtering
  ├─ Product detail surfaces
  ├─ Cart and checkout flow
  └─ Custom order pathways

Application Layer
  ├─ Next.js App Router
  ├─ React server/client composition
  ├─ Cached storefront data
  ├─ Route handlers
  └─ Validation and business rules

Data & Media Layer
  ├─ Prisma ORM
  ├─ PostgreSQL relational schema
  ├─ Product / variant / order / payment models
  ├─ Cloudflare R2 object storage
  └─ Sharp-based media processing

Operations Layer
  ├─ Protected admin access
  ├─ Product and variant management
  ├─ Media manager
  ├─ Order lifecycle tracking
  ├─ Admin push notifications
  └─ Merchandising controls

Infrastructure Layer
  ├─ Linux VPS
  ├─ Nginx reverse proxy
  ├─ PM2 process supervision
  └─ Production environment management
```

---

## System Modules

| Module | Purpose | Why it matters |
| --- | --- | --- |
| Storefront | Presents the brand, products, collections, and promotional surfaces | Converts the site from a plain catalog into a controlled selling environment |
| Product system | Handles products, variants, media, tags, labels, and selling modes | Gives the owner control over how products behave and appear |
| Checkout system | Validates order rules, payment requirements, custom notes, and variant integrity | Turns messy customer requests into structured operational records |
| Admin system | Controls products, orders, media, merchandising, and operational states | Reduces dependency on scattered manual workflows |
| Media pipeline | Processes and stores responsive image variants | Supports visual quality without unmanaged asset bloat |
| Notification layer | Alerts the admin about important order events | Connects customer action to operator response faster |
| Infrastructure | Runs the app through VPS, Nginx, PM2, and PostgreSQL | Shows responsibility beyond local demo development |

---

## Case Study Map

| Document | Focus | Read when you want to understand... |
| --- | --- | --- |
| [`vivien-master-journal.mdx`](./vivien-master-journal.mdx) | Narrative backbone | How the project should be framed beyond “a candle store” |
| [`vivien-creative-control.mdx`](./vivien-creative-control.mdx) | Admin and behavior governance | How product data controls storefront behavior |
| [`vivien-performance-infrastructure.mdx`](./vivien-performance-infrastructure.mdx) | Performance and deployment | How the build was approached as a production-minded system |
| [`vivien-future-strategy.mdx`](./vivien-future-strategy.mdx) | Roadmap and transferability | How the platform can evolve into retention, automation, and BI layers |
| [`vivien-claims-proof-gaps.mdx`](./vivien-claims-proof-gaps.mdx) | Honest proof boundaries | Which claims are safe now and which need measurable evidence |

---

## Proof-Oriented Claims

| Claim | Current status | Safe wording |
| --- | --- | --- |
| Full-stack ownership | Strong | Designed and built across storefront, backend logic, admin operations, media handling, and deployment thinking |
| Custom commerce logic | Strong | Built custom product, variant, checkout, order, and admin workflows rather than relying only on template behavior |
| Admin-controlled storefront governance | Strong | Admin tools influence product behavior, merchandising, media, and storefront presentation |
| Conversion-aware UX | Strong but not measured | Designed product discovery, checkout, trust surfaces, and custom-order paths with conversion intent |
| Performance optimization | Architecture-backed, not benchmark-backed | Built with caching, responsive media, and loading behavior decisions intended to improve browsing fluidity |
| Business impact | Needs owner feedback or analytics | Designed to reduce manual order handling and improve operational clarity |
| Revenue/conversion lift | Not claimed yet | Requires analytics, funnel data, or before/after evidence before making numeric claims |

---

## Visual Evidence Plan

Use visuals as proof surfaces, not decoration.

| Asset | Suggested file path | What it should prove |
| --- | --- | --- |
| Hero showcase | `./assets/hero-vivien-showcase.png` | Premium storefront atmosphere and project scale |
| Order lifecycle diagram | `./assets/order-lifecycle.png` | Customer action becomes structured admin workflow |
| Admin notification screenshot | `./assets/admin-notification.png` | Operational alerting after checkout |
| Product editor screenshot | `./assets/product-editor.png` | Admin controls variants, selling modes, media, and merchandising |
| Storefront governance crop | `./assets/storefront-governance.png` | Backend-controlled product presentation |
| Infrastructure diagram | `./assets/infrastructure-map.png` | VPS, Nginx, PM2, app, database, and media storage relationship |
| Performance proof | `./assets/performance-proof.png` | Lighthouse/Web Vitals only after measurement exists |

### Image Style Direction

For this repo, the best visuals are:

- clean desktop/mobile mockups
- cropped admin screenshots with callout labels
- architecture diagrams
- before/after workflow diagrams
- short GIFs of product filtering, checkout, and admin editing
- cinematic hero image for the first impression

Avoid dumping random full-page screenshots. Every image should answer one question: **what does this prove?**

---

## Future Roadmap

| Layer | Future direction | Business value |
| --- | --- | --- |
| Revenue intelligence | Product views, add-to-cart, checkout start, checkout completion, drop-off tracking | Makes design and merchandising decisions measurable |
| Retention marketing | Abandoned cart, thank-you flows, reorder reminders, win-back campaigns | Moves the brand beyond one-time transactions |
| Support automation | Order tracking, FAQ automation, AI-assisted support, issue workflows | Reduces repetitive customer support load |
| Subscription commerce | Monthly candle boxes, pause/skip/swap logic, customer portal | Creates recurring revenue possibilities |
| Advanced merchandising | Recommendations, bundles, scheduled campaigns, inventory-sensitive display | Gives the owner stronger selling control |
| Multi-channel feeds | Google Shopping, Meta Catalog, TikTok Shop, structured product exports | Turns the website into the product source of truth |
| Business intelligence | Revenue dashboard, order velocity, repeat customers, best-selling variants | Helps the owner make faster operational decisions |

---

## What This Proves

| Lens | Evidence from the project |
| --- | --- |
| Builder | I can turn an ambiguous business need into a working full-stack product |
| Designer | I can shape premium visual direction while respecting usability and conversion flow |
| Developer | I can model data, build workflows, handle media, protect admin routes, and deploy production systems |
| Operator | I can think about the person running the business, not only the person visiting the website |
| Strategist | I can position a project for future analytics, retention, automation, and growth systems |

---

## Privacy Boundary

This public documentation intentionally excludes:

- private client repository access
- credentials or environment variables
- production database content
- customer data
- internal business-sensitive logic
- private admin URLs
- proprietary client assets that should not be redistributed

The goal is to make the work understandable without making the client vulnerable.

---

## Recommended Repo Structure

```txt
.
├── README.md
├── vivien-master-journal.mdx
├── vivien-creative-control.mdx
├── vivien-performance-infrastructure.mdx
├── vivien-future-strategy.mdx
├── vivien-claims-proof-gaps.mdx
└── assets/
    ├── hero-vivien-showcase.png
    ├── order-lifecycle.png
    ├── admin-notification.png
    ├── product-editor.png
    ├── storefront-governance.png
    ├── infrastructure-map.png
    └── performance-proof.png
```

---

## Final Positioning

> I do not only build websites. I build controllable digital business assets that connect brand experience, user behavior, operational workflow, and production engineering.

<div align="center">

<br />

[![Back to Top](https://img.shields.io/badge/Back_to_Top-111827?style=for-the-badge&logo=github&logoColor=white)](#vivien-lifestyle--live-client-commerce-platform)

</div>
