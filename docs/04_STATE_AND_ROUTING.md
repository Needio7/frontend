# Client State & Routing Architecture

---

## 1. Routing Model

Needio employs a declarative client router in `App.tsx` supporting three distinct persona contexts:
1. **Unauthenticated Flow**: Splash ➔ Landing ➔ Role Selection ➔ Login / OTP.
2. **Worker Flow**: Tab navigation (`/app`, `/app/search`, `/app/my-jobs`, `/app/earnings`, `/app/settings`).
3. **Company Flow**: Tab navigation (`/company`, `/company/jobs`, `/company/post`, `/company/finance`, `/company/profile`).

---

## 2. Persona Access Guards

Access to protected routes is guarded by the active session role:
- If a user with role `worker` attempts to open a `/company/*` route, they are automatically redirected to `/app`.
- If an unauthenticated user navigates to `/app/*`, they are redirected to `/login`.
- If the global maintenance flag is active, all non-admin traffic is intercepted by `MaintenanceScreen.tsx`.

---

## 3. Store Architecture

Application state is managed through modular stores in `src/app/store/`:
- **`authStore`**: Current user identity, active role, and authentication tokens.
- **`jobStore`**: Cached shift vacancies, active search filters, and selected job details.
- **`chatStore`**: Active deal chat threads and incoming real-time messages.
- **`notificationStore`**: Unread notification counts and system broadcast alerts.
