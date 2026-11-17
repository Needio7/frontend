# Mobile Capacitor 8 Architecture & Native Features

---

## 1. Android 15 Edge-to-Edge Compatibility

Needio is built to comply with Android 15's mandatory edge-to-edge window insets:
- Status bar and navigation bar are configured with transparent backgrounds.
- Insets are managed via CSS safe-area variables (`env(safe-area-inset-top)`, `env(safe-area-inset-bottom)`) to ensure UI components never overlap with device camera cutouts or gesture bars.

---

## 2. Geofenced Attendance Engine

When a worker initiates check-in on `ActiveJobScreen.tsx`:
1. The app requests device GPS coordinates via `@capacitor/geolocation`.
2. The coordinate is compared against the event venue's latitude and longitude.
3. If within the authorized radius (e.g. 150 meters), the attendance punch is confirmed and locked.

---

## 3. Native Back Button Handling

On Android devices, hardware back-button presses are intercepted via `@capacitor/app`:
- If a modal or drawer is open, back-button closes the modal.
- If on a nested screen (e.g. `JobDetailScreen`), it navigates back to the parent list.
- If on the root tab screen (`HomeScreen`), a second press within 2 seconds exits the app cleanly.
