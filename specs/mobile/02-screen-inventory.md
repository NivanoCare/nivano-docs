# 02 — Screen Inventory

## Complete Screen Hierarchy

```
nivano-mobile/
├── Auth Stack
│   ├── SCR-A01  Welcome / Splash
│   ├── SCR-A02  Login
│   ├── SCR-A03  Register (Email + Password)
│   ├── SCR-A04  Email Verification
│   └── SCR-A05  Forgot Password
│
├── Onboarding Stack
│   ├── SCR-O01  Personal Information
│   ├── SCR-O02  Professional Details
│   ├── SCR-O03  Document Upload
│   ├── SCR-O04  Availability Setup
│   ├── SCR-O05  Review & Submit
│   └── SCR-O06  Pending Approval (Waiting Room)
│
├── Main Tab: Home
│   ├── SCR-H01  Dashboard (Home)
│   ├── SCR-H02  Notification Center
│   └── SCR-H03  Notification Detail
│
├── Main Tab: Shifts
│   ├── SCR-S01  Available Shifts (Browse/Search)
│   ├── SCR-S02  Shift Detail
│   ├── SCR-S03  Apply Confirmation
│   ├── SCR-S04  My Shifts (Upcoming + Past)
│   ├── SCR-S05  Active Shift (In-Progress)
│   ├── SCR-S06  Check-In Prompt
│   ├── SCR-S07  Check-Out & Break Entry
│   └── SCR-S08  Shift Complete Summary
│
├── Main Tab: Profile
│   ├── SCR-P01  Profile Overview
│   ├── SCR-P02  Edit Personal Info
│   ├── SCR-P03  Credentials & Documents
│   ├── SCR-P04  Upload/Renew Document
│   ├── SCR-P05  Availability Calendar
│   ├── SCR-P06  Earnings Summary
│   └── SCR-P07  Settings
│
├── Timesheets (accessible from Shifts & Home)
│   ├── SCR-T01  Timesheet List
│   ├── SCR-T02  Timesheet Detail
│   └── SCR-T03  Dispute Detail
│
└── Suspended State
    └── SCR-X01  Suspended Screen (Upload Only)
```

## Screen Count Summary

| Section | Screen Count |
|---------|:------------:|
| Auth | 5 |
| Onboarding | 6 |
| Home | 3 |
| Shifts | 8 |
| Profile | 7 |
| Timesheets | 3 |
| Suspended | 1 |
| **Total** | **33** |

## Screen ID Convention

- `SCR-A##` — Auth screens
- `SCR-O##` — Onboarding screens
- `SCR-H##` — Home/Dashboard screens
- `SCR-S##` — Shift screens
- `SCR-P##` — Profile screens
- `SCR-T##` — Timesheet screens
- `SCR-X##` — Blocked/Suspended states
