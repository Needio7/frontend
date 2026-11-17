# Frontend Tech Stack & Frameworks Overview

This document outlines the core client-side technologies, libraries, and design frameworks powering Needio.

---

## 1. Core Frameworks & Tooling

| Technology | Version | Purpose in Needio |
| :--- | :---: | :--- |
| **React** | `18.3.x` | Core UI library utilizing functional components, custom hooks, and concurrent rendering features. |
| **Vite** | `5.x` | Next-generation frontend build tool providing sub-second Hot Module Replacement (HMR) and optimized Rollup production builds. |
| **TypeScript** | `5.x` | Static typing with strict mode enabled (`strict: true`), ensuring compile-time safety across all screens and components. |
| **Tailwind CSS** | `3.4.x` | Utility-first styling framework driving our responsive design, dark mode tokens, and custom animation utilities. |
| **Capacitor** | `8.x` | Cross-platform native runtime packaging the web SPA into a high-performance Android 15 application. |

---

## 2. UI Libraries & Icon Systems

- **Lucide React** (`lucide-react`): Lightweight, customizable SVG icon set utilized throughout headers, buttons, cards, and bottom tabs.
- **Radix UI Primitives**: Accessible, unstyled UI primitives powering modals, tooltips, dialogs, and dropdown menus with built-in ARIA support.
- **Recharts**: Declarative charting library used for earnings breakdowns, shift hours, and company billing analytics.

---

## 3. Mobile Runtime Plugins (Capacitor 8)

| Plugin | Usage |
| :--- | :--- |
| `@capacitor/android` | Android native platform bridge and project container. |
| `@capacitor/geolocation` | GPS coordinate capture for geofenced venue check-ins. |
| `@capacitor/camera` | Document and student ID photo capture for verification. |
| `@capacitor/app` | Native hardware back-button listener to prevent accidental app exits. |
| `@capacitor/status-bar` | Android 15 edge-to-edge transparent status bar styling. |

---

## 4. Performance & Design Philosophy

1. **Mobile-First Responsive Design**: Interfaces are styled starting at 390px (mobile viewport) and adapt seamlessly up to 1920px (desktop monitors).
2. **Instant Visual Feedback**: Buttons and tabs leverage optimistic UI updates and active touch-opacity feedback.
3. **Touch Sizing Standards**: All clickable targets meet the minimum **44 × 44 dp** touch target standard.
