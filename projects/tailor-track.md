---
title: "Tailor Track"
slug: tailor-track
description: "A customer and measurement app for a family member's tailoring shop, with a web app, a mobile app and one API."
category: Product
role: "Solo, independent product"
status: In Progress
date: "Oct 2025 - Present"
technologies:
  - Next.js
  - Tailwind CSS
  - shadcn/ui
  - React Native
  - Expo
  - Node.js
  - Express
  - TypeScript
  - PostgreSQL
  - Prisma
  - Redis
  - TanStack Query
  - Zustand
  - Zod
  - Turborepo
  - Vitest
  - Docker
  - Jenkins
  - SonarQube
features:
  - Accounts can belong to several shops, as owner or staff
  - One Zod validation layer shared by web, mobile and API
  - 320+ API tests, unit and integration, and a Jenkins pipeline
  - Designed around the day-to-day work of a family-run tailoring shop
  - Customer management with per-customer measurement records
  - Cookie-based auth for web, token + SecureStore auth for mobile
  - Mobile app built with Expo, covering auth, shops, customers, and measurements
  - Jenkins pipeline for lint, typecheck, tests, build, and Docker images
  - Redis-backed rate limiting, structured request logging, and bcrypt password hashing
  - Today screen that opens any customer by their shop number
  - Fast measurement entry with garment presets, last-time values and quarter inches typed as 38.5, 38 1/2 or 38½
  - Printed slips and WhatsApp sharing, with optional Gujarati measurement names
links: []
order: 2
hidden: false
---

## The problem

A family member runs a tailoring shop, and like most small shops in India it keeps customer measurements in a notebook. Measurements are taken at the counter, often with the customer standing there, and finding someone's last measurements means flipping pages. Tailor Track is meant to replace that notebook: look up a customer's last measurements, record a new sheet at the counter, and share it with the karigar (the craftsman who cuts and stitches) or the customer.

I'm building it on my own: the API, the web app and the mobile app. It is still in progress, and the shop isn't using it yet.

## Version 1 (Oct 2025 - Feb 2026)

The first version did one job: keep customers and their measurements somewhere better than a notebook. It was two separate repositories, a Next.js web app with shadcn/ui and an Express and TypeScript API on PostgreSQL. There was no mobile app.

Building it was also how I learned backend development, and it showed me what the notebook actually did well: it was fast at the counter, and it worked without a connection.

## The current version (Jun 2026 - present)

I rebuilt Tailor Track around what version 1 taught me:

- **A redesigned interface** built around the counter. The day starts on a Today screen: type a customer's shop number and press Enter to open them. Taking a sheet uses kurta, sherwani and suit presets, moves field to field on Enter, shows last time's value under each field, and accepts quarter inches the way tailors write them (38.5, 38 1/2 or 38½).
- **A reworked backend.** The API is still Node.js, Express and TypeScript, now layered into routes, services and repositories, with Prisma on PostgreSQL and Redis for rate limiting and revoking tokens.
- **Mobile apps.** A React Native (Expo) app for Android and iOS, built for one-handed use at the counter. It reads and saves offline and syncs in order when the connection is back. The web app and the mobile app are separate clients of the same API.
- **Sharing the way shops already work.** A sheet goes out as a WhatsApp message or prints as a slip from the web, with Gujarati measurement names next to the English ones if the shop wants them.
- **Multiple shops per account**, with owner and staff roles, and every customer gets a shop number that is never reused.

```mermaid
flowchart LR
    subgraph shared["Shared packages"]
        V["Zod validation"]
        U["UI components"]
    end
    W["Next.js web app"] -- "httpOnly cookies" --> API["Express API"]
    M["React Native (Expo) app"] -- "Bearer token from SecureStore" --> API
    V -.-> W & M & API
    U -.-> W
    API --> PG[("PostgreSQL via Prisma")]
    API --> R[("Redis")]
```

## How the backend handles a request

Every request is logged and passes a Redis-backed rate limiter. Protected routes then check the JWT and a Redis denylist, so logout, password change and account deletion revoke the current token immediately. Shop routes also check that the caller belongs to that shop.

```mermaid
flowchart TD
    A["Request"] --> B["morgan → winston logging"] --> C["Rate limiter (Redis)"] --> D["JWT check + denylist (Redis)"] --> E["Shop membership check"] --> F["Route → service → repository"] --> G[("PostgreSQL")]
```

A few decisions behind it:

- **Redis failing is not an outage.** If Redis goes down, customers and sheets keep working and only sign-in asks the user to retry.
- **One set of validation rules.** The same Zod schemas validate input in the API, the web app and the mobile app.
- **Unsafe config refuses to start.** In production the API won't boot with a weak or example JWT secret.

## Testing and delivery

- The API has 320+ tests written with Vitest and Supertest: unit tests for services, middleware, routes and utilities, plus integration tests for auth, customers and measurements against a real database.
- A Jenkins pipeline runs lint, typecheck, tests, the build and Docker images, and Turborepo limits each stage to the packages that changed. SonarQube runs separately over the whole repo for code quality and API test coverage.

## What's next

Orders and delivery tracking, payments and invoices, and staff invitations are not built yet.
