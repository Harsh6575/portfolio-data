---
title: "Spotify Clone - Music Streaming App"
slug: spotify-clone
description: "A music streaming app with song uploads, a custom player and Stripe premium subscriptions."
category: Early work
role: "Solo, learning project"
status: Completed
date: "Aug - Sep 2023"
technologies:
  - Next.js
  - React
  - TypeScript
  - Node.js
  - Tailwind CSS
  - PostgreSQL
  - Supabase
  - Stripe
  - Zustand
features:
  - Song upload with audio and cover image storage
  - Custom audio player with playback controls
  - Liked songs and personal library
  - Search across the song catalog
  - Premium subscription checkout and billing with Stripe
  - Email/password and OAuth authentication via Supabase
links:
  - type: github
    label: Code
    url: https://github.com/harsh6575/spotify-clone
order: 9
hidden: true
---

A Spotify clone I built in 2023 to learn Supabase and Stripe. It covers song upload, search, playback and premium subscriptions.

## How It Works

- Supabase covers authentication, a Postgres database, and file storage in one project, so uploaded songs and cover images are stored and served without standing up a separate backend service.
- Tracks go up with their metadata through an upload modal, and songs, liked-song relations, and user records all live as related Postgres tables.
- Playback runs through a custom audio player built on `use-sound`, with Zustand holding the player state so it survives navigation between pages instead of resetting on every route change.
- Stripe handles premium subscriptions. Products, prices, and customer billing get synced into Supabase tables (`customers`, `products`, `prices`, `subscriptions`), and subscription status from those tables is what gates the premium features.
- Tailwind CSS and Radix UI primitives (dialogs, sliders) round out the player and modal interfaces.

## Tech Stack

- **Next.js, React, TypeScript & Node.js** for the full-stack application
- **Supabase & PostgreSQL** for auth, relational database, and file storage
- **Stripe** for subscription billing
- **Zustand** for player and modal state
- **Tailwind CSS & Radix UI** for the interface
