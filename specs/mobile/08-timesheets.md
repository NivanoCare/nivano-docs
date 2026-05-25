# 08 — Timesheets

## SCR-T01: Timesheet List

```
┌─────────────────────────────────┐
│ ←  Timesheets                   │
│                                 │
│  ┌────────┐┌────────┐┌───────┐  │
│  │  All   ││Pending ││Approved│ │
│  │▔▔▔▔▔▔▔▔││        ││       │  │
│  └────────┘└────────┘└───────┘  │
│                                 │
│  May 2026                       │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⏳ Sunnybrook LTC        │    │
│  │ May 26 • 7:02AM-3:05PM  │    │
│  │ 7h 33m • $320.88        │    │
│  │ Status: Awaiting         │    │
│  │         Facility Review ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Maple Grove Care      │    │
│  │ May 23 • 3:00PM-11:02PM │    │
│  │ 7h 32m • $320.10        │    │
│  │ Status: Approved        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ St. Michael's         │    │
│  │ May 20 • 7:00AM-3:15PM  │    │
│  │ 7h 45m • $377.81        │    │
│  │ Status: Approved        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⚡ Grace Community        │    │
│  │ May 18 • 11PM-7:10AM    │    │
│  │ 7h 40m • $345.00        │    │
│  │ Status: Disputed        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ── Monthly Summary ──          │
│  Total hours: 30h 30m           │
│  Total earned: $1,363.79        │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Tabs filter by status: All | Pending | Approved | Disputed
- Monthly summary at bottom shows aggregate
- Each card tap → SCR-T02
- Status icons: ⏳ Pending | ✅ Approved | ⚡ Disputed
- API: `GET /timesheets?page=1&status=all`

---

## SCR-T02: Timesheet Detail

```
┌─────────────────────────────────┐
│ ←  Timesheet Detail             │
│                                 │
│  Status: ✅ APPROVED            │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Sunnybrook LTC          │    │
│  │  May 26, 2026            │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Time Record ──              │
│                                 │
│  Scheduled:   7:00 AM - 3:00 PM│
│  Actual In:   7:02 AM          │
│  Actual Out:  3:05 PM          │
│  Raw Time:    8h 03m           │
│                                 │
│  ── Breaks ──                   │
│                                 │
│  Meal break:  30 min (unpaid)  │
│                                 │
│  ── Billable Summary ──         │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Billable Hours: 7h 33m │    │
│  │  Rate:           $42.50  │    │
│  │  ─────────────────────── │    │
│  │  Gross Pay:     $320.88  │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Verification ──             │
│                                 │
│  Nurse submitted: May 26, 3:06PM│
│  Facility verified: May 26,    │
│                     4:15 PM    │
│  Verified by: Coordinator Smith │
│                                 │
│  ── Pay Rate Breakdown ──       │
│                                 │
│  Base Unit Rate:      $35.00    │
│  Experience Premium:   $4.50    │
│  Tenure Bonus:         $1.50    │
│  Demand Multiplier:    $1.50    │
│  ─────────────────────────      │
│  Total Rate:          $42.50/hr │
│                                 │
│                                 │
│  This timesheet is immutable.   │
│  Contact support for questions. │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Read-only view of immutable timesheet record
- Shows full pay rate breakdown (transparency into dynamic pricing)
- Verification trail shows who/when facility confirmed
- If status is "Pending" → shows "Awaiting facility verification" message
- If status is "Disputed" → shows dispute details + "VIEW DISPUTE" button
- No edit capability (immutable per blueprint §7)

---

## SCR-T03: Dispute Detail

```
┌─────────────────────────────────┐
│ ←  Dispute Details              │
│                                 │
│  Status: ⚡ UNDER REVIEW        │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Grace Community Health  │    │
│  │  May 18, 2026            │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Dispute Reason ──           │
│                                 │
│  Facility reported:             │
│  "Nurse arrived 20 minutes      │
│   late. Actual start should     │
│   be 11:20 PM, not 11:00 PM."  │
│                                 │
│  ── Your Recorded Times ──      │
│                                 │
│  Your check-in:   11:02 PM     │
│  Your check-out:   7:10 AM     │
│  Your billable:    7h 38m      │
│                                 │
│  ── Facility's Claim ──         │
│                                 │
│  Their start:     11:20 PM     │
│  Their end:        7:10 AM     │
│  Their billable:   7h 20m      │
│                                 │
│  ── Difference ──               │
│  18 minutes ($13.50)            │
│                                 │
│  ── Resolution ──               │
│                                 │
│  This dispute has been          │
│  escalated to the Nivano Care   │
│  Admin team for resolution.     │
│                                 │
│  Estimated resolution:          │
│  1-2 business days              │
│                                 │
│  ┌─────────────────────────┐    │
│  │  CONTACT SUPPORT        │    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Shows both nurse's recorded times and facility's disputed claim
- Calculates difference in time and pay impact
- Nurse cannot modify their submission (immutable)
- Resolution handled by Admin (per blueprint §4.5 — escalation to Admin desk)
- "CONTACT SUPPORT" opens support chat or email
- Once resolved → status updates to "Approved" or "Adjusted" with final amount
- Push notification sent when dispute is resolved
