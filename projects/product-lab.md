---
title: "Product Lab"
slug: product-lab
description: "A research notebook for deciding what to build next, based on what worked or failed for existing products."
category: Product
role: "Solo, personal tool"
status: In Progress
date: "Dec 2026 - Present"
technologies:
  - Next.js
  - React
  - TypeScript
  - Tailwind CSS
  - shadcn/ui
  - TanStack Query
  - TanStack Table
  - Zod
  - MongoDB
  - Mongoose
features:
  - Eight research questions answered for each product
  - Findings marked as fact, opinion or assumption
  - Opportunities linked to the findings behind them
  - Launch suggestions from Hacker News
links: []
order: 5
hidden: false
---

Product Lab is a tool I'm building for myself. Picking the next project from a list of ideas is mostly guessing, so here I study real products first: what problem they solved, who paid, and why they grew or shut down.

## How it works

- Every product is studied with the same eight questions, such as who has the problem, who pays and what else exists. Unanswered questions stay visible as gaps.
- Each finding is marked as a fact, an opinion or an assumption, and can link to its source.
- When the same problem shows up in several products, it becomes an opportunity, linked to the findings behind it.
- A search on Hacker News suggests recent launches for a topic. Nothing becomes a product until I add it.

```mermaid
flowchart LR
    H["Hacker News launches"] -. "suggests" .-> P["Product"]
    P --> F["Findings for 8 questions"]
    F --> O["Opportunity"]
```

## Decisions

- **Evidence can't disappear quietly.** A finding used by an opportunity can't be deleted until it is unlinked.
- **Running a search twice is safe.** Launches are unique by their Hacker News id, so repeats are never added.
- **Sessions live in the database.** Logged-in devices can be listed and logged out one by one, and passwords are stored as scrypt hashes.
- **Accounts are added by the owner.** It is for me and a few people, so there is no public sign-up.

## Where it is now

It is new and runs on my own machine. It isn't deployed yet. The next step is to research five real products with it and see what gets in the way.
