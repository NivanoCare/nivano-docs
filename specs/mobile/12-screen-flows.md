# 12 — End-to-End Screen Flows

This document maps every user scenario from the blueprint through the complete screen sequence.

---

## Flow 1: New Nurse Registration → First Shift

**Scenario:** A nurse downloads the app, completes onboarding, gets approved, finds a shift, applies, gets confirmed, works the shift, and submits a timesheet.

```
┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐
│SCR-A01│──►│SCR-A03│──►│SCR-A04│──►│SCR-O01│──►│SCR-O02│
│Welcome│   │Register│   │Verify │   │Personal│  │Profess.│
└───────┘   └───────┘   │Email  │   │Info    │   │Details │
                         └───────┘   └───────┘   └───────┘
                                                      │
┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐       │
│SCR-O06│◄──│SCR-O05│◄──│SCR-O04│◄──│SCR-O03│◄──────┘
│Pending│   │Review &│   │Avail. │   │Doc     │
│Approval│  │Submit  │   │Setup  │   │Upload  │
└───┬───┘   └───────┘   └───────┘   └───────┘
    │
    │ (Admin approves — push notification)
    ▼
┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐
│SCR-H01│──►│SCR-S01│──►│SCR-S02│──►│SCR-S03│
│Home   │   │Browse │   │Shift  │   │Apply  │
│Dashbrd│   │Shifts │   │Detail │   │Confirm│
└───────┘   └───────┘   └───────┘   └───┬───┘
                                         │
    │ (Admin confirms — push notification)│
    ▼                                    │
┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐
│SCR-S04│   │SCR-S06│──►│SCR-S05│──►│SCR-S07│
│My     │   │Check-In│   │Active │   │Check  │
│Shifts │   │Prompt  │   │Shift  │   │Out    │
└───────┘   └───────┘   └───────┘   └───┬───┘
                                         │
                                         ▼
                                     ┌───────┐   ┌───────┐
                                     │SCR-S08│──►│SCR-T02│
                                     │Complete│   │Timesheet│
                                     │Summary │   │Detail  │
                                     └───────┘   └───────┘
```

**Step-by-step:**

| Step | Screen | User Action | System Response |
|------|--------|-------------|-----------------|
| 1 | SCR-A01 | Taps "Get Started" | Navigate to Register |
| 2 | SCR-A03 | Fills form, taps "Create Account" | Sends verification email |
| 3 | SCR-A04 | Clicks email link | Email verified |
| 4 | SCR-O01 | Enters personal info, taps "Next" | Saves draft |
| 5 | SCR-O02 | Selects RN, enters license, taps "Next" | Saves draft |
| 6 | SCR-O03 | Uploads 4 documents with expiry dates | Files uploaded to server |
| 7 | SCR-O04 | Sets availability & preferences | Saves draft |
| 8 | SCR-O05 | Reviews all info, taps "Submit" | Profile → Pending Approval |
| 9 | SCR-O06 | Waits (enables notifications) | Admin reviews in background |
| 10 | — | Receives push "Profile Approved 🎉" | State → Active |
| 11 | SCR-H01 | Sees empty dashboard, taps "Browse Shifts" | Navigate to shift list |
| 12 | SCR-S01 | Scrolls available shifts | Matching engine pre-filters |
| 13 | SCR-S02 | Taps shift card, reviews details | Shows personalized pay rate |
| 14 | SCR-S03 | Taps "Apply Now", confirms | Application → Under Review |
| 15 | — | Receives push "Shift Confirmed ✅" | Admin selected this nurse |
| 16 | SCR-S04 | Sees shift in "Confirmed" section | Shift locked, revoked from others |
| 17 | SCR-S06 | At shift time, receives push, taps "Confirm Arrival" | Check-in timestamp recorded |
| 18 | SCR-S05 | Works shift, sees live timer | Earnings accumulate |
| 19 | SCR-S07 | At end, receives push, enters breaks, taps "End Shift" | Check-out timestamp + timesheet created |
| 20 | SCR-S08 | Reviews summary | Timesheet sent to facility |
| 21 | SCR-T02 | Views timesheet detail (eventually approved) | Payment processed |

---

## Flow 2: Returning Nurse — Quick Shift Application

**Scenario:** An active nurse opens the app, sees a recommended shift on the dashboard, and applies.

```
┌───────┐   ┌───────┐   ┌───────┐   ┌───────┐
│SCR-A02│──►│SCR-H01│──►│SCR-S02│──►│SCR-S03│
│Login  │   │Dashboard│  │Shift  │   │Apply  │
│       │   │(reco'd)│   │Detail │   │Confirm│
└───────┘   └───────┘   └───────┘   └───────┘
                                         │
                                         ▼
                                     ┌───────┐
                                     │SCR-S04│
                                     │My Shifts│
                                     │(Pending)│
                                     └───────┘
```

| Step | Screen | Action | Result |
|------|--------|--------|--------|
| 1 | SCR-A02 | Logs in with biometrics | Authenticated |
| 2 | SCR-H01 | Taps recommended shift card | Navigate to detail |
| 3 | SCR-S02 | Reviews, taps "Apply Now" | Bottom sheet appears |
| 4 | SCR-S03 | Taps "Confirm Apply" | Application submitted |
| 5 | SCR-S04 | Views in "Pending Review" | Awaits admin decision |

---

## Flow 3: Credential Expiry → Suspension → Restoration

**Scenario:** A nurse ignores all warnings, gets suspended, then uploads renewal.

```
Day -30                Day -7                 Day -1                Day 0
┌───────┐            ┌───────┐            ┌───────┐            ┌───────┐
│SCR-H01│            │SCR-H01│            │Full   │            │SCR-X01│
│Banner:│            │Banner:│            │Screen │            │Suspended│
│ℹ️ Info │            │⚠️ Urgent│           │Interst│            │Screen  │
└───┬───┘            └───┬───┘            └───┬───┘            └───┬───┘
    │                    │                    │                    │
    ▼                    ▼                    ▼                    │
(Nurse                (Nurse               (Nurse               (Auto-lock
 dismisses)            dismisses)           dismisses)            at 00:00)
                                                                  │
                                                                  ▼
                                                             ┌───────┐
                                                             │SCR-P04│
                                                             │Upload │
                                                             │Renewal│
                                                             └───┬───┘
                                                                 │
                                                                 ▼
                                                             ┌───────┐
                                                             │SCR-X01│
                                                             │"Pending│
                                                             │Review"│
                                                             └───┬───┘
                                                                 │
                                                    (Admin approves)
                                                                 ▼
                                                             ┌───────┐
                                                             │SCR-H01│
                                                             │Active │
                                                             │Again  │
                                                             └───────┘
```

| Step | Day | Screen | Event |
|------|-----|--------|-------|
| 1 | -30 | SCR-H01 | Info banner: "CPR expires in 30 days" |
| 2 | -30 | — | Push notification sent |
| 3 | -7 | SCR-H01 | Urgent banner (persistent, can't dismiss) |
| 4 | -7 | — | Push + email sent |
| 5 | -1 | Interstitial | Full-screen warning on app launch |
| 6 | -1 | — | Critical push notification |
| 7 | 0 | SCR-X01 | Auto-suspension at 00:00. All access locked. |
| 8 | 0 | SCR-X01 | Active applications revoked, hidden from matching |
| 9 | +1 | SCR-X01 | Nurse opens app, sees suspended screen |
| 10 | +1 | SCR-P04 | Taps "Upload Renewal", uploads new CPR cert |
| 11 | +1 | SCR-X01 | Shows "Pending admin review" state |
| 12 | +2 | — | Admin approves. Push: "Account Restored ✅" |
| 13 | +2 | SCR-H01 | Full access restored |

---

## Flow 4: Shift Day — Two-Tap Check-In/Out

**Scenario:** The nurse's shift day experience, from wake-up to completion.

```
    6:30 AM              7:00 AM              3:00 PM             3:05 PM
┌───────────┐        ┌───────────┐       ┌───────────┐       ┌──────────┐
│ Push:     │        │ SCR-S06   │       │ Push:     │       │ SCR-S07  │
│ "Shift in │───────►│ Confirm   │──────►│ "Shift   │──────►│ Check-Out│
│  30 min"  │  tap   │ Arrival   │ work  │  ending" │  tap  │ + Breaks │
└───────────┘        └─────┬─────┘       └───────────┘       └────┬─────┘
                           │                                      │
                           ▼                                      ▼
                     ┌───────────┐                          ┌───────────┐
                     │ SCR-S05   │                          │ SCR-S08   │
                     │ Active    │                          │ Complete  │
                     │ Shift     │                          │ Summary   │
                     └───────────┘                          └───────────┘
```

| Time | Event | Taps Required |
|------|-------|:-------------:|
| 6:30 AM | Push: "Shift starts in 30 min" | 0 (info only) |
| 7:00 AM | Push: "Time to check in!" | 1 (open app) |
| 7:00 AM | SCR-S06 appears | 1 (tap "Confirm Arrival") |
| 7:00 AM → 3:00 PM | SCR-S05 active (works shift) | 0 |
| 3:00 PM | Push: "Shift ending soon!" | 1 (open app) |
| 3:05 PM | SCR-S07 appears | 1-2 (enter breaks + "End Shift") |
| 3:05 PM | SCR-S08 complete summary | 0 (info only) |

**Total taps for check-in: 2** (notification + confirm button)  
**Total taps for check-out: 2-3** (notification + optional break + submit)

---

## Flow 5: Timesheet Dispute

**Scenario:** Facility disputes a timesheet, Admin resolves it.

```
┌───────┐   ┌───────┐   ┌───────┐         ┌───────┐
│Push:  │──►│SCR-H02│──►│SCR-T02│         │SCR-T03│
│"Dispute│   │Notif. │   │Timesheet│──────►│Dispute│
│flagged"│   │Center │   │Detail  │        │Detail │
└───────┘   └───────┘   └───────┘         └───┬───┘
                                               │
                                          (Admin resolves)
                                               │
                                               ▼
                                           ┌───────┐
                                           │Push:  │
                                           │"Resolved"│
                                           └───┬───┘
                                               │
                                               ▼
                                           ┌───────┐
                                           │SCR-T02│
                                           │Updated │
                                           │Timesheet│
                                           └───────┘
```

| Step | Screen | Event |
|------|--------|-------|
| 1 | — | Facility clicks "Flag Dispute" on their web portal |
| 2 | Push | Nurse receives "Timesheet Disputed ⚡" notification |
| 3 | SCR-H02 | Taps notification, sees in notification center |
| 4 | SCR-T02 | Views timesheet now showing "Disputed" status |
| 5 | SCR-T03 | Taps to see dispute details, facility's claim vs theirs |
| 6 | — | Admin reviews both sides, makes decision |
| 7 | Push | Nurse receives "Dispute Resolved ✅" |
| 8 | SCR-T02 | Timesheet shows final approved/adjusted amount |

---

## Flow 6: Shift Schedule Conflict Prevention

**Scenario:** Nurse tries to apply for a shift that overlaps with an already confirmed shift.

```
┌───────┐   ┌───────┐   ┌───────────────────────────┐
│SCR-S01│──►│SCR-S02│──►│ Bottom Sheet Error:        │
│Browse │   │Detail │   │                            │
│Shifts │   │       │   │ ⚠️ Schedule Conflict        │
└───────┘   └───────┘   │                            │
                         │ You already have a         │
                         │ confirmed shift on this    │
                         │ date that overlaps:        │
                         │                            │
                         │ Maple Grove Care           │
                         │ May 27 • 3PM - 11PM       │
                         │                            │
                         │ ┌──────────────────────┐   │
                         │ │   VIEW CONFLICTING   │   │
                         │ │       SHIFT          │   │
                         │ └──────────────────────┘   │
                         │                            │
                         │ Close                      │
                         └───────────────────────────┘
```

**Behavior:**
- Matching engine hides most conflicting shifts from browse
- Edge case: if timing is close, shift appears but "Apply" shows conflict error
- Hard block — cannot bypass (per blueprint §4.2 Conflict Validation)

---

## Flow 7: Profile Rejection During Onboarding

**Scenario:** Admin reviews profile and requests changes.

```
┌───────┐         ┌───────┐   ┌───────┐   ┌───────┐
│SCR-O06│────────►│Push:  │──►│SCR-O05│──►│SCR-O03│
│Pending│         │"Changes│   │Review │   │Fix    │
│       │         │Needed"│   │w/notes│   │Docs   │
└───────┘         └───────┘   └───┬───┘   └───┬───┘
                                   │           │
                                   │           ▼
                                   │       ┌───────┐
                                   │       │SCR-O05│
                                   └──────►│Re-submit│
                                           └───┬───┘
                                               │
                                               ▼
                                           ┌───────┐
                                           │SCR-O06│
                                           │Pending│
                                           │Again  │
                                           └───────┘
```

| Step | Screen | Event |
|------|--------|-------|
| 1 | SCR-O06 | Nurse waiting for approval |
| 2 | Push | "Action Needed: Admin requested changes" |
| 3 | SCR-O05 | Review screen shows rejection reasons highlighted in red |
| 4 | SCR-O03 | Nurse navigates to flagged section, re-uploads document |
| 5 | SCR-O05 | Reviews corrections, taps "Re-submit" |
| 6 | SCR-O06 | Returns to pending state |

---

## Flow 8: App Launch — State Routing

**Scenario:** What happens when the nurse opens the app based on their current state.

```
                    ┌──────────────┐
                    │  App Launch  │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │ Valid Token? │
                    └──────┬───────┘
                      No   │   Yes
              ┌────────────┼────────────┐
              ▼            │            │
        ┌───────┐          │     ┌──────▼───────┐
        │SCR-A01│          │     │Profile Status?│
        │Welcome│          │     └──────┬───────┘
        └───────┘          │            │
                           │    ┌───────┼───────┬──────────┐
                           │    ▼       ▼       ▼          ▼
                           │ ┌─────┐ ┌─────┐ ┌─────┐ ┌───────┐
                           │ │Onbrd│ │Pend.│ │Active│ │Suspnd│
                           │ │O01  │ │O06  │ │H01  │ │X01   │
                           │ └─────┘ └─────┘ └─────┘ └───────┘
                           │
                           │ (Token expired)
                           ▼
                    ┌──────────────┐
                    │Refresh Token │
                    │    Attempt   │
                    └──────┬───────┘
                      Fail │   Success
                    ┌──────┼──────┐
                    ▼             ▼
              ┌───────┐    ┌───────────┐
              │SCR-A01│    │Route by   │
              │Welcome│    │status     │
              └───────┘    └───────────┘
```

---

## Summary: Screen Transition Map

```
Legend:  ──► = user tap/action    ···► = system/push trigger

SCR-A01 ──► SCR-A02 (Login)
SCR-A01 ──► SCR-A03 (Register)
SCR-A02 ──► SCR-H01 | SCR-O01 | SCR-X01 (based on state)
SCR-A02 ──► SCR-A05 (Forgot Password)
SCR-A03 ──► SCR-A04 (Email Verification)
SCR-A04 ──► SCR-O01 (Start Onboarding)
SCR-O01 ──► SCR-O02 ──► SCR-O03 ──► SCR-O04 ──► SCR-O05 ──► SCR-O06
SCR-O06 ···► SCR-H01 (Admin approves)
SCR-O06 ···► SCR-O05 (Admin requests changes)
SCR-H01 ──► SCR-S01 (Browse Shifts)
SCR-H01 ──► SCR-S02 (Tap upcoming shift)
SCR-H01 ──► SCR-H02 (Notifications)
SCR-H01 ──► SCR-P04 (Credential warning)
SCR-S01 ──► SCR-S02 (Shift Detail)
SCR-S02 ──► SCR-S03 (Apply)
SCR-S03 ──► SCR-S04 (My Shifts)
SCR-S04 ──► SCR-S02 (Tap any shift)
SCR-S06 ──► SCR-S05 (Check-in confirmed)
SCR-S05 ──► SCR-S07 (End Shift)
SCR-S07 ──► SCR-S08 (Complete)
SCR-S08 ──► SCR-T02 (View Timesheet)
SCR-S08 ──► SCR-H01 (Back to Home)
SCR-T01 ──► SCR-T02 (Timesheet Detail)
SCR-T02 ──► SCR-T03 (Dispute)
SCR-P01 ──► SCR-P02 | SCR-P03 | SCR-P05 | SCR-P06 | SCR-P07
SCR-P03 ──► SCR-P04 (Upload/Renew)
SCR-X01 ──► SCR-P04 (Upload Renewal)
SCR-X01 ···► SCR-H01 (Admin restores)
```
