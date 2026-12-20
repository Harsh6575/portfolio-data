---
title: "Hotel Reservation Platform"
slug: hotel-reservation-platform
description: "A booking marketplace in the style of Airbnb: host listings, map search and date-range reservations."
category: Early work
role: "Solo, learning project"
status: Completed
date: "May - Jun 2023"
technologies:
  - Next.js
  - React
  - TypeScript
  - Node.js
  - Tailwind CSS
  - Prisma
  - MongoDB
  - NextAuth.js
  - React-Leaflet
  - Cloudinary
  - Zustand
features:
  - Multi-provider authentication - GitHub, Google, and email/password
  - Host workflow for creating listings with Cloudinary image uploads
  - Search and filtering by category, location, dates, and guests
  - Interactive map-based location search and picker
  - Booking system with date-range reservations and price calculation
  - Favorites and a dedicated trips/reservations dashboard
  - Responsive layout
links:
  - type: github
    label: Code
    url: https://github.com/harsh6575/airbnb-clone
order: 7
hidden: true
---

An Airbnb clone I built in 2023 to learn full-stack development. It covers the main booking flow, from browsing listings to confirming a reservation.

## How It Works

- Authentication runs through NextAuth.js with GitHub, Google, and a bcrypt-backed credentials flow, so there is more than one way to sign up.
- Hosts list properties through a multi-step form, and photos go straight to Cloudinary instead of sitting on the application server.
- Guests filter listings by category, location, dates and number of guests, and pick a location on a React-Leaflet map.
- Prisma sits over MongoDB as a type-safe ORM, modeling users, listings, reservations, and linked OAuth accounts as related entities, with reservation pricing derived from the selected date range.
- Zustand handles the lighter client state, modals and search filters, while Tailwind CSS keeps the UI usable from phone to desktop.
- Guests can favorite listings and track upcoming and past stays from a dedicated trips page.

## Tech Stack

- **Next.js, React, TypeScript & Node.js** for the full-stack application
- **Prisma & MongoDB** for type-safe, flexible-schema data storage
- **NextAuth.js** for multi-provider authentication
- **React-Leaflet** for interactive map search
- **Cloudinary** for image hosting
- **Zustand** for client-side UI state
