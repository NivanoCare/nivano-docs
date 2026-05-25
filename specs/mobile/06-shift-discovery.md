# 06 — Shift Discovery & Application

## SCR-S01: Available Shifts (Browse/Search)

```
┌─────────────────────────────────┐
│  Available Shifts        🔍     │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🔍 Search by facility.. │    │
│  └─────────────────────────┘    │
│                                 │
│  Filters:                       │
│  ┌─────┐┌──────┐┌─────┐┌────┐  │
│  │Today││This Wk││ RN  ││ $$ │  │
│  └─────┘└──────┘└─────┘└────┘  │
│                                 │
│  12 shifts match your profile   │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Sunnybrook LTC          │    │
│  │ 📅 May 26 • 7:00AM-3PM │    │
│  │ 🏥 Long-Term Care       │    │
│  │ 📍 4.2 km away          │    │
│  │ 💰 $42.50/hr            │    │
│  │ 🔴 URGENT               │    │
│  │                        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Maple Grove Care        │    │
│  │ 📅 May 27 • 3:00PM-11PM│    │
│  │ 🏥 Long-Term Care       │    │
│  │ 📍 8.7 km away          │    │
│  │ 💰 $40.00/hr            │    │
│  │                        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ St. Michael's Hospital  │    │
│  │ 📅 May 28 • 7:00AM-3PM │    │
│  │ 🏥 ER/ICU               │    │
│  │ 📍 12.1 km away         │    │
│  │ 💰 $48.75/hr            │    │
│  │                        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Grace Community Health  │    │
│  │ 📅 May 29 • 11PM-7AM   │    │
│  │ 🏥 Community            │    │
│  │ 📍 6.3 km away          │    │
│  │ 💰 $45.00/hr (night)    │    │
│  │                        ›│    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Filter Bottom Sheet (on tap "🔍" or filter chips):**

```
┌─────────────────────────────────┐
│  ──────  Filter Shifts  ──────  │
│                                 │
│  Date Range                     │
│  ┌──────────┐  ┌──────────┐    │
│  │From: Today│  │To: +7 days│   │
│  └──────────┘  └──────────┘    │
│                                 │
│  Shift Type                     │
│  ┌─────┐ ┌──────┐ ┌──────┐    │
│  │☑ Day│ │☑ Eve │ │☐Night│    │
│  └─────┘ └──────┘ └──────┘    │
│                                 │
│  Unit Type                      │
│  ┌──────────┐ ┌──────────────┐  │
│  │☑ All    │ │☐ ER/ICU     │  │
│  └──────────┘ └──────────────┘  │
│  ┌──────────┐ ┌──────────────┐  │
│  │☐ LTC    │ │☐ Med/Surg   │  │
│  └──────────┘ └──────────────┘  │
│                                 │
│  Distance                       │
│  ┌─────────────────────────┐    │
│  │ ◄━━━━━━━━━●━━━━━━━━━► │    │
│  │       Max 25 km         │    │
│  └─────────────────────────┘    │
│                                 │
│  Min Pay Rate                   │
│  ┌─────────────────────────┐    │
│  │ $35 /hr minimum         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │    APPLY FILTERS (12)   │    │
│  └─────────────────────────┘    │
│  Clear all                      │
└─────────────────────────────────┘
```

**Behavior:**
- Only shows shifts where nurse holds 100% required credentials (matching engine pre-filters)
- Shifts with overlapping schedule conflicts are hidden (conflict validation)
- URGENT badge shows for shifts with urgency flags
- Distance calculated from nurse's registered address
- Pay rate is personalized (dynamic pricing algorithm applied per nurse)
- Infinite scroll pagination (20 per page)
- Pull-to-refresh
- Sorting options: Distance (default), Pay Rate, Date

**API:** `GET /shifts/available?page=1&limit=20&sort=distance&filters=...`

**Empty State:**
```
┌─────────────────────────────────┐
│                                 │
│         No shifts found         │
│                                 │
│  There are no available shifts  │
│  matching your credentials and  │
│  preferences right now.         │
│                                 │
│  Try adjusting your filters     │
│  or check back later.           │
│                                 │
│  ┌─────────────────────────┐    │
│  │    CLEAR FILTERS        │    │
│  └─────────────────────────┘    │
└─────────────────────────────────┘
```

---

## SCR-S02: Shift Detail

```
┌─────────────────────────────────┐
│ ←  Shift Details                │
│                                 │
│  ┌─────────────────────────┐    │
│  │       MAP PREVIEW       │    │
│  │    📍 Sunnybrook LTC    │    │
│  │       4.2 km away       │    │
│  └─────────────────────────┘    │
│                                 │
│  Sunnybrook Long-Term Care      │
│  🔴 URGENT — Posted 2h ago     │
│                                 │
│  ── Shift Info ──               │
│                                 │
│  📅 Date      May 26, 2026     │
│  ⏰ Time      7:00 AM - 3:00 PM│
│  ⏱️ Duration  8 hours          │
│  🏥 Unit      Long-Term Care    │
│  👩‍⚕️ Role     Registered Nurse │
│  💰 Pay       $42.50/hr        │
│  💵 Total     ~$340.00         │
│                                 │
│  ── Requirements ──             │
│                                 │
│  ✅ Nursing License (CNO)       │
│  ✅ CPR Certification           │
│  ✅ Vulnerable Sector Check     │
│                                 │
│  ── Facility Notes ──           │
│                                 │
│  "Looking for an experienced    │
│   RN comfortable with dementia  │
│   care. Station B, 2nd floor."  │
│                                 │
│  ── Facility Info ──            │
│                                 │
│  📍 45 Sunnybrook Ave          │
│     Toronto, ON M4N 3M5        │
│  📞 (416) 555-0123             │
│                                 │
│  ┌─────────────────────────┐    │
│  │   GET DIRECTIONS        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │      APPLY NOW          │    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Map preview shows facility pin (tappable → full map)
- ✅ checkmarks show credentials the nurse already has that match requirements
- Pay rate is nurse-specific (dynamic pricing model applied)
- "GET DIRECTIONS" → opens native maps
- "APPLY NOW" → SCR-S03 (confirmation bottom sheet)
- If nurse already applied → button shows "APPLICATION PENDING" (disabled)
- If shift already confirmed for nurse → button shows "VIEW ACTIVE SHIFT"

---

## SCR-S03: Apply Confirmation

```
┌─────────────────────────────────┐
│                                 │
│  (Shift Detail dimmed behind)   │
│                                 │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  │  Confirm Application    │    │
│  │                         │    │
│  │  You're applying for:   │    │
│  │                         │    │
│  │  Sunnybrook LTC         │    │
│  │  May 26 • 7AM - 3PM    │    │
│  │  $42.50/hr (~$340)      │    │
│  │                         │    │
│  │  By applying, you       │    │
│  │  confirm you are        │    │
│  │  available for the      │    │
│  │  full shift duration.   │    │
│  │                         │    │
│  │  ┌───────────────────┐  │    │
│  │  │  CONFIRM APPLY ✓  │  │    │
│  │  └───────────────────┘  │    │
│  │                         │    │
│  │  Cancel                 │    │
│  │                         │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**After applying — success state:**

```
┌─────────────────────────────────┐
│                                 │
│         ┌──────────┐            │
│         │    ✓     │            │
│         └──────────┘            │
│                                 │
│    Application Submitted!       │
│                                 │
│  Your application is now        │
│  under review by the Nivano     │
│  Care team.                     │
│                                 │
│  You'll be notified when a      │
│  decision is made.              │
│                                 │
│  ┌─────────────────────────┐    │
│  │    VIEW MY SHIFTS       │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │    BROWSE MORE SHIFTS   │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Bottom sheet / modal overlay pattern
- "CONFIRM APPLY" → API `POST /shifts/{id}/apply`
  - Success → shows success state, shift moves to "Under Review" (per blueprint §4.1)
  - Conflict error → "You have an overlapping shift" message
  - Already applied → "You've already applied to this shift"
- Application goes to Admin Dashboard for manual review
- Cancel dismisses bottom sheet, returns to shift detail

---

## SCR-S04: My Shifts

```
┌─────────────────────────────────┐
│  My Shifts                      │
│                                 │
│  ┌──────────┐ ┌──────────────┐  │
│  │ Upcoming │ │ Past         │  │
│  │▔▔▔▔▔▔▔▔▔│ │              │  │
│  └──────────┘ └──────────────┘  │
│                                 │
│  ── Confirmed ──                │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Maple Grove Care      │    │
│  │ May 27 • 3PM - 11PM    │    │
│  │ LTC • $42.50/hr        ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ St. Michael's         │    │
│  │ May 28 • 7AM - 3PM     │    │
│  │ ER/ICU • $48.75/hr     ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ── Pending Review ──           │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⏳ Sunnybrook LTC        │    │
│  │ May 26 • 7AM - 3PM     │    │
│  │ LTC • $42.50/hr        ›│    │
│  │ Applied 2 hours ago      │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Declined ──                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ❌ Grace Hospital        │    │
│  │ May 25 • 7AM - 3PM     │    │
│  │ Another candidate was    │    │
│  │ selected.               ›│    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**"Past" tab:**

```
┌─────────────────────────────────┐
│  My Shifts                      │
│                                 │
│  ┌──────────┐ ┌──────────────┐  │
│  │ Upcoming │ │ Past         │  │
│  │          │ │▔▔▔▔▔▔▔▔▔▔▔▔▔│  │
│  └──────────┘ └──────────────┘  │
│                                 │
│  May 2026                       │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Sunnybrook LTC        │    │
│  │ May 23 • 7AM - 3PM     │    │
│  │ 8.0 hrs • $340.00       │    │
│  │ Timesheet: Approved     ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Maple Grove Care      │    │
│  │ May 20 • 3PM - 11PM    │    │
│  │ 7.5 hrs • $318.75       │    │
│  │ Timesheet: Approved     ›│    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Tabs: Upcoming (default) | Past
- Upcoming grouped by: Confirmed → Pending Review → Declined
- Past grouped by month, shows total hours and earnings per shift
- Tap any card → SCR-S02 (shift detail) with context-appropriate actions
- Declined shifts show reason if available
- API: `GET /shifts/mine?status=upcoming|past&page=1`
