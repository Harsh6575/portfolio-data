---
title: "Pump Inventory"
slug: pump-inventory
description: "Stock tracking for a family-run water pump manufacturer. Recording a batch of pumps deducts the parts it used."
category: Product
role: "Solo, built for a small manufacturer"
status: In use
date: "Nov 2026 - Present"
technologies:
  - Next.js
  - React
  - TypeScript
  - Tailwind CSS
  - shadcn/ui
  - Zod
  - PostgreSQL
  - Drizzle ORM
  - Vercel
features:
  - Production entries that deduct parts from a parts list for each pump model
  - Purchases, faulty parts and stock corrections
  - Stock history and an activity log
  - Admin and staff roles
links: []
order: 1
hidden: false
---

## The problem

A family-run water pump manufacturer in India kept its parts stock in a paper register. When pumps were made, someone had to remember which parts went into that model and subtract each one by hand. Not everyone who wrote in the register knew what was inside every pump, so deductions got missed, and the mistakes only showed up at the yearly physical count.

I built this on my own, from working out the requirements with them to the design, the code and the releases.

## How it works

Each pump model has a parts list with the quantity used per pump. To record production, you pick the model and enter how many were made. The app shows every part it will deduct, and you can adjust a quantity with a reason if a different amount was used.

```mermaid
flowchart LR
    A["Pump model + number made"] --> B["Parts list x quantity"]
    B --> C["Adjust if needed"]
    C --> D["Batch saved"]
    D --> E["Parts deducted"]
    D --> F["Activity log"]
```

- Purchases add stock, faulty parts reduce it, and an admin can correct a part's stock after a physical count.
- A batch recorded by mistake can be edited or archived, and the stock moves back by the right amount.
- Every change is in the stock history, so a difference at the next count can be traced to an entry.
- Admins manage parts, pump models and team members. Staff record the daily entries.

## Decisions

- **Stock is calculated, not stored.** A part's stock is the sum of its entries, so editing a batch can't leave a wrong total behind.
- **One transaction per save.** An entry, its part lines and its activity log row are saved together or not at all.
- **A retry never records twice.** Each new entry carries an idempotency key, so pressing save again on a bad connection returns the first result.
- **Two people can work at once.** Part rows are locked in a fixed order while stock changes. If someone else edited a batch after you opened it, your save is refused and you are asked to reload.
- **Stock can go below zero.** The app warns but still saves, because the pumps were already made and the record should say so.

## Where it is now

Version 1 is released and the team is using it. There is no automated test suite yet. Billing and accounts stay in the software they already use.
