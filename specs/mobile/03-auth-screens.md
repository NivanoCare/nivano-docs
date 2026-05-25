# 03 — Authentication Screens

## SCR-A01: Welcome / Splash

```
┌─────────────────────────────────┐
│                                 │
│                                 │
│                                 │
│         ┌───────────┐           │
│         │   LOGO    │           │
│         │  NIVANO   │           │
│         │   CARE    │           │
│         └───────────┘           │
│                                 │
│     "Find shifts that fit       │
│      your life."                │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │      GET STARTED        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │      I HAVE AN ACCOUNT  │    │
│  └─────────────────────────┘    │
│                                 │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- "Get Started" → navigates to SCR-A03 (Register)
- "I Have an Account" → navigates to SCR-A02 (Login)
- If valid refresh token exists → auto-navigate to Main Tab

---

## SCR-A02: Login

```
┌─────────────────────────────────┐
│ ←                               │
│                                 │
│         Welcome Back            │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✉  Email address        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🔒 Password         👁  │    │
│  └─────────────────────────┘    │
│                                 │
│         Forgot password? ›      │
│                                 │
│  ┌─────────────────────────┐    │
│  │         LOG IN          │    │
│  └─────────────────────────┘    │
│                                 │
│  ─────────── or ───────────     │
│                                 │
│  ┌─────────────────────────┐    │
│  │    Continue with Google │    │
│  └─────────────────────────┘    │
│                                 │
│  Don't have an account?         │
│  Register ›                     │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Email + password fields with validation
- "Forgot password?" → SCR-A05
- "LOG IN" → API call `POST /auth/login`
  - Success → check profile completeness → route to Onboarding or Main
  - 401 → inline error "Invalid email or password"
  - 403 (suspended) → SCR-X01
- "Continue with Google" → Keycloak OAuth2 flow
- Eye icon toggles password visibility

**Validation Rules:**
| Field | Rule |
|-------|------|
| Email | Required, valid email format |
| Password | Required, min 8 characters |

---

## SCR-A03: Register

```
┌─────────────────────────────────┐
│ ←                               │
│                                 │
│     Create Your Account         │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 👤 First name           │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 👤 Last name            │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✉  Email address        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📱 Phone number         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🔒 Password         👁  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🔒 Confirm password  👁  │    │
│  └─────────────────────────┘    │
│                                 │
│  ☐ I agree to the Terms of     │
│    Service and Privacy Policy   │
│                                 │
│  ┌─────────────────────────┐    │
│  │      CREATE ACCOUNT     │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- All fields required
- "CREATE ACCOUNT" → API `POST /auth/register`
  - Success → SCR-A04 (Email Verification)
  - 409 (email exists) → inline error with "Login instead" link
- Terms link opens in-app browser

**Validation Rules:**
| Field | Rule |
|-------|------|
| First name | Required, 2-50 chars, letters only |
| Last name | Required, 2-50 chars, letters only |
| Email | Required, valid email, unique |
| Phone | Required, valid Canadian format (+1XXXXXXXXXX) |
| Password | Min 8 chars, 1 uppercase, 1 number, 1 special |
| Confirm PW | Must match password |
| Terms | Must be checked |

---

## SCR-A04: Email Verification

```
┌─────────────────────────────────┐
│                                 │
│                                 │
│          ┌──────┐               │
│          │  ✉   │               │
│          └──────┘               │
│                                 │
│    Check Your Email             │
│                                 │
│  We sent a verification link    │
│  to john.doe@email.com          │
│                                 │
│  Please click the link to       │
│  verify your account.           │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │    OPEN EMAIL APP       │    │
│  └─────────────────────────┘    │
│                                 │
│  Didn't receive it?             │
│  Resend email › (60s cooldown)  │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │   I'VE VERIFIED →      │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- "Open Email App" → system email intent
- "Resend email" → API `POST /auth/resend-verification` (60s cooldown timer)
- "I've Verified" → API `GET /auth/me` to check verification status
  - Verified → navigate to Onboarding SCR-O01
  - Not verified → inline error "Email not yet verified"
- Deep link `nivano://verify?token=X` auto-verifies and redirects

---

## SCR-A05: Forgot Password

```
┌─────────────────────────────────┐
│ ←                               │
│                                 │
│     Reset Password              │
│                                 │
│  Enter your email and we'll     │
│  send you a reset link.         │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✉  Email address        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │    SEND RESET LINK      │    │
│  └─────────────────────────┘    │
│                                 │
│                                 │
│  ─── After submission: ───      │
│                                 │
│          ┌──────┐               │
│          │  ✓   │               │
│          └──────┘               │
│                                 │
│  Reset link sent!               │
│  Check your inbox.              │
│                                 │
│  ┌─────────────────────────┐    │
│  │    BACK TO LOGIN        │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Always shows success message (prevents email enumeration)
- "SEND RESET LINK" → API `POST /auth/forgot-password`
- Password reset handled via deep link `nivano://reset-password?token=X`
- New password form appears in-app with same validation rules as registration
