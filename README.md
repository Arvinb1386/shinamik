<div align="center">

# Shinamik (`shinamik.ir`)

<p align="center">
  <strong>English</strong> | <a href="README.fa.md">فارسی</a>
</p>

**Full-Stack E-Commerce Platform, Admin & Financial Suite, and AI Shopping Assistant**

[![Website](https://img.shields.io/badge/Live%20Site-shinamik.ir-2ea44f?style=for-the-badge)](https://shinamik.ir)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)

> **Portfolio Showcase** — This repository presents the architecture and feature overview of **Shinamik**.  
> The source code is kept **private** (`All Rights Reserved`).

</div>

---

## Overview

**Shinamik** ([shinamik.ir](https://shinamik.ir)) is a custom-built, production full-stack e-commerce platform designed for high performance, Persian RTL typography, integrated Iranian payment & shipping workflows, an internal accounting/financial suite, and an AI-powered Persian customer support assistant.

---

## Key Features

### Storefront & Customer Experience
- **Modern RTL Storefront**: Custom Persian typography (`Vazirmatn`), responsive mobile-first layout with mobile bottom navigation, hero sliders, and skeleton loading states.
- **Product Discovery**: Category browsing, live search, incredible/special offers, recommended products, and detailed product views.
- **Shopping & Checkout**: Slide-over cart drawer, wishlist, coupon validation, map-based address/location picker, and real-time order tracking.
- **Customer Engagement**: Product reviews & ratings, ticketing/support system, FAQ, magazine & educational content views.

### Admin, Operations & Financial Suite
- **Management Dashboard**: Full control over products, categories, orders, users, role-based admin access, hero banners, special offers, and customer support.
- **Financial & Accounting Modules**: Cashflow tracking, expense management, tax configuration, refunds, financial documents, product accounting, transaction logs, and audit trails.

### Integrations & AI
- **AI Shopping Assistant**: Persian-language AI support guide connected to live store product catalog, pricing, and availability.
- **Payment Gateways**: Integrated with **Zarinpal** and **Digipay** (request, callback, and status verification).
- **Shipping & Logistics**: **Tapin** integration for live shipping cost calculation, address resolution, and parcel registration.
- **Authentication & Messaging**: JWT-based authentication with **SMS.ir** OTP verification and notifications.

---

## Architecture

```text
┌──────────────────────────────────────────────────────────┐
│                  Frontend (React + Vite)                 │
│     Storefront • Cart & Checkout • Admin & Dev Panels    │
└────────────────────────────┬─────────────────────────────┘
                             │ REST API / JSON
┌────────────────────────────▼─────────────────────────────┐
│             Backend (Node.js / Express + Next.js)        │
│   Auth (JWT/OTP) • AI Assistant • Payments • Shipping    │
└────────────────────────────┬─────────────────────────────┘
                             │ Prisma ORM
┌────────────────────────────▼─────────────────────────────┐
│              Database & Infra (PostgreSQL + Docker)      │
└──────────────────────────────────────────────────────────┘
```

---

## Tech Stack

- **Frontend**: React, TypeScript, Vite
- **Backend**: Node.js, Express, Next.js API Routes
- **Database & Caching**: PostgreSQL, Prisma ORM, Redis
- **Infrastructure**: Docker Compose
- **External Services**: Zarinpal, Digipay, Tapin, SMS.ir, LLM API

---

## Copyright

**Copyright © 2026 Arvin ([Arvinb1386](https://github.com/Arvinb1386)). All Rights Reserved.**  
This repository contains only project documentation as a portfolio showcase; source code is proprietary and private.
