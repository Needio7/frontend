# Complete Screen Catalog & User Flows

Needio contains **64 specialized screen components** organized into 4 functional groups:
- **Worker Screens (40 screens)**
- **Company / Employer Screens (20 screens)**
- **Captain Screens (1 screen)**
- **Administrative Screens (3 screens)**

---

## 1. 👷 Worker & Shared Screens (40 Screens)

| # | Screen File | Route / Key | What This Screen Does |
|---|---|---|---|
| **01** | `SplashScreen.tsx` | `/splash` | Initial brand splash screen with animated lightning logo, version check, and automatic session routing. |
| **02** | `LandingScreen.tsx` | `/` | Public landing page featuring value proposition, hero banner, live shift ticker, testimonials, and dual role CTA. |
| **03** | `RoleSelectionScreen.tsx` | `/role` | Persona selection screen: allows the user to choose between "I Want to Work" (Worker) and "I Want to Hire" (Company). |
| **04** | `LoginScreen.tsx` | `/login` | Worker authentication screen with +91 Indian phone number input, validation, and Google OAuth button. |
| **05** | `OTPScreen.tsx` | `/otp` | 6-digit OTP verification screen with auto-focus inputs, paste support, and resend countdown timer. |
| **06** | `OnboardingScreen.tsx` | `/onboarding` | Multi-step welcome walkthrough explaining shift discovery, GPS check-in, and instant UPI payouts. |
| **07** | `ProfileSetupScreen.tsx` | `/setup` | Worker initial profile builder: full name, age, city, primary skill categories, and profile avatar upload. |
| **08** | `ProfileSettingsScreen.tsx` | `/app/settings` | Account settings: notification preferences, language switch, emergency SOS contacts, and logout. |
| **09** | `HomeScreen.tsx` | `/app` | Worker primary dashboard: recommended shifts, earnings quick-card, active shift banner, and quick filters. |
| **10** | `JobSearchScreen.tsx` | `/app/search` | Full shift search interface with debounced keyword search, category pill toggles, and pay-rate filters. |
| **11** | `NearbyMapScreen.tsx` | `/app/map` | Interactive Leaflet/Mapbox map displaying nearby event venues with pins, distance radius, and quick shift preview. |
| **12** | `JobDetailScreen.tsx` | `/app/job/:id` | Shift overview: venue location, timings, hourly pay rate, perks, dress code, organizer details, and 1-click Apply CTA. |
| **13** | `JobCompareScreen.tsx` | `/app/compare` | Side-by-side shift comparison tool evaluating pay rate, travel distance, shift duration, and perks. |
| **14** | `SmartMatchScreen.tsx` | `/app/smart-match` | Algorithmically matched shifts tailored to worker skills, past ratings, and geographic proximity. |
| **15** | `BookingConfirmedScreen.tsx` | `/app/booking/confirmed` | Shift booking celebration screen: venue directions, captain contact details, and calendar reminder sync. |
| **16** | `ActiveJobScreen.tsx` | `/app/active` | Live shift workspace: real-time timer, venue GPS geofence radar, dynamic QR code attendance, and captain chat. |
| **17** | `MyJobsScreen.tsx` | `/app/my-jobs` | Shift history segmented into 4 tabs: Applied, Confirmed, Completed, and Cancelled. |
| **18** | `EarningsScreen.tsx` | `/app/earnings` | Wallet overview: total platform earnings, pending settlements, statutory TDS deductions, and withdrawal history. |
| **19** | `WithdrawalScreen.tsx` | `/app/withdraw` | UPI withdrawal screen: VPA validation (`user@upi`), amount input (₹100–₹50,000 bounds), and PIN confirmation. |
| **20** | `PaymentHistoryScreen.tsx` | `/app/payments` | Itemized ledger list of bank transfers, UTR tracking numbers, and downloadable payment receipts. |
| **21** | `MessagesScreen.tsx` | `/app/messages` | Active conversation list of 1-on-1 deal chats with event organizers and squad captains. |
| **22** | `ChatScreen.tsx` | `/app/chat/:id` | Real-time WebSocket deal chat with organizers: text messaging, location sharing, and shift updates. |
| **23** | `NotificationsScreen.tsx` | `/app/notifications` | Notification center for new shift alerts, application approvals, check-in reminders, and payment credits. |
| **24** | `GetVerifiedScreen.tsx` | `/app/verify` | Identity verification center: Aadhaar DigiLocker integration, college student ID upload, and verified badge unlock. |
| **25** | `AchievementsScreen.tsx` | `/app/achievements` | Gamification screen: shift milestone badges, streak rewards (e.g. "5 Shifts Completed"), and XP points. |
| **26** | `LeaderboardScreen.tsx` | `/app/leaderboard` | City-wide worker leaderboard ranking top performers by shift hours, reliability score, and customer ratings. |
| **27** | `RatingsScreen.tsx` | `/app/ratings` | Two-way reputation reviews received from event organizers with breakdown of punctuality and professionalism. |
| **28** | `WorkerPortfolioScreen.tsx` | `/app/portfolio` | Visual gig portfolio showing past event photos, role specialties (Catering, Security, Hospitality), and verified badges. |
| **29** | `WorkerResumeScreen.tsx` | `/app/resume` | Public shareable resume link displaying verified shifts, college name, skills, and aggregate star rating. |
| **30** | `WorkerCompanyProfileScreen.tsx` | `/app/company/:id` | Public event organizer profile showing company rating, past events hosted, and worker reviews. |
| **31** | `WorkerReviewCompanyScreen.tsx` | `/app/review/:id` | Post-shift rating modal allowing the worker to rate the event organizer on payment punctuality and workplace safety. |
| **32** | `SupportScreen.tsx` | `/app/support` | Help desk interface: categorized FAQ accordions, ticket submission, and emergency SOS hotline. |
| **33** | `PublicContactScreen.tsx` | `/contact` | Public inquiries page for corporate event organizers, enterprise partnerships, and media inquiries. |
| **34** | `PrivacySecurityScreen.tsx` | `/app/security` | Security settings: withdrawal PIN management, active session devices, and account deletion request. |
| **35** | `PrivacyPolicyScreen.tsx` | `/privacy` | Legal privacy policy explaining data handling, consent, and DPDP Act 2023 compliance. |
| **36** | `TermsOfServiceScreen.tsx` | `/terms` | Master terms of service governing shift agreements, cancellations, and user responsibilities. |
| **37** | `AvailabilityScreen.tsx` | `/app/availability` | Interactive weekly calendar where workers set their available days and preferred shift times (Morning, Evening, Night). |
| **38** | `NotFoundScreen.tsx` | `/404` | Custom 404 page with route recovery button redirecting users back to their respective home screen. |
| **39** | `MaintenanceScreen.tsx` | `/maintenance` | System maintenance overlay displayed when platform maintenance mode is toggled by leadership. |
| **40** | `AuthCallbackScreen.tsx` | `/auth/callback` | OAuth deep-link handler parsing Google tokens and redirecting into session store. |

---

## 2. 🏢 Company / Employer Screens (20 Screens)

| # | Screen File | Route / Key | What This Screen Does |
|---|---|---|---|
| **41** | `CompanyLoginScreen.tsx` | `/company/login` | B2B company login portal with business work email/phone credentials. |
| **42** | `CompanyOTPScreen.tsx` | `/company/otp` | B2B OTP authentication step for event organizers. |
| **43** | `CompanySetupScreen.tsx` | `/company/setup` | Company profile wizard: company name, GSTIN (optional), event venue locations, and billing details. |
| **44** | `CompanyDashboardScreen.tsx` | `/company` | Executive B2B dashboard: active shift summary, total workers on-site, pending applications, and wallet budget. |
| **45** | `CompanyJobsScreen.tsx` | `/company/jobs` | Shift management hub: lists open, active, completed, and draft event staffing posts. |
| **46** | `CompanyPostJobScreen.tsx` | `/company/post` | 3-step shift creation wizard: event details, role requirements, worker quota, shift timings, and budget calculation. |
| **47** | `CompanyManageJobScreen.tsx` | `/company/job/:id` | Event command center: shift status, live attendee counter, replacement dispatch, and shift notes. |
| **48** | `CompanyApplicantsScreen.tsx` | `/company/job/:id/applicants` | Candidate roster review: worker star ratings, college badges, distance, and 1-click Accept / Reject actions. |
| **49** | `CompanyLiveMonitorScreen.tsx` | `/company/job/:id/live` | Live shift attendance monitor: displays dynamic QR code for workers to scan, check-in timestamps, and absent alerts. |
| **50** | `CompanyWorkerTrackingScreen.tsx` | `/company/job/:id/tracking` | Real-time map displaying confirmed workers en route to the event venue. |
| **51** | `CompanyWorkersScreen.tsx` | `/company/workers` | Roster directory of past hired workers with favorite bookmarks for future priority booking. |
| **52** | `WorkerProfileScreen.tsx` | `/company/worker/:id` | In-depth worker profile view: past gig history, verified badges, punctuality percentage, and reviews. |
| **53** | `CompanyReviewWorkersScreen.tsx` | `/company/job/:id/review` | Bulk worker review screen: rate punctuality and performance for all attendees at shift conclusion. |
| **54** | `CompanyTeamsDashboardScreen.tsx`| `/company/teams` | Squad management: allocate shift quotas across teams, assign Captains, and track team leaderboards. |
| **55** | `CompanyFinanceScreen.tsx` | `/company/finance` | Escrow financial center: prepaid staffing wallet, deposit history, invoice downloads, and GST summaries. |
| **56** | `CompanyAnalyticsScreen.tsx` | `/company/analytics` | Staffing analytics: total hours worked, attendance rate (%), worker retention, and average cost per shift. |
| **57** | `CompanyNotificationsScreen.tsx`| `/company/notifications` | B2B notification feed: applicant alerts, check-in updates, emergency cancellations, and invoice receipts. |
| **58** | `CompanyProfileScreen.tsx` | `/company/profile` | Organizer public branding settings: logo, company description, website link, and office address. |
| **59** | `CompanySecurityScreen.tsx` | `/company/security` | Security controls: team member permissions, password updates, and session termination. |
| **60** | `CompanyWorkerChatScreen.tsx` | `/company/chat/:workerId` | Real-time chat channel between event manager and hired worker. |

---

## 3. 🎖️ Captain & Admin Screens (4 Screens)

| # | Screen File | Route / Key | What This Screen Does |
|---|---|---|---|
| **61** | `CaptainDashboardScreen.tsx` | `/captain` | Squad Captain command screen: view assigned event squad, conduct bulk QR check-ins, and report shift issues. |
| **62** | `AdminJobsScreen.tsx` | `/admin/jobs` | Internal shift monitoring screen reviewing open vacancies across the city. |
| **63** | `AdminKycScreen.tsx` | `/admin/kyc` | Identity verification dashboard reviewing submitted Aadhaar documents and student IDs. |
| **64** | `AdminFinancialSettingsScreen.tsx`| `/admin/finance` | Master settings interface for platform fee percentage and statutory TDS deduction rates. |
