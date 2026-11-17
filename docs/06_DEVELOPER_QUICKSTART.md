# Developer Quickstart & Build Instructions

---

## 1. Environment Requirements
- **Node.js**: v22.x LTS
- **npm**: v10.x+
- **Android Studio**: (For native mobile builds)

---

## 2. Daily Development Workflow

```bash
# Install packages
npm install

# Start development server with live reload
npm run dev

# Run unit and screen integrity tests
npm test

# Check TypeScript types
npx tsc --noEmit
```

---

## 3. Production Web & Android Build

```bash
# 1. Compile production web bundle
npm run build

# 2. Sync web bundle into Android native container
npx cap sync android

# 3. Open project in Android Studio
npx cap open android

# 4. Generate signed release APK / AAB from Android Studio
```
