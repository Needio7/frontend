<p align="center">
  <img src="./assets/logo.png" width="140" alt="Needio Technologies Logo" />
</p>

# Needio Frontend Architecture & Screen Documentation

<p align="center">
  <img src="https://img.shields.io/badge/Framework-React%2018-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Bundler-Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Language-TypeScript%205-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Mobile-Capacitor%208-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor" />
  <img src="https://img.shields.io/badge/Screens-64%20Screens%20Documented-863bff?style=flat-square" alt="Screens" />
</p>

> **Authoritative guide to Needio's frontend architecture, client frameworks, directory organization, and comprehensive 64-screen application catalog.**

Welcome to the **Needio Frontend Hub**. This repository is created specifically for frontend and mobile engineers to quickly understand our user interface architecture, screen catalog, state management patterns, and build systems.

---

## 🧭 Quick Summary of the Application

Needio is a dual-persona on-demand gig workforce and event staffing application connecting:
1. **Gig Workers**: Searching shifts, applying with 1-click, GPS geofenced check-in, tracking real-time earnings, and instant UPI withdrawals.
2. **Event Organizers & Companies**: Posting vacancies, managing candidate rosters, verifying live on-site attendance, and downloading invoices.
3. **Event Captains**: On-site squad leaders coordinating group arrivals and milestone completions.

---

## 📚 Frontend Documentation Index

| Guide | Description |
| :--- | :--- |
| [**1. Tech Stack & Frameworks**](./docs/01_TECH_STACK_AND_FRAMEWORKS.md) | Comprehensive overview of React 18, Vite, TypeScript, Tailwind CSS, Lucide React, and Capacitor 8. |
| [**2. Complete Screen Catalog**](./docs/02_SCREEN_CATALOG_AND_USER_FLOWS.md) | **Full breakdown of all 64 screens**: Purpose, routes, primary actions, and components. |
| [**3. Component Hierarchy**](./docs/03_COMPONENT_HIERARCHY.md) | Reusable UI design system: Buttons, Cards, Modals, Drawers, Navigation bars, and Badges. |
| [**4. State & Routing Architecture**](./docs/04_STATE_AND_ROUTING.md) | Client-side routing, persona access gates (Worker vs Company), and reactive store patterns. |
| [**5. Mobile Capacitor Setup**](./docs/05_MOBILE_CAPACITOR_SETUP.md) | Android 15 edge-to-edge support, Geolocation, Camera capture, and native hardware back-button handling. |
| [**6. Developer Quickstart**](./docs/06_DEVELOPER_QUICKSTART.md) | Step-by-step commands to run the dev server, execute tests, and build Android APK/AAB packages. |

---

## 🏗️ High-Level Directory Layout

```
needio/
├── android/                   # Capacitor native Android shell
├── public/                    # Static assets, icons, manifest.json
├── src/
│   ├── app/
│   │   ├── components/        # Reusable UI widgets, Modals, Drawers, Navigation bars
│   │   │   ├── auth/          # OTP digit inputs, login forms
│   │   │   ├── company/       # Candidate roster cards, live attendance tables
│   │   │   ├── jobs/          # Job cards, category filters, map pins
│   │   │   ├── layout/        # Bottom tab bar, top header, status banners
│   │   │   └── ui/            # Buttons, dialogs, badges, tooltips
│   │   ├── screens/           # 64 Application screens (Worker, Company, Captain, Shared)
│   │   └── store/             # Reactive application state (User, Jobs, Chat, Bookings)
│   ├── lib/                   # API bindings, geofencing math, date formatters
│   └── styles/                # Tailwind CSS configuration and theme tokens
├── index.html                 # HTML entrypoint & viewport meta tags
├── package.json
└── vite.config.ts             # Vite build & plugin configuration
```

---

## 🛠️ Local Development Quickstart

```bash
# 1. Clone repository
git clone https://github.com/Needio7/needio.git
cd needio

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev

# 4. Open in browser
# http://localhost:5173
```

---

## 🔒 Confidentiality & IP Notice

Copyright © 2026 Needio Technologies. All rights reserved.  
This documentation is proprietary to Needio Technologies. Unauthorized distribution or reproduction is strictly prohibited.
