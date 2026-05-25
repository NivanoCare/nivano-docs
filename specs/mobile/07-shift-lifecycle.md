# 07 — Shift Lifecycle (Check-In / Check-Out)

## SCR-S05: Active Shift (In-Progress View)

```
┌─────────────────────────────────┐
│  Active Shift          ⏱ 3h 24m│
│                                 │
│  ┌─────────────────────────┐    │
│  │  🟢 YOU ARE CHECKED IN   │    │
│  │                          │    │
│  │  Sunnybrook LTC          │    │
│  │  Started: 7:02 AM        │    │
│  │  Scheduled End: 3:00 PM  │    │
│  │                          │    │
│  │  ┌──────────────────┐    │    │
│  │  │  ⏱ 3h 24m        │    │    │
│  │  │  elapsed          │    │    │
│  │  └──────────────────┘    │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Shift Details ──            │
│                                 │
│  📍 45 Sunnybrook Ave, Toronto  │
│  🏥 Long-Term Care • Station B │
│  👩‍⚕️ Charge Nurse: Patricia    │
│  📞 (416) 555-0123             │
│                                 │
│  ── Your Pay ──                 │
│                                 │
│  Rate: $42.50/hr                │
│  Earned so far: ~$144.50        │
│                                 │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │     END SHIFT & SUBMIT  │    │
│  └─────────────────────────┘    │
│                                 │
│  Note: Only end your shift      │
│  when your work is complete.    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Timer runs live (calculated from check-in timestamp)
- "Earned so far" updates in real-time based on elapsed × rate
- "END SHIFT & SUBMIT" → SCR-S07 (Check-Out)
- Back navigation preserved but active shift persists in header
- If nurse navigates away, a persistent mini-banner stays on all screens:

```
┌─────────────────────────────────┐
│ 🟢 Active: Sunnybrook • 3h24m ›│
└─────────────────────────────────┘
```

---

## SCR-S06: Check-In Prompt

This screen is triggered by a push notification at shift start time.

```
┌─────────────────────────────────┐
│                                 │
│                                 │
│                                 │
│         ┌──────────┐            │
│         │   📍     │            │
│         └──────────┘            │
│                                 │
│     Confirm Your Arrival        │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Sunnybrook LTC          │    │
│  │  Scheduled: 7:00 AM      │    │
│  │  Current time: 6:58 AM   │    │
│  └─────────────────────────┘    │
│                                 │
│  By tapping below, you          │
│  confirm you have arrived       │
│  at the facility and are        │
│  ready to begin your shift.     │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  │    ✓ CONFIRM ARRIVAL    │    │
│  │                         │    │
│  └─────────────────────────┘    │
│                                 │
│                                 │
│  Having trouble getting there?  │
│  Contact support ›              │
│                                 │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Triggered via push notification (deep link: `nivano://checkin/{shiftId}`)
- Push fires at scheduled shift start time (or when nurse opens notification)
- Single large tap target — "Two-Tap" philosophy (notification tap + confirm tap)
- "CONFIRM ARRIVAL" → API `POST /shifts/{id}/check-in`
  - Records server timestamp as check-in time
  - Success → transitions to SCR-S05 (Active Shift)
  - Failure → retry with error message
- Check-in window: up to 15 minutes before and 30 minutes after scheduled start
- After 30 minutes with no check-in → escalation alert to Admin

**Push Notification Format:**
```
┌─────────────────────────────────┐
│ NIVANO CARE                     │
│ 📍 Time to check in!           │
│ Tap to confirm your arrival at  │
│ Sunnybrook LTC (7:00 AM shift) │
└─────────────────────────────────┘
```

---

## SCR-S07: Check-Out & Break Entry

Triggered by push notification at shift end time, or manually via "END SHIFT & SUBMIT" button.

```
┌─────────────────────────────────┐
│     End Your Shift              │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Sunnybrook LTC          │    │
│  │  Check-in:  7:02 AM      │    │
│  │  Now:       3:05 PM      │    │
│  │  Total:     8h 03m       │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Break Deductions ──         │
│                                 │
│  Did you take any unpaid        │
│  breaks during this shift?      │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Break 1                  │    │
│  │ Duration: [30 min    ▼]  │    │
│  │ Type:     [Meal break ▼] │    │
│  └─────────────────────────┘    │
│                                 │
│  + Add another break            │
│                                 │
│  ── Summary ──                  │
│                                 │
│  Total shift time:    8h 03m    │
│  Less breaks:        -0h 30m    │
│  ─────────────────────────      │
│  Billable hours:      7h 33m    │
│  Estimated pay:      $320.88    │
│                                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  │   END SHIFT & SUBMIT ✓ │    │
│  │                         │    │
│  └─────────────────────────┘    │
│                                 │
│  This generates your timesheet  │
│  for facility verification.     │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Push notification fires at scheduled shift end time
- Break entry: dropdown for duration (15/30/45/60 min) and type (Meal/Rest)
- Multiple breaks supported via "+ Add another break"
- Real-time summary calculation updates as breaks are added
- "END SHIFT & SUBMIT" → API `POST /shifts/{id}/check-out`
  - Body: `{ breaks: [{ duration_minutes: 30, type: "meal" }] }`
  - Records server timestamp as check-out time
  - Creates immutable timesheet record
  - Success → SCR-S08 (Shift Complete Summary)
- Cannot undo once submitted (immutable timesheet per blueprint §7)

**Push Notification Format:**
```
┌─────────────────────────────────┐
│ NIVANO CARE                     │
│ 🏁 Shift ending soon!          │
│ Tap to review your hours and    │
│ submit your timesheet.          │
└─────────────────────────────────┘
```

---

## SCR-S08: Shift Complete Summary

```
┌─────────────────────────────────┐
│                                 │
│         ┌──────────┐            │
│         │   🎉     │            │
│         └──────────┘            │
│                                 │
│     Shift Complete!             │
│     Great work today.           │
│                                 │
│  ┌─────────────────────────┐    │
│  │                          │    │
│  │  Sunnybrook LTC          │    │
│  │  May 26, 2026            │    │
│  │                          │    │
│  │  Checked in:   7:02 AM   │    │
│  │  Checked out:  3:05 PM   │    │
│  │  Breaks:       30 min    │    │
│  │  ──────────────────────  │    │
│  │  Billable:     7h 33m    │    │
│  │  Pay rate:     $42.50/hr │    │
│  │  ──────────────────────  │    │
│  │  Estimated:    $320.88   │    │
│  │                          │    │
│  └─────────────────────────┘    │
│                                 │
│  Your timesheet has been sent   │
│  to the facility for            │
│  verification. You'll be        │
│  notified once approved.        │
│                                 │
│  ┌─────────────────────────┐    │
│  │   VIEW TIMESHEET        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │   BACK TO HOME          │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Celebratory animation on screen entry
- Summary is read-only (immutable record)
- "VIEW TIMESHEET" → SCR-T02
- "BACK TO HOME" → SCR-H01
- Timesheet now awaits facility coordinator verification
- Once verified by facility → nurse gets "Timesheet Approved" notification
