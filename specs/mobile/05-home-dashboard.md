# 05 — Home Dashboard

## SCR-H01: Dashboard (Home)

```
┌─────────────────────────────────┐
│  Good morning, Jane      🔔 (3) │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🟢 ACTIVE SHIFT         │    │
│  │ Sunnybrook LTC          │    │
│  │ Today 7:00 AM - 3:00 PM │    │
│  │ Status: Checked In ✓    │    │
│  │                         │    │
│  │ ┌─────────────────────┐ │    │
│  │ │   VIEW SHIFT →      │ │    │
│  │ └─────────────────────┘ │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Upcoming Shifts ──          │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📅 Tomorrow             │    │
│  │ Maple Grove Care        │    │
│  │ 3:00 PM - 11:00 PM     │    │
│  │ RN • Evening • LTC     │    │
│  │ $42.50/hr              ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📅 May 28               │    │
│  │ St. Michael's Hospital  │    │
│  │ 7:00 AM - 3:00 PM      │    │
│  │ RN • Day • ER/ICU      │    │
│  │ $48.75/hr              ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ── Quick Actions ──            │
│                                 │
│  ┌──────┐  ┌──────┐  ┌──────┐  │
│  │Browse│  │ My   │  │Time- │  │
│  │Shifts│  │Sched.│  │sheets│  │
│  └──────┘  └──────┘  └──────┘  │
│                                 │
│  ── Compliance Status ──        │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⚠️  CPR Cert expires in  │    │
│  │    28 days. Renew now › │    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Greeting adapts to time of day (morning/afternoon/evening)
- Active shift card appears only during an active shift (checked-in)
- Upcoming shifts show next 3 confirmed shifts
- Compliance warning appears when any credential is within 30 days of expiry
- Quick action tiles navigate to respective tabs/screens
- Pull-to-refresh reloads dashboard data
- 🔔 badge shows unread notification count → taps to SCR-H02

**Data Sources:**
| Section | API Endpoint |
|---------|-------------|
| Active Shift | `GET /shifts/active` |
| Upcoming Shifts | `GET /shifts/upcoming?limit=3` |
| Compliance Alerts | `GET /credentials/expiring` |
| Notification Count | `GET /notifications/unread-count` |

**Empty States:**

When no upcoming shifts:
```
┌─────────────────────────────────┐
│  ┌─────────────────────────┐    │
│  │     No upcoming shifts   │    │
│  │                          │    │
│  │  Browse available shifts │    │
│  │  to find your next one.  │    │
│  │                          │    │
│  │  ┌──────────────────┐    │    │
│  │  │  BROWSE SHIFTS   │    │    │
│  │  └──────────────────┘    │    │
│  └─────────────────────────┘    │
└─────────────────────────────────┘
```

---

## SCR-H02: Notification Center

```
┌─────────────────────────────────┐
│ ←  Notifications                │
│                                 │
│  Today                          │
│  ┌─────────────────────────┐    │
│  │ 🟢 Shift Confirmed       │    │
│  │ You're booked for        │    │
│  │ Maple Grove Care         │    │
│  │ Tomorrow 3:00 PM         │    │
│  │                 2h ago  ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⚠️ Credential Expiring   │    │
│  │ Your CPR Certification   │    │
│  │ expires in 28 days.      │    │
│  │ Upload renewal now.      │    │
│  │                 5h ago  ›│    │
│  └─────────────────────────┘    │
│                                 │
│  Yesterday                      │
│  ┌─────────────────────────┐    │
│  │ 💰 Timesheet Approved    │    │
│  │ Sunnybrook LTC shift on  │    │
│  │ May 23 — $340.00         │    │
│  │                12h ago  ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ❌ Application Declined  │    │
│  │ Your application for     │    │
│  │ Grace Hospital was not   │    │
│  │ selected.                │    │
│  │                18h ago  ›│    │
│  └─────────────────────────┘    │
│                                 │
│  Earlier This Week              │
│  ┌─────────────────────────┐    │
│  │ ✅ Shift Completed       │    │
│  │ Great work! Your shift   │    │
│  │ at St. Michael's is done.│    │
│  │                 3d ago  ›│    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Grouped by time period (Today, Yesterday, This Week, Older)
- Unread notifications have bold text + blue dot indicator
- Tap notification → deep link to relevant screen (shift detail, credential, timesheet)
- Swipe left to dismiss/mark read
- API: `GET /notifications?page=1&limit=20` (paginated, infinite scroll)

**Notification Types:**

| Type | Icon | Deep Link Target |
|------|------|-----------------|
| Shift Confirmed | 🟢 | SCR-S02 (Shift Detail) |
| Shift Reminder | ⏰ | SCR-S02 (Shift Detail) |
| Check-In Prompt | 📍 | SCR-S06 (Check-In) |
| Check-Out Prompt | 🏁 | SCR-S07 (Check-Out) |
| Application Declined | ❌ | SCR-S04 (My Shifts) |
| Credential Expiring | ⚠️ | SCR-P04 (Upload Doc) |
| Credential Suspended | 🚫 | SCR-X01 (Suspended) |
| Timesheet Approved | 💰 | SCR-T02 (Timesheet Detail) |
| Timesheet Disputed | ⚡ | SCR-T03 (Dispute Detail) |

---

## SCR-H03: Notification Detail

```
┌─────────────────────────────────┐
│ ←  Shift Confirmed              │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🟢                       │    │
│  │ You've been confirmed    │    │
│  │ for a shift!             │    │
│  └─────────────────────────┘    │
│                                 │
│  Facility: Maple Grove Care     │
│  Date: May 27, 2026            │
│  Time: 3:00 PM - 11:00 PM     │
│  Unit: Long-Term Care          │
│  Pay Rate: $42.50/hr           │
│                                 │
│  Address:                       │
│  123 Maple Ave, Toronto, ON    │
│  ┌─────────────────────────┐    │
│  │   OPEN IN MAPS          │    │
│  └─────────────────────────┘    │
│                                 │
│  Notes from facility:           │
│  "Please report to Station B,  │
│   2nd floor. Ask for Charge    │
│   Nurse Patricia."             │
│                                 │
│  ┌─────────────────────────┐    │
│  │   VIEW FULL SHIFT →     │    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Renders full context of the notification
- "Open in Maps" launches native maps app with facility address
- "View Full Shift" → SCR-S02
- Back navigates to notification list
