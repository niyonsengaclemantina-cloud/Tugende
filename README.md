# Tugende - Moto Discovery Mobile App (Android, Java + XML)

"Tugende" means "Let's go". An Android app for safer, clearer moto and car trips in
Huye District, Rwanda. Accounts, driver document review, approval, discovery, and trip tracking use the PHP/MySQL backend.

## Modules
| Module | Screens and features |
|---|---|
| Authentication and onboarding | Welcome, Register (Passenger or Driver), Sign in, session kept on the device |
| Passenger | Nearby approved drivers (list sorted by distance), live driver refresh, search, map-based destination selection and route fare estimate, live trip map |
| Driver | Dashboard with online/offline switch (only after approval), live GPS publishing, shared trip requests, pickup navigation |
| Admin | Statistics, search and filter drivers, approve / reject / suspend, review and resolve safety reports |
| Shared | Form validation, error messages, empty states, role-aware navigation |

## Demo accounts (sample data)
| Role | Phone | Password |
|---|---|---|
| Passenger | 0781111111 | pass123 |
| Driver | 0782222222 | pass123 |
| Admin | 0780000000 | admin123 |

## How to open and run
1. Install Android Studio (with JDK 17, included) and an Android phone with USB debugging, or an emulator.
2. File > Open > choose the `Tugende` folder. Wait for Gradle sync (needs internet the first time).
   If Android Studio offers to update the Android Gradle Plugin, accept.
3. Press Run. To reset the sample data: uninstall the app, then run again.
4. Unit tests: right-click `app/src/test` > Run Tests.

## Architecture
```
rw.tugende.app
  models/   User, Driver, Report (plain data classes)
  data/     BackendApi (PHP REST), DatabaseHelper (local demo data), SessionManager
  utils/    Validators (pure Java, unit tested), Navigator (role-aware routing), UiUtils
  ui/auth/       WelcomeActivity, SignInActivity, RegisterActivity
  ui/passenger/  PassengerHomeActivity, DriverAdapter, DriverDetailActivity
  ui/driver/     DriverDashboardActivity
  ui/admin/      AdminDashboardActivity, AdminDriverAdapter, AdminReportsActivity
res/layout/      XML screens   res/values/  colors, theme (Material 3)
```
Backend passwords use PHP's password hashing. Existing imported SHA-256 demo hashes are upgraded at first successful server login.

## Backend setup
See [backend/README.md](backend/README.md) for XAMPP/MySQL setup, Android API URL configuration, and deployment notes.

## Limitations (by design for this demo)
- SMS phone verification remains a client-side demo; connect a trusted SMS provider before production.
- Ratings, safety reports, and password reset still use local SQLite and do not synchronize across devices.
- No payments, no booking, no live tracking between users, no push notifications.
- Driver document approval is an internal Tugende review, not government certification.
- Nearby drivers are sample data around Huye; distances use the phone's last known location
  (or Huye town center if you are outside Huye or location is off).
- Live trip tracking requires both participants to keep their trip screen open. Map tiles and road routes use public OpenStreetMap/OSRM endpoints.
- Interface is in English only; Kinyarwanda and French are planned.
- Not included: recent-contacts screen for passengers, activity history, settings screen. Tugende support does not replace emergency services.
