# Reusable Component Hierarchy & Design Primitives

Needio organizes reusable UI elements into an atomic component hierarchy located in `src/app/components/`.

---

## 1. Atomic Primitives (`components/ui/`)

- **`Button.tsx`**: Core interactive button supporting variants (`primary`, `secondary`, `outline`, `ghost`, `danger`), sizes (`sm`, `md`, `lg`), and loading state spinners.
- **`Badge.tsx`**: Status pill for shift statuses (`Open`, `Confirmed`, `Completed`, `Cancelled`) and worker levels.
- **`Input.tsx`**: Form text input with focus ring, error message support, and leading/trailing icon slots.
- **`Modal.tsx`**: Accessible dialog container utilizing Radix primitives with backdrop blur and escape-key dismissal.
- **`Drawer.tsx`**: Mobile bottom-sheet action drawer for filters, profile options, and shift details.

---

## 2. Domain Composite Widgets

- **`JobCard.tsx`**: Standard shift card rendering venue name, category badge, pay rate (₹/hr or ₹/shift), distance, and 1-click action button.
- **`AttendanceQRModal.tsx`**: Dynamic QR code generator updating every 30 seconds for fraud-proof shift attendance check-ins.
- **`RatingStars.tsx`**: Interactive 5-star rating input and read-only aggregate review display.
- **`BottomNav.tsx`**: Fixed mobile bottom navigation bar providing seamless switching between Home, Search, My Jobs, and Profile.
