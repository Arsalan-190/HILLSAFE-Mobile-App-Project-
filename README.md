# HillSafe – Android App (Assignment 2)

**Course:** Mobile Application Development · **Program:** BS(AI)-5C · SZABIST-ISB
**Student:** Arsalan Ahmad (24108114) · **Instructor:** Mr. Muhammad Azhar

HillSafe is the app from my project proposal: an offline-first, community-driven hazard reporting app for hilly areas.
This assignment implements the **common screens** of the app in **Java + XML**. Authentication and password recovery are **simulated locally** (no back end).

## Screens and features

| # | Screen (Activity) | Layout used | What it does |
|---|---|---|---|
| 1 | Splash (`SplashActivity`) | ConstraintLayout | Logo + name, opens Login after 2.5 s or on **Get Started** |
| 2 | Login (`LoginActivity`) | LinearLayout | Email/username + password, **Login**, **Register**, **Forgot password?** |
| 3 | Register (`RegisterActivity`) | LinearLayout | Name, email, password, confirm password with validation |
| 4 | Forgot Password (`ForgotPasswordActivity`) | ConstraintLayout | Accepts an email and starts a simulated recovery (spinner + dialog) |
| 5 | Reset Password (`ResetPasswordActivity`) | ConstraintLayout | New password + confirm password with validation |
| 6 | Dashboard (`DashboardActivity`) | LinearLayout + **GridLayout** | Six module cards (icon + text) in a 2-column grid |
| 7 | Profile (`ProfileActivity`) | ConstraintLayout | User name/email/username/role, dark-mode switch, **Logout** |

## Navigation flow (explicit Intents)

```mermaid
flowchart LR
    A[Splash] --> B[Login]
    B -->|Register| C[Register]
    C -->|account created| B
    B -->|Forgot password?| D[Forgot Password]
    D -->|recovery code sent| E[Reset Password]
    E -->|password updated| B
    B -->|valid credentials| F[Dashboard]
    F -->|profile icon| G[Profile]
    G -->|Logout| B
```

## How the requirements are met

- **Default + alternative resources:** `values/strings.xml` (English), `values-ur/strings.xml` (Urdu), `values/colors.xml` (light) and `values-night/colors.xml` (night mode).
- **Layouts:** LinearLayout (Login, Register), GridLayout (Dashboard), ConstraintLayout (Splash, Forgot, Reset, Profile).
- **Input controls:** `TextInputEditText` with `textEmailAddress`, `textPersonName` and `textPassword` (show/hide eye icon).
- **Buttons + validation:** empty-field, email-format, name, password-strength and password-match checks (`FormUtils.java`); errors clear as the user types.
- **Explicit Intents:** `new Intent(this, XxxActivity.class)` for every transition, with extras (name, email) passed Login → Dashboard → Profile.
- **Consistent UI:** one theme (`Theme.HillSafe`, Material 3 DayNight), shared styles, green header band and the same button/field style on every screen.

## Demo account

| Email / username | Password |
|---|---|
| `arsalan@hillsafe.pk` or `arsalan` | `Hill@123` |

New accounts created on the Register screen are stored on the device (SharedPreferences, passwords hashed with SHA-256) and can be used to log in. Password recovery works for any registered email.
To reset the demo data, clear the app's storage.

## Run the project

1. Open the `HillSafe` folder in **Android Studio** (File → Open).
2. Let Gradle sync (accept the SDK / plugin update prompts if shown).
3. Run on an emulator or phone (Android 8.0 / API 26 or higher).

## Screenshots

Output screens are in [`docs/screenshots`](docs/screenshots):

| Splash | Login | Register | Forgot password |
|---|---|---|---|
| ![](docs/screenshots/01_splash.png) | ![](docs/screenshots/02_login.png) | ![](docs/screenshots/03_register.png) | ![](docs/screenshots/04_forgot_password.png) |

| Reset password | Dashboard | Profile | Dark mode |
|---|---|---|---|
| ![](docs/screenshots/06_reset_password.png) | ![](docs/screenshots/07_dashboard.png) | ![](docs/screenshots/08_profile.png) | ![](docs/screenshots/15_dark_dashboard.png) |

## Project structure

```
app/src/main
├── java/com/arsalan/hillsafe   Activities, UserStore (local auth), FormUtils (validation)
├── res/layout                  7 screen layouts
├── res/values                  strings, colors, dimens, themes, styles
├── res/values-night            night-mode colors
├── res/values-ur               Urdu strings
└── res/drawable                logo, icons, backgrounds
```
